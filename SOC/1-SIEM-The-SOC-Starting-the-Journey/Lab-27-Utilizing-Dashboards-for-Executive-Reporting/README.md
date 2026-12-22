# Lab 27 — Utilizing Dashboards for Executive Reporting

## 1. Problem and SOC scenario

Technical dashboards can show hundreds of fields, but executives need a concise view of service health, detection trends, and operational risk. The objective is to present accurate measures without implying that every metric is a confirmed security incident.

**Existing dashboard baseline:** Grafana is already connected to Prometheus / Node Exporter. The existing dashboard is `Node Exporter Full`, with job `linux-server`, node `siem-test`, and instance `localhost:9100`. An earlier observed panel showed CPU Busy at approximately **13.3%** at that time; it is a historical screenshot value, not a current reading.

## 2. Concepts

- **Operational metric:** CPU, memory, disk, ingestion delay, or service availability.
- **Security event:** a recorded activity such as an authentication failure or IDS alert.
- **Incident:** a validated security situation, not simply an event count.
- **Executive dashboard:** a small set of trusted indicators with plain-language labels and context.

Analogy: engineers need the machine's detailed gauges; executives need the dashboard's warning lights and trend line, with enough context to decide what action is needed.

## 3. Architecture and data flow

~~~text
RHEL 9.8 host metrics
       |
       v
Node Exporter :9100
       |
       v
Prometheus
       |
       v
Grafana: executive infrastructure view

Wazuh / Snort / Elastic detections
       |
       v
Elasticsearch 9.5.7
       |
       v
Kibana Discover / Lens
       |
       v
SOC event and alert dashboard
       |
       v
Executive summary (validated metrics only)
~~~

## 4. Build the infrastructure view in Grafana

Open the existing Grafana instance and inspect the existing `Node Exporter Full` dashboard before creating a second dashboard. Use the configured Prometheus data source; do not add another data source unless its endpoint and credentials are known.

Useful PromQL panels:

**CPU utilization (%):**

~~~promql
100 * (1 - avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])))
~~~

**Memory utilization (%):**

~~~promql
100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)
~~~

**Filesystem utilization (%):**

~~~promql
100 * (1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"})
~~~

Use readable panel titles: `CPU Utilization`, `Memory Utilization`, and `Root Disk Used`. Set appropriate time ranges and do not treat resource pressure as proof of an attack.

## 5. Build the SOC event view in Kibana

Use existing data views for Wazuh, Snort, and the lab detection indices. Before saving panels, verify the fields actually exist in the selected data view.

Useful executive panel ideas:
- Security alerts by severity.
- Events over time.
- Top source IPs for investigated detections.
- Wazuh file-integrity changes.
- Snort IDS events by signature or SID.
- Open versus closed cases, only if the case workflow is actually used.

Use labels such as `High-severity alerts` rather than technical field names. Add a note that event volume and alert volume are not the same as incident volume.

## 6. Result interpretation

**Previously observed:** Node Exporter Full was available in Grafana for `siem-test` through `localhost:9100`; CPU Busy displayed around 13.3% in one earlier observation.

**Expected result for this lab:** an infrastructure dashboard that shows time-based resource health and a Kibana dashboard that summarizes available SOC event data. Do not report invented incident counts or assume all Snort documents are Elastic Security alerts.

Validation:
- [ ] Grafana panels return recent Prometheus samples.
- [ ] Kibana panels use the correct data view and timestamp.
- [ ] Empty panels are investigated, not hidden.
- [ ] Labels and definitions are understandable to a non-technical reader.
- [ ] Dashboard permissions are restricted to authorized users.

## 7. Troubleshooting and governance

- **Grafana shows no data:** check Prometheus target health and Node Exporter reachability on port 9100.
- **Kibana panel is empty:** check index pattern, time picker, and field mappings.
- **Counts differ:** document whether the panel counts raw events, alerts, or cases.
- **High CPU:** correlate with workload, containers, and indexing before raising a security incident.

Never publish a public snapshot containing usernames, IP addresses, or host details without approval.

## 8. SOC relevance and knowledge check

Executive reporting converts monitoring evidence into decisions about risk, availability, and response priorities.

1. Why should raw IDS event counts not be labelled as confirmed incidents?
2. What is the difference between Grafana infrastructure metrics and Kibana security events?
3. Which dashboard panels would help an executive understand service health?

## 9. Summary

This lab builds on the existing Prometheus/Grafana setup and the Elastic/Kibana event store. The earlier 13.3% CPU value is retained only as historical observed evidence; all new dashboard panels must be validated against live data.