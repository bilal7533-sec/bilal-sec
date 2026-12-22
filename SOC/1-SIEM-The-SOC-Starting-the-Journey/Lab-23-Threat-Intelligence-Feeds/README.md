# Lab 23 — Threat Intelligence Feeds: SIEM Integration and IOC Correlation

## 1. Lab overview

**Lab number:** 23  
**Lab title:** Threat Intelligence Feeds — SIEM Integration and IOC Correlation  
**Platform:** RHEL 9.8, Elastic Stack 9.5.7, Kibana, Filebeat, Elastic Security  
**Lab type:** Hands-on proof of concept (PoC)

### Problem and SOC scenario

A SIEM collects security events from Linux systems, but an event containing an IP address does not automatically tell an analyst whether that IP is associated with a known threat.

A SOC team can enrich its events with external threat intelligence. The SIEM extracts an indicator from an event, compares it with a threat-intelligence dataset, adds context when a match is found, and allows a detection rule to create an alert.

This lab built that workflow using IP addresses as Indicators of Compromise (IOCs).

> **Important evidence boundary:** The feed downloaded for this lab reported a last-update time of **2026-03-04 14:28:39 UTC**. The lab was performed on 2026-12-22. The five downloaded IPs were therefore retained as **historical_unverified** indicators for learning and correlation testing. A match in this lab is not proof that an IP was currently malicious or that a real system was compromised.

## 2. Concepts explained

### Threat Intelligence Feed

A threat-intelligence feed is a source of indicators and related context, such as IP addresses, domains, URLs, and file hashes. A SOC can use these indicators to add context to events and support detection and investigation.

### IOC

An Indicator of Compromise (IOC) is an observable value that may be associated with malicious activity. An IP address can be an IOC, but its reputation and freshness must be validated before treating it as evidence of an active threat.

### Elasticsearch index

An Elasticsearch index stores searchable documents. This lab used one index for threat indicators and another isolated index for test security events.

### Grok processor

Grok extracts structured fields from unstructured text. In this lab it extracted an IP address from an audit-log string containing **addr=...**, placing the result in **source.ip**.

### Enrich policy and processor

The Enrich Policy defines which indicator index and field should be used for matching. The Enrich Processor performs that lookup while an ingest pipeline processes a document and adds matching context to the event.

### Detection rule

An Elastic Security detection rule periodically searches for documents that meet a query. When the rule finds a qualifying event, Elastic Security can create an alert for investigation.

## 3. Architecture and data flow

~~~text
External Feodo Tracker IP feed
             |
             v
Clean and extract IP indicators
             |
             v
Elasticsearch: threat-intel-feodo-lab
             |
             v
Enrich Policy: feodo-ip-match
             |
             |                         RHEL audit-style event
             |                                    |
             |                                    v
             |                           event.original text
             |                                    |
             |                                    v
             |                              Grok processor
             |                                    |
             |                                    v
             +---------------------------> source.ip
                                                  |
                                                  v
                                         Enrich Processor
                                                  |
                                                  v
                                      threat.enrichment context
                                                  |
                                                  v
                              Elasticsearch: threat-intel-lab-events
                                                  |
                                                  v
                                      Kibana Discover / Data View
                                                  |
                                                  v
                                      Elastic Security detection
                                                  |
                                                  v
                                              Alert
~~~

## 4. Lab environment and prerequisites

The lab used the existing environment; no new SIEM installation was required.

| Component | Lab configuration |
|---|---|
| Operating system | RHEL 9.8 |
| Elasticsearch | 9.5.7 |
| Kibana | Existing Docker-based deployment |
| Log collection | Filebeat 9.5.7 |
| Event source used for parsing tests | RHEL audit-log format |
| Threat-intelligence source | Feodo Tracker (abuse.ch) |
| Elasticsearch endpoint | http://localhost:9200 |

The Elasticsearch endpoint in this environment was reachable over HTTP. Attempting HTTPS returned a TLS **wrong version number** error, so the lab commands used HTTP. Do not assume that HTTP is appropriate for a production deployment; secure transport and authentication should be configured according to the production architecture.

## 5. Practical implementation

### Task 1 — Download and inspect the feed

Create a working directory:

~~~bash
mkdir -p /opt/enterprise-security-lab/threat-intel
cd /opt/enterprise-security-lab/threat-intel
~~~

Download the IP-only Feodo Tracker list:

~~~bash
curl -fL --retry 3 \
  https://feodotracker.abuse.ch/downloads/ipblocklist.txt \
  -o feodo-ipblocklist.txt
