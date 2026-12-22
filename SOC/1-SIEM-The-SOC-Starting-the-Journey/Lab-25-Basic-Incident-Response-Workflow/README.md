# Lab 25 — Basic Incident Response Workflow

## 1. Problem and SOC scenario

A detection is raised for repeated authentication failures. The SOC must validate the alert, identify the affected account and source, preserve evidence, decide containment, and document closure. An alert is a starting point—not the incident conclusion.

**Environment fit:** RHEL 9.8 `siem-test`, Elastic Stack 9.5.7, Kibana / Elastic Security, Wazuh, Filebeat, and the existing authentication correlation work in `auth-lab1`.

## 2. Zero-to-Understanding concepts

- **Event:** one recorded activity.
- **Alert:** a rule's signal that an event or event sequence needs review.
- **Incident:** a validated security situation requiring coordinated response.
- **Triage:** assess severity, scope, confidence, and business impact.
- **Containment:** limit further damage while preserving evidence.
- **Eradication and recovery:** remove the cause and safely restore service.
- **Lessons learned:** record control improvements after closure.

Analogy: an alert is a fire alarm; triage checks whether there is smoke, incident response controls the fire, and closure records what prevented recurrence.

## 3. Architecture and data flow

~~~text
Linux authentication / audit events
             |
             v
       Filebeat / Wazuh
             |
             v
       Elasticsearch
             |
             v
 Elastic Security detection / alert
             |
             v
     Analyst triage and validation
             |
             v
 Evidence preservation + timeline
             |
             v
 Containment decision / approval
             |
             v
 Recovery + lessons learned
             |
             v
       Incident closure report
~~~

## 4. Identify and preserve evidence

Start with the actual RHEL authentication log locations. RHEL generally uses `/var/log/secure`; Ubuntu's `/var/log/auth.log` path from older course material does not apply to this host.

~~~bash
# Confirm host time and time synchronization.
date -Is
timedatectl status

# Review recent SSH authentication messages on RHEL.
sudo journalctl -u sshd --since '1 hour ago' --no-pager

# If rsyslog writes the traditional authentication file, inspect it.
sudo test -f /var/log/secure && sudo tail -n 100 /var/log/secure

# Review the existing Wazuh audit watch evidence.
sudo ausearch -k audit-wazuh-x -ts recent -i
~~~

Export only the relevant, approved time range. Keep the original timestamps and host identity. Do not overwrite source logs or change the system clock to simulate an incident.

For a safe Elastic-side exercise, use the existing `auth-lab1` test data and the Lab 15 sequence detection. Its documented scenario was five failed authentication attempts followed by a successful login for `labuser` from `192.168.149.200` within ten minutes. Re-open the raw documents before treating that historical lab scenario as a live incident.

## 5. Triage and response sequence

1. **Validate:** check the alert rule, timestamp, user, source IP, event sequence, and raw records.
2. **Scope:** search for the same user and source across the relevant time window and other hosts.
3. **Classify:** false positive, suspicious activity, or confirmed incident. Record the reason.
4. **Preserve:** save alert ID, event IDs, query, timestamps, relevant log extracts, and analyst notes.
5. **Contain:** propose a reversible action. Obtain authorization before disabling an account or changing firewall rules.
6. **Recover:** verify access and system health after the approved action.
7. **Close:** document impact, evidence, decision, action owner, and prevention work.

A containment action is intentionally not automated in this lab. Do not block a real address or lock an account merely to create a demonstration.

## 6. Results

**Previously observed:** the Lab 15 correlation exercise used `auth-lab1`, the `labuser` account, source `192.168.149.200`, five failures followed by a success, and a High-severity / risk-73 detection. This is evidence of the earlier lab's test case, not evidence of a current compromise.

**Expected Lab 25 output:** an incident record with a timeline, validated scope, analyst classification, containment decision, and closure summary. No new containment or incident closure is claimed until it is performed.

Suggested incident record:

~~~text
Incident ID: SOC-LAB25-001
Detection: Repeated SSH failures followed by success
Host: siem-test
User: labuser (test account)
Source: 192.168.149.200 (lab source)
Classification: Suspicious activity - validation required
Evidence: alert reference + raw event IDs + UTC timeline
Containment: Not executed; approval required
Status: Open / awaiting analyst validation
~~~

## 7. Troubleshooting and safety

- **No `/var/log/auth.log`:** use RHEL's `/var/log/secure` and `journalctl -u sshd`.
- **No alert:** confirm the index, time picker, query fields, and rule execution history.
- **Different timestamps:** compare `@timestamp`, event creation time, and host timezone; preserve UTC in the case notes.
- **No Wazuh result:** check the manager/agent health and whether the audit key was active during the test.

## 8. SOC relevance and knowledge check

A good analyst separates detection from confirmation, maintains a defensible timeline, and avoids destructive response actions without approval.

1. Why is an alert not automatically a confirmed incident?
2. Which evidence should be preserved before containment?
3. Why must the analyst distinguish the lab source IP from a real external attacker?

## 9. Summary

This lab turns an existing authentication detection into a repeatable response workflow. The previously recorded Lab 15 test scenario is reused; new containment and closure outcomes must be documented only after a fresh exercise.