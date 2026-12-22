# Lab 07 — OSINT with theHarvester

**Learning method:** Zero-to-Understanding
**Track:** Incident Response & Adversary Emulation
**Source alignment:** Al Razzaq source material, Lab 7

## 1. Problem / SOC scenario
Incident response team ko apne organization ke approved domain ka public-facing footprint samajhna hai—public email references, subdomains aur related infrastructure.

## 2. Core concept
OSINT publicly available data ko collect aur assess karna hai. theHarvester passive sources se domain-related public references gather karta hai. Data source coverage, freshness aur false attribution important hain.

### Simple analogy
Public notice boards aur business directories se company ke footprint ki information collect karna.

## 3. Architecture / workflow
~~~text
Authorized seed domain
   |
   v
selected passive sources
   |
   v
theHarvester output
   |
   v
JSON/CSV normalization
   |
   v
deduplication
   |
   v
report
~~~

## 4. Objectives from the supplied lab
- Understand the fundamentals of Open-Source Intelligence (OSINT) gathering
- Install and configure theHarvester tool on Linux systems
- Use theHarvester to collect email addresses and subdomain information from various sources
- Analyze and interpret OSINT data for security assessment purposes
- Create automated Python scripts for report generation and data processing
- Apply OSINT techniques in incident response and adversary emulation scenarios
- Understand the legal and ethical considerations of OSINT activities

## 5. Prerequisites from the supplied lab
- Basic understanding of Linux command-line operations
- Fundamental knowledge of networking concepts (domains, subdomains, DNS)
- Basic Python programming skills
- Understanding of cybersecurity principles
- Familiarity with text editors (nano, vim, or gedit)
- Knowledge of file system navigation in Linux

## 6. Source task map
Original task/subtask headings retained from the supplied material:
- Troubleshooting Common Issues
- Lab Verification and Testing
- Conclusion

## 7. Scripts and code — input, purpose, output
Yeh table source ke named scripts/configurations ko explain karti hai. File ka naam dekh kar hi script run na karein; neeche diye gaye input, side effects aur output ko pehle review karein.
| Script / artefact | Input | Purpose | Output |
|---|---|---|---|
| `theHarvester CLI` | Input: authorized domain, result limit and chosen data sources. | Public emails, hostnames and source references collect karta hai. | Tool output or JSON/XML/HTML files, depending on version/options. |
| `harvester_automation.py` | Domain plus theHarvester output/CLI result. | Collection run/automation aur normalized evidence package banata hai. | Timestamped JSON/CSV/HTML report. |
| `advanced_processor.py` | Raw results file and domain scope. | Duplicates remove, subdomains/emails group and basic validation karta hai. | Cleaned report with counts and source metadata. |
| `visualize_results.py` | Normalized JSON/CSV file. | Collected entities ko chart/graph view mein summarize karta hai. | Visual report/image or HTML summary. |
| `osint_legal_checklist.txt` | Investigation scope, domain ownership and approvals. | Scope, source and retention decisions record karta hai. | Signed/dated authorization checklist. |

## 8. Key lab-safe code example
Neeche wala code is lab ke central workflow ka portfolio-safe, copy-ready example hai. Yeh destructive action ya unauthorized target access perform nahi karta.
~~~python
#!/usr/bin/env python3
import json, sys
from pathlib import Path

if len(sys.argv) != 3:
    raise SystemExit(f"Usage: {sys.argv[0]} <harvester.json> <summary.md>")
src, dest = map(Path, sys.argv[1:])
data = json.loads(src.read_text(encoding="utf-8"))
emails = sorted(set(data.get("emails", [])))
hosts = sorted(set(data.get("hosts", [])))
lines = ["# OSINT collection summary", "", f"- Unique emails: {len(emails)}", f"- Unique hosts: {len(hosts)}", "", "## Hosts"]
lines += [f"- {host}" for host in hosts]
dest.write_text("\n".join(lines) + "\n", encoding="utf-8")
print(f"Summary written to {dest}")
~~~

### Code walkthrough
- **Input:** Input: authorized domain, result limit and chosen data sources.
- **Purpose:** Public emails, hostnames and source references collect karta hai.
- **Output:** Tool output or JSON/XML/HTML files, depending on version/options.

## 9. Verification and output interpretation
Target domain authorization record karein. theHarvester version ke `-h` output se supported source names aur export format verify karein. Raw source URLs, collection time aur query limits report mein preserve karein.

## 10. SOC / enterprise application
Incident response mein OSINT malicious domain/brand impersonation aur exposed infrastructure ke context ko support karta hai; OSINT match ko ownership proof na samjhein.

## 11. Limitations and security considerations
Public OSINT bhi legal/privacy obligations ke under aa sakta hai. Sirf organization-owned/authorized domains aur permitted sources use karein. API keys source code mein commit na karein; environment variables/secret manager use karein.

## 12. Knowledge check
1. Passive OSINT aur active scanning mein kya difference hai?
2. OSINT record ka source aur collection timestamp kyun save karte hain?
3. Subdomain result ko organization ka asset declare karne se pehle kya verify karenge?

## 13. Completion evidence
Apni lab run ke baad actual command output, timestamp, tool version, relevant screenshots/log excerpts, aur SHA-256 evidence (jahan applicable ho) attach karein. Expected output ko actual result claim na karein.

## 14. Source artefact inventory
- `requirements.txt`
- `theHarvester.py`
- `api-keys.yaml`
- `harvester_automation.py`
- `advanced_processor.py`
- `unique_emails.txt`
- `unique_subdomains.txt`
- `visualize_results.py`
- `osint_legal_checklist.txt`
- `robots.txt`
- `rate_limited_harvest.py`

---
*Portfolio note: original material ke incomplete templates, version-sensitive commands aur unsafe operational steps ko review karke yeh teaching-oriented version banaya gaya hai. Jahan zaroori tha, defensive/local-only implementation use ki gayi hai.*