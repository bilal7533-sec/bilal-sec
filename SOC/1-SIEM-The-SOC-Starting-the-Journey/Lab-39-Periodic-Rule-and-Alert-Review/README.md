# Lab 39 — Periodic Rule and Alert Review

## 1. Problem and SOC scenario

Detection rules can become noisy or ineffective as infrastructure, users, software, and attacker behavior change. A SOC should periodically decide whether a rule should be retained, revised, or retired, and record the evidence for that decision.

**Environment fit:** existing Elastic Security rules, ElastAlert 2.32.0, the two known ElastAlert rule files `failed-ssh-rule.yaml` and `blocked-connections-rule.yaml`, and Snort local SIDs 1000001/1000002.

## 2. Concepts

- **Rule owner:** person accountable for the rule's purpose and review.
- **Last triggered:** most recent time the rule produced an alert.
- **Coverage:** threats or behaviors the rule is intended to detect.
- **False positive / false negative:** incorrect alert versus missed detection.
- **Retain / revise / retire:** documented outcome of the periodic review.

Analogy: a security control is like a fire exit. It should be inspected regularly; a quiet period does not automatically mean the exit is unnecessary.

## 3. Architecture and review lifecycle

~~~text
Elastic Security / ElastAlert / Snort rules
                   |
                   v
          Rule inventory and owner
                   |
                   v
    Trigger history + sample raw events
                   |
                   v
       Coverage / FP / FN assessment
                   |
                   v
     Test rule against known test cases
                   |
                   v
           Retain / Revise / Retire
                   |
                   v
        Change record + approval
                   |
                   v
            Next review date
~~~

## 4. Inventory the current lab rules

~~~bash
# Locate the known ElastAlert rules without assuming their exact folder.
sudo find /opt/enterprise-security-lab -type f -name 'failed-ssh-rule.yaml' -print
sudo find /opt/enterprise-security-lab -type f -name 'blocked-connections-rule.yaml' -print

# Review Snort local rule signatures.
sudo grep -nE 'sid:(1000001|1000002)' /etc/snort/rules/local.rules

# Identify the ElastAlert container.
docker ps --format 'table {{.Names}}\\t{{.Image}}' | grep -i elastalert
~~~

In Kibana, open **Security → Rules** and record rule name, enabled state, severity, risk score, schedule, index pattern, tags, last execution, and last alert. In ElastAlert, record each rule's source file, index, filter, threshold, alert destination, and recent matches.

Do not assume that a rule is active just because its YAML file exists.

## 5. Evaluate a rule

For each rule, answer:

1. What security behavior is it intended to detect?
2. Which event source and fields does it require?
3. Has the source schema or field mapping changed?
4. Has the rule triggered recently? Were those alerts useful?
5. Does a known positive test still match?
6. Does a known benign test remain below threshold or get excluded narrowly?
7. Does the rule duplicate another detection?
8. What is the owner, review date, and rollback plan?

Use the ElastAlert test tool from the actual container and configuration path. First inspect the container's help output and locate its config; do not guess paths or install another version on the RHEL host.

~~~bash
EA_CONTAINER=$(docker ps --format '{{.Names}}' | grep -i -m1 elastalert)
docker exec "$EA_CONTAINER" elastalert-test-rule --help
~~~

## 6. Decision record

Use this table for each reviewed rule:

| Field | Example value |
|---|---|
| Rule | failed-ssh-rule.yaml |
| Purpose | Detect repeated SSH failures |
| Data source | Authentication events |
| Last triggered | Fill from actual rule history |
| Positive test | Lab 15 failure sequence |
| Benign test | Approved lab login / synthetic control |
| Decision | Retain / Revise / Retire |
| Reason | Evidence-based explanation |
| Owner / next review | Named role and date |

Retire only after checking whether another rule or process depends on the same coverage. Disable or modify a production detector only through the approved change process.

## 7. Results

**Previously observed:** the two ElastAlert rule file names and Snort SIDs 1000001/1000002 are part of the current lab environment. Lab 15 also provides a known positive authentication sequence for testing.

**Expected Lab 39 result:** a completed review table for the selected rule set, with a test result, reasoned retain/revise/retire decision, owner, and next review date.

**Not evidenced:** a completed periodic review, an approved rule retirement, or a measured false-positive reduction.

## 8. Troubleshooting and safeguards

- **Rule file not found:** search the actual lab directory and mounted container volumes.
- **Rule file exists but no alerts:** check service status, rule loader logs, data source, and schedule.
- **No recent triggers:** replay controlled test data; do not assume the rule is irrelevant.
- **Field no longer exists:** check mappings and update the parser/rule together.
- **Review causes missed detections:** restore the last known-good configuration and retest the positive control.

Keep versioned backups, change approval, test evidence, and rollback instructions for every rule modification.

## 9. SOC relevance and knowledge check

Periodic rule review is a core detection-engineering practice. It keeps detection logic aligned with data sources and reduces both alert fatigue and coverage gaps.

1. Why is “has not triggered recently” not enough reason to retire a rule?
2. What two test cases should be used when tuning a rule?
3. Which records make a rule change auditable?

## 10. Summary

This lab builds a repeatable rule-review process around the actual ElastAlert and Snort objects in the environment. It requires evidence and approval before any live rule is disabled or changed.