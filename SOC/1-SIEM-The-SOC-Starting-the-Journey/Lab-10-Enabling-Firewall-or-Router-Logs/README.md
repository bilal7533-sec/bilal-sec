# Lab 10 — Enabling Firewall or Router Logs

## 1. Problem and SOC scenario

Endpoint logs show what happened on a host, but they do not always show which connections the network allowed or denied. Firewall and router logs provide network-control context, including blocked traffic, policy decisions and routing-related events.

## 2. Objectives

- Identify useful network-device events.
- Understand remote syslog configuration.
- Verify the collector listener and network path.
- Search firewall events centrally.

## 3. Core concepts

A firewall evaluates traffic against security policies. A **deny** event means a rule rejected a connection; it does not automatically indicate an attack. A **syslog destination** is the collector to which the device sends logs. Log severity controls how much detail is emitted.

## 4. Simple analogy

A firewall is a building's gate. Its logs are the guard's entry register: who attempted to enter, which gate was used, and whether the guard allowed or rejected the attempt.

## 5. Architecture

```text
Router / Firewall
       |
  Remote syslog
       |
 Collector listener (UDP/TCP)
       |
 Logstash / rsyslog
       |
 Elasticsearch
       |
 Kibana / SOC analyst
```

The exact destination protocol and port must match the receiver configuration. Common syslog ports include UDP/TCP 514 and TLS syslog TCP 6514; the existing Elastic Beats listener on 5044 is a different protocol.

## 6. Practical implementation

### Task 1 — Identify the device and log options

Record device model, firmware, interface, management address, event categories and supported syslog transport. Prefer authentication, configuration changes, policy denies and VPN events.

### Task 2 — Configure a remote destination

In the device's authorized administration interface, configure:

- Collector address: `<SYSLOG-COLLECTOR-IP>`
- Protocol/port: exactly as configured on the receiving service.
- Severity: sufficient for security operations without flooding the collector.
- Facility or source tag: a clear device identifier if supported.

Do not paste generic vendor CLI syntax into an unknown firewall. Use commands documented for the actual device model and firmware.

### Task 3 — Verify packets at the collector

On the Linux collector, use the interface and port that are actually configured:

```bash
sudo tcpdump -ni ens160 'udp port 514'
```

For TCP syslog, use `tcp port 514`; for TLS syslog, use the configured TCP 6514 endpoint.

### Task 4 — Verify ingestion

Search Kibana using a device hostname, source address or distinctive test event. Inspect timestamp, device identity, action, source and destination fields.

## 7. Expected result and interpretation

The collector should receive traffic from the configured network device, and the event should become searchable after parsing and indexing. Packet arrival alone does not prove that a correctly parsed document was stored.

## 8. Verification

- Device logging enabled.
- Collector address, protocol and port match.
- Network path and firewall rules permit the traffic.
- Packet capture shows arriving syslog messages.
- Kibana shows searchable events with device identity and timestamp.

## 9. Troubleshooting

- No packets: check the device destination, route and intervening ACLs.
- Packets but no documents: inspect collector input and Logstash pipeline.
- Garbled fields: check the device's syslog format and parser.
- Events appear late: inspect buffering, queueing and time synchronization.

## 10. SOC application

Firewall logs help validate scanning, repeated denies, suspicious outbound connections, policy changes and VPN access. Correlate them with endpoint and authentication records before assigning severity.

## 11. Limitations and security considerations

Use authenticated/encrypted syslog where supported. Restrict collector access to trusted device addresses, protect the receiver and monitor dropped events. A blocked packet is not proof of successful compromise.

## 12. Knowledge check

1. What does a firewall deny log prove?
2. Why must the sender and receiver agree on the protocol and port?
3. What does tcpdump prove, and what does it not prove?
