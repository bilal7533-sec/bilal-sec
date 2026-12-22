# Lab 38 — Reviewing System Health and Performance

## 1. Problem and SOC scenario

A SIEM may miss or delay alerts when the host runs out of memory, disk space, CPU, or ingestion capacity. The SOC must monitor both the security data path and the underlying platform.

**Environment fit:** RHEL 9.8 `siem-test`, Docker 29.x, Elastic Stack 9.5.7, Filebeat 9.5.7, Wazuh, Snort 3, Prometheus, Node Exporter, and Grafana.

## 2. Concepts

- **Host health:** CPU, memory, disk, load, and service state.
- **Ingestion health:** records received, rejected, delayed, or dropped.
- **Indexing health:** Elasticsearch cluster status, shard allocation, and indexing pressure.
- **Bottleneck:** a resource or component limiting system performance.

Analogy: a SOC pipeline is like a delivery chain. A broken truck, blocked road, or full warehouse can stop evidence reaching the analyst even if the detection rule is correct.

## 3. Architecture and data flow

~~~text
RHEL host resources
        |
        +--------------------+
        |                    |
        v                    v
Node Exporter           Docker services
        |                    |
        v                    v
 Prometheus          Elasticsearch / Logstash
        |                    |
        v                    v
    Grafana             Filebeat / Wazuh / Snort
                             |
                             v
                        Event ingestion
                             |
                             v
                         Kibana / SOC
~~~

## 4. Capture a host baseline

~~~bash
# OS, kernel, CPU and memory overview.
cat /etc/redhat-release
uname -r
nproc
free -h
uptime

# Disk and inode availability.
df -h
df -ih

# Container resource use and service state.
docker stats --no-stream
cd /opt/enterprise-security-lab/docker-elk
docker compose ps
~~~

The host was previously recorded with 4 CPUs, roughly 3.5 GiB RAM, about 70 GiB root storage, and Docker-based Elastic services. Re-check current values; they can change after resource allocation or data growth.

## 5. Check Elasticsearch health and indexing

~~~bash
# Cluster health.
curl -u elastic 'http://localhost:9200/_cluster/health?pretty'

# Node resource and shard overview.
curl -u elastic 'http://localhost:9200/_cat/nodes?v'
curl -u elastic 'http://localhost:9200/_cat/shards?v'

# Index sizes and document counts.
curl -u elastic 'http://localhost:9200/_cat/indices?v'
~~~

Look for:
- cluster status and unassigned shards;
- high heap or CPU use;
- disk watermarks and low free space;
- indexing/rejected requests;
- repeated service restarts;
- Filebeat backpressure or output errors.

Use logs to correlate a performance symptom with the time ingestion slowed.

## 6. Use existing Grafana / Prometheus metrics

The existing Grafana setup includes Node Exporter Full with job `linux-server`, node `siem-test`, and instance `localhost:9100`.

Useful PromQL panels:

**CPU busy (%):**
~~~promql
100 * (1 - avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])))
~~~

**Memory used (%):**
~~~promql
100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)
~~~

**Root filesystem used (%):**
~~~promql
100 * (1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"})
~~~

Keep the query label and time range visible in the dashboard so the values can be reproduced.

## 7. Results

**Previously observed:** Grafana's Node Exporter Full dashboard had data for `siem-test`; one earlier screenshot showed CPU Busy around 13.3%. Filebeat 9.5.7 and the Docker Elastic services were also active in earlier verification.

**Expected Lab 38 result:** a timestamped baseline for CPU, memory, disk, Docker containers, Elasticsearch health, and Filebeat/Wazuh service state. The current live values must be captured during execution; no new values are invented here.

## 8. Troubleshooting and safety

- **Prometheus target down:** check Node Exporter service/container and port 9100 connectivity.
- **Elasticsearch yellow/red:** inspect shard allocation, disk, and node logs before restarting.
- **High disk usage:** identify large indices and Docker volumes; do not delete data directories manually.
- **Filebeat output errors:** run `filebeat test output` and inspect service logs.
- **Wazuh slow startup:** the manager previously required a 180-second systemd timeout override; verify current service state before changing it again.
- **Memory pressure:** compare Docker memory limits, JVM heap, swap, and host available memory.

Never run `docker compose down -v` as a generic troubleshooting step; it risks deleting persistent data volumes.

## 9. SOC relevance and knowledge check

Platform health directly affects detection coverage and response time. A quiet SIEM can mean no threats—or a broken ingestion path.

1. What is the difference between host health and ingestion health?
2. Why should cluster health and shard state be included in a SIEM health review?
3. Why is one CPU screenshot insufficient to diagnose a bottleneck?

## 10. Summary

This lab combines Linux, Docker, Elasticsearch, Filebeat, and the existing Grafana metrics pipeline. It reuses the monitoring stack already deployed rather than installing a second Prometheus/Grafana stack.