# Lab 13 — Basic SIEM Dashboards

## 1. Problem and SOC scenario

A SOC receives more events than an analyst can read one by one. A dashboard summarizes volume, trends, source systems and event categories so the analyst can spot where further investigation is needed.

## 2. Objectives

- Explain the purpose and limits of a SIEM dashboard.
- Create basic visualizations in Kibana.
- Understand the role of time, field mappings and aggregations.
- Use dashboard panels to guide raw-event investigation.

## 3. Core concepts

A **visualization** represents a query result. A **metric** displays a value such as event count. A **terms aggregation** groups documents by a field such as `source.ip`. A **time-series chart** shows how event volume changes over time.

## 4. Simple analogy

A dashboard is the cockpit of an aircraft. It summarizes important measurements, but a warning light does not explain the full cause. The operator must inspect the underlying system.

## 5. Suggested dashboard architecture

```text
Elasticsearch data view
        |
  Kibana visualizations
        |
  Basic SIEM dashboard
   |       |       |
  Trend   Top IP  Categories
        |
  Discover for investigation
```

## 6. Practical implementation

### Task 1 — Confirm the data view

Open Kibana Discover and select the data view containing the intended events. Confirm that the timestamp field is correct and the time range contains data.

### Task 2 — Build three basic panels

Create visualizations for:

1. **Events over time:** date histogram on `@timestamp`, metric count.
2. **Top source IPs:** terms aggregation on `source.ip`, when populated and correctly mapped.
3. **Event categories:** terms aggregation on `event.category`, when the source provides this field.

### Task 3 — Assemble the dashboard

Create a dashboard named `Basic SIEM Overview` and add the saved visualizations. Use a clear time range and descriptive panel titles.

## 7. Expected result and interpretation

The dashboard should show event count over time and the most common values for selected fields. If the source IP or event category fields are not populated, that panel may be empty; fix ingestion or mapping rather than inventing values.

## 8. Verification

- Each panel uses the intended data view.
- Panel time filtering matches dashboard time filtering.
- Clicking or drilling into a panel leads to relevant raw events.
- Counts are consistent with a Discover query for the same time range.

## 9. Troubleshooting

- Empty panel: check field existence, mappings, and time range.
- Unexpected top IP: inspect raw documents and aggregation field.
- Counts differ: check filters, time zones and data views.
- Slow dashboard: reduce broad queries and avoid excessive high-cardinality aggregations.

## 10. SOC application

Dashboards help analysts monitor failed logins, firewall blocks, endpoint alerts, top source IPs and event trends. A panel should raise a question that the analyst can answer through investigation.

## 11. Limitations and security considerations

A dashboard can hide outliers, duplicate events and parsing errors. Never infer incident severity from event volume alone. Restrict access to sensitive operational details and preserve the underlying event evidence.

## 12. Knowledge check

1. What does a terms aggregation show?
2. Why can a top-IP panel be misleading?
3. What should an analyst do after noticing an unusual chart pattern?
