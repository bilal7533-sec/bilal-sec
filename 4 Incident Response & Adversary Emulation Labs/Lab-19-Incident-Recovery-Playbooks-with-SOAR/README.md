# Lab 19 — Incident Recovery Playbooks with SOAR

**Method:** Zero-to-Understanding | **Source:** Al Razzaq, Lab 19

## 1. Problem / SOC scenario

SOC ko repeatable malware/phishing alerts handle karne hote hain. Manual steps inconsistent aur time-consuming ho sakte hain. SOAR workflow enrichment, case creation, human approval, containment recommendation aur closure evidence ko standardize karta hai.

## 2. Core concept and analogy

**SOAR** (Security Orchestration, Automation and Response) security alerts, tools, APIs aur human approvals ko orchestrate karta hai. Playbook event ke baad ordered tasks/action conditions define karta hai.

**Analogy:** Emergency response checklist jo right task ko right team ko sahi order mein assign karti hai.

## 3. Architecture / workflow

~~~text
SIEM alert
   ↓
Normalize alert fields
   ↓
TheHive case / alert record
   ↓
Cortex analyzers and enrichment
   ↓
Analyst review / approval gate
   ↓
Containment recommendation or approved action
   ↓
Recovery verification and closure
~~~

## 4. Objectives and source task map

- SOAR concepts and platform components samajhna.
- TheHive/Cortex lab platform deploy/configure karna.
- Malware response playbook design karna.
- Phishing response playbook design karna.
- SIEM alert integration and result validation karna.

**Source tasks:** Deploy SOAR Platform; Create Malware Response Playbook; Create Phishing Response Playbook; Integrate with SIEM Alerts.

## 5. Script/config input → purpose → output

| Script / artefact | Input | Purpose | Output |
|---|---|---|---|
| `docker-compose.yml` | Container images, ports, environment and volume settings | Lab TheHive/Cortex/search services define | Running containers and UI/API endpoints |
| `application.conf` | TheHive/Cortex service settings | Platform service behavior configure | Service configuration |
| `malware_playbook.py` | Normalized malware alert JSON (hash, host, severity, evidence) | Enrichment and response checklist assemble | Case-plan JSON/markdown |
| `phishing_playbook.py` | Email alert metadata, URLs/domains and sender fields | Phishing triage/enrichment tasks sequence | Phishing case plan |
| `siem_integration.py` | SIEM webhook payload and SOAR API configuration | Alert normalize then case payload create | Case API response / integration log |

## 6. Key code — safe playbook plan generator

~~~python
#!/usr/bin/env python3
import json
import sys
from pathlib import Path

if len(sys.argv) != 3:
    raise SystemExit(f"Usage: {sys.argv[0]} <alert.json> <case-plan.json>")

alert = json.loads(Path(sys.argv[1]).read_text(encoding="utf-8"))
plan = {
    "case_title": alert.get("rule_name", "Unclassified SOC alert"),
    "severity": alert.get("severity", "unknown"),
    "host": alert.get("host", "unknown"),
    "source_ip": alert.get("source_ip"),
    "evidence": alert.get("evidence", []),
    "recommended_tasks": [
        "Validate alert context and source telemetry",
        "Preserve relevant endpoint and network evidence",
        "Check related alerts and affected assets",
        "Request approval before containment actions",
        "Document recovery and lessons learned",
    ],
}
Path(sys.argv[2]).write_text(
    json.dumps(plan, indent=2) + "\n",
    encoding="utf-8",
)
print(f"Case plan written to {sys.argv[2]}")
~~~

**Input:** JSON alert path and output case-plan path.  
**Purpose:** Normalized alert ko structured response checklist mein convert karna.  
**Output:** JSON case plan; this example does not call SOAR APIs or change hosts.

## 7. Verification

- Compose services ka status/health check karein.
- Actual TheHive/Cortex version ke API schema ke mutabiq payload validate karein.
- Synthetic alert JSON se offline plan generate karein.
- API integration enable karne se pehle secret handling, TLS, authentication and audit logs verify karein.

## 8. SOC / enterprise application

SOAR repeatability, case quality and MTTR improve kar sakta hai. Playbook ko evidence, analyst decision and approval ke saath maintain karein. High-impact action (account disable, host isolation, file deletion) automatic approval ke baghair execute nahi hona chahiye.

## 9. Limitations and safety

Source Compose example mein legacy versions and Elasticsearch security disabled jaisi lab-only settings ho sakti hain. Production mein secure transport, authentication, secrets management, persistent storage, backup and supported versions required hain. Playbook sample action plan create karta hai; automatic remediation nahi.

## 10. Knowledge check

1. SOAR aur SIEM mein kya difference hai?
2. Playbook mein human approval gate kahan hona chahiye?
3. Malformed alert payload par automation fail-safe kaise hogi?

## 11. Troubleshooting

- Container unhealthy: service logs, resource limits and dependency readiness inspect karein.
- API auth failure: API token scope and endpoint version validate karein.
- Missing fields: payload normalization and schema validation add karein.
