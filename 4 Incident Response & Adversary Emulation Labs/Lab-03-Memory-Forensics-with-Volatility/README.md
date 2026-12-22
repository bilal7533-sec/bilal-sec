# Lab 03 — Memory Forensics with Volatility

**Learning method:** Zero-to-Understanding
**Track:** Incident Response & Adversary Emulation
**Source alignment:** Al Razzaq source material, Lab 3

## 1. Problem / SOC scenario
Incident ke waqt host par suspicious process ya network session active hai. Disk logs se har detail nahi milti, is liye RAM image ko preserve karke offline analyze karna hai.

## 2. Core concept
Memory forensics RAM snapshot se processes, sockets, loaded kernel modules aur memory-resident artefacts inspect karti hai. Volatility 3 plugin-based framework hai; Linux analysis ko matching kernel symbols/debug information ki zarurat ho sakti hai.

### Simple analogy
Disk image ghar ke stored documents hain; memory image us waqt room mein maujood logon aur open files ka snapshot hai.

## 3. Architecture / workflow
~~~text
Authorized live host
   |
   v
memory acquisition (LiME/AVML)
   |
   v
immutable dump + hash
   |
   v
Volatility symbols/plugins
   |
   v
process/network/module analysis
   |
   v
findings report
~~~

## 4. Objectives from the supplied lab
- Understand the fundamentals of memory forensics and its importance in incident response
- Install and configure Volatility framework for memory analysis
- Create memory dumps from a running Linux system
- Analyze memory dumps to identify suspicious processes and network connections
- Detect potential rootkits and malware artifacts in memory
- Generate comprehensive forensic reports from memory analysis
- Apply memory forensics techniques in real-world incident response scenarios

## 5. Prerequisites from the supplied lab
- Basic understanding of Linux command line operations
- Fundamental knowledge of operating system processes and memory management
- Basic familiarity with cybersecurity concepts
- Understanding of malware and rootkit concepts
- No prior experience with Volatility is required as this lab covers installation and basic usage

## 6. Source task map
Original task/subtask headings retained from the supplied material:
- CONCLUSION
- Troubleshooting Common Issues
- Conclusion

## 7. Scripts and code — input, purpose, output
Yeh table source ke named scripts/configurations ko explain karti hai. File ka naam dekh kar hi script run na karein; neeche diye gaye input, side effects aur output ko pehle review karein.
| Script / artefact | Input | Purpose | Output |
|---|---|---|---|
| `suspicious_script.py (lab stimulus)` | Controlled local test environment; connects only to 127.0.0.1 test service and reads benign test data. | Memory image mein identifiable test process create karta hai. | Running Python PID; memory dump mein process/network artefacts. |
| `rootkit_detection.sh` | Memory dump path argument. | Process-list comparison, module list aur supported syscall checks chalata hai. | rootkit-analysis.txt. |
| `comprehensive_analysis.sh` | Required input: memory dump file path. | System banner, process tree, network and module artefacts collect karta hai. | analysis-results/ per-plugin output. |
| `advanced_rootkit_detection.sh / signature_detection.sh` | Memory dump aur optional known-indicator/signature list. | Cross-checks and indicator searches perform karte hain; heuristic findings generate karte hain. | Separate text findings and suspicious-artifact list. |
| `generate_final_report.sh` | Analysis output directory and case metadata. | Results consolidate karke analyst-readable forensic report banata hai. | FORENSIC_REPORT_<case>.txt. |

## 8. Key lab-safe code example
Neeche wala code is lab ke central workflow ka portfolio-safe, copy-ready example hai. Yeh destructive action ya unauthorized target access perform nahi karta.
~~~bash
#!/usr/bin/env bash
set -euo pipefail
if [[ $# -ne 1 || ! -r "$1" ]]; then
  echo "Usage: $0 <authorized-memory-dump>" >&2; exit 2
fi
DUMP=$1
OUT="memory-analysis-$(date +%Y%m%d_%H%M%S)"
mkdir -p "$OUT"

# Plugin availability depends on the Volatility build and Linux symbols.
vol3 -f "$DUMP" linux.banner.Banner > "$OUT/banner.txt"
vol3 -f "$DUMP" linux.pslist.PsList > "$OUT/processes.txt"
vol3 -f "$DUMP" linux.pstree.PsTree > "$OUT/process-tree.txt"
vol3 -f "$DUMP" linux.netstat.Netstat > "$OUT/network.txt"
vol3 -f "$DUMP" linux.lsmod.Lsmod > "$OUT/modules.txt"
sha256sum "$DUMP" > "$OUT/dump.sha256"
echo "Analysis output: $OUT"
~~~

### Code walkthrough
- **Input:** Controlled local test environment; connects only to 127.0.0.1 test service and reads benign test data.
- **Purpose:** Memory image mein identifiable test process create karta hai.
- **Output:** Running Python PID; memory dump mein process/network artefacts.

## 9. Verification and output interpretation
Original dump ka SHA-256 record karein. `vol3 -h` aur `vol3 -f <dump> linux.pslist.PsList` se plugin compatibility verify karein. Output mein process PID, parent PID, network endpoints aur module names ko host inventory se compare karein.

## 10. SOC / enterprise application
Memory analysis ransomware, fileless malware, suspicious process aur active network-session investigations mein useful hoti hai. Ek plugin ka empty output missing symbols/unsupported plugin ki wajah se bhi ho sakta hai; usay clean host ka proof na samjhein.

## 11. Limitations and security considerations
Memory dump highly sensitive hota hai aur us mein secrets, tokens, personal data ho sakta hai. Dump ko encrypted restricted storage mein rakhein. `/proc/kcore` ko generic full RAM dump substitute na samjhein. LiME/AVML acquisition kernel compatibility aur permissions ke mutabiq karein. Volatility 2 aur 3 ke plugin syntax ko mix na karein.

## 12. Knowledge check
1. Volatile evidence kya hota hai?
2. Memory dump ka hash kyun record karte hain?
3. Volatility plugin error aur suspicious result mein farq kaise identify karenge?

## 13. Completion evidence
Apni lab run ke baad actual command output, timestamp, tool version, relevant screenshots/log excerpts, aur SHA-256 evidence (jahan applicable ho) attach karein. Expected output ko actual result claim na karein.

## 14. Source artefact inventory
- `requirements.txt`
- `vol.py`
- `suspicious_script.py`
- `process-list.txt`
- `network-connections.txt`
- `loaded-modules.txt`
- `detailed-processes.txt`
- `memory-strings.txt`
- `open-files.txt`
- `rootkit_detection.sh`
- `rootkit-analysis.txt`
- `maps.txt`
- `timeline-analysis.txt`
- `comprehensive_analysis.sh`
- `01-system-info.txt`
- `02-process-list.txt`
- `03-process-tree.txt`
- `04-network-connections.txt`
- `05-loaded-modules.txt`
- `06-open-files.txt`
- `07-suspicious-strings.txt`
- `00-analysis-summary.txt`
- `advanced_rootkit_detection.sh`
- `advanced-rootkit-analysis.txt`
- `signature_detection.sh`
- `temp_strings.txt`
- `signature-analysis.txt`
- `generate_final_report.sh`

---
*Portfolio note: original material ke incomplete templates, version-sensitive commands aur unsafe operational steps ko review karke yeh teaching-oriented version banaya gaya hai. Jahan zaroori tha, defensive/local-only implementation use ki gayi hai.*