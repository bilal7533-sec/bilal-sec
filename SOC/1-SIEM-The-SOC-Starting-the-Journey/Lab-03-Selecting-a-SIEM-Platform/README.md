# Lab 3 — Selecting a SIEM Platform

## 1. Problem and SOC scenario

An organization needs centralized security monitoring but has to choose a platform that fits its data volume, team skills, budget, integrations and response process. Selecting a product only because it is popular can lead to a costly or unsupported design.

## 2. Objectives

- Identify open-source and commercial SIEM options.
- Compare platforms using operational criteria.
- Explain the roles of Elastic Stack and Wazuh.
- Justify a platform choice for a small enterprise-style lab.

## 3. Core concepts

A SIEM aggregates security telemetry, makes it searchable, applies detection logic and supports investigation. A log-management stack may provide collection, search and dashboards but still need security content, alert workflows and operational tuning.

**Elastic Stack:** Elasticsearch stores and searches events, Logstash can parse/transform them, and Kibana provides search, dashboards and security workflows.

**Wazuh:** Provides host-based security monitoring, security configuration assessment, file integrity monitoring and rule-based alert generation. It can send alert data into an Elastic environment.

**Splunk and IBM QRadar:** Commercial platforms commonly used for enterprise security analytics. Licensing, deployment model, integration and staff expertise must be evaluated.

## 4. Simple analogy

Choosing a SIEM is like choosing a vehicle for a delivery fleet. Price matters, but so do fuel cost, capacity, maintenance, reliability, route conditions and whether drivers know how to use it.

## 5. Evaluation matrix

| Criterion | Questions to ask |
|---|---|
| Cost | What are licensing, storage and support costs? |
| Data ingestion | Can it collect the required Linux, Windows and network sources? |
| Detection | Are rules, correlation and threat-intelligence workflows available? |
| Search | Can analysts filter large datasets quickly? |
| Scale | Can storage and compute grow with event volume? |
| Skills | Can the team install, operate and troubleshoot it? |
| Security | Are RBAC, auditability, protected secrets and secure transport available? |

## 6. Practical evaluation

### Task 1 — Define requirements

List the sources that matter to the lab: RHEL authentication logs, system logs, auditd, Wazuh alerts, IDS alerts and optional Windows events.

### Task 2 — Map tools to roles

```text
Filebeat / Wazuh agent  -> collect endpoint data
Logstash                -> parse and route data
Elasticsearch           -> index and search data
Kibana                  -> investigate, visualize, detect
Wazuh                   -> host monitoring and FIM
Snort                   -> network IDS
Grafana + Prometheus    -> infrastructure metrics
```

### Task 3 — Select the lab platform

The existing hands-on environment uses Docker-based Elastic Stack 9.5.7 with Filebeat and Wazuh. This choice offers a practical learning path for ingestion, search, dashboards and detection. Snort and Grafana/Prometheus extend the lab for network and infrastructure visibility.

## 7. Expected result

A defensible platform decision with a clear statement of which component collects, parses, stores, detects or visualizes each type of data.

## 8. Verification

Check that every required use case has a data source and a path to a searchable destination. A product feature list is not evidence that the feature is configured in the lab.

## 9. Troubleshooting and design pitfalls

- Do not call Prometheus/Grafana a SIEM: they primarily provide metrics monitoring and visualization.
- Do not assume every Wazuh alert automatically appears in Kibana; configure and verify the integration.
- Do not choose storage capacity without estimating daily ingest and retention.
- Check version compatibility among Elastic components and shippers.

## 10. SOC application

A SOC engineering team selects tools by detection coverage, source support, workflow integration and operational sustainability—not by brand name alone.

## 11. Limitations and security considerations

The lab's open-source stack is a learning platform, not a complete enterprise SOC service. Production selection also requires high availability, disaster recovery, access governance, retention policy, privacy and support planning.

## 12. Knowledge check

1. What is the difference between Elastic Stack and Wazuh?
2. Why are Grafana and Prometheus not a replacement for a SIEM?
3. Which factors matter more than product popularity when selecting a SIEM?
