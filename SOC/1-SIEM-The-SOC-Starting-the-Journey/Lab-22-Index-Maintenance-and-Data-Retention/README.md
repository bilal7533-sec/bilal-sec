# Lab 22 — Index Maintenance and Data Retention

## 1. Problem and SOC scenario

A SIEM accumulates logs continuously. Without retention and lifecycle management, storage grows, searches can become slower and retention obligations may be missed. The SOC engineer must know how data is indexed, how its lifecycle is controlled and how deletion is verified.

## 2. Objectives

- Inspect Elasticsearch indexes and data streams.
- Understand index health, shard and document counts.
- Configure a controlled retention policy for isolated lab data.
- Verify lifecycle settings and understand deletion timing.

## 3. Core concepts

An **index** stores documents. A **shard** is a unit of index storage and processing. A **data stream** provides a single named interface over backing indexes for append-only time-series data. **Retention** specifies how long data is kept. **Rollover** moves writes to a new backing index. **ILM** automates index lifecycle phases and actions.

For the lab's Elastic 9.5.7 environment, Elastic also documents data stream lifecycle retention directly in an index template. The API and UI option should be chosen to match the deployed stack and intended data stream.

## 4. Simple analogy

An index is a filing cabinet, shards are drawers, rollover is starting a new drawer, and retention is the approved schedule for archiving or disposing of old records. Deletion must follow policy, not an ad hoc cleanup command.

## 5. Practical implementation

### Task 1 — Inspect existing indexes

```bash
curl -u elastic "http://localhost:9200/_cat/indices?v"
curl -u elastic "http://localhost:9200/_cat/shards?v"
curl -u elastic "http://localhost:9200/_cluster/health?pretty"
```

The retained lab evidence showed an Elastic 9.5.7 cluster with system and log data streams, sample data indexes and a Security alerts index. This proves index inventory and health were inspected; it does not prove a custom retention policy had already deleted old events.

### Task 2 — Inspect lifecycle configuration

```bash
curl -u elastic "http://localhost:9200/_ilm/policy?pretty"
curl -u elastic "http://localhost:9200/_index_template?pretty"
```

Built-in policies do not automatically mean a custom SOC retention period is attached to the intended data stream.

### Task 3 — Configure an isolated 30-day data stream retention test (Elastic Stack 9.5+)

Create a template that applies a retention period to a dedicated lab data stream:

```bash
curl -u elastic -X PUT \
  "http://localhost:9200/_index_template/soc-lab-retention-template" \
  -H 'Content-Type: application/json' \
  -d '{
    "index_patterns": ["soc-lab-*"],
    "data_stream": {},
    "priority": 501,
    "template": {
      "lifecycle": {
        "data_retention": "30d"
      }
    },
    "_meta": {
      "description": "Isolated SOC lab data stream with 30-day retention"
    }
  }'
```

Create the dedicated data stream:

```bash
curl -u elastic -X PUT \
  "http://localhost:9200/_data_stream/soc-lab-events"
```

Insert a controlled test event:

```bash
curl -u elastic -X POST \
  "http://localhost:9200/soc-lab-events/_doc?refresh=true" \
  -H 'Content-Type: application/json' \
  -d '{
    "@timestamp": "2026-12-22T00:00:00Z",
    "message": "SOC-LAB-22 retention verification record",
    "event": {"kind": "event", "category": ["configuration"]}
  }'
```

Use an appropriate current timestamp for your execution. The fixed timestamp above is only an example and does not make the event immediately eligible for deletion.

### Task 4 — Verify the data stream and template

```bash
curl -u elastic \
  "http://localhost:9200/_data_stream/soc-lab-events?pretty"

curl -u elastic \
  "http://localhost:9200/_index_template/soc-lab-retention-template?pretty"

curl -u elastic \
  "http://localhost:9200/soc-lab-events/_search?pretty"
```

Inspect Index Management in Kibana to confirm the effective lifecycle/retention configuration for the data stream.

### Alternative — Classic ILM policy

For environments using classic Index Lifecycle Management, Elastic documents a policy with a hot rollover phase and a delete phase. For example, roll over at seven days or when a shard reaches 10 GB, then delete 30 days after rollover. The delete clock is relative to rollover time, not simply the timestamp inside an individual document.

See the official [time-series data stream ILM tutorial](https://www.elastic.co/docs/manage-data/lifecycle/index-lifecycle-management/tutorial-time-series-with-data-streams).

## 6. Expected result and interpretation

The isolated `soc-lab-events` data stream should be created with the intended lifecycle setting, and the test document should be searchable. A 30-day policy does not delete the document immediately. The retention engine evaluates age and lifecycle state over time.

## 7. Verification

- Existing index/data stream inventory recorded.
- Template matches only the intended `soc-lab-*` pattern.
- Dedicated data stream inherits the configured retention setting.
- Test document is searchable before expiry.
- Lifecycle status is checked through Kibana Index Management or the relevant lifecycle API.
- Deletion is confirmed only after the configured retention period and lifecycle processing.

## 8. Troubleshooting

- Template not applied: check priority, pattern, data-stream setting and whether the stream was created after the template.
- Data stream missing: inspect API response and template match.
- Retention not visible: check whether the current stack uses data stream lifecycle or classic ILM.
- Data still present: check lifecycle timing and processing; do not assume deletion is synchronous.
- Policy affects wrong data: stop and review the template pattern before continuing.

## 9. SOC application

Retention supports search performance, storage capacity, incident investigation windows and compliance requirements. Different event classes may need different retention periods, approved by the organization's policy owner.

## 10. Limitations and security considerations

Never attach a test delete policy to production or built-in Elastic indexes. Do not change the system clock or use a broad `find ... -delete` command to simulate retention. Confirm legal holds, backups and approved retention schedules before deleting real security evidence.

## 11. Observed evidence boundary

The retained session contains Elasticsearch index inventory and built-in lifecycle-policy output. That is evidence of index inspection. A completed custom 30-day deletion test was not established by the available transcript; the isolated data-stream procedure above is the reproducible lab exercise for that step.

## 12. Knowledge check

1. What is the difference between an index and a data stream?
2. Why should a retention test use a dedicated index pattern?
3. In classic ILM with rollover, what is the delete-phase age measured from?