~~~

Inspect the header and entries:

~~~bash
ls -lh feodo-ipblocklist.txt
head -20 feodo-ipblocklist.txt
~~~

The file header reported:

~~~text
Last updated: 2026-03-04 14:28:39 UTC
~~~

Five IP addresses were present:

~~~text
162.243.103.246
178.62.3.223
27.133.154.218
34.204.119.63
50.16.16.211
~~~

#### Root cause: CRLF line endings

The initial IP-counting expression returned zero because the file contained carriage-return characters (CR) at line endings. This was confirmed with:

~~~bash
sed -n '8,20l' feodo-ipblocklist.txt
~~~

Remove carriage returns while extracting IPv4-formatted lines:

~~~bash
tr -d '\r' < feodo-ipblocklist.txt |
  grep -E '^[0-9]{1,3}(\.[0-9]{1,3}){3}$'
~~~

Create a clean file and count its entries:

~~~bash
tr -d '\r' < feodo-ipblocklist.txt |
  grep -E '^[0-9]{1,3}(\.[0-9]{1,3}){3}$' \
  > feodo-ipblocklist.clean.txt

wc -l feodo-ipblocklist.clean.txt
~~~

**Observed result:** 5 IP-formatted lines. This regular expression is a basic format filter, not a complete IPv4 validity check.

### Task 2 — Create the threat-intelligence index

The lab created an isolated index named:

**threat-intel-feodo-lab**

Its mapping defined the indicator as an Elasticsearch **ip** field and the feed metadata as keyword/date fields.

The important mapping fields were:

| Field | Mapping type | Purpose |
|---|---|---|
| @timestamp | date | Document time used by Kibana |
| event.kind | keyword | Event classification |
| event.created | date | Time the record was ingested |
| threat.feed.name | keyword | Feed name |
| threat.feed.reference | keyword | Feed reference |
| threat.feed.last_updated | date | Source feed's update time |
| threat.feed.status | keyword | Indicator validation state |
| threat.indicator.ip | ip | Searchable IP indicator |
| threat.indicator.type | keyword | Indicator type |

The index was created with one primary shard and zero replicas for this single-node lab.

### Task 3 — Convert indicators to bulk format and ingest them

Elasticsearch Bulk API uses newline-delimited JSON (NDJSON): an action line followed by a document line for each record.

The lab generated one document per IP and labelled each record **historical_unverified**:

~~~bash
FEED_UPDATED="2026-03-04T14:28:39Z"
INGESTED_AT=$(date -u +%FT%TZ)

: > feodo-bulk.ndjson

while IFS= read -r ip; do
  printf '{"index":{}}\n' >> feodo-bulk.ndjson

  printf '{"@timestamp":"%s","event":{"kind":"enrichment","created":"%s"},"threat":{"feed":{"name":"Feodo Tracker","reference":"https://feodotracker.abuse.ch/downloads/ipblocklist.txt","last_updated":"%s","status":"historical_unverified"},"indicator":{"ip":"%s","type":"ipv4-addr"}}}\n' \
    "$FEED_UPDATED" "$INGESTED_AT" "$FEED_UPDATED" "$ip" \
    >> feodo-bulk.ndjson
done < feodo-ipblocklist.clean.txt

wc -l feodo-bulk.ndjson
~~~

Five documents produced ten NDJSON lines: one action line and one document line per IP.

Ingest the file:

~~~bash
curl -u elastic -X POST \
  "http://localhost:9200/threat-intel-feodo-lab/_bulk?refresh=wait_for" \
  -H 'Content-Type: application/x-ndjson' \
  --data-binary @feodo-bulk.ndjson
~~~

**Observed result:**

- Bulk response: **errors: false**
- Five indexing operations returned HTTP status **201**.
- The count API returned **5**.

Verify the index count:

~~~bash
curl -u elastic \
  "http://localhost:9200/threat-intel-feodo-lab/_count?pretty"
~~~

### Task 4 — Correct the indicator document timeline

Initially, **@timestamp** held the feed's old update time while **event.created** held the actual ingestion time. To make the records visible in recent Kibana time windows, the lab updated **@timestamp** to the ingestion time while preserving the original source update time in **threat.feed.last_updated**.

~~~bash
curl -u elastic -X POST \
  "http://localhost:9200/threat-intel-feodo-lab/_update_by_query?refresh=true" \
  -H 'Content-Type: application/json' \
  -d '{
    "script": {
      "lang": "painless",
      "source": "ctx._source.put(\"@timestamp\", ctx._source.event.created)"
    }
  }'
