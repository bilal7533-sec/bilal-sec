# Lab 19 — Creating a Real-Time Dashboard

## 1. Problem and SOC scenario

A SOC engineer needs continuous visibility into the health and performance of the monitoring host. If CPU, memory, disk or network utilization suddenly changes, the analyst needs context to determine whether it is routine load, a fault or a possible security signal.

## 2. Objectives

- Understand Prometheus metrics collection.
- Explain the role of Node Exporter and Grafana.
- Build a dashboard with a short refresh interval.
- Distinguish infrastructure metrics from SIEM security events.

## 3. Core concepts

**Prometheus** scrapes numeric metrics from configured targets and stores time-series samples. **Node Exporter** exposes Linux host metrics. **Grafana** queries a data source and visualizes those metrics.

Prometheus metrics are not automatically security alerts. They provide operational context that can support investigation.

## 4. Simple analogy

Prometheus is the instrument reader that records engine temperature and fuel pressure. Grafana is the dashboard that displays those readings. A high reading tells you to investigate; it does not explain the cause by itself.

## 5. Architecture

```text
RHEL host
   |
Node Exporter :9100
   |
Prometheus scrape
   |
Prometheus data source
   |
Grafana dashboard
   |
SOC / infrastructure investigation
```

## 6. Practical implementation

### Task 1 — Verify the exporter and Prometheus target

```bash
curl -s http://localhost:9100/metrics | head
```

In Prometheus, check **Status → Targets** and confirm the Linux target is UP.

### Task 2 — Review useful PromQL queries

CPU busy percentage:

```promql
100 * (1 - avg by (instance) (
  rate(node_cpu_seconds_total{mode="idle"}[5m])
))
```

Memory used percentage:

```promql
100 * (1 -
  node_memory_MemAvailable_bytes /
  node_memory_MemTotal_bytes
)
```

Network receive rate:

```promql
rate(node_network_receive_bytes_total[5m])
```

Use the actual metric labels and target names exposed by your Prometheus instance.

### Task 3 — Review the Grafana dashboard

The retained session used the **Node Exporter Full** dashboard with Prometheus as its data source. The host was displayed as `siem-test`, instance `localhost:9100`. One observed CPU Busy panel showed about 13.3% at the time of the screenshot; that value is time-specific, not an expected constant.

Set a short refresh such as 5 seconds only when the data source and host can support that polling frequency.

### Task 4 — Investigate a metric change

When network traffic or CPU rises, compare the time window with:
- SSH authentication events.
- Wazuh FIM alerts.
- Snort IDS records.
- Docker and system logs.
- Known maintenance or backup jobs.

## 7. Observed result and interpretation

Grafana displayed Node Exporter metrics through Prometheus, including CPU, memory, disk and network indicators. The session also showed a Docker Hub image-pull timeout for Prometheus/Node Exporter images while GitHub Container Registry connectivity was available. This was an image-registry connectivity issue, not proof of a security event.

## 8. Verification

- Exporter endpoint returns metrics.
- Prometheus target is UP.
- Grafana data source test succeeds.
- Dashboard panels return recent samples.
- Metric time range and refresh interval are understood.

## 9. Troubleshooting

- No data: check exporter service, Prometheus target and scrape configuration.
- Target DOWN: test network reachability and port 9100.
- Dashboard empty: confirm data source and metric names.
- Registry pull timeout: inspect DNS, routing and registry connectivity; do not repeatedly restart healthy containers.

## 10. SOC application

Metrics can reveal resource exhaustion, unexpected network volume, abnormal service load and possible denial-of-service symptoms. Correlate metric anomalies with logs and IDS data before classifying them.

## 11. Limitations and security considerations

Node Exporter does not identify the user or process responsible for every metric change. Metrics can be delayed or sampled. Restrict exporter access and avoid exposing Prometheus/Grafana publicly.

## 12. Knowledge check

1. What does Node Exporter expose?
2. Why is a CPU spike not automatically a security incident?
3. Which logs would you correlate with an unexplained network increase?
