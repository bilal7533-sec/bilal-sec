# Lab 30 — Analyzing Trends Over Time

## 1. Problem and SOC scenario

One alert may be isolated; a rising count of authentication failures or repeated detections over several days may indicate a broader pattern. Trend analysis groups events into time buckets so analysts can compare periods and identify unusual changes.

**Environment fit:** Elasticsearch 9.5.7 and Kibana for security-event trends; Prometheus/Grafana for host-resource trends.

## 2. Concepts

- **Time series:** measurements or events ordered by timestamp.
- **Aggregation:** summarize many documents into counts or groups.
- **Baseline:** the normal range for a specific system and time period.
- **Anomaly:** a value that differs from the baseline and needs investigation.

Analogy: a single speed reading is one point; the speed graph shows whether the vehicle is accelerating or behaving unusually.

## 3. Architecture and data flow

~~~text
Authentication / Wazuh / IDS events
              |
              v
       Elasticsearch index
              |
              v
    @timestamp + event fields
              |
              v
  Date histogram / Lens aggregation
              |
              v
      Hourly / daily event trend
              |
              v
      Compare with baseline
              |
              v
      Investigate anomalies
~~~

A separate metrics path is already available:

~~~text
RHEL host -> Node Exporter -> Prometheus -> Grafana time-series panels
~~~

## 4. Check the event time field

Start with a known lab index such as `auth-lab1` and confirm the timestamp field exists:

~~~bash
curl -u elastic \
  'http://localhost:9200/auth-lab1/_field_caps?fields=@timestamp,event.action,user.name,source.ip&pretty'
~~~

If `@timestamp` is not mapped as a date, inspect the documents and select the actual date field. Do not silently graph ingestion time as event time.

## 5. Build an hourly histogram

~~~bash
curl -u elastic -X POST \
  'http://localhost:9200/auth-lab1/_search?pretty' \
  -H 'Content-Type: application/json' \
  -d '{
    "size": 0,
    "query": {
      "range": {
        "@timestamp": {"gte": "now-7d", "lte": "now"}
      }
    },
    "aggs": {
      "events_per_hour": {
        "date_histogram": {
          "field": "@timestamp",
          "fixed_interval": "1h"
        }
      }
    }
  }'
~~~

The response's `aggregations.events_per_hour.buckets` array contains each time bucket and its `doc_count`. A bucket with zero or low count is not automatically a data-loss issue; compare ingestion health and the selected time range.

## 6. Build the Kibana trend

1. Open Discover and confirm the index data view and time field.
2. In Lens, select a line chart.
3. Set the horizontal axis to `@timestamp` and the vertical axis to document count.
4. Add a filter for a relevant event type, user, or source IP only after validating the field mapping.
5. Save the visualization and add it to a dashboard.
6. Compare the same time range with Wazuh/ElastAlert rule executions and host health.

For infrastructure trends, use the existing Grafana Prometheus data source and Node Exporter Full dashboard. Do not combine CPU samples with security-event counts as if they were the same unit.

## 7. Results

**Expected result:** Elasticsearch returns hourly buckets for records in the selected period; Kibana plots the event count over time. The shape of the chart depends on the data and the time range, so no fixed spike count is claimed.

**Previously observed environment:** Grafana already displays Node Exporter metrics for `siem-test`. The earlier 13.3% CPU Busy value is a single historical observation and should not be used as a seven-day baseline.

## 8. Troubleshooting and controls

- **Empty histogram:** check `@timestamp` mapping, data view time field, index, and time picker.
- **Unexpected time shift:** compare UTC and local timezone settings.
- **Spike after ingestion:** check whether replayed files or bulk imports caused duplicate events.
- **No baseline:** collect enough representative data before labelling a value anomalous.

Do not use a short lab sample to set production thresholds. Keep event counts, unique users, unique source IPs, and incident counts as separate metrics.

## 9. SOC relevance and knowledge check

Trend analysis helps distinguish isolated noise from recurring or escalating activity.

1. What is the role of `@timestamp` in a date histogram?
2. Why should the SOC compare event trends with ingestion health?
3. Why is a single CPU sample not a baseline?

## 10. Summary

This lab uses Elasticsearch date-histogram aggregation for event trends and the existing Prometheus/Grafana path for system trends. The analysis is data-driven; anomaly claims require a defensible baseline.