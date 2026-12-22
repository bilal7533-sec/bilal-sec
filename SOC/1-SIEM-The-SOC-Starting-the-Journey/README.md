# 1 — SIEM: The SOC Starting the Journey

This learning track introduces Security Information and Event Management (SIEM) from the ground up. It follows the **Zero-to-Understanding Method**: begin with the security problem, learn the concepts, trace the architecture and data flow, implement the lab, interpret results, and verify what was achieved.

## Learning approach

Every lab is structured around:

- Problem and real-world SOC scenario.
- Core concepts with a simple analogy.
- Architecture and end-to-end data-flow diagram.
- Environment-specific setup and commands.
- Expected output and how to interpret it.
- Observed results separated from expected results.
- Verification, troubleshooting, and security controls.
- SOC relevance and a short knowledge check.

See the [Zero-to-Understanding Method](../README.md) for the full learning framework.

## Labs 01–40

| Lab | Title | Main skills |
|---|---|---|
| [Lab 01](Lab-01-Introduction-to-SIEM/README.md) | Introduction to SIEM | SIEM fundamentals, collection, correlation, alerting |
| [Lab 02](Lab-02-Preparing-the-Lab-Environment/README.md) | Preparing the Lab Environment | VM sizing, IP addressing, routing, service baseline |
| [Lab 03](Lab-03-Selecting-a-SIEM-Platform/README.md) | Selecting a SIEM Platform | Platform comparison, requirements, component roles |
| [Lab 04](Lab-04-Installing-Your-Chosen-SIEM/README.md) | Installing Your Chosen SIEM | Docker Compose, Elasticsearch, Logstash, Kibana |
| [Lab 05](Lab-05-Navigating-the-SIEM-Interface/README.md) | Navigating the SIEM Interface | Kibana, Discover, data views, dashboards, Security |
| [Lab 07](Lab-07-Configuring-Data-Sources/README.md) | Configuring Data Sources | Filebeat, RHEL logs, Wazuh JSON, Logstash |
| [Lab 08](Lab-08-Gathering-Windows-Event-Logs/README.md) | Gathering Windows Event Logs | Windows channels, Winlogbeat, endpoint telemetry |
| [Lab 09](Lab-09-Gathering-Linux-Syslogs/README.md) | Gathering Linux Syslogs | journald, rsyslog, Filebeat, authentication logs |
| [Lab 10](Lab-10-Enabling-Firewall-or-Router-Logs/README.md) | Enabling Firewall or Router Logs | Remote syslog, collector validation, network telemetry |
| [Lab 11](Lab-11-Parsing-and-Normalization-Basics/README.md) | Parsing and Normalization Basics | Raw events, parsing, ECS fields, mappings |
| [Lab 12](Lab-12-Custom-Field-Extraction/README.md) | Custom Field Extraction | Regex, Grok, structured field extraction |
| [Lab 13](Lab-13-Basic-SIEM-Dashboards/README.md) | Basic SIEM Dashboards | Kibana visualizations, aggregations, dashboard design |
| [Lab 14](Lab-14-Setting-Up-Email-Notifications/README.md) | Setting Up Email Notifications | Alert conditions, connectors, SMTP verification |
| [Lab 15](Lab-15-Basic-Correlation-Rules/README.md) | Basic Correlation Rules | EQL sequence, brute-force detection, threshold logic |
| [Lab 16](Lab-16-Investigating-Alerts-in-a-SIEM-System/README.md) | Investigating Alerts in a SIEM System | Triage, event drill-down, evidence, classification |
| [Lab 17](Lab-17-Host-Monitoring-Configuration/README.md) | Host Monitoring Configuration | Wazuh FIM, auditd, endpoint alerts |
| [Lab 18](Lab-18-Network-Traffic-and-IDS-Integration/README.md) | Network Traffic & IDS Integration | Snort 3, local rules, Kibana investigation |
| [Lab 19](Lab-19-Creating-a-Real-Time-Dashboard/README.md) | Creating a Real-Time Dashboard | Prometheus, Node Exporter, Grafana, metrics |
| [Lab 20](Lab-20-Role-Based-Access-Control/README.md) | Role-Based Access Control | Linux groups, permissions, POSIX ACLs, ACL mask |
| [Lab 21](Lab-21-Searching-and-Filtering-Data/README.md) | Searching & Filtering Data | Kibana KQL, time range, severity, saved queries |
| [Lab 22](Lab-22-Index-Maintenance-and-Data-Retention/README.md) | Index Maintenance & Data Retention | Elasticsearch indices, data streams, lifecycle, retention |
| [Lab 23](Lab-23-Threat-Intelligence-Feeds/README.md) | Threat Intelligence Feeds | Feodo Tracker IOC ingestion, Grok, Enrich Policy, detection |
| [Lab 24](Lab-24-Alarm-Tuning/README.md) | Alarm Tuning | False-positive review, narrow exceptions, validation |
| [Lab 25](Lab-25-Basic-Incident-Response-Workflow/README.md) | Basic Incident Response Workflow | Triage, evidence, containment decision, closure |
| [Lab 26](Lab-26-Creating-an-HOA-Focused-Use-Case/README.md) | Creating an HOA-Focused Use Case | Synthetic physical-access events, custom detection |
| [Lab 27](Lab-27-Utilizing-Dashboards-for-Executive-Reporting/README.md) | Utilizing Dashboards for Executive Reporting | Grafana health metrics, Kibana SOC summaries |
| [Lab 28](Lab-28-Simple-Log-Forensics/README.md) | Simple Log Forensics | RHEL journal/auth logs, timeline, evidence hashes |
| [Lab 29](Lab-29-Regular-Expressions-in-Log-Searches/README.md) | Regular Expressions in Log Searches | grep, Python regex, IP validation |
| [Lab 30](Lab-30-Analyzing-Trends-Over-Time/README.md) | Analyzing Trends Over Time | Elasticsearch date histograms, Kibana Lens, baselines |
| [Lab 31](Lab-31-File-Integrity-Monitoring/README.md) | File Integrity Monitoring | Wazuh FIM, auditd watch, change validation |
| [Lab 32](Lab-32-Setting-Up-User-and-Entity-Behavior-Analytics/README.md) | Setting Up User and Entity Behavior Analytics | User baseline, source-IP behavior, deviations |
| [Lab 33](Lab-33-Backup-and-Restore-of-SIEM-Data/README.md) | Backup and Restore of SIEM Data | Saved Objects, snapshots, isolated restore validation |
| [Lab 34](Lab-34-Creating-a-Test-Incident-Response-Plan/README.md) | Creating a Test Incident Response Plan | Roles, escalation, tabletop exercise |
| [Lab 35](Lab-35-Generating-Security-Reports/README.md) | Generating Security Reports | Event aggregation, evidence references, reporting |
| [Lab 36](Lab-36-Automating-Simple-Responses-SOAR-Lite/README.md) | Automating Simple Responses (SOAR Lite) | Safe response queue, validation, human approval |
| [Lab 37](Lab-37-Onboarding-a-New-Log-Source/README.md) | Onboarding a New Log Source | Filebeat 9.5.7 filestream, NDJSON, validation |
| [Lab 38](Lab-38-Reviewing-System-Health-and-Performance/README.md) | Reviewing System Health & Performance | RHEL, Docker, Elasticsearch, Prometheus, Grafana |
| [Lab 39](Lab-39-Periodic-Rule-and-Alert-Review/README.md) | Periodic Rule & Alert Review | Rule inventory, positive/benign tests, review record |
| [Lab 40](Lab-40-Final-SIEM-Health-Check-and-Next-Steps/README.md) | Final SIEM Health Check & Next Steps | End-to-end validation, known gaps, improvement roadmap |

