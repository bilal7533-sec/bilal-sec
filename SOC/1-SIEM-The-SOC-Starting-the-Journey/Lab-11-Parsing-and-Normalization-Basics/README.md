# Lab 11 — Parsing and Normalization Basics

> **Numbering correction:** The uploaded source labels this topic “Lab 12”, then labels the following topic “Lab 12” as well. To preserve the sequence before Lab 13, this first topic is documented as Lab 11. Its title and learning content are retained.

## 1. Problem and SOC scenario

Different systems describe similar activity in different ways. One log may say `src=10.0.0.5`; another may say `source_ip=10.0.0.5`. Analysts need consistent fields to search and correlate events reliably.

## 2. Objectives

- Explain raw, parsed and normalized events.
- Identify fields needed for security analysis.
- Understand parser and mapping responsibilities.
- Validate timestamps, IP addresses and event categories.

## 3. Core concepts

**Parsing** extracts meaningful attributes from a raw message. **Normalization** maps those attributes to a consistent field model. Elastic Common Schema (ECS) provides standard field names such as `source.ip`, `destination.ip`, `user.name`, `host.name`, `event.category` and `@timestamp`.

A parser can extract a string successfully and still produce incorrect data if the pattern captures the wrong portion or the timestamp is interpreted incorrectly.

## 4. Simple analogy

Parsing is reading a handwritten form and extracting the name, address and date. Normalization is entering those values into the same standard form no matter which branch submitted the document.

## 5. Data flow

```text
Raw syslog / JSON
       |
 Filebeat / Logstash
       |
 Parse fields (Grok / JSON / date)
       |
 Normalize field names and types
       |
 Elasticsearch mappings
       |
 Kibana search and correlation
```

## 6. Practical implementation

### Task 1 — Inspect a raw event

```bash
sudo journalctl -u sshd -n 10 --no-pager
sudo tail -n 10 /var/log/secure
```

Identify the timestamp, process, host, account, remote address and outcome when those values are present.

### Task 2 — Define the target fields

For an SSH authentication record, a useful normalized representation may include:

- `@timestamp`: event time
- `host.name`: affected host
- `user.name`: account involved
- `source.ip`: remote address
- `event.category`: authentication
- `event.action`: login attempt or authentication failure
- `event.outcome`: success or failure

Only populate fields supported by the raw event. Do not guess missing values.

### Task 3 — Review ingestion and mappings

In Kibana Discover, open a document and compare structured fields with the original `message`. Check mappings with Elasticsearch:

```bash
curl -u elastic \
  "http://localhost:9200/logs-generic-default/_mapping?pretty"
```

Use the actual index or data stream name in your environment.

## 7. Expected result and interpretation

A correctly parsed event exposes searchable fields with appropriate data types. The original message should remain available for validation. A field mapped as text when it should be an IP or date can prevent expected filtering and aggregation.

## 8. Verification

- Timestamp matches the source event's time zone.
- Source and destination IP values parse as IP fields.
- Event category/action/outcome match the actual activity.
- The raw message has not been lost.
- Kibana filters return the intended documents.

## 9. Troubleshooting

- Wrong timestamp: inspect date format and time zone handling.
- Missing fields: verify parser patterns and field names.
- Mapping conflict: check whether the field was previously created with another type.
- Incorrect category: compare the rule with raw evidence and correct the parser, not the event itself.

## 10. SOC application

Normalization enables cross-source searches and correlation, such as matching a Linux SSH failure to a firewall deny or a later successful login.

## 11. Limitations and security considerations

Normalization does not make a source trustworthy. Preserve the original message and source metadata. Document parser assumptions and avoid converting unknown values into fabricated data.

## 12. Knowledge check

1. What is the difference between parsing and normalization?
2. Why is `source.ip` better than several inconsistent source-address field names?
3. Why should the original message be retained?
