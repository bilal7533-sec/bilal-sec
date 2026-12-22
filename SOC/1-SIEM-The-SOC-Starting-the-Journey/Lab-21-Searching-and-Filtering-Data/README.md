# Lab 21 — Searching and Filtering Data

## 1. Problem and SOC scenario

During an investigation, the SIEM may contain thousands or millions of events. The analyst needs to narrow data by time, host, source IP, user, event type or severity without losing context.

## 2. Objectives

- Use field-based Kibana queries.
- Filter by time range and severity.
- Combine conditions to narrow a search.
- Save useful searches for repeat investigations.

## 3. Core concepts

A **field-based query** targets a specific field. A **time picker** limits the search window. **KQL** is Kibana Query Language for filtering documents. A saved query preserves the search logic for reuse; it does not preserve an immutable snapshot of the data.

## 4. Simple analogy

Searching all logs is like searching every page in a library. Filtering by field and date is like choosing the correct shelf, book and chapter before reading.

## 5. Practical implementation

### Task 1 — Open Discover and select the correct data view

Choose the view that includes the events being investigated. Set the time picker to a relevant interval, such as Last 24 hours, and confirm the displayed time zone.

### Task 2 — Search by source IP

KQL example:

```text
source.ip: 192.168.0.*
```

This works only if the event documents have a compatible `source.ip` field and mapping.

### Task 3 — Filter errors

```text
log.level: error
```

If the data uses another severity field, inspect the document and field list first. For numeric event severity:

```text
event.severity >= 4
```

Use the field actually populated by the selected source.

### Task 4 — Combine filters

The Wazuh FIM investigation used this search:

```text
log_source:"wazuh" and rule.id:("550" or "553" or "554")
```

It narrows Wazuh records to file-integrity event IDs used in the lab. Confirm the event description and file path before deciding what happened.

### Task 5 — Save the query

After verifying the search, save it with a descriptive name such as `Wazuh_FIM_Changes` or `Authentication_Failures_Last_24h`. Record which data view and field assumptions it depends on.

## 6. Expected result and interpretation

The result set should contain only documents meeting the selected time and query conditions. A query returning zero documents may indicate no event, an incorrect field, a wrong data view or a time-range mismatch.

## 7. Verification

- Check the time range and time zone.
- Inspect a returned document's fields.
- Compare the result count with a broader query.
- Confirm the query does not omit relevant events due to null fields.
- Reopen the saved query and confirm it retains the intended logic.

## 8. Troubleshooting

- No results: remove one condition at a time and inspect available fields.
- Wildcard does not work: confirm KQL syntax and field type.
- Severity query returns odd results: determine whether severity is keyword or numeric.
- Saved query behaves differently later: remember that it runs against current indexed data and current time selection.

## 9. SOC application

Analysts use field filters to identify a source IP's events, a user's activity, failed logins, Wazuh FIM changes, IDS signatures and error bursts. Searches should be reproducible and recorded in the investigation notes.

## 10. Limitations and security considerations

Search results depend on ingestion, mappings, retention and selected time range. A query is not evidence that an event never occurred. Preserve original event documents for audit and investigation.

## 11. Summary and knowledge check

1. What is the role of the time picker?
2. Why should you inspect a field before writing a KQL filter?
3. What does saving a query preserve, and what does it not preserve?
