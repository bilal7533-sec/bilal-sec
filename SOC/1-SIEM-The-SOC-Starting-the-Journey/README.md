# 1 — SIEM: The SOC Starting the Journey

This learning track introduces Security Information and Event Management (SIEM) from the ground up. It uses the **Zero-to-Understanding Method**: understand the security problem, learn the concepts, follow the data flow, implement the lab, interpret the results, and validate the outcome.

## Learning approach

Every lab explains:

- The real-world problem and SOC scenario.
- The core concepts and a simple analogy.
- The architecture and data flow.
- What each command or configuration does and why it is needed.
- Expected output and how to interpret it.
- Verification, troubleshooting and security considerations.
- What was actually achieved versus what remains outside the lab scope.
- A short knowledge check to confirm understanding.

See the [Zero-to-Understanding Method](../README.md) for the full learning framework.

## Labs before Lab 23

| Lab | Title | Main skills |
|---|---|---|
| [Lab 01](Lab-01-Introduction-to-SIEM/README.md) | Introduction to SIEM | SIEM fundamentals, log collection, correlation, alerting |
| [Lab 02](Lab-02-Preparing-the-Lab-Environment/README.md) | Preparing the Lab Environment | VM sizing, IP addressing, routing, service baseline |
| [Lab 03](Lab-03-Selecting-a-SIEM-Platform/README.md) | Selecting a SIEM Platform | Platform comparison, requirements, component roles |
| [Lab 04](Lab-04-Installing-Your-Chosen-SIEM/README.md) | Installing Your Chosen SIEM | Docker Compose, Elasticsearch, Logstash, Kibana |
| [Lab 05](Lab-05-Navigating-the-SIEM-Interface/README.md) | Navigating the SIEM Interface | Kibana, Discover, data views, dashboards, Security |
| [Lab 07](Lab-07-Configuring-Data-Sources/README.md) | Configuring Data Sources | Filebeat, RHEL logs, Wazuh JSON, Logstash |
| [Lab 08](Lab-08-Gathering-Windows-Event-Logs/README.md) | Gathering Windows Event Logs | Windows Security/System/Application channels, Winlogbeat |
| [Lab 09](Lab-09-Gathering-Linux-Syslogs/README.md) | Gathering Linux Syslogs | journald, rsyslog, Filebeat, authentication logs |
| [Lab 10](Lab-10-Enabling-Firewall-or-Router-Logs/README.md) | Enabling Firewall or Router Logs | Remote syslog, collector validation, network telemetry |
| [Lab 11](Lab-11-Parsing-and-Normalization-Basics/README.md) | Parsing and Normalization Basics | Raw events, parsing, ECS fields, mappings |
| [Lab 12](Lab-12-Custom-Field-Extraction/README.md) | Custom Field Extraction | Regex, Grok, structured field extraction |
| [Lab 13](Lab-13-Basic-SIEM-Dashboards/README.md) | Basic SIEM Dashboards | Kibana visualizations, aggregations, dashboard design |
| [Lab 14](Lab-14-Setting-Up-Email-Notifications/README.md) | Setting Up Email Notifications | Alert conditions, connectors, SMTP verification |
| [Lab 15](Lab-15-Basic-Correlation-Rules/README.md) | Basic Correlation Rules | EQL sequence, brute-force detection, threshold logic |
| [Lab 16](Lab-16-Investigating-Alerts-in-a-SIEM-System/README.md) | Investigating Alerts in a SIEM System | Triage, event drill-down, evidence and classification |
| [Lab 17](Lab-17-Host-Monitoring-Configuration/README.md) | Host Monitoring Configuration | Wazuh FIM, auditd, endpoint alerts |
| [Lab 18](Lab-18-Network-Traffic-and-IDS-Integration/README.md) | Network Traffic & IDS Integration | Snort 3, local rules, Kibana investigation |
| [Lab 19](Lab-19-Creating-a-Real-Time-Dashboard/README.md) | Creating a Real-Time Dashboard | Prometheus, Node Exporter, Grafana, metrics |
| [Lab 20](Lab-20-Role-Based-Access-Control/README.md) | Role-Based Access Control | Linux groups, permissions, POSIX ACLs, ACL mask |
| [Lab 21](Lab-21-Searching-and-Filtering-Data/README.md) | Searching & Filtering Data | Kibana KQL, time range, severity, saved queries |
| [Lab 22](Lab-22-Index-Maintenance-and-Data-Retention/README.md) | Index Maintenance & Data Retention | Elasticsearch indexes, data streams, lifecycle and retention |

## Source numbering notes

- The supplied course file contains no Lab 06 section. No Lab 06 content has been invented or published.
- The supplied file labels both “Parsing & Normalization Basics” and “Custom Field Extraction” as Lab 12. To preserve numeric order before Lab 13, **Parsing & Normalization Basics** is published as Lab 11; **Custom Field Extraction** remains Lab 12.
- Lab 23 remains the next numbered lab in this learning track.

## Evidence and implementation boundaries

These pages are practical learning guides, not blanket claims that every optional task was completed on a live system. Commands marked as examples or expected results are instructional. Observed RHEL/Elastic/Wazuh/Snort/Grafana/RBAC details are identified in the relevant pages. In particular, Windows endpoint forwarding, SMTP delivery and a completed custom retention-expiry test are not claimed as verified by the retained session evidence.

## Lab environment

The practical environment documented in this track includes:

- RHEL 9.8 host `siem-test`.
- Docker-based Elastic Stack 9.5.7: Elasticsearch, Logstash and Kibana.
- Filebeat for Linux log collection.
- Wazuh for host monitoring and file-integrity alerts.
- Snort 3 for network IDS.
- Prometheus, Node Exporter and Grafana for infrastructure metrics.

Environment details are recorded for reproducibility. They are not production architecture recommendations.
