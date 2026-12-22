# Lab 24 — Alarm Tuning: Reduce False Positives Without Hiding Real Threats

## 1. Problem and SOC scenario

A SOC analyst sees the same alert repeatedly. Some events are benign lab traffic, but a broad exception could also hide a real brute-force attempt or IDS event. Alarm tuning means reducing noise while preserving detection coverage.

**Environment fit:** RHEL 9.8 host `siem-test`; ElastAlert 2.32.0; existing rules `failed-ssh-rule.yaml` and `blocked-connections-rule.yaml`; Snort 3 local SIDs `1000001` and `1000002`; Elastic Security and Kibana.

## 2. Concepts in simple words

- **False positive:** the rule fires, but investigation shows the activity is expected or benign.
- **True positive:** the alert is supported by evidence of suspicious or malicious activity.
- **Tuning:** changing scope, threshold, grouping, suppression, or exclusions based on evidence.
- **Exception:** a narrowly-scoped condition that suppresses a known benign case. It is not a blanket allow-list.

Analogy: a smoke detector should ignore harmless cooking steam only when the evidence supports it; it must still detect a real fire.

## 3. Architecture and data flow

~~~text
RHEL / Wazuh / Snort events
             |
             v
      Filebeat / Logstash
             |
             v
       Elasticsearch
             |
             v
  ElastAlert rules / Elastic Security
             |
             v
       Alert frequency review
             |
             v
  Inspect raw event + analyst verdict
             |
             v
  Narrow threshold / exception change
             |
             v
       Rule test / replay
             |
             v
  Benign noise reduced + real test still alerts
~~~

## 4. Pre-change baseline

Do not edit a rule before recording its current behavior.

~~~bash
# Find the two existing ElastAlert rule files in the lab tree.
sudo find /opt/enterprise-security-lab -type f -name 'failed-ssh-rule.yaml' -print
sudo find /opt/enterprise-security-lab -type f -name 'blocked-connections-rule.yaml' -print

# Find the running ElastAlert container and version.
docker ps --format '{{.Names}} {{.Image}}' | grep -i elastalert

# Confirm the Snort local rules currently present.
sudo grep -nE 'sid:(1000001|1000002)' /etc/snort/rules/local.rules
~~~

In Kibana Discover, inspect the same alert over a fixed window (for example, Last 24 hours). Record the rule name, event count, source IP, destination, user, time range, and analyst verdict. Compare the alert with the original Wazuh/Snort event; an alert count alone is not enough.

## 5. Tune safely

1. Back up the exact rule file before editing it.
2. Identify the repeated benign pattern from raw events. Do not assume that an internal address is always safe.
3. Prefer a precise filter or threshold over excluding an entire source subnet.
4. Use a reserved documentation IP such as `192.0.2.55` only in synthetic test events; do not add a real production IP to an allow-list just to make a test pass.
5. Test the modified rule against both a benign sample and a suspicious sample.

Example of a narrowly-scoped ElastAlert filter for a synthetic test event (merge it into the rule only after confirming the field name and rule type used by the installed rule):

~~~yaml
filter:
  - term:
      source.ip: "192.0.2.55"
~~~

This is an example filter, not a ready-made universal exception. If the rule searches a different field or uses a different data shape, the filter must be adapted. Do not paste this blindly into the Snort `snort.lua` or `local.rules` files.

Locate the ElastAlert config and test binary from the actual running container instead of guessing the container name or config path:

~~~bash
EA_CONTAINER=$(docker ps --format '{{.Names}}' | grep -i -m1 elastalert || true)
if [ -z "$EA_CONTAINER" ]; then
  echo "ElastAlert container not found; inspect docker ps first." >&2
  exit 1
fi
printf 'ElastAlert container: %s\n' "$EA_CONTAINER"
docker exec "$EA_CONTAINER" elastalert-test-rule --help
~~~

Then run `elastalert-test-rule` with the real config and rule paths discovered inside that container. Keep the original rule file available for rollback.

## 6. Results and validation

**Previously observed environment:** ElastAlert 2.32.0 is present; two lab rules are named `failed-ssh-rule.yaml` and `blocked-connections-rule.yaml`; Snort local SIDs 1000001 and 1000002 exist.

**Lab 24 tuning result:** no before/after tuning run is evidenced in the retained session, so no reduction percentage or successful suppression is claimed.

**Expected result after performing the test:**
- the benign synthetic event is excluded by the narrow exception;
- the suspicious control event still matches the rule;
- the test command reports the rule loaded without YAML/schema errors;
- the analyst records before/after alert counts and why the exception is safe.

Validation checklist:
- [ ] Save the original rule and its checksum.
- [ ] Confirm the test rule loads successfully.
- [ ] Confirm the benign case is suppressed.
- [ ] Confirm the positive control still alerts.
- [ ] Record the change, owner, reason, date, and rollback plan.

## 7. Troubleshooting and security controls

- **No test command found:** inspect the ElastAlert container image and executable path; do not install a second ElastAlert version on the host.
- **No matches:** confirm the rule's index pattern, time range, timestamp field, and exact field mapping.
- **Everything is suppressed:** remove the exception and test the positive control before re-enabling the rule.
- **YAML error:** check indentation and quote strings; validate a copy before replacing the live rule.
- **Too many alerts continue:** verify whether duplicate events, replayed files, or a missing time filter cause repeats.

Never tune by deleting alerts or disabling a detector simply to make the dashboard quiet. Keep a change record and rollback copy.

## 8. SOC relevance and knowledge check

Alarm tuning improves the signal-to-noise ratio, analyst focus, and confidence in detection engineering. It does not prove a threat is absent.

1. Why must a raw event be reviewed before adding an exception?
2. What is the difference between an exception and a threshold?
3. Which positive-control test proves that tuning did not disable the detection?

## 9. Summary

This lab provides a controlled tuning workflow for the existing ElastAlert and Snort environment. The current rules and Snort SIDs are documented facts; successful tuning remains a task to execute and record, not a claimed result.