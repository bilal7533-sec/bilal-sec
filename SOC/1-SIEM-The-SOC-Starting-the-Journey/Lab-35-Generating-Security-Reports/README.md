# Lab 35 — Generating Security Reports

## 1. Problem and SOC scenario

A SOC needs to communicate findings consistently: what was detected, which systems were involved, how many events were observed, what was investigated, and what action remains open. A report should be reproducible and must distinguish events, alerts, and incidents.

**Environment fit:** Elasticsearch 9.5.7, Kibana, Wazuh, Snort 3, Filebeat, and Prometheus/Grafana. Existing data includes the `auth-lab1` detection exercise and isolated threat-intelligence lab indices.

## 2. Concepts

- **Security report:** a structured summary of validated evidence and operational status.
- **Metric:** a count or measurement with a defined meaning.
- **Event count:** number of raw event documents.
- **Alert count:** number of rule-generated detections.
- **Incident count:** number of validated cases or incidents.
- **Evidence reference:** a query, event ID, alert ID, screenshot, or hash that another analyst can reproduce.

Analogy: a report is the SOC's handover note. It should tell the next person what happened, how it was verified, and what still needs a decision.

## 3. Architecture and data flow

~~~text
Wazuh / Snort / authentication data
                 |
                 v
          Elasticsearch
                 |
                 v
      Discover / Search / Aggregations
                 |
                 v
       Validate counts and time range
                 |
                 v
          Analyst interpretation
                 |
                 v
     Markdown / CSV / PDF report
                 |
                 v
       Restricted stakeholder sharing
~~~

## 4. Inventory data before reporting

~~~bash
# Identify current indices and data streams.
curl -u elastic 'http://localhost:9200/_cat/indices?v'
curl -u elastic 'http://localhost:9200/_data_stream?pretty'

# Confirm fields in the known authentication lab index.
curl -u elastic \
  'http://localhost:9200/auth-lab1/_field_caps?fields=@timestamp,event.action,user.name,source.ip&pretty'
~~~

Use only indices and fields confirmed by the API. Do not assume that every Wazuh or Snort dataset shares the same schema.

## 5. Generate an event trend report

~~~bash
curl -u elastic -X POST \
  'http://localhost:9200/auth-lab1/_search?pretty' \
  -H 'Content-Type: application/json' \
  -d '{
    "size": 0,
    "query": {
      "range": {"@timestamp": {"gte": "now-7d", "lte": "now"}}
    },
    "aggs": {
      "events_per_day": {
        "date_histogram": {
          "field": "@timestamp",
          "calendar_interval": "day"
        }
      }
    }
  }'
~~~

If the data set contains a keyword field for the user or action, add a terms aggregation using the exact field name reported by `_field_caps`.

## 6. Assemble a consistent SOC report

Recommended sections:

1. **Executive summary:** one paragraph about the reporting period and material findings.
2. **Scope:** hosts, data sources, indices, time range, and timezone.
3. **Metrics:** raw event counts, alerts, and incidents reported separately.
4. **Notable findings:** alert title, rule, severity, source, affected asset, evidence reference.
5. **Analyst assessment:** true positive, false positive, suspicious, or inconclusive—with justification.
6. **Actions:** approved containment, recovery, owner, and status.
7. **Limitations:** missing sources, retention gaps, parser issues, or unverified indicators.
8. **Next steps:** prioritized actions, owners, and due dates.

Use Kibana Discover exports for small evidence extracts and Lens dashboards for charts. Use Grafana for Prometheus host health; do not label a CPU metric as a security finding.

## 7. Results

**Previously observed evidence:** one earlier Snort data view displayed 267 IDS event documents while Elastic Security showed zero alerts at that point. This illustrates why raw IDS documents and rule-generated alerts must be reported as separate measures; it is not a current count.

**Expected Lab 35 result:** a report with a reproducible time window, data-source inventory, event trend, validated alert references, analyst assessment, and limitations.

**Not evidenced:** a new PDF/CSV security report generated and reviewed by a stakeholder.

## 8. Troubleshooting and controls

- **Counts are zero:** check index name, time field, timestamp range, and field mapping.
- **Numbers disagree:** check whether one source counts events, another counts alerts, and another counts cases.
- **Missing host data:** check Filebeat/Wazuh agent health and index availability.
- **CSV contains sensitive data:** restrict output permissions and remove unnecessary identifiers before sharing.
- **Time zone mismatch:** report in UTC and state the display timezone.

## 9. SOC relevance and knowledge check

Reporting supports shift handovers, audit evidence, management decisions, and detection-improvement planning.

1. Why must event, alert, and incident counts be separate?
2. What details make a query reproducible?
3. Why should limitations be included in a report?

## 10. Summary

This lab uses the existing Elastic and Grafana data paths to create a reproducible report. Historical counts are clearly labelled as historical, and no new report output is claimed before generation.