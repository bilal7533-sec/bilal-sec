# Lab 36 — Automating Simple Responses (SOAR Lite) — Optional

## 1. Problem and SOC scenario

A SIEM detects suspicious activity, but an analyst still has to decide what action should happen next. SOAR links alert context to a response workflow. This lab uses a safe response queue rather than automatically changing the RHEL firewall.

**Environment fit:** RHEL 9.8, Elastic Security, Wazuh, Snort, and the existing Docker-based Elastic stack. No StackStorm deployment or firewall automation is assumed.

## 2. Concepts

- **SOAR:** Security Orchestration, Automation and Response.
- **Playbook:** documented steps to investigate and respond to a particular alert.
- **Enrichment:** add context to an alert before action.
- **Approval gate:** require a human to approve a high-impact action.
- **Dry run:** record the action that would be taken without applying it.

Analogy: an automated assistant can prepare a suggested action, but a responsible operator approves it before the building's access control changes.

## 3. Architecture and data flow

~~~text
Elastic Security / Wazuh alert
              |
              v
     Alert context validation
              |
              v
   Response playbook / script
              |
              v
     IP and action validation
              |
              v
      Dry-run response queue
              |
              v
        Human approval
              |
              v
     Manual change + verification
              |
              v
       Response audit record
~~~

## 4. Create a dry-run response queue

~~~bash
sudo install -d -m 0750 /opt/enterprise-security-lab/response
sudo install -m 0600 /dev/null /opt/enterprise-security-lab/response/response-queue.jsonl

sudo tee /opt/enterprise-security-lab/response/request-response.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

IP_ADDRESS="${1:?Usage: request-response.sh <source-ip>}"

# Validate input using Python's standard IP address parser.
python3 - "$IP_ADDRESS" <<'PY'
import ipaddress
import sys
ipaddress.ip_address(sys.argv[1])
print("Validated IP:", sys.argv[1])
PY

# This lab records a request only. It does NOT modify firewalld/iptables.
TIMESTAMP=$(date -u +'%Y-%m-%dT%H:%M:%SZ')
printf '{"requested_at":"%s","source_ip":"%s","action":"manual_review_only","status":"pending_approval"}\n' \
  "$TIMESTAMP" "$IP_ADDRESS" \
  | sudo tee -a /opt/enterprise-security-lab/response/response-queue.jsonl >/dev/null

echo "Response request recorded; no firewall change was made."
EOF

sudo chmod 0750 /opt/enterprise-security-lab/response/request-response.sh
~~~

Run it with a reserved documentation address:

~~~bash
/opt/enterprise-security-lab/response/request-response.sh 192.0.2.55
sudo tail -n 5 /opt/enterprise-security-lab/response/response-queue.jsonl
~~~

## 5. Add approval and response evidence

Before any real action, an analyst must confirm:
- the alert is valid and the source IP is parsed correctly;
- the IP is not an internal service, NAT gateway, trusted scanner, or approved test source;
- the affected asset and business owner are known;
- the action has an approver, expiry time, rollback, and verification plan.

If an approved containment action is required, the authorized administrator should apply it through the organization's existing firewall management process. This lab intentionally does not issue `iptables -A`, `firewall-cmd --add-rich-rule`, or automatic ban commands.

## 6. Results

**Expected result:** the script rejects malformed IP values, records a JSON line for a valid test IP, reports `pending_approval`, and leaves firewall state unchanged.

**Evidence status:** the response-queue script is a new lab exercise; no automatic containment platform or completed firewall block is claimed.

## 7. Troubleshooting and safety

- **Python validation fails:** confirm the input is a valid IPv4 or IPv6 literal.
- **Permission denied:** use the intended sudo permissions; keep the response directory restricted.
- **Malformed JSON:** inspect quoting and validate one line with `python3 -m json.tool`.
- **No queue entry:** inspect the script exit code and file ownership.
- **Accidental firewall change:** this documented script does not perform one; if another script is used, stop and review it before execution.

Never connect an untested SIEM alert directly to a destructive action. Rate-limit automation, use allow-lists carefully, log all decisions, and provide an emergency rollback.

## 8. SOC relevance and knowledge check

SOAR can reduce repetitive tasks, but automation must be deterministic, monitored, approved, and reversible.

1. What is the purpose of dry-run mode?
2. Why should IP validation happen before response?
3. Which actions require human approval?

## 9. Summary

This optional lab demonstrates the SOAR workflow using a safe, auditable response queue. It deliberately avoids installing StackStorm or automatically blocking traffic on the current lab host.