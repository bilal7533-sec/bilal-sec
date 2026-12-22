# Lab 14 — Setting Up Email Notifications

## 1. Problem and SOC scenario

A SOC cannot rely on an analyst continuously watching every dashboard. Important detections should create a notification through an approved channel, with enough context for a responder to begin triage.

## 2. Objectives

- Understand alert conditions and notification actions.
- Distinguish alert generation from email delivery.
- Configure a safe test notification workflow.
- Verify the complete detection-to-notification path.

## 3. Core concepts

A **rule** defines the condition to detect. An **alert** is the result when that condition is met. A **connector** or notification integration delivers a message. SMTP is a common email transport protocol.

An alert can exist even when email delivery fails. Likewise, a working SMTP connection does not prove a detection rule is correctly configured.

## 4. Simple analogy

The detection rule is a smoke detector, the alert is the alarm signal, and email is the telephone call to the response team. Testing the detector and testing the phone line are separate jobs.

## 5. Workflow

```text
Security event
     |
Detection rule
     |
Alert record
     |
Notification connector
     |
SMTP relay
     |
SOC mailbox / on-call team
```

## 6. Practical implementation

### Task 1 — Define a low-risk test rule

Example lab condition: five failed authentication events for a test account within one minute. Use a dedicated lab account and controlled test messages; do not generate repeated failures against a real account.

### Task 2 — Configure the notification destination

In the SIEM's alerting settings, create an approved email connector using the organization's SMTP host, port, TLS mode and credential method. Store credentials in the platform's protected secret configuration, never in a Git file or command transcript.

### Task 3 — Test connectivity and rule action separately

First use the platform's connector test, if available. Then generate the controlled test events and confirm that the rule produces an alert. Finally confirm mailbox delivery and inspect message content.

### Task 4 — Review the existing lab alerting component

The retained Elastic lab evidence shows ElastAlert2 2.32.0 running with:
- `Failed SSH Login Attempts`: 3 matching events within 5 minutes.
- `Blocked Network Connections`: 5 matching events within 10 minutes.

The saved rules used a debug action. That confirms a rule/alerting test path; it does **not** establish successful SMTP email delivery.

## 7. Expected result and interpretation

A successful end-to-end test requires all of these: test event indexed, rule matched, alert generated, connector action executed and message received. Record each stage separately.

## 8. Verification

- Rule is enabled and queries the correct index/data stream.
- Test events match the rule threshold and time window.
- Alert appears in the alert store or rule output.
- Connector reports success.
- Intended mailbox receives the notification.

## 9. Troubleshooting

- No alert: validate event fields, index name, query and threshold.
- Alert but no email: inspect connector credentials, SMTP reachability and mail relay logs.
- Kibana connector initialization errors: verify the required encrypted saved-object key is configured persistently.
- Repeated alerts: review the rule's suppression or re-alert interval.

## 10. SOC application

Email notifications can support on-call escalation for critical authentication, endpoint and network detections. The notification should include rule name, severity, event time, host and a secure investigation link.

## 11. Limitations and security considerations

Do not put passwords, API keys or SMTP secrets in repositories. Avoid sending sensitive raw logs to broad mailing lists. Debug output and an alert record are not proof that a real email was sent.

## 12. Knowledge check

1. What is the difference between an alert and a notification?
2. What does a debug action prove?
3. Which checks are required to confirm end-to-end email delivery?
