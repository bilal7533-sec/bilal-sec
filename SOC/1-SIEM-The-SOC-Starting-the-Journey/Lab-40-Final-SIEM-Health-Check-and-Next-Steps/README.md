# Lab 40 — Final SIEM Health Check and Next Steps

## 1. Problem and SOC scenario

A SIEM project is not complete merely because Kibana opens or an alert was seen once. A final health check verifies collection, parsing, storage, detection, investigation, dashboards, retention, backup, access control, and operational readiness.

This lab closes the first SIEM learning track and identifies the next improvements using the actual RHEL 9.8 lab environment.

## 2. Concepts

- **Coverage:** which hosts, applications, and network controls provide telemetry.
- **Data quality:** whether events arrive with correct timestamps and useful fields.
- **Detection coverage:** whether the rules identify the behaviors they were designed for.
- **Operational readiness:** whether analysts can investigate and respond reliably.
- **Roadmap:** prioritized improvement work with owners and target dates.

Analogy: the final health check is a vehicle inspection. A working dashboard is not enough; brakes, tires, engine, records, and emergency equipment all need inspection.

## 3. Architecture and end-to-end data flow

~~~text
RHEL 9.8 / authentication / auditd
          |                 |
          v                 v
      Filebeat           Wazuh
          |                 |
          +--------+--------+
                   |
                   v
           Elasticsearch 9.5.7
                   ^
                   |
             Logstash 9.5.7

Snort 3 / network IDS
          |
          v
   Snort event pipeline
          |
          v
 Elasticsearch / Kibana

Threat Feeds -> IOC index -> Enrich -> Lab event -> Detection -> Alert

Prometheus <- Node Exporter -> Grafana
                   |
                   v
          Platform health checks
                   |
                   v
        SOC investigation and reports
~~~

## 4. Review the current environment

| Component | Recorded lab baseline |
|---|---|
| Host OS | RHEL 9.8 |
| Host name | `siem-test` |
| Elasticsearch / Kibana / Logstash | Docker-based Elastic Stack 9.5.7 |
| Filebeat | 9.5.7 |
| Wazuh | Host monitoring and FIM integration |
| Snort | 3.13.3.0; DAQ 3.0.29.0 |
| Network interface | `ens160` |
| Prometheus / Grafana | Node Exporter Full dashboard |
| ElastAlert | 2.32.0 |
| Existing threat-intel lab | `threat-intel-feodo-lab`, `feodo-ip-match`, `threat-intel-lab-events` |

These values are the retained learning-lab baseline. Re-run verification commands before treating them as the current live state.

~~~bash
cat /etc/redhat-release
hostnamectl --static
ip -br addr
docker ps --format 'table {{.Names}}\\t{{.Image}}\\t{{.Status}}'
systemctl is-active filebeat
systemctl is-active auditd
~~~

## 5. Check core SIEM services and data

~~~bash
# Elasticsearch cluster and node health.
curl -u elastic 'http://localhost:9200/_cluster/health?pretty'
curl -u elastic 'http://localhost:9200/_cat/nodes?v'

# Current indices and data streams.
curl -u elastic 'http://localhost:9200/_cat/indices?v'
curl -u elastic 'http://localhost:9200/_data_stream?pretty'

# Filebeat health.
sudo filebeat test config -c /etc/filebeat/filebeat.yml -e
sudo filebeat test output -c /etc/filebeat/filebeat.yml -e

# Host and disk health.
free -h
df -h
docker stats --no-stream
~~~

Then verify in Kibana:
- Discover can find recent events from the expected data views.
- timestamps and host identity are correct;
- Wazuh FIM events have useful fields and rule descriptions;
- Snort records are distinguishable from Elastic Security alerts;
- detection rules are enabled and have successful recent executions;
- dashboards use current data and a clear time range;
- RBAC restricts administration and sensitive data.

## 6. Review strengths and gaps

**Recorded strengths:**
- Elastic Stack 9.5.7 and Filebeat 9.5.7 are deployed.
- Wazuh FIM and auditd evidence were integrated into Elastic.
- Snort 3 local rules were validated and events were visible in Kibana.
- Grafana/Prometheus Node Exporter monitoring was demonstrated.
- RBAC and POSIX ACL behavior was tested.
- Lab 23 completed an IOC feed, Enrich Policy, Grok extraction, event enrichment, Discover view, and an Elastic Security alert for synthetic historical IOC data.

**Known limitations to keep visible:**
- The Lab 23 Feodo feed timestamp was old relative to the lab date and indicators were marked `historical_unverified`; this is not proof of current malicious reputation.
- Automatic scheduled feed refresh and real malicious connection testing were not implemented.
- Windows event forwarding and SMTP email delivery were not evidenced as completed.
- A custom retention-expiry deletion test was not evidenced.
- A snapshot repository and restore test are not yet evidenced.
- New labs 24–39 are documentation and execution guides; their expected outputs must not be presented as completed until run.

## 7. Prioritized roadmap

| Priority | Improvement | Why it matters |
|---|---|---|
| 1 | Complete and test Elasticsearch snapshot/restore | Protect evidence and detection configuration |
| 2 | Automate threat-feed refresh with freshness checks | Avoid stale IOC matching |
| 3 | Finish Windows log forwarding and validate source fields | Increase endpoint coverage |
| 4 | Tune and periodically review detection rules | Reduce alert noise without losing coverage |
| 5 | Add tested onboarding for new log sources | Improve visibility safely |
| 6 | Improve executive and SOC reporting | Make metrics and decisions understandable |
| 7 | Document incident response and approval workflow | Ensure response is accountable and repeatable |

Do not scale the cluster or raise heap/shard counts without measuring resource pressure and workload first. The recorded host is a small lab machine, not a production sizing target.

## 8. Final result and acceptance checklist

**Expected final outcome:** a verified health-check record showing which components are healthy, which data sources are ingesting, which detections work, which dashboards display data, which backups can be restored, and which gaps remain.

Acceptance checklist:
- [ ] RHEL and Docker service health recorded.
- [ ] Elasticsearch cluster health checked.
- [ ] Filebeat configuration and output tests pass.
- [ ] Wazuh and auditd event flow verified.
- [ ] Snort event flow and alert distinction documented.
- [ ] Detection rule positive and benign tests recorded.
- [ ] Grafana and Kibana dashboards reviewed.
- [ ] RBAC access tested with least privilege.
- [ ] Retention and snapshot restore tests completed.
- [ ] Incident response owner and escalation process documented.
- [ ] Roadmap owners and dates assigned.

## 9. SOC relevance and knowledge check

The final health check demonstrates that SIEM engineering is an end-to-end discipline: collection, parsing, storage, detection, investigation, reporting, resilience, and governance must work together.

1. Why is an open Kibana page not sufficient proof of SIEM health?
2. Why should a threat-intelligence match with stale indicators remain low-confidence?
3. Which three improvements should be prioritized before adding more data sources?

## 10. Summary

Lab 40 consolidates the actual components and prior evidence from the existing RHEL 9.8 environment. It clearly separates completed lab capabilities from unverified integrations and defines a practical roadmap for improving the SIEM without unnecessary reinstallation or risky infrastructure changes.