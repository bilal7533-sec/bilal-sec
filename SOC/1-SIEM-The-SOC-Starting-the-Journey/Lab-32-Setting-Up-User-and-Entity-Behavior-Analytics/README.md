# Lab 32 — Setting Up User and Entity Behavior Analytics (UEBA)

## 1. Problem and SOC scenario

A single failed login may be normal. A user who suddenly authenticates from a new source, attempts many passwords, or behaves differently from their normal pattern may need investigation. UEBA looks at behavior across time and entities rather than treating each event in isolation.

**Environment fit:** Elastic Stack 9.5.7, Kibana / Elastic Security, and the existing authentication dataset `auth-lab1`. The previous Lab 15 scenario included user `labuser` and source `192.168.149.200`.

## 2. Concepts

- **User baseline:** a summary of normal activity for a user over a representative period.
- **Entity:** a user, host, service account, or other monitored object.
- **Deviation:** activity that differs from the established baseline.
- **UEBA alert:** a signal that a behavior deserves investigation; it is not proof of insider threat or account compromise.

Analogy: a bank does not decide fraud from one purchase alone. It compares the purchase with the customer's usual behavior and asks for more evidence when activity is unusual.

## 3. Architecture and data flow

~~~text
RHEL authentication / audit events
              |
              v
       Filebeat / Wazuh
              |
              v
       Elasticsearch 9.5.7
              |
              v
       auth-lab1 event history
              |
              v
 Aggregate by user / source / time
              |
              v
        Behavioral baseline
              |
              v
 Unusual pattern / threshold condition
              |
              v
       Kibana investigation
              |
              v
       Analyst validation
~~~

## 4. Verify the available fields first

Do not copy an Elastic 7.15 installation recipe from the original course. The current Elastic 9.5.7 stack is already deployed in Docker.

~~~bash
curl -u elastic \
  'http://localhost:9200/auth-lab1/_field_caps?fields=@timestamp,user.name,source.ip,event.action,event.outcome&pretty'
~~~

Use the returned mapping to identify the exact aggregatable fields. If the field is `text` only, use its `.keyword` multifield if one exists; do not guess a field suffix.

## 5. Build a simple behavioral baseline

For a field mapped as a keyword, summarize activity by user:

~~~bash
curl -u elastic -X POST \
  'http://localhost:9200/auth-lab1/_search?pretty' \
  -H 'Content-Type: application/json' \
  -d '{
    "size": 0,
    "query": {
      "range": {"@timestamp": {"gte": "now-7d", "lte": "now"}}
    },
    "aggs": {
      "users": {
        "terms": {"field": "user.name", "size": 20},
        "aggs": {
          "source_ips": {"terms": {"field": "source.ip", "size": 10}},
          "activity_over_time": {
            "date_histogram": {
              "field": "@timestamp",
              "fixed_interval": "1h"
            }
          }
        }
      }
    }
  }'
~~~

If field capabilities show a different exact mapping name, replace it in the query. Compare:
- usual login hours;
- usual source addresses;
- failed versus successful events;
- frequency and geographic/network context where trustworthy enrichment exists.

Use Kibana Discover or Lens to visualize the timeline and compare the baseline with the Lab 15 test sequence.

## 6. Turn a behavior into a detection

A controlled starter use case is repeated authentication failures for one account followed by a success. Lab 15 already demonstrated an EQL sequence for five failures followed by success within ten minutes. Reuse that logic as a rule-based behavior signal, and add baseline context before raising severity.

Do not claim the Elastic ML anomaly-detection job has been configured. ML availability depends on the deployment/license and an actual job configuration. This lab's baseline/aggregation method is transparent and can be completed without assuming that a licensed ML feature exists.

## 7. Results

**Previously observed:** the `auth-lab1` Lab 15 test contained five failures followed by a success for `labuser` from `192.168.149.200` within ten minutes. A High severity / risk 73 correlation rule was documented in that lab.

**Expected Lab 32 result:** a per-user summary of event counts, source IPs, and activity over time; an analyst identifies behavior that differs from the baseline and records why it is suspicious or expected.

**Not evidenced:** a long-running user baseline, anomaly-detection ML job, or validated insider-threat alert.

## 8. Troubleshooting and governance

- **Aggregation error:** check the field capabilities; the field may be text-only or unmapped.
- **No time buckets:** confirm `@timestamp` is a date and records fall inside the time picker.
- **One user appears as several values:** normalize usernames consistently at ingestion.
- **Too many anomalies:** extend the baseline period and account for maintenance, shift changes, VPN, NAT, and service accounts.
- **Privacy:** restrict user-level reports to approved SOC roles and retain data under the organization's policy.

## 9. SOC relevance and knowledge check

UEBA provides context for insider-threat and compromised-account investigations, but unusual behavior must be validated with the user's role, change schedule, endpoint telemetry, and identity controls.

1. Why does UEBA need a baseline period?
2. Why is a new source IP not automatically malicious?
3. What is the difference between a transparent threshold rule and a machine-learning anomaly job?

## 10. Summary

This lab builds a simple, explainable UEBA baseline using the existing Elastic 9.5.7 data. It avoids reinstalling Elastic 7.15.2 or assuming ML features that have not been verified.