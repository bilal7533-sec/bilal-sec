# Lab 34 — Creating a Test Incident Response Plan

## 1. Problem and SOC scenario

A SOC may detect a real threat but still respond poorly if roles, escalation paths, evidence handling, and communication are unclear. An Incident Response Plan (IRP) defines who makes decisions and what happens at each stage.

This is a planning and tabletop exercise. It does not change the running RHEL/Elastic services.

## 2. Concepts

- **IRP:** documented process for handling security incidents.
- **Incident commander / response manager:** coordinates the response and tracks decisions.
- **Technical responder:** investigates endpoints, logs, identity, and network evidence.
- **System owner:** explains business impact and approves service changes.
- **Escalation:** moving an incident to the right level based on severity and impact.
- **Tabletop exercise:** discussion-based simulation that tests the plan without attacking production systems.

Analogy: the IRP is an emergency building plan. It tells people where to go and who coordinates; it is not a substitute for the actual fire alarm or responders.

## 3. Architecture and workflow

~~~text
Elastic / Wazuh / Snort detection
              |
              v
        Initial triage
              |
              v
       Incident classification
              |
              v
    Incident Response Manager
              |
              +------------------+
              |                  |
              v                  v
        Technical team       System owner
              |                  |
              +---------+--------+
                        |
                        v
              Containment approval
                        |
                        v
                Recovery and validation
                        |
                        v
                Lessons learned / closure
~~~

## 4. Define roles and responsibilities

| Role | Responsibility |
|---|---|
| Incident Response Manager | Owns coordination, severity, escalation, and closure approval |
| SOC Analyst | Validates alert, preserves evidence, builds timeline, recommends action |
| Linux / Platform Administrator | Executes approved host, identity, or service changes |
| Network / Firewall Owner | Evaluates and executes approved network containment |
| Business / System Owner | Confirms business impact and acceptable downtime |
| Communications Lead | Coordinates approved internal or external communication |
| Evidence Custodian | Records evidence source, timestamps, hashes, storage, and access |

A person may hold more than one role in a small lab, but the approval and execution responsibilities should still be recorded separately.

## 5. Set escalation levels

Use a simple severity guide and adapt it to the organization's policy:

| Severity | Example | Expected handling |
|---|---|---|
| Low | One blocked scan or benign test event | Record, validate, monitor |
| Medium | Repeated failures or suspicious account behavior | Prompt analyst investigation and owner notification |
| High | Confirmed unauthorized access or material system impact | Immediate incident manager escalation and approved containment |
| Critical | Widespread compromise, sensitive data loss, or major service disruption | Activate full incident response and executive communication path |

Do not use time targets copied from an example as a contractual SLA. Define response windows with the actual business owner.

## 6. Create the tabletop scenario

**Scenario:** the Lab 15 pattern appears again—multiple failed SSH attempts followed by a successful login for a test account. The analyst must determine whether the source and account are authorized.

Tabletop sequence:
1. Analyst receives an Elastic Security alert and records alert ID, host, user, source, and UTC timestamp.
2. Analyst checks raw events in `auth-lab1` and current RHEL authentication evidence.
3. System owner confirms whether the account and source are expected.
4. Incident Manager decides whether to classify as false positive, suspicious activity, or confirmed incident.
5. Linux Administrator proposes containment; the owner approves or rejects it.
6. Team discusses recovery, monitoring, and closure evidence.

Do not perform an actual account lockout or firewall change during the discussion exercise.

## 7. Results and evidence

**Previously observed:** Lab 15 provides a usable tabletop scenario (five failures followed by one success for `labuser` from `192.168.149.200` within ten minutes).

**Expected result:** a written role matrix, severity/escalation guide, tabletop timeline, decisions, and at least three improvement actions.

Suggested exercise record:

~~~text
Exercise ID: IRP-TTX-34
Scenario: Repeated SSH failures followed by successful authentication
Detection source: Elastic Security / auth-lab1
Decision owner: Incident Response Manager
Containment: Discussed only; not executed
Outcome: Record gaps, owners, and due dates
~~~

No formal IRP approval or completed tabletop is claimed until the organization completes and signs the exercise record.

## 8. Troubleshooting and quality controls

- **No one owns containment:** name the authorized service or network owner in advance.
- **Unclear severity:** base severity on impact, confidence, scope, and asset criticality.
- **Evidence missing:** define a standard evidence checklist and secure storage location.
- **Conflicting communications:** nominate one communications owner and approved channel.
- **Plan becomes outdated:** review contacts, tools, escalation paths, and responsibilities at a defined interval.

## 9. SOC relevance and knowledge check

The IRP connects technical detection with accountable organizational decisions. It also prevents analysts from taking high-impact actions without authorization.

1. Who decides whether a suspected event becomes a declared incident?
2. Why should containment approval be explicit?
3. What evidence belongs in the closure record?

## 10. Summary

This lab produces a test incident-response plan and tabletop scenario around the existing authentication detection. It is a governance exercise, not a claim that the organization has adopted or approved a formal IRP.