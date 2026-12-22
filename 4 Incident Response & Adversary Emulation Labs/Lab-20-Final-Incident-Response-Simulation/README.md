# Lab 20 — Final Incident Response Simulation

**Method:** Zero-to-Understanding | **Source:** Al Razzaq, Lab 20

## 1. Problem / SOC scenario

Final exercise mein endpoint, network aur SIEM signals combine karke synthetic incident triage, evidence preservation, containment decision, recovery verification aur final documentation complete karni hai.

## 2. Core concept and analogy

Incident simulation ek end-to-end rehearsal hai. Wazuh endpoint events, Suricata network alerts, Zeek metadata aur Linux logs complementary evidence dete hain. Har finding ko observed, synthetic ya inferred label karna chahiye.

**Analogy:** Fire drill—alarm, response team, isolation, evidence, recovery aur after-action review ek scenario mein practice hote hain.

## 3. Architecture / workflow

~~~text
Wazuh endpoint events ─┐
Suricata EVE alerts ───┼→ SIEM / analyst triage
Zeek network logs ─────┘         ↓
                       Incident classification
                                 ↓
                       Evidence preservation
                                 ↓
                       Containment approval
                                 ↓
                       Eradication / recovery
                                 ↓
                       Verification and report
~~~

## 4. Objectives and source task map

- Wazuh, Suricata and Zeek telemetry integration review karna.
- Controlled test activity generate and detect karna.
- Incident classification and prioritization practice karna.
- Evidence-preserving containment and recovery checklist execute karna.
- Post-incident analysis and final documentation package generate karna.

**Source tasks:** Environment Preparation and Tool Installation; Attack Simulation and Detection; Incident Response Execution; Verification and Documentation.

## 5. Script input → purpose → output

| Script / artefact | Input | Purpose | Output |
|---|---|---|---|
| `port_scan_simulation.sh` | Local lab host and benign connectivity checks | Test-only network telemetry create | Local scan/test log; alerts only if matching rule exists |
| `web_attack_simulation.sh` | Local intentionally vulnerable training app and safe request | App logging/detection pipeline verify | Synthetic web request events |
| `malware_simulation.sh` | Harmless marker string and test directory | File-monitoring workflow test; no malware executed | Synthetic marker file/event |
| `incident_response_playbook.sh` | Incident ID, findings and evidence path | Response tasks and timestamps track | Playbook execution log |
| `containment_procedures.sh` | Verified lab PID/file and approval state | Identified lab-only artefact isolate | Containment log/quarantine evidence |
| `eradication_recovery.sh` | Known test markers and system health | Residual test artefacts check and service verification | Recovery report |
| `post_incident_analysis.sh` | Timeline, hashes and findings | Lessons learned and incident summary | Post-incident report |
| `security_verification.sh` | Service status, logs and test directories | Post-recovery checks | Security validation report |
| `compile_documentation.sh` | Evidence directory and generated reports | Documentation package consolidate | Final report directory |

## 6. Key code — synthetic marker/evidence workflow

~~~bash
#!/usr/bin/env bash
set -euo pipefail

BASE="${1:-$HOME/ir-lab20}"
mkdir -p "$BASE/evidence" "$BASE/quarantine" "$BASE/reports"
STAMP=$(date -Is)
MARKER="$BASE/simulated-indicator.txt"

# Harmless synthetic marker; no exploit or malware is executed.
printf 'SIMULATED incident marker\ncreated=%s\n' "$STAMP" > "$MARKER"
sha256sum "$MARKER" > "$BASE/evidence/marker.sha256"
cp -p "$MARKER" "$BASE/evidence/"

printf '%s\t%s\n' "$STAMP" \
  'Synthetic marker created for Lab 20' \
  >> "$BASE/reports/timeline.tsv"

# Isolate only this known lab marker after evidence copy.
mv "$MARKER" "$BASE/quarantine/"

printf '%s\t%s\n' "$(date -Is)" \
  'Lab marker quarantined; evidence copy retained' \
  >> "$BASE/reports/timeline.tsv"

echo "Lab evidence package: $BASE"
~~~

**Input:** Optional base directory; default `$HOME/ir-lab20`.  
**Purpose:** Harmless marker create karke hash, evidence copy, timeline and quarantine demonstrate karna.  
**Output:** `evidence/`, `quarantine/` and `reports/timeline.tsv`; no real malicious payload or network activity.

## 7. Verification

- Evidence and quarantine copies exist hon.
- `cd "$BASE/evidence" && sha256sum -c marker.sha256` se evidence integrity verify karein (marker copy ka filename hash file ke path ke mutabiq adjust ho sakta hai).
- Timeline mein event order and timestamps inspect karein.
- Wazuh alert, Suricata EVE event and Zeek logs ko host/time ke mutabiq correlate karein.
- Alert absent ho to report mein "not observed" likhein—synthetic expected output fabricate na karein.

## 8. SOC / enterprise application

Exercise incident commander, endpoint analyst, network analyst aur system owner ke handoffs test karti hai. Final report mein scope, impact, timeline, evidence, IOCs, containment, recovery, limitations and lessons learned record karein.

## 9. Limitations and safety

Simulation markers synthetic hain, real compromise evidence nahi. Source ke attack-simulation components ko benign/local test traffic and inert markers se replace kiya gaya hai. Production containment commands ko test script se run na karein. Recovery se pehle original evidence and hash preserve karein.

## 10. Knowledge check

1. Synthetic alert aur real detection evidence ko report mein kaise distinguish karenge?
2. Evidence hash aur event timeline ka kya role hai?
3. Incident closure ke liye recovery ke ilawa kya validate karna hota hai?

## 11. Troubleshooting

- No Wazuh alert: agent connection, log source and rule scope verify karein.
- No Suricata alert: interface, HOME_NET and loaded rule check karein.
- No Zeek records: capture interface, permissions and traffic verify karein.
- Hash validation fail: original file path/content changed ho sakta hai; preserve and investigate.
