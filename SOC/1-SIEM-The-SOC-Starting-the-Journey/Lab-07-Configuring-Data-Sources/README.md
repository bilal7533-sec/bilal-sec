# Lab 7 — Configuring Data Sources

## 1. Problem and SOC scenario

A SIEM is only as useful as the events it receives. A SOC team needs to decide which systems matter, which logs are available, how they will be collected and how to prove that the data reached the search platform.

## 2. Objectives

- Identify high-value security log sources.
- Configure a shipper to collect Linux and Wazuh records.
- Understand the Filebeat-to-Logstash path.
- Verify collection, transport and indexing independently.

## 3. Core concepts

**Data source:** A system or application that generates events.

**Input:** The file, journal or event channel read by the shipper.

**Shipper:** A lightweight agent that forwards data, such as Filebeat.

**Destination:** The receiving service, such as Logstash.

**Fields and tags:** Metadata used to identify the host and classify the event.

## 4. Simple analogy

A SIEM data source is a branch office producing paperwork. Filebeat is the courier, Logstash is the sorting room, and Elasticsearch is the archive. If the courier never collects a document, the archive cannot search it.

## 5. Architecture used in the lab

```text
RHEL 9.8
  |-- /var/log/secure
  |-- /var/log/messages
  |-- /var/log/audit/audit.log
  |-- /var/ossec/logs/alerts/alerts.json
                |
             Filebeat
                |
         Logstash TCP/Beats 5044
                |
          Elasticsearch
                |
              Kibana
```

## 6. Practical implementation

### Task 1 — Identify available log files

```bash
sudo ls -l /var/log/secure /var/log/messages
sudo ls -l /var/log/audit/audit.log
sudo ls -l /var/ossec/logs/alerts/alerts.json
```

A missing file may indicate that the relevant service is not installed or has a different log destination. Do not silently create an empty file and treat it as evidence.

### Task 2 — Review Filebeat inputs

The existing lab configuration used inputs equivalent to:

```yaml
filebeat.inputs:
  - type: filestream
    id: rhel9-authentication
    enabled: true
    paths:
      - /var/log/secure
    tags: ["rhel9", "authentication"]
    fields:
      log_source: rhel9
      log_category: authentication
    fields_under_root: true

  - type: filestream
    id: rhel9-system-messages
    enabled: true
    paths:
      - /var/log/messages
    tags: ["rhel9", "system"]
    fields:
      log_source: rhel9
      log_category: system
    fields_under_root: true
```

The lab also configured Linux audit and Wazuh JSON alert inputs. For JSON alert files, use an NDJSON parser only when each line is a separate JSON document.

### Task 3 — Verify the configuration and output

```bash
sudo filebeat test config -e
sudo filebeat test output -e
sudo systemctl status filebeat --no-pager
```

When the tests pass, restart Filebeat after a controlled configuration change:

```bash
sudo systemctl restart filebeat
sudo journalctl -u filebeat -n 50 --no-pager
```

## 7. Expected result and interpretation

The configuration test should report that the YAML is valid. The output test should establish a connection to the configured Logstash destination. Filebeat logs should show that inputs are running and events are being published.

A successful output test does not prove that every configured file contains events; inspect the indexed documents in Kibana.

## 8. Verification

- Confirm the source paths exist and are readable.
- Check Filebeat input IDs and configured tags.
- Check Filebeat output connectivity.
- In Kibana Discover, filter on the lab field `log_source: rhel9`.
- Open a document and confirm host, timestamp and message fields.

## 9. Troubleshooting

- Permission denied: check service account access and SELinux policy; do not weaken permissions broadly.
- No documents: check file path, file activity, Filebeat logs and Logstash pipeline.
- Duplicate events: review input IDs and overlapping paths.
- JSON parse issues: confirm that each line is valid JSON before enabling NDJSON parsing.

## 10. SOC application

Multiple source categories let analysts separate authentication, system, audit and endpoint alerts. Consistent tags make it easier to build searches and dashboards.

## 11. Limitations and security considerations

Collect only sources needed for the use case. Protect sensitive logs, avoid collecting secrets, restrict shipper credentials and monitor ingestion lag. A configured input is not proof of successful ingestion.

## 12. Knowledge check

1. What is the difference between a Filebeat input and its output?
2. Why should each input have a unique ID?
3. How would you prove that a Wazuh alert reached Elasticsearch?
