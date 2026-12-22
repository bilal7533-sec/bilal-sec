# Lab 05 — Incident Detection with Suricata

**Learning method:** Zero-to-Understanding
**Track:** Incident Response & Adversary Emulation
**Source alignment:** Al Razzaq source material, Lab 5

## 1. Problem / SOC scenario
Network IDS ko suspicious traffic identify karna hai. Analyst Suricata signatures aur EVE JSON alerts inspect karke incident triage karta hai.

## 2. Core concept
Suricata signature-based aur protocol-aware network IDS/IPS hai. Rule match hone par alert generate hota hai. EVE JSON structured output hai jise SIEM ya jq se analyze kiya ja sakta hai.

### Simple analogy
Suricata ek security checkpoint jaisa hai: har packet check hota hai aur known rule match par alert record hota hai.

## 3. Architecture / workflow
~~~text
Network interface/PCAP
   |
   v
Suricata decoder
   |
   v
signatures/protocol inspection
   |
   v
eve.json
   |
   v
alert analysis
   |
   v
incident playbook
~~~

## 4. Objectives from the supplied lab
- Install and configure Suricata network intrusion detection system (NIDS)
- Create and customize Suricata detection rules
- Generate test network traffic to simulate potential threats
- Analyze Suricata logs to identify security incidents
- Interpret alert data and understand threat indicators
- Implement basic incident response procedures based on Suricata findings

## 5. Prerequisites from the supplied lab
- Basic understanding of Linux command line operations
- Fundamental knowledge of networking concepts (TCP/IP, ports, protocols)
- Basic familiarity with log file analysis
- Understanding of cybersecurity concepts like intrusion detection
- Knowledge of text editors like nano or vim

## 6. Source task map
Original task/subtask headings retained from the supplied material:
- Troubleshooting Common Issues
- Conclusion

## 7. Scripts and code — input, purpose, output
Yeh table source ke named scripts/configurations ko explain karti hai. File ka naam dekh kar hi script run na karein; neeche diye gaye input, side effects aur output ko pehle review karein.
| Script / artefact | Input | Purpose | Output |
|---|---|---|---|
| `suricata.yaml + local.rules` | Interface name, HOME_NET, rule files and thresholds. | Suricata capture and rule evaluation behavior configure karte hain. | Validated configuration; alerts in eve.json. |
| `attack_simulator.sh` | Only benign test requests to localhost/test services. | Known lab events generate karta hai; real attack traffic nahi. | Controlled traffic and corresponding IDS events, if rules match. |
| `suricata_analyzer.sh / advanced_parser.py` | eve.json input file and optional time/filter values. | Alert count, signature, source/destination and event category summarize karte hain. | Summary report/CSV/JSON. |
| `monitor_alerts.sh / alert_dashboard.sh` | Live eve.json stream. | Real-time alert feed and high-level counters dikhate hain. | Terminal/dashboard output. |
| `incident_response.sh / performance_monitor.sh / rule_performance.sh` | Alert evidence, rule metadata and system counters. | Triage checklist, throughput and rule coverage/performance metrics produce karte hain. | Incident notes and performance report. |

## 8. Key lab-safe code example
Neeche wala code is lab ke central workflow ka portfolio-safe, copy-ready example hai. Yeh destructive action ya unauthorized target access perform nahi karta.
~~~bash
#!/usr/bin/env bash
set -euo pipefail
LOG=${1:-/var/log/suricata/eve.json}
if [[ ! -r "$LOG" ]]; then echo "Cannot read $LOG" >&2; exit 2; fi

echo "=== Suricata alert summary ==="
jq -r 'select(.event_type == "alert") |
  [.timestamp, .src_ip, .src_port, .dest_ip, .dest_port, .alert.signature] | @tsv' "$LOG"

echo "=== Alert count ==="
jq -s '[.[] | select(.event_type == "alert")] | length' "$LOG"
~~~

### Code walkthrough
- **Input:** Interface name, HOME_NET, rule files and thresholds.
- **Purpose:** Suricata capture and rule evaluation behavior configure karte hain.
- **Output:** Validated configuration; alerts in eve.json.

## 9. Verification and output interpretation
`sudo suricata -T -c /etc/suricata/suricata.yaml` se config test karein. Interface aur `HOME_NET` verify karein. `jq` se `event_type == alert` records count karein; zero alert ka matlab rule load, interface, traffic aur threshold sab check karna hoga.

## 10. SOC / enterprise application
SOC analyst alert signature, source/destination, port, timestamp aur raw packet context dekh kar endpoint and firewall telemetry correlate karta hai.

## 11. Limitations and security considerations
Custom signature ka match malicious intent ka proof nahi. IDS tuning ke liye exact `sid`, `rev`, direction, network scope aur false-positive evidence document karein. Production inline IPS blocking ko change approval ke baghair enable na karein.

## 12. Knowledge check
1. IDS alert aur IPS block mein kya difference hai?
2. EVE JSON raw text log se zyada useful kyun hai?
3. False positive tune karte waqt detection coverage kaise preserve karenge?

## 13. Completion evidence
Apni lab run ke baad actual command output, timestamp, tool version, relevant screenshots/log excerpts, aur SHA-256 evidence (jahan applicable ho) attach karein. Expected output ko actual result claim na karein.

## 14. Source artefact inventory
- `suricata.yaml`
- `eve.json`
- `suricata_analyzer.sh`
- `monitor_alerts.sh`
- `attack_simulator.sh`
- `incident_response.sh`
- `alerts.json`
- `high_severity_alerts.json`
- `suspicious_ips.txt`
- `timeline.txt`
- `incident_summary.txt`
- `performance_monitor.sh`
- `advanced_parser.py`
- `alert_dashboard.sh`
- `rule_performance.sh`

---
*Portfolio note: original material ke incomplete templates, version-sensitive commands aur unsafe operational steps ko review karke yeh teaching-oriented version banaya gaya hai. Jahan zaroori tha, defensive/local-only implementation use ki gayi hai.*