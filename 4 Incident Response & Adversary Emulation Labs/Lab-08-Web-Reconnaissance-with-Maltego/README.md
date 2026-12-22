# Lab 08 — Web Reconnaissance with Maltego

**Learning method:** Zero-to-Understanding
**Track:** Incident Response & Adversary Emulation
**Source alignment:** Al Razzaq source material, Lab 8

## 1. Problem / SOC scenario
Analyst domain, subdomain, email aur infrastructure entities ke darmiyan relationships visual form mein map karna chahta hai.

## 2. Core concept
Maltego entity-transform model par graph analysis provide karta hai. Seed entity se transforms related public entities add karte hain; graph relationship hypotheses dikhata hai, verified ownership nahi.

### Simple analogy
Mind map jahan har node ek entity aur har edge ek observed relationship hai.

## 3. Architecture / workflow
~~~text
Seed domain/email/IP
   |
   v
transforms and OSINT sources
   |
   v
entity graph
   |
   v
deduplication and validation
   |
   v
exported graph/report
~~~

## 4. Objectives from the supplied lab
- Install and configure Maltego Community Edition on Linux
- Integrate Maltego with other open-source OSINT tools
- Perform comprehensive web reconnaissance using Maltego transforms
- Create visual maps of interconnected domains and email addresses
- Analyze relationships between digital entities and infrastructure
- Export and document reconnaissance findings for incident response

## 5. Prerequisites from the supplied lab
- Basic understanding of networking concepts (domains, IP addresses, DNS)
- Familiarity with Linux command line operations
- Knowledge of OSINT (Open Source Intelligence) fundamentals
- Understanding of cybersecurity reconnaissance concepts
- Basic knowledge of email systems and web infrastructure

## 6. Source task map
Original task/subtask headings retained from the supplied material:
- Troubleshooting Common Issues
- Conclusion

## 7. Scripts and code — input, purpose, output
Yeh table source ke named scripts/configurations ko explain karti hai. File ka naam dekh kar hi script run na karein; neeche diye gaye input, side effects aur output ko pehle review karein.
| Script / artefact | Input | Purpose | Output |
|---|---|---|---|
| `recon_automation.py` | Authorized domain and selected OSINT tool output. | Supporting recon commands coordinate aur artifacts collect karta hai. | Subdomain/DNS files and graph-import data. |
| `email_analysis.py` | Collected email list and source references. | Address patterns, domains and duplicates summarize karta hai. | Email analysis report. |
| `network_analysis.py` | IP/subdomain inventory and optional ASN/WHOIS data. | Infrastructure relationships group karta hai. | Network relationship report. |
| `custom_subdomain_transform.py` | Maltego domain entity and transform input. | Subdomain result entities produce karta hai. | Maltego graph nodes/edges. |
| `maltego_report_generator.py / verify_integration.py / performance_test.py` | Exported graph/results and tool availability. | Reports, integration checks and response-time measurements generate karta hai. | HTML/CSV report and verification output. |

## 8. Key lab-safe code example
Neeche wala code is lab ke central workflow ka portfolio-safe, copy-ready example hai. Yeh destructive action ya unauthorized target access perform nahi karta.
~~~python
#!/usr/bin/env python3
import csv, sys
from collections import Counter

if len(sys.argv) != 2:
    raise SystemExit(f"Usage: {sys.argv[0]} <maltego-export.csv>")
counts = Counter()
with open(sys.argv[1], newline="", encoding="utf-8") as handle:
    for row in csv.DictReader(handle):
        counts[row.get("Entity Type", "Unknown")] += 1
print("Entity counts from exported graph:")
for entity_type, count in sorted(counts.items()):
    print(f"{entity_type}: {count}")
~~~

### Code walkthrough
- **Input:** Authorized domain and selected OSINT tool output.
- **Purpose:** Supporting recon commands coordinate aur artifacts collect karta hai.
- **Output:** Subdomain/DNS files and graph-import data.

## 9. Verification and output interpretation
Maltego export se graph CSV/Excel format confirm karein. `verify_integration.py` mein executable paths aur Python dependencies verify karein. Graph edge ke source aur transform name ko audit notes mein rakhein.

## 10. SOC / enterprise application
Threat-intelligence analysts infrastructure, campaign overlap aur external exposure investigate karne ke liye graph relationships use karte hain.

## 11. Limitations and security considerations
Third-party transforms API calls ya external queries bhej sakte hain. API keys protect karein aur target authorization confirm karein. Graph relationship ko fact/attribution declare na karein jab tak independent source corroborate na kare.

## 12. Knowledge check
1. Maltego entity aur transform kya hota hai?
2. Graph edge ko verified fact kyun nahi samajhna chahiye?
3. Multiple sources se corroboration kaise establish karenge?

## 13. Completion evidence
Apni lab run ke baad actual command output, timestamp, tool version, relevant screenshots/log excerpts, aur SHA-256 evidence (jahan applicable ho) attach karein. Expected output ko actual result claim na karein.

## 14. Source artefact inventory
- `requirements.txt`
- `harvester_results.txt`
- `sublist3r.py`
- `subdomains.txt`
- `maltego_subdomains.txt`
- `dns_recon_results.txt`
- `a_records.txt`
- `mx_records.txt`
- `ns_records.txt`
- `recon_automation.py`
- `recon_commands.txt`
- `email_analysis.py`
- `network_analysis.py`
- `custom_subdomain_transform.py`
- `maltego_report_generator.py`
- `verify_integration.py`
- `performance_test.py`

---
*Portfolio note: original material ke incomplete templates, version-sensitive commands aur unsafe operational steps ko review karke yeh teaching-oriented version banaya gaya hai. Jahan zaroori tha, defensive/local-only implementation use ki gayi hai.*