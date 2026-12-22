# Lab 16 — Investigating Alerts in a SIEM System

## 1. Problem and SOC scenario

A detection rule has generated an alert. The SOC analyst must decide whether it is true positive, false positive or inconclusive; identify the affected assets and accounts; reconstruct what happened; and document an evidence-based next action.

## 2. Objectives

- Locate and prioritize a SIEM alert.
- Pivot from the alert to raw events.
- Establish who, what, when, where and how.
- Record evidence and recommend proportionate response steps.

## 3. Core concepts

**Triage** is the initial assessment of an alert. **Raw event review** validates the fields and message that caused the alert. **Correlation** links relevant events across time and sources. **True positive** means the rule correctly identified activity that meets its detection purpose; it does not automatically mean a confirmed breach. **False positive** means benign activity triggered the rule.

## 4. Simple analogy

An alert is a smoke alarm. The analyst checks the location, looks for smoke, identifies the cause and decides whether emergency action is needed. The alarm alone does not tell you whether there is a fire.

## 5. Investigation workflow

```text
Alert
  |
Validate rule and severity
  |
Inspect alert details
  |
Open source events / Discover
  |
Build event timeline
  |
Check related host, user and IP activity
  |
Classify and document
  |
Escalate / contain / monitor
```

## 6. Practical implementation

### Task 1 — Locate the alert

In Kibana **Security → Alerts**, set a time range that includes the alert. Filter by rule name, severity, host, user or source IP.

### Task 2 — Inspect alert details

Capture the alert name, rule ID, severity, risk score, timestamp, host, user, source/destination addresses and the exact query or sequence that matched.

### Task 3 — Drill down to raw events

Open the related events in Discover or Timeline. Compare the structured fields with the original message. Check whether the event sequence is complete and timestamps are in the expected order.

### Task 4 — Build an investigation timeline

For the Lab 15 correlation exercise, inspect the five authentication failures and the later success for the same user and source. Then look for surrounding activity such as sudo use, new sessions, unusual processes or additional authentication events where those logs are available.

### Task 5 — Write a concise finding

Use this structure:

```text
Alert:
Time range:
Affected host:
Account:
Source IP:
Detection logic:
Supporting events:
Benign explanation considered:
Classification:
Impact / scope:
Recommended next action:
Evidence references:
```

## 7. Evidence interpretation

The retained lab sequence contains a High-severity alert for repeated failures followed by a successful login in `auth-lab1`. It is appropriate to describe this as a simulated authentication sequence. Do not label the lab user or source address as a real attacker.

## 8. Verification

- Alert details match the detection rule.
- Raw events support the alert's logic.
- User, source IP and time window are consistent.
- The conclusion distinguishes observed facts from assumptions.
- Recommended action is proportionate to evidence.

## 9. Troubleshooting

- Alert has no source event link: inspect the underlying index and alert document.
- Timestamp mismatch: check the event's source timestamp and time zone.
- Missing context: identify which data source is not onboarded.
- High severity but weak evidence: explain the uncertainty and gather more telemetry before escalating.

## 10. SOC application

SOC L1/L2 analysts use this workflow to validate detection quality, identify affected users/assets, document impact and decide when specialist escalation is required.

## 11. Limitations and security considerations

Do not block an address or disable an account solely because a test alert appeared. Follow approved incident procedures, preserve evidence and record any containment action with time and authorization.

## 12. Knowledge check

1. What is the difference between a detection alert and a confirmed incident?
2. Which event fields are essential for a login investigation?
3. What evidence would you seek after a suspicious successful login?
