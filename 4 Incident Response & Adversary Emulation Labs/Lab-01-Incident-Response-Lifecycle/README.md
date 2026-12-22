# Lab 01 — Incident Response Lifecycle

**Learning method:** Zero-to-Understanding
**Track:** Incident Response & Adversary Emulation
**Source alignment:** Al Razzaq source material, Lab 1

## 1. Problem / SOC scenario
SOC ko ek Linux server par unusual CPU usage, temporary directory mein unknown files aur suspicious authentication/network entries nazar aati hain. Analyst ko evidence preserve karte hue incident detect, contain, recover aur document karna hai.

## 2. Core concept
Incident Response (IR) ek repeatable process hai: preparation, detection and analysis, containment, eradication/recovery, aur post-incident improvement. Is lab ka focus monitoring baseline, suspicious artefacts, evidence preservation aur recovery validation hai.

### Simple analogy
Jaise emergency response mein pehle situation samjhi jati hai, phir affected area isolate hota hai, evidence/documentation preserve hoti hai aur phir service safely restore hoti hai.

## 3. Architecture / workflow
~~~text
System baseline
   |
   v
controlled marker/process activity
   |
   v
detection evidence
   |
   v
evidence preservation
   |
   v
containment/quarantine
   |
   v
recovery checks
   |
   v
final report
~~~

## 4. Objectives from the supplied lab
- Understand the fundamental phases of the incident response lifecycle
- Configure and utilize open-source incident response tools on a Linux system
- Perform detection activities using system monitoring and log analysis
- Implement containment strategies to limit incident impact
- Execute recovery procedures to restore normal operations
- Document incident response activities following industry best practices
- Apply the NIST incident response framework in a practical scenario

## 5. Prerequisites from the supplied lab
- Basic Linux command-line knowledge
- Understanding of file system navigation and permissions
- Familiarity with text editors (nano, vim, or gedit)
- Basic networking concepts (IP addresses, ports, protocols)
- Elementary understanding of system logs and processes

## 6. Source task map
Original task/subtask headings retained from the supplied material:
- Troubleshooting Tips
- Conclusion

