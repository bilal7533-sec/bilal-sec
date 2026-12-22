# Lab 15 — Basic Correlation Rules

## 1. Problem and SOC scenario

One failed SSH login may be a typing mistake. Many failures against the same account and source, followed by a successful login, may indicate a password-guessing attempt that eventually succeeded. A correlation rule connects those separate events into one detection.

## 2. Objectives

- Explain event correlation and sequence-based detection.
- Build a detection for repeated authentication failures followed by success.
- Understand time windows, grouping keys and alert severity.
- Validate a detection with controlled lab events.

## 3. Core concepts

**Threshold:** The number of events required to satisfy a condition.

**Time window:** The period in which events must occur.

**Grouping key:** Fields such as username and source IP that associate related events.

**EQL sequence:** Event Query Language can describe an ordered sequence of event types, such as failures followed by success.

A detection rule reports that its logic matched. It does not by itself prove that the account was compromised.

## 4. Simple analogy

One person knocking once on a door may be harmless. The same person trying many keys and then entering is a much more important sequence. Correlation recognizes the relationship between the knocks and the eventual entry.

## 5. Detection workflow

```text
Authentication failures
        |
Group by user + source IP
        |
5 failures within 10 minutes
        |
Successful authentication
        |
Elastic Security detection
        |
Alert for SOC investigation
```

## 6. Practical implementation

### Task 1 — Identify the data

The hands-on exercise used the isolated test dataset `auth-lab1`. The event sequence was associated with user `labuser` and source IP `192.168.149.200`. Treat this as lab evidence, not a real-world attack attribution.

### Task 2 — Define the correlation logic

The rule was designed around five failures followed by a success within a 10-minute maximum span. A representative EQL sequence is:

```eql
sequence by user.name, source.ip with maxspan=10m
  [authentication where event.outcome == "failure"] with runs=5
  [authentication where event.outcome == "success"]
```

Field names must match the actual event mapping. If the data uses different event categories or outcomes, inspect the documents and adapt the query.

### Task 3 — Configure the rule

In Kibana **Security → Rules**, create or edit the EQL detection using the intended index/data view and sequence logic. Set a descriptive name, severity and risk score. The retained lab configuration was:

| Property | Lab value |
|---|---|
| Rule name | Brute Force Followed by Successful Login |
| Dataset | `auth-lab1` |
| Failure threshold | 5 |
| Maximum span | 10 minutes |
| Severity | High |
| Risk score | 73 |
| Tags | Brute Force, Auth, SOC |

### Task 4 — Validate the alert

Open the resulting alert and inspect the user, source IP, event order, time window and matching source documents. Confirm that the failures and success belong to the same grouping key.

## 7. Observed result and interpretation

The lab exercise documented a detection for `labuser` from `192.168.149.200` with five failures followed by a success inside the configured 10-minute window. Elastic Security displayed the rule as **High** severity with a risk score of **73**.

Because `auth-lab1` is a lab dataset, this demonstrates detection logic—not a confirmed compromise of a production account.

## 8. Verification

- Five failure events exist in the selected time range.
- A success event follows them within the maximum span.
- Username and source IP match across the sequence.
- The rule produces an alert with the expected rule name and severity.
- The alert links to the underlying events.

## 9. Troubleshooting

- No alert: check time range, data view, event category and field mappings.
- Wrong correlation: group by both account and source IP when appropriate.
- Excessive alerts: assess legitimate retries, shared NAT addresses and service accounts.
- EQL syntax errors: validate field names and sequence syntax against the actual dataset.

## 10. SOC application

This pattern supports brute-force triage. Analysts should next determine whether the successful login was expected, whether MFA was used, what the account accessed afterwards and whether the source address is trusted.

## 11. Limitations and security considerations

A shared proxy or NAT can make many users appear to use the same source address. Password resets, automated clients and monitoring checks can also produce failure bursts. Thresholds should be tuned against normal activity.

## 12. Knowledge check

1. Why should the sequence be grouped by username and source IP?
2. What does `maxspan=10m` control?
3. Why is the alert not proof of a successful compromise?
