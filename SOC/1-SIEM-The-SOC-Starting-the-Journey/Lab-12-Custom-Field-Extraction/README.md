# Lab 12 — Custom Field Extraction

## 1. Problem and SOC scenario

A log source may contain useful data inside one unstructured message. If the source IP, account or action is not extracted into a field, the SOC cannot reliably filter, aggregate or correlate it.

## 2. Objectives

- Understand regular expressions and Grok.
- Extract custom fields from raw log messages.
- Validate the extracted values.
- Avoid false matches and destructive parsing.

## 3. Core concepts

A **regular expression (regex)** describes a text pattern. **Grok** combines named patterns such as `%{IP}` and `%{USERNAME}` to extract readable fields. A parser should match the whole intended format, not simply find any text that resembles an IP address.

## 4. Simple analogy

A raw log is a paragraph. Field extraction is highlighting the account, address and action so that a filing system can sort the paragraph by each attribute.

## 5. Example data flow

```text
Raw message
  |
Grok / regex parser
  |
source.ip, user.name, event.action, event.outcome
  |
Elasticsearch mapping
  |
Kibana search and visualizations
```

## 6. Practical implementation

### Task 1 — Identify the message format

Example SSH failure message for parser practice:

```text
Failed password for bilal from 203.0.113.10 port 51122 ssh2
```

This is a synthetic example for learning. It is not an observed attack.

### Task 2 — Build a Grok pattern

A candidate pattern is:

```text
Failed password for %{USERNAME:user.name} from %{IP:source.ip} port %{NUMBER:source.port} ssh2
```

The pattern uses named fields so that extracted values can be searched independently.

### Task 3 — Test the parser

Use the Logstash Grok debugger or an isolated test pipeline. Example Logstash filter:

```ruby
filter {
  grok {
    match => {
      "message" => "Failed password for %{USERNAME:user.name} from %{IP:source.ip} port %{NUMBER:source.port} ssh2"
    }
    tag_on_failure => ["_ssh_grok_failure"]
  }
}
```

Validate the pipeline before reloading Logstash. Keep this parser isolated until sample valid and invalid messages have been tested.

### Task 4 — Inspect the result in Kibana

Search for the synthetic test record and verify `user.name`, `source.ip` and `source.port`. Check whether the parser-failure tag appears on unmatched messages.

## 7. Expected result and interpretation

For the sample message, the intended values are account `bilal`, IP `203.0.113.10` and port `51122`. These are illustrative values. A parser match proves extraction only; it does not prove the message describes a real or malicious login.

## 8. Verification

- Valid message extracts every intended field.
- Malformed or unrelated messages do not produce misleading values.
- IP and port fields have suitable mappings.
- Original message remains available.
- Parser failure is visible for review.

## 9. Troubleshooting

- Pattern fails: compare whitespace and optional fields in real messages.
- Wrong field captured: narrow the pattern and test negative examples.
- Mapping error: avoid mixing numeric and string values in the same field.
- Pipeline does not reload: inspect Logstash logs and validate configuration first.

## 10. SOC application

Custom extraction enables searches by source address, account and action, supporting brute-force investigations and event correlation.

## 11. Limitations and security considerations

Regex can be too broad or computationally expensive. Test against real variations, preserve raw records and do not normalize uncertain text into authoritative identity or network fields.

## 12. Knowledge check

1. What does a named Grok capture create?
2. Why should a parser be tested against malformed messages?
3. Does extracting an IP address prove that it was the attacker's address?