## 7. Scripts and code — input, purpose, output
Yeh table source ke named scripts/configurations ko explain karti hai. File ka naam dekh kar hi script run na karein; neeche diye gaye input, side effects aur output ko pehle review karein.
| Script / artefact | Input | Purpose | Output |
|---|---|---|---|
| `system_monitor.sh` | Koi mandatory CLI input nahi; HOME ke neeche system metrics aur login history read karta hai. | Current host ka timestamped health snapshot banata hai. | logs/system/monitor_*.log; stdout mein saved report ka path. |
| `collect_logs.sh` | Linux system logs (/var/log/syslog, auth.log, kern.log), dmesg aur /var/log file listing. | Incident investigation ke liye time-stamped log copies aur available-log inventory. | logs/system/*, logs/network/*, logs/application/available_logs_*.txt. |
| `simulate_incident.sh` | Koi input nahi; controlled lab host par marker file aur limited test activity create karta hai. | Detection practice ke liye synthetic artefacts generate karta hai; production host par run nahi karna. | /tmp marker files, PID marker aur logs/network/suspicious_activity.log. |
| `preserve_evidence.sh` | Live host state: process list, sockets, logged-in users, mounts, /proc data. | Containment se pehle volatile evidence snapshot leta hai. | evidence/volatile/* timestamped text files. |
| `containment_actions.sh` | Simulation PID file aur known lab marker files. | Lab process terminate, marker files quarantine aur actions log karta hai. Source mein IP blocking actual nahi; firewall command commented/simulated hai. | evidence/quarantine/* aur logs/system/containment_*.log. |
| `recovery_verification.sh / final_validation.sh` | Current process, filesystem, system resources, services, evidence directory. | Verify karta hai ke known lab artefacts active location se remove/quarantine hue aur system operational hai. | logs/system/recovery_*.log aur final_validation_*.log. |
| `system_hardening.sh / continuous_monitor.sh / log_cleanup.sh` | AIDE database state, process/file checks, logs older than configured retention. | Monitoring enhancement aur log housekeeping; threshold-based alert sirf signal hai, incident verdict nahi. | alerts.log, maintenance.log, archive directory aur hardening log. |

## 8. Key lab-safe code example
Neeche wala code is lab ke central workflow ka portfolio-safe, copy-ready example hai. Yeh destructive action ya unauthorized target access perform nahi karta.
~~~bash
#!/usr/bin/env bash
set -euo pipefail

# Usage: ./system_monitor.sh [output-directory]
OUT_DIR="${1:-$HOME/incident_response/logs/system}"
mkdir -p "$OUT_DIR"
STAMP=$(date '+%Y-%m-%d_%H-%M-%S')
OUT="$OUT_DIR/monitor_$STAMP.log"

{
  echo "=== Incident Response Host Snapshot: $STAMP ==="
  echo "--- Host ---"; hostname; uname -a
  echo "--- Uptime ---"; uptime
  echo "--- CPU-heavy processes ---"; ps aux --sort=-%cpu | head -n 10
  echo "--- Listening sockets ---"; ss -tulpen
  echo "--- Disk ---"; df -h
  echo "--- Recent logins ---"; last -n 10
} > "$OUT"

printf 'Report saved: %s\n' "$OUT"
~~~

### Code walkthrough
- **Input:** Koi mandatory CLI input nahi; HOME ke neeche system metrics aur login history read karta hai.
- **Purpose:** Current host ka timestamped health snapshot banata hai.
- **Output:** logs/system/monitor_*.log; stdout mein saved report ka path.

## 9. Verification and output interpretation
Run script ko pehle non-production lab VM par execute karein. `ls -lh "$HOME/incident_response/logs/system"` se output file aur `sed -n '1,35p' <report>` se sections verify karein. `ss` absent ho to `iproute2` package check karein.

## 10. SOC / enterprise application
SOC L1/L2 analyst is workflow ko incident ticket, evidence package aur containment log ke saath use karta hai. Production containment se pehle system owner, business impact aur change authority validate honi chahiye.

## 11. Limitations and security considerations
Source ke `pkill -f yes` jese broad process-kill patterns unrelated `yes` processes ko bhi terminate kar sakte hain. PID ko process command line aur ownership se verify kiye baghair kill na karein. Source ka 'Blocking suspicious IP' step sirf log entry likhta hai; actual firewall block perform nahi karta. Evidence ko quarantine/move karne se pehle hash, timestamp aur chain-of-custody record rakhein.

## 12. Knowledge check
1. Detection aur containment mein kya farq hai?
2. Containment se pehle volatile evidence kyun preserve karte hain?
3. Agar script sirf 'IP blocked' log likhe to firewall block ka proof kaunsa hoga?

## 13. Completion evidence
Apni lab run ke baad actual command output, timestamp, tool version, relevant screenshots/log excerpts, aur SHA-256 evidence (jahan applicable ho) attach karein. Expected output ko actual result claim na karein.

## 14. Source artefact inventory
- `system_monitor.sh`
- `collect_logs.sh`
- `available_logs_$DATE.txt`
- `baseline_network_connections.txt`
- `baseline_services.txt`
- `simulate_incident.sh`
- `suspicious_file.txt`
- `fake_malware.sh`
- `malware_log.txt`
- `detection_results.txt`
- `detection_timeline.txt`
- `containment_actions.sh`
- `preserve_evidence.sh`
- `processes_$DATE.txt`
- `network_connections_$DATE.txt`
- `open_files_$DATE.txt`
- `logged_users_$DATE.txt`
- `mounted_filesystems_$DATE.txt`
- `memory_info_$DATE.txt`
- `cpu_info_$DATE.txt`
- `network_config_$DATE.txt`
- `routing_table_$DATE.txt`
- `system_info_$DATE.txt`
- `uptime_$DATE.txt`
- `timestamp_$DATE.txt`
- `containment_report.md`
- `recovery_verification.sh`
- `system_hardening.sh`
- `continuous_monitor.sh`
- `log_cleanup.sh`
- `recovery_report.md`
- `final_validation.sh`
- `script_name.sh`

---
*Portfolio note: original material ke incomplete templates, version-sensitive commands aur unsafe operational steps ko review karke yeh teaching-oriented version banaya gaya hai. Jahan zaroori tha, defensive/local-only implementation use ki gayi hai.*