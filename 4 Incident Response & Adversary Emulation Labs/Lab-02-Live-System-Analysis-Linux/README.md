# Lab 02 — Live System Analysis (Linux)

**Learning method:** Zero-to-Understanding
**Track:** Incident Response & Adversary Emulation
**Source alignment:** Al Razzaq source material, Lab 2

## 1. Problem / SOC scenario
Live Linux host par analyst ko current users, running processes, network sockets, file activity aur audit events ko ek evidence snapshot mein collect karna hai.

## 2. Core concept
auditd kernel audit subsystem hai. Rules define karte hain ke kin files aur system calls par audit records banenge. Log correlation ka matlab alag sources ke timestamps aur identities ko jor kar event sequence samajhna hai.

### Simple analogy
CCTV cameras alag-alag jagah record karte hain; analyst footage ko timestamp aur person ke basis par correlate karta hai.

## 3. Architecture / workflow
~~~text
auditd rules
   |
   v
system/auth/audit logs
   |
   v
collector scripts
   |
   v
per-source analysis
   |
   v
timeline
   |
   v
IOC summary/report
~~~

## 4. Objectives from the supplied lab
- Configure and utilize auditd for system monitoring and log collection
- Implement live system monitoring using open-source forensic tools
- Create custom scripts to analyze system logs for indicators of compromise
- Identify suspicious activities through log correlation and analysis
- Generate forensic reports based on collected evidence from a live Linux system

## 5. Prerequisites from the supplied lab
- Basic Linux command line operations and file navigation
- Familiarity with text editors (nano or vim)
- Understanding of system logs and their locations in Linux
- Basic shell scripting concepts

## 6. Source task map
Original task/subtask headings retained from the supplied material:
- Expected Outcomes
- Troubleshooting Tips
- Conclusion

## 7. Scripts and code — input, purpose, output
Yeh table source ke named scripts/configurations ko explain karti hai. File ka naam dekh kar hi script run na karein; neeche diye gaye input, side effects aur output ko pehle review karein.
| Script / artefact | Input | Purpose | Output |
|---|---|---|---|
| `forensic.rules` | Audit rule definitions (paths, permissions, syscall filters, keys). | auditd ko selected identity/configuration/process events record karne ke liye configure karta hai. | /var/log/audit/audit.log mein records; `auditctl -l` loaded rules dikhata hai. |
| `system_info_collector.sh` | Live host commands (hostname, uname, who, last, ps, ip, ss, df). | System, user, process, network aur filesystem context collect karta hai. | system_analysis_TIMESTAMP/ mein category-wise TXT files. |
| `audit_analyzer.sh` | /var/log/audit/audit.log aur ausearch keys (identity, logins, process_execution, privilege_escalation). | Event counts, key-based records aur failed syscall summaries nikalta hai. | audit_analysis_TIMESTAMP/ reports. |
| `log_correlator.sh` | auth.log, syslog, audit.log aur current network state. | Authentication, service, network aur timeline signals correlate karta hai. | correlation_analysis_TIMESTAMP/ mein auth/system/network/timeline/IOC reports. |
| `threat_hunter.sh` | Cron/systemd/startup/profile files, process list, file permissions aur network state. | Persistence, process aur filesystem anomalies hunt karta hai. | threat_hunting_TIMESTAMP/ per-category findings aur threat_report.txt. |

## 8. Key lab-safe code example
Neeche wala code is lab ke central workflow ka portfolio-safe, copy-ready example hai. Yeh destructive action ya unauthorized target access perform nahi karta.
~~~bash
#!/usr/bin/env bash
set -euo pipefail
OUT_DIR="${1:-$HOME/forensic_analysis/live-snapshot-$(date +%Y%m%d_%H%M%S)}"
mkdir -p "$OUT_DIR"

{ hostname; uname -a; uptime; date -Is; } > "$OUT_DIR/system.txt"
{ who; last -n 20; } > "$OUT_DIR/users.txt"
ps aux --sort=-%cpu | head -n 30 > "$OUT_DIR/processes.txt"
{ ip -br address; ip route; ss -tulpn; } > "$OUT_DIR/network.txt"
{ findmnt; df -h; } > "$OUT_DIR/filesystems.txt"

echo "Read-only snapshot written to: $OUT_DIR"
~~~

### Code walkthrough
- **Input:** Audit rule definitions (paths, permissions, syscall filters, keys).
- **Purpose:** auditd ko selected identity/configuration/process events record karne ke liye configure karta hai.
- **Output:** /var/log/audit/audit.log mein records; `auditctl -l` loaded rules dikhata hai.

## 9. Verification and output interpretation
`sudo systemctl is-active auditd`, `sudo auditctl -l`, `sudo ausearch -k identity -ts recent -i` aur collector directory ke files verify karein. `auditd` events tabhi milenge jab rule loaded ho aur monitored activity hui ho.

## 10. SOC / enterprise application
SOC analyst endpoint telemetry ke saath authentication, process execution aur privilege changes ka timeline banata hai. Audit log mein event hona compromise ka proof nahi; actor, executable, parent process aur approved change window correlate karein.

## 11. Limitations and security considerations
Uploaded source ke collector/analyzer scripts mein TODO placeholders aur malformed starter-function braces hain; unhein complete kiye baghair executable script na samjhein. `-e 2` audit rules ko immutable bana deta hai; misconfiguration ke baad reboot ki zarurat ho sakti hai. Audit configuration ko controlled VM par test karein.

## 12. Knowledge check
1. auditd aur rsyslog mein kya farq hai?
2. Audit key ka purpose kya hota hai?
3. Kya 10 failed logins automatic compromise prove karte hain?

## 13. Completion evidence
Apni lab run ke baad actual command output, timestamp, tool version, relevant screenshots/log excerpts, aur SHA-256 evidence (jahan applicable ho) attach karein. Expected output ko actual result claim na karein.

## 14. Source artefact inventory
- `system_info_collector.sh`
- `system_info.txt`
- `user_info.txt`
- `process_info.txt`
- `network_info.txt`
- `filesystem_info.txt`
- `audit_analyzer.sh`
- `log_correlator.sh`
- `auth_analysis.txt`
- `system_analysis.txt`
- `network_analysis.txt`
- `timeline_correlation.txt`
- `ioc_analysis.txt`
- `forensic_report.txt`
- `test_file.txt`
- `analysis_summary.txt`
- `identity_changes.txt`
- `process_execution.txt`
- `threat_hunter.sh`
- `persistence_analysis.txt`
- `process_anomalies.txt`
- `suspicious_files.txt`
- `network_indicators.txt`
- `threat_report.txt`
- `final_report.txt`

---
*Portfolio note: original material ke incomplete templates, version-sensitive commands aur unsafe operational steps ko review karke yeh teaching-oriented version banaya gaya hai. Jahan zaroori tha, defensive/local-only implementation use ki gayi hai.*