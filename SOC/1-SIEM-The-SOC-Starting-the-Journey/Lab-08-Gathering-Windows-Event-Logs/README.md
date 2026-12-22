# Lab 8 — Gathering Windows Event Logs

## 1. Problem and SOC scenario

A Windows workstation may record account logons, process activity, service changes and system errors. If these events remain only on the endpoint, the SOC cannot easily correlate them with Linux or firewall activity.

## 2. Objectives

- Identify important Windows Event Log channels.
- Configure a Windows log shipper.
- Forward events to the SIEM.
- Verify that records are searchable and correctly timestamped.

## 3. Core concepts

Windows Event Logs are organized into channels. The **Security** channel contains security auditing events, **System** records operating-system and service events, and **Application** contains application-generated records.

Winlogbeat reads selected channels and forwards them. It is a shipper, not a detection engine. Detection rules and investigation happen in the SIEM.

## 4. Simple analogy

Windows Event Viewer is the workstation's local diary. Winlogbeat is the courier that copies selected pages to the SOC's central archive.

## 5. Architecture

```text
Windows endpoint
  |-- Security
  |-- System
  |-- Application
        |
     Winlogbeat
        |
   Logstash Beats input
        |
  Elasticsearch / Kibana
        |
    SOC investigation
```

## 6. Practical implementation

> **Evidence boundary:** The uploaded course material contains this exercise. The retained practical session notes do not establish that a Windows endpoint was successfully enrolled in the RHEL/Elastic lab. Treat the following as the implementation guide until the Kibana verification step has been completed.

### Task 1 — Inspect Windows event channels

Run PowerShell as Administrator:

```powershell
Get-WinEvent -ListLog Security, System, Application |
  Select-Object LogName, RecordCount, IsEnabled
```

### Task 2 — Configure Winlogbeat

Install a Winlogbeat version compatible with the Elastic deployment and edit `winlogbeat.yml`:

```yaml
winlogbeat.event_logs:
  - name: Security
  - name: System
  - name: Application

output.logstash:
  hosts: ["<LOGSTASH-HOST>:5044"]
```

Replace the placeholder with the reachable Logstash address. Match the shipper version to the Elastic Stack version used by the lab.

### Task 3 — Validate and start the service

```powershell
cd "C:\Program Files\Winlogbeat"
.\winlogbeat.exe test config -e
.\winlogbeat.exe test output -e
Start-Service winlogbeat
Get-Service winlogbeat
```

If Winlogbeat was installed under a different path, use that directory.

### Task 4 — Generate a benign event

```powershell
eventcreate /T INFORMATION /ID 100 /L APPLICATION /D "SOC lab test event"
```

Search for the message in Kibana after allowing time for collection.

## 7. Expected result and interpretation

The service should be running and the test event should appear in the SIEM. The Windows source host and event channel should be identifiable. A successful service start does not prove Logstash accepted the events.

## 8. Verification

- Check Winlogbeat service state.
- Check Winlogbeat logs for output errors.
- Confirm the Logstash Beats listener is reachable.
- Search Kibana for the test message and inspect `host.name`, `event.code`, `winlog.channel` and `@timestamp`.

## 9. Troubleshooting

- Access denied for Security channel: confirm the service account has the required event-log permissions.
- Connection refused: verify routing, firewall and Logstash listener configuration.
- No search results: check data view and time range, then inspect Logstash and Elasticsearch ingestion.
- Invalid configuration: run the shipper's config test before restarting.

## 10. SOC application

Windows authentication and system events can be correlated with Linux SSH events, VPN activity and firewall logs during an account-compromise investigation.

## 11. Limitations and security considerations

Collect only the event channels needed for the use case. Protect endpoint credentials and avoid exposing the Beats port to untrusted networks. Preserve event IDs and original timestamps during parsing.

## 12. Knowledge check

1. What type of information is commonly found in the Security channel?
2. What does Winlogbeat do, and what does it not do?
3. Which evidence proves that an event reached Elasticsearch?
