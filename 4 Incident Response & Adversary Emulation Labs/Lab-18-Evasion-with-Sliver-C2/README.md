# Lab 18 — C2 Behavior, Evasion Signals and Detection (Sliver Context)

**Method:** Zero-to-Understanding | **Source:** Al Razzaq, Lab 18

## 1. Problem / SOC scenario

Endpoint aur network telemetry mein repeated outbound sessions, unexpected destinations aur periodic communication patterns nazar aate hain. Defender ko C2-like behavior investigate karna hai without deploying an implant.

## 2. Core concept and analogy

Command-and-Control (C2) channel compromised host aur operator infrastructure ke darmiyan communication provide karta hai. Beaconing mein outbound connections regular intervals par repeat ho sakti hain. Evasion techniques monitoring ko blind spots dene ki koshish karti hain.

**Analogy:** Ek agent baar-baar central controller ko status report bhej raha hai; defender timing, destination aur initiating process observe karta hai.

## 3. Workflow

~~~text
Zeek conn.log / endpoint telemetry
          ↓
Repeated destination and timing analysis
          ↓
Process / service / scheduled-task review
          ↓
DNS / TLS / proxy correlation
          ↓
C2 candidate triage
          ↓
Investigation report
~~~

## 4. Objectives and source task map

- C2 framework concepts and detection surfaces samajhna.
- Outbound connection patterns and beaconing indicators analyze karna.
- Persistence/evasion concepts ko defensive indicators ke saath map karna.
- Zeek/network logs se candidate behavior hunt karna.
- Findings aur recommendations document karna.

**Source tasks:** Install and Configure Sliver C2 Framework; Generate and Deploy C2 Implants; Implement Evasion Techniques; Automation Scripts for Persistence; Testing and Verification; Advanced Evasion Techniques.

## 5. Script input → purpose → output

| Script / artefact | Input | Purpose | Output |
|---|---|---|---|
| Original `launcher.sh`, implant profile/listener steps | Source described C2 implant and listener parameters | Public version deployable implant/listener instructions include nahi karti | Defensive telemetry workflow only |
| `install_persistence.sh`, `cron_persistence.sh`, `master_automation.sh` | Original service/cron persistence actions | Replaced by persistence inventory review | Service/cron findings |
| `detection_test.sh` | Process/service/cron inventory and lab indicators | Unexpected agent-like references flag | Detection review report |
| `domain_fronting.sh`, `traffic_shaping.sh` | Original traffic obfuscation simulation | Public version transport-evasion code omit; defenders inspect metadata | Network investigation checklist |
| Defensive C2 hunter | Zeek `conn.log` | Source/destination/port combinations count | Candidate beacon summary |

## 6. Key code — offline Zeek connection summary

~~~python
#!/usr/bin/env python3
import sys
from collections import Counter

if len(sys.argv) != 2:
    raise SystemExit(f"Usage: {sys.argv[0]} <zeek-conn.log>")

fields = None
counts = Counter()

with open(sys.argv[1], encoding="utf-8", errors="replace") as handle:
    for line in handle:
        if line.startswith("#fields"):
            fields = line.rstrip().split("\t")[1:]
            continue
        if not line.strip() or line.startswith("#") or not fields:
            continue
        values = line.rstrip().split("\t")
        row = dict(zip(fields, values))
        key = (
            row.get("id.orig_h"),
            row.get("id.resp_h"),
            row.get("id.resp_p"),
        )
        counts[key] += 1

for (src, dst, port), count in counts.most_common(25):
    print(f"{count:6d} connections  {src} -> {dst}:{port}")
~~~

**Input:** One Zeek TSV-format `conn.log` file with `#fields` header.  
**Purpose:** Repeated source/destination/port combinations summarize karna.  
**Output:** Top connection tuples and counts; this is a candidate list, not a C2 verdict.

## 7. Verification

- Known benign browser/updater traffic ka baseline capture karein.
- Zeek log ka `#fields` header verify karein; JSON logs ke liye separate parser chahiye.
- Candidate destination ko DNS, TLS SNI/certificate, process owner and timestamps se correlate karein.
- Connection frequency and interval regularity separately analyze karein.

## 8. SOC / enterprise application

C2 hunting mein periodicity, rare destinations, long-lived connections, DNS patterns, proxy logs, endpoint process tree and EDR telemetry correlate hoti hai. Repeated connections legitimate monitoring/updaters bhi generate kar sakte hain.

## 9. Limitations and safety

Source material includes Sliver implant generation, process hollowing, anti-analysis, systemd/cron persistence, domain-fronting and traffic-shaping topics. Public portfolio version mein implant, stealth, evasion, persistence deployment ya covert communication code include nahi. Executable sample offline log analysis only hai.

## 10. Knowledge check

1. Beaconing ka basic signal kya ho sakta hai?
2. Legitimate updater traffic C2 false positive kyun ban sakti hai?
3. C2 detection ke liye network aur endpoint telemetry dono kyun chahiye?

## 11. Troubleshooting

- Parser empty: Zeek log format and `#fields` row check karein.
- Too many candidates: baseline, time windows and known service allowlist compare karein.
- No DNS context: resolver/endpoint DNS telemetry availability verify karein.