## Source numbering notes

- The supplied course source contains no Lab 06 section. No Lab 06 content has been invented or published.
- The supplied source labels both “Parsing & Normalization Basics” and “Custom Field Extraction” as Lab 12. To preserve sequence, **Parsing & Normalization Basics** is published as Lab 11; **Custom Field Extraction** remains Lab 12.
- The original course labels Lab 28 without the “Lab” prefix; it is published as Lab 28 to keep the repository numbering consistent.
- Original lab topics and order from Lab 23 through Lab 40 are preserved. Where the supplied instructions used old Ubuntu or Elastic 7.x examples, the implementation guidance was adapted to the recorded RHEL 9.8 / Elastic 9.5.7 environment.

## Evidence and implementation boundaries

These pages are practical learning guides, not blanket claims that every optional task was completed on a live system. Each page distinguishes **previously observed results** from **expected results** for work that still needs to be executed. No fabricated alert count, backup/restore outcome, Windows forwarding result, SMTP delivery, or firewall action is presented as completed.

Lab 23's threat-intelligence match used historical, unverified feed data and synthetic events. It demonstrates enrichment and alert flow; it is not evidence of a current malicious connection or confirmed compromise. Labs 24–40 include environment-aligned procedures and validation checks; execute them and add real output/evidence before marking those tasks complete.

## Lab environment baseline

The practical environment documented in this track includes:

- RHEL 9.8 host siem-test.
- Docker-based Elastic Stack 9.5.7: Elasticsearch, Logstash, and Kibana.
- Filebeat 9.5.7 for Linux log collection.
- Wazuh for host monitoring and file-integrity alerts.
- Snort 3.13.3.0 with DAQ 3.0.29.0 for network IDS.
- ElastAlert 2.32.0 with existing SSH and blocked-connection rules.
- Prometheus, Node Exporter, and Grafana for infrastructure metrics.
- Existing lab datasets including auth-lab1, threat-intel-feodo-lab, and threat-intel-lab-events.

Re-run service and version checks before each new practical exercise. These details describe the learning lab, not a production sizing or architecture recommendation.
