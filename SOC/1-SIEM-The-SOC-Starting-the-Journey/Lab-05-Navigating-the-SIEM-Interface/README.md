# Lab 5 — Navigating the SIEM Interface

## 1. Problem and SOC scenario

A SOC analyst receives an alert and must quickly find the relevant event, understand its fields, review related activity and preserve useful evidence. Poor navigation wastes investigation time and can cause important details to be overlooked.

## 2. Objectives

- Locate the key Kibana areas used in daily SOC work.
- Understand data views, Discover, dashboards and Security.
- Inspect a raw event and its structured fields.
- Save useful searches and dashboards responsibly.

## 3. Core concepts

**Discover** is used to search and inspect documents. **Data views** define which indexes or data streams are searchable. **Dashboards** combine visualizations. **Elastic Security** provides security alerts, detection rules, timelines and investigation workflows when configured.

A field is a named attribute in an event. For example, `@timestamp` records event time, `host.name` identifies the host, and `source.ip` may identify a remote source.

## 4. Simple analogy

Kibana is a control room. Discover is the searchable incident log, dashboards are the overview wall, and Security is the dedicated investigation desk.

## 5. Workflow

```text
Sign in
  -> Select the correct data view
  -> Set the investigation time range
  -> Search in Discover
  -> Expand an event
  -> Inspect fields and raw message
  -> Save a useful query or visualization
  -> Open Security alerts when investigating detections
```

## 6. Practical tasks

### Task 1 — Open Kibana

Browse to `http://<SIEM-HOST>:5601` on the trusted lab network and authenticate with the configured user.

### Task 2 — Inspect Discover

1. Open **Discover**.
2. Select the data view that contains the lab logs, such as the configured generic logs data view.
3. Set a time range that includes the event timestamps.
4. Expand one event and inspect its fields and original message.

### Task 3 — Inspect dashboards

Open **Dashboards** and review any saved lab dashboards. Identify what each panel measures and which index/data view supplies its data.

### Task 4 — Inspect Elastic Security

Open **Security** and locate **Alerts**, **Rules**, **Discover** or **Timelines**, depending on the installed version and enabled features. Do not assume a menu item means rules or connectors are configured.

## 7. Expected result and interpretation

You should be able to select the correct data view, change a time range, search for an event and inspect its details. A dashboard summarizes data; it does not replace raw-event review.

## 8. Verification

- Confirm that the data view matches the intended index or data stream.
- Check that the time field is correct.
- Open an event and compare structured fields with the original message.
- Confirm the selected time range includes the event.

## 9. Troubleshooting

- No results: check data view, timestamp field and time range.
- Missing fields: inspect mappings and ingestion parsing.
- Dashboard panels empty: inspect each panel's query and data view.
- Security page reports configuration errors: inspect Kibana logs and required encryption/connector settings.

## 10. SOC application

Analysts use Discover to establish facts, dashboards to understand trends, and Security alerts to prioritize potential threats. Evidence should be taken from event details, not inferred from a chart alone.

## 11. Limitations and security considerations

Saved objects can contain queries, visualizations and sensitive operational context. Share only with authorized users. Never store real account credentials in saved searches or dashboard descriptions.

## 12. Knowledge check

1. What is the purpose of a data view?
2. Why must you check the time range before concluding that no event exists?
3. Why should a chart be followed by raw-event inspection?
