# Lab 26 — Creating an HOA-Focused Use Case (Adapted to the Existing SOC Lab)

## 1. Problem and SOC scenario

The original course scenario is an HOA gate-access system. A SOC can apply the same method to any organization with badge or door-access events: identify unusual access patterns, enrich the event with context, and route a detection for analyst review.

This lab uses synthetic HOA records in the existing Elastic 9.5.7 environment. It does not claim that a real gate controller or camera is connected to `siem-test`.

## 2. Concepts

- **Use case:** a specific security question the SOC intends to answer.
- **Event source:** a system that records an activity, such as a badge reader.
- **Detection condition:** a documented pattern that requires investigation.
- **Context:** gate, badge owner, expected schedule, and access result.

Analogy: a door log is like a building's visitor register; the SOC compares each entry with the expected schedule and identity context.

## 3. Architecture and data flow

~~~text
Synthetic HOA gate / badge events
             |
             v
     JSON event records
             |
             v
     Elasticsearch index
      soc-hoa-lab-events
             |
             v
       Kibana Discover
             |
             v
   After-hours / denied-access filter
             |
             v
     Elastic Security rule
             |
             v
        Analyst alert
             |
             v
     Validate with access owner
~~~

## 4. Define the use case

Use this controlled test condition:

**Use case:** a badge access event marked as after-hours or denied is reviewed by the SOC.

Suggested event fields:

| Field | Purpose |
|---|---|
| `@timestamp` | Event time |
| `event.category` | `physical_access` |
| `event.action` | `entry` or `exit` |
| `event.outcome` | `success` or `failure` |
| `user.name` | Synthetic badge identity |
| `hoa.gate.name` | Gate identifier |
| `hoa.access.after_hours` | Lab rule condition |
| `host.name` | Source or collector identity |

Use only invented identities such as `badge-test-001`; do not upload residents' names, personal schedules, video, or real badge identifiers into a public Git repository.

## 5. Create synthetic events in Elasticsearch

Use the existing endpoint and authentication style from Lab 23. `curl -u elastic` prompts for the password; do not put it in a saved shell command.

~~~bash
curl -u elastic -X POST \
  'http://localhost:9200/soc-hoa-lab-events/_doc?refresh=wait_for' \
  -H 'Content-Type: application/json' \
  -d '{
    "@timestamp": "2026-12-22T20:15:00Z",
    "event": {
      "kind": "event",
      "category": ["physical_access"],
      "action": "entry",
      "outcome": "success"
    },
    "user": {"name": "badge-test-001"},
    "hoa": {
      "gate": {"name": "Gate-A"},
      "access": {"after_hours": true}
    },
    "host": {"name": "siem-test"},
    "tags": ["soc-lab26", "synthetic"]
  }'
~~~

Insert a second control event with `hoa.access.after_hours:false` and a different synthetic badge. This control helps prove the query is selective.

## 6. Search and create the detection

In Kibana Discover, select a data view for `soc-hoa-lab-events`, set a time range that includes the test records, and query:

~~~text
event.category: "physical_access" and hoa.access.after_hours: true
~~~

A second query for denied access:

~~~text
event.category: "physical_access" and event.outcome: "failure"
~~~

For Elastic Security, create a custom query rule against `soc-hoa-lab-events` with the first KQL expression. Use a low lab severity and tag it `SOC`, `HOA`, and `Synthetic`. Confirm the rule's permissions and index access before enabling it.

## 7. Results

**Expected result:** the after-hours synthetic event appears in Discover and matches the query; the normal-hours control event does not. A scheduled detection can create an alert after its next successful execution.

**Evidence status:** this is a new lab design. No physical access system, real HOA feed, or Lab 26 alert execution is recorded as completed.

## 8. Troubleshooting and safeguards

- **Index not visible:** refresh the data view or create one for `soc-hoa-lab-events`.
- **No documents:** inspect the POST response and query the index count API.
- **Query returns zero:** verify field names and the time picker; `event.category` is an array in this sample.
- **No alert:** check rule status, execution history, and look-back window.
- **Privacy:** keep all sample identities synthetic and restrict dashboard access.

## 9. SOC relevance and knowledge check

This use case demonstrates how an enterprise can monitor physical-access events using SIEM principles without confusing an unusual event with a confirmed breach.

1. Why is an after-hours badge event not proof of malicious activity?
2. Why are synthetic identities used?
3. What human context should the SOC obtain before escalating the alert?

## 10. Summary

This lab adapts the course's HOA scenario to an isolated Elasticsearch index. It reuses the working SIEM stack and avoids deploying an obsolete Elastic 7.17 Docker stack alongside the current Elastic 9.5.7 environment.