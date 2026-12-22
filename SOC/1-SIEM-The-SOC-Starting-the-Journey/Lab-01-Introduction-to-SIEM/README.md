# Lab 1 — Introduction to SIEM

## 1. Problem and SOC scenario

An organization has Linux servers, endpoints, firewalls and applications. Each system writes its own logs. When an incident occurs, an analyst must otherwise sign in to each device and manually compare timestamps and events. This is slow and makes relationships between events easy to miss.

A Security Information and Event Management (SIEM) platform centralizes security telemetry, makes it searchable, applies detection logic and presents alerts for investigation.

## 2. Objectives

- Explain SIEM, log collection, parsing, normalization, correlation and alerting.
- Distinguish an event, an alert and an incident.
- Trace a log from its source to an analyst.
- Identify what a SIEM can and cannot prove.

## 3. Core concepts

**Event:** A recorded activity, such as an SSH login failure.

**Log source:** The system that generated the record, such as `sshd`, auditd, a firewall or a Windows Event Log.

**Collection:** Reading and transporting records from the source.

**Parsing and normalization:** Turning raw text into fields with consistent meaning, such as `@timestamp`, `source.ip`, `user.name` and `event.action`.

**Correlation:** Connecting multiple related events. Five failed logins followed by a successful login may deserve investigation.

**Alert:** A detection result indicating that a rule's condition was met. It is not automatically proof of compromise.

**Incident:** A security case that has been triaged and is being managed through response procedures.

## 4. Simple analogy

A SIEM is like a building's central security office. Cameras, door readers and alarms are the data sources. The office collects their records, puts them on one timeline and alerts guards when a pattern needs attention. A guard still has to validate what happened.

## 5. Architecture

```text
Linux / Windows / Firewall / Applications
                  |
             Log shippers
          (Filebeat / agents)
                  |
          Log processing layer
             (Logstash)
                  |
          Searchable storage
           (Elasticsearch)
                  |
       Dashboards / detection rules
             (Kibana)
                  |
          SOC triage and response
```

Wazuh can provide host-based monitoring, rule-based analysis and file-integrity monitoring. Elastic Stack provides collection, search, dashboards and detection workflows. They are related tools, not interchangeable names for the same component.

## 6. Lab environment

This learning track uses the existing RHEL 9.8 host `siem-test`, Docker-based Elastic Stack 9.5.7, Filebeat, Wazuh and Kibana. The SIEM host has been observed at `192.168.40.128`; confirm the current address before using it.

## 7. Practical tasks

### Task 1 — Identify the services

```bash
hostnamectl
ip -br address
docker compose ps
```

Run the Docker command from the directory containing the Elastic `docker-compose.yml`.

### Task 2 — Confirm the SIEM endpoints

```bash
curl -u elastic http://localhost:9200/
```

The command prompts for the Elasticsearch password. Do not put a real password directly in shell history.

Open Kibana in a browser at `http://<SIEM-HOST>:5601` when the lab network permits access.

### Task 3 — Follow one event

Generate a benign message:

```bash
logger "SOC-LAB-01 test event from $(hostname)"
```

Check the local system journal:

```bash
journalctl -n 20 --no-pager
```

Then locate the event in the configured collection and search interface. A locally visible message does not prove that the SIEM ingested it; confirm the event in Elasticsearch/Kibana too.

## 8. Expected result and interpretation

You should be able to explain the event's source, collection path, stored representation and search location. The test message is benign test data, not a security alert.

## 9. Verification and troubleshooting

- If Elasticsearch is unavailable, inspect `docker compose ps` and `docker compose logs elasticsearch`.
- If Kibana does not load, inspect `docker compose logs kibana`.
- If the event is local but missing in Kibana, check the Filebeat input, Logstash output and selected Kibana time range.
- Check time synchronization when timestamps appear out of order.

## 10. SOC application

A SOC analyst uses this pipeline to investigate failed authentication, privilege use, suspicious process activity and network security events from one searchable location.

## 11. Limitations and security considerations

A SIEM only sees events that are collected and retained. Missing logs, incorrect timestamps, poor parsing and overly broad detection rules reduce its reliability. A matching alert is a lead for investigation, not a final verdict.

## 12. Summary and knowledge check

You learned why central collection, normalization, correlation and alerting are separate stages.

1. What is the difference between a raw event and an alert?
2. Why does a SIEM need parsing and normalization?
3. Does an alert alone prove that an attacker compromised a host? Explain.
