# Lab 09 — Scanning & Enumeration with Nmap

**Method:** Zero-to-Understanding | **Source:** Al Razzaq, Lab 9

## 1. Problem / SOC scenario

Incident response ke dauran analyst ko authorized lab subnet par active hosts, open ports aur running services identify karne hain. Ye inventory compromised host ka scope aur unexpected exposed services samajhne mein madad karti hai.

## 2. Core concept

Nmap host discovery aur network service enumeration tool hai. Host discovery batati hai kaun sa host response de raha hai; port scan service availability dikhata hai; service detection application/protocol details identify karne ki koshish karti hai.

**Analogy:** Building survey mein pehle buildings identify hoti hain, phir accessible entrances aur un par chalne wali services note hoti hain.

## 3. Architecture / workflow

~~~text
Approved target list
       ↓
Host discovery
       ↓
TCP/UDP port scan
       ↓
Service/version identification
       ↓
Normal/XML output
       ↓
Exposure review and report
~~~

## 4. Objectives and source tasks

- Nmap install/version verify karna.
- Host discovery, basic port scanning aur service detection samajhna.
- Authorized target list maintain karna.
- Bash automation ke through repeatable scan output generate karna.
- Results parse karke potential exposure identify karna.

**Source task map:** Verify Nmap Installation and Basic Setup; Host Discovery Scanning; Basic Port Scanning; Service Detection and OS Identification; Scan Automation; Analyze Results.

## 5. Script input → purpose → output

| Script / command | Input | Purpose | Output |
|---|---|---|---|
| `nmap_scanner.sh` | Authorized target hostname/IP and optional port list | Basic scan execute and output save | Timestamped normal/XML scan report |
| `advanced_nmap_scanner.sh` | Approved targets, selected ports and scan options | More detailed discovery/service assessment | Detailed scan output |
| `analyze_results.sh` | Nmap XML/normal output | Open ports and service summary extract | Exposure summary |
| `targets.txt` | One approved host per line | Scope define and repeatability | Target inventory consumed by scripts |

## 6. Key code — localhost-only portfolio example

~~~bash
#!/usr/bin/env bash
set -euo pipefail

TARGET="${1:-127.0.0.1}"
case "$TARGET" in
  127.0.0.1|localhost) ;;
  *) echo "This demo is restricted to localhost." >&2; exit 2 ;;
esac

OUT="nmap-local-$(date +%Y%m%d_%H%M%S)"
nmap -sV -oN "$OUT.txt" -oX "$OUT.xml" "$TARGET"
printf 'Normal report: %s.txt\nXML report: %s.xml\n' "$OUT" "$OUT"
~~~

**Input:** First argument = target; default `127.0.0.1`. The script rejects non-local targets.  
**Purpose:** Local test VM ki listening services aur service banners identify karna.  
**Output:** Human-readable `.txt` aur machine-readable `.xml` scan reports.

## 7. Verification and output interpretation

- `nmap --version` se version confirm karein.
- `ip -br addr` se apne test host ka interface/IP identify karein.
- Output mein `PORT STATE SERVICE VERSION` columns inspect karein.
- Open ka matlab service reachable/listening hai; ye vulnerability ya compromise ka proof nahi.
- XML output ko parser/asset inventory se compare karein.

## 8. SOC / enterprise application

Incident investigation mein Nmap unexpected listening ports, unknown services aur asset exposure identify karne mein useful ho sakta hai. Findings ko CMDB, firewall rules aur service owner se corroborate karein.

## 9. Limitations and safety

Sirf owned ya explicitly authorized targets par scan karein. Public hosts ko scan karna is lab ka objective nahi. Broad UDP/full-port scans production network load aur alerts generate kar sakte hain; approved window/rate settings use karein.

## 10. Knowledge check

1. Host discovery aur port scan mein kya farq hai?
2. Open port vulnerability ka automatic proof kyun nahi?
3. Nmap XML output ko save karna useful kyun hota hai?

## 11. Troubleshooting

- Nmap missing: package manager se install aur `nmap --version` verify.
- Host appears down: test host state, routing and host firewall inspect; discovery may be filtered.
- No version: service banner unavailable or probe filtered ho sakta hai.
- Permission issues: scan type ke mutabiq privilege requirements verify karein.