~~~

**Observed result:** **total: 5**, **updated: 5**, and no failures.

This is a lab timeline choice. The source feed timestamp remains available in **threat.feed.last_updated** and must not be confused with the ingestion time.

### Task 5 — Create and execute the Enrich Policy

The policy name was:

**feodo-ip-match**

Its match configuration was:

- Source index: **threat-intel-feodo-lab**
- Match field: **threat.indicator.ip**
- Enrichment fields: feed name, reference, last-update time, status, and indicator type.

Create the policy:

~~~bash
curl -u elastic -X PUT \
  "http://localhost:9200/_enrich/policy/feodo-ip-match" \
  -H 'Content-Type: application/json' \
  -d '{
    "match": {
      "indices": ["threat-intel-feodo-lab"],
      "match_field": "threat.indicator.ip",
      "enrich_fields": [
        "threat.feed.name",
        "threat.feed.reference",
        "threat.feed.last_updated",
        "threat.feed.status",
        "threat.indicator.type"
      ]
    }
  }'
~~~

Execute it:

~~~bash
curl -u elastic -X POST \
  "http://localhost:9200/_enrich/policy/feodo-ip-match/_execute?wait_for_completion=true"
~~~

**Observed result:** **phase: COMPLETE**.

The policy prepares the lookup data used by the Enrich Processor. Creating a policy and executing it are separate operations.

### Task 6 — Create an enrichment pipeline

The first pipeline, **feodo-ip-enrich**, tested the Enrich Processor against an already structured **source.ip** field. It used:

- Policy: **feodo-ip-match**
- Input field: **source.ip**
- Output field: **threat.enrichment**
- **max_matches: 1**
- **ignore_missing: true**

A simulation returned enrichment for **162.243.103.246** and no enrichment for **192.0.2.10**.

### Task 7 — Parse RHEL audit text and enrich the extracted IP

The existing RHEL audit sample contained an IP inside the raw event text:

~~~text
type=USER_END ... addr=192.168.40.1 ... res=success
~~~

The field-capabilities check showed that **source.ip**, **destination.ip**, **client.ip**, and **related.ip** were not mapped in the existing generic data stream. The IP was present in the original event string, but it had not been extracted into a structured field.

The lab created a separate pipeline named **feodo-audit-enrich** with two processors:

1. Grok extracts the IP after **addr=** into **source.ip**.
2. Enrich compares **source.ip** with the **feodo-ip-match** policy and writes matching context to **threat.enrichment**.

The Grok pattern was:

~~~text
.*addr=%{IP:source.ip}.*
~~~

The pipeline was tested with two synthetic/sample documents:

| Input address | Grok result | Enrich result |
|---|---|---|
| 192.168.40.1 | Extracted to source.ip | No match |
| 162.243.103.246 | Extracted to source.ip | Historical indicator metadata attached |

The successful test demonstrated both parsing and lookup. It did not change the existing Filebeat pipeline or reprocess the existing production-style data stream.

### Task 8 — Store test events in a dedicated index

The lab created a separate event index:

**threat-intel-lab-events**

Two initial documents were stored using the **feodo-audit-enrich** pipeline:

- A normal sample event from **192.168.40.1**.
- A synthetic historical IOC event from **162.243.103.246**.

The count API returned **2**. A search for documents with **threat.enrichment.threat.indicator.ip** returned exactly one document.

Two additional synthetic events using **162.243.103.246** were then ingested to test scheduled detection.

A later search returned three enriched documents. All were synthetic lab events; they did not represent three real connections or attacks.

### Task 9 — Create a Kibana Data View and investigate in Discover

A Kibana Data View was created:

| Setting | Value |
|---|---|
| Data View name | Threat Intelligence Lab Events |
| Index pattern | threat-intel-lab-events |
| Time field | @timestamp |

The enriched document was visible in Discover with fields including:

- **source.ip**
- **event.action**
- **event.category**
- **threat.enrichment.threat.feed.name**
- **threat.enrichment.threat.feed.status**
- **threat.enrichment.threat.indicator.ip**

Useful KQL queries:

Find enriched events:

~~~text
threat.enrichment.threat.indicator.ip: *
~~~

Find events with a source IP but no enrichment:

~~~text
source.ip: * and not threat.enrichment.threat.indicator.ip: *
~~~

Find the lab indicator:

~~~text
source.ip: "162.243.103.246"
~~~

Set an appropriate time range, such as **Last 24 hours**, when reviewing the lab events.

### Task 10 — Configure and validate an Elastic Security detection rule

The rule was created in Elastic Security with these settings:

| Setting | Value |
|---|---|
| Rule name | Lab - Historical Feodo IOC Match |
| Index pattern | threat-intel-lab-events |
| Query language | KQL |
| Query | threat.enrichment.threat.indicator.ip: * |
| Severity | Low |
| Risk score | 21 |
| Schedule | Every 5 minutes |
| Additional look-back | 1 minute |
| Tags | SOC, Threat-Intel, Lab |

The first scheduled execution succeeded but created zero alerts. After fresh synthetic IOC events were ingested, a later scheduled execution succeeded and created one alert.

**Observed final evidence:**

- Execution status: **Succeeded**
- Execution duration: **703 ms**
- Alerts created in that execution: **1**
- Alert severity: **low**
- Alert risk score: **21**
- Alert reason referenced source IP **162.243.103.246**.

This verified that the detection rule could convert a matching enriched lab event into an Elastic Security alert.

## 6. Final SOC investigation interpretation

### Finding

A synthetic authentication-style event contained source IP **162.243.103.246**. The ingest pipeline extracted the IP, the Enrich Processor found it in the lab's historical indicator index, and the Elastic Security rule generated a low-severity alert.

### Evidence observed

1. The threat-intelligence index contained five indicator documents.
2. The Enrich Policy completed successfully.
3. Grok extracted the **addr=** value into **source.ip**.
4. The matching event received Feodo Tracker enrichment metadata.
5. Kibana Discover displayed the enriched document.
6. Elastic Security produced one alert during a later scheduled execution.

### Analyst conclusion

Classify this lab finding as:

**Historical IOC Match — Requires Validation**

Do not classify it as a confirmed compromise. The feed timestamp was old relative to the lab date, its status was explicitly **historical_unverified**, and the alert was generated from synthetic test data. No real malicious connection was demonstrated.

## 7. What was completed and what was not

| Capability | Lab outcome |
|---|---|
| Download an external IP feed | Completed |
| Clean line endings and extract IPs | Completed |
| Store indicators in Elasticsearch | Completed |
| Define and execute an Enrich Policy | Completed |
| Extract an IP from audit-style text with Grok | Completed |
| Correlate and enrich an event | Completed |
| Store isolated test events | Completed |
| Investigate data in Kibana Discover | Completed |
| Generate an Elastic Security alert | Completed |
| Schedule automatic feed refresh | Not implemented |
| Validate indicators as currently malicious | Not implemented |
| Automatically enrich the existing Filebeat data stream | Not implemented |
| Demonstrate a real malicious connection | Not performed |
| Configure automated blocking or response | Not implemented |

## 8. Production considerations

Before adapting this proof of concept for production:

- Choose a maintained threat-intelligence source and verify its update cadence, licensing, confidence, and expiration data.
- Track feed retrieval time separately from the source's last-update time.
- Validate IP addresses and reject malformed records before ingestion.
- Add an automated, monitored feed-refresh process.
- Decide how indicators are expired or removed when they are no longer trusted.
- Parse relevant production events into normalized ECS fields, then attach enrichment in a deliberately tested ingestion path.
- Test for false positives and account for shared hosting, NAT, proxies, and other context that can affect IP reputation.
- Protect Elasticsearch credentials and use secure transport and least-privilege access.
- Keep detection severity proportional to indicator confidence and event evidence.
- Do not automatically block an address solely because a stale or unverified feed contains it.

## 9. Knowledge check

1. Why did the initial IP extraction return zero, and how was it fixed?
2. What is the difference between an Enrich Policy and an Enrich Processor?
3. Why was Grok needed before the Enrich Processor in the audit-log example?
4. What does the **historical_unverified** status tell the analyst?
5. Why is a successful detection-rule execution not the same as an alert being created?
6. What additional work would be required before this proof of concept could be used in production?

## 10. Lab summary

This lab demonstrated an end-to-end threat-intelligence correlation proof of concept with Elasticsearch and Elastic Security. It covered feed ingestion, structured IOC storage, Grok-based IP extraction, enrichment, Kibana investigation, and scheduled alert generation.

The key learning outcome is not simply that an alert appeared. It is understanding how an external indicator becomes structured threat context on an event, how a detection rule evaluates that event, and why an analyst must validate indicator freshness and supporting evidence before declaring an incident.
