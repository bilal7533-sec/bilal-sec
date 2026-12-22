# Lab 18 — Network Traffic & IDS Integration

## 1. Problem and SOC scenario

Host logs do not show every network conversation. An Intrusion Detection System (IDS) inspects network packets and compares traffic against detection rules. Sending IDS alerts to the SIEM allows an analyst to correlate network activity with endpoint events.

## 2. Objectives

- Explain the role of a network IDS.
- Build and validate Snort 3 in the RHEL lab.
- Create local detection rules for controlled traffic.
- Send Snort alert output into the Elastic search pipeline.

## 3. Core concepts

**IDS:** Detects suspicious traffic and raises alerts.

**Signature/rule:** A condition that matches packet characteristics.

**SID:** A unique Snort rule identifier.

**Packet capture interface:** The network interface from which Snort reads traffic.

An IDS detects; it does not automatically block. Blocking requires an inline IPS or a separate control.

## 4. Simple analogy

A network IDS is like a security camera watching a corridor. It records suspicious movement and raises an alert, but unless it is connected to an access-control mechanism, it does not stop someone from entering.

## 5. Lab architecture

```text
Lab network traffic
       |
RHEL interface ens160
       |
Snort 3 rules + packet inspection
       |
Fast alert output
       |
Filebeat / ingestion pipeline
       |
Elasticsearch -> Kibana
       |
SOC investigation
```

## 6. Practical implementation

### Task 1 — Verify Snort and DAQ

The lab built Snort 3.13.3.0 with DAQ 3.0.29.0. The binary and configuration were installed under:

- `/opt/snort-3.13.3.0/bin/snort`
- `/opt/snort-3.13.3.0/etc/snort/snort.lua`

Check versions:

```bash
/opt/snort-3.13.3.0/bin/snort -V
/opt/snort-3.13.3.0/bin/snort --daq-list
```

### Task 2 — Validate local rules

The local rule file was `/etc/snort/rules/local.rules`. It was validated with zero warnings and contained 221 rules in the retained lab record.

```bash
sudo /opt/snort-3.13.3.0/bin/snort \
  -T -c /opt/snort-3.13.3.0/etc/snort/snort.lua \
  -R /etc/snort/rules/local.rules
```

### Task 3 — Understand the lab SIDs

Two controlled rules were used:

| SID | Lab purpose |
|---|---|
| 1000001 | ICMP echo traffic test |
| 1000002 | SYN scan activity against a lab target |

The exercise used the `ens160` interface and lab addresses. Only test systems you own or are authorized to monitor should be used.

### Task 4 — Run Snort

```bash
sudo /opt/snort-3.13.3.0/bin/snort \
  -q -c /opt/snort-3.13.3.0/etc/snort/snort.lua \
  -R /etc/snort/rules/local.rules \
  -i ens160 -A alert_fast
```

Generate only controlled traffic within the isolated lab and observe fast alerts.

### Task 5 — Investigate in Kibana

Open the Snort events data view and filter by SID, source/destination, timestamp or rule message. The retained Kibana data-view session displayed 267 documents and 194 fields at one point; this is a historical view count, not a fixed expected total.

## 7. Observed result and interpretation

Snort 3 was built and rule-validated on RHEL. The local rule set validated without warnings, and Snort events were visible in a Kibana data view. An earlier view showed zero Elastic Security detection alerts even though Snort events were present.

This distinction matters: indexed IDS events are not automatically Elastic Security alerts. A separate detection rule is needed to create alert records.

## 8. Verification

- Snort binary and DAQ versions are correct.
- Local rules pass test mode.
- Snort sees the intended interface.
- Controlled traffic matches the expected SID.
- Alert output is collected and searchable in Kibana.
- Any downstream Elastic detection rule is tested separately.

## 9. Troubleshooting

- No packets: check interface name and traffic path.
- Rule not loading: run Snort test mode and inspect syntax warnings.
- Alerts local but not in Kibana: verify file output, Filebeat input and index destination.
- Events present but Security alerts empty: create and validate a separate Elastic detection rule.

## 10. SOC application

An analyst can investigate reconnaissance, suspicious ICMP activity, unexpected connections and network patterns, then correlate them with host authentication and process events.

## 11. Limitations and security considerations

Encrypted payloads limit signature visibility. IDS alerts can be noisy and do not prove exploitation. Monitor only authorized networks and document the capture interface and sensor position.

## 12. Knowledge check

1. What is the difference between IDS and IPS?
2. What does a Snort SID identify?
3. Why can Kibana contain Snort events while Elastic Security shows zero alerts?
