# Lab 06 — Analyzing DNS Traffic

**Learning method:** Zero-to-Understanding
**Track:** Incident Response & Adversary Emulation
**Source alignment:** Al Razzaq source material, Lab 6

## 1. Problem / SOC scenario
DNS traffic mein unusual query frequency, very long subdomain labels ya unexpected domains detect karne hain. SOC PCAP se patterns identify karta hai.

## 2. Core concept
DNS name resolution ke liye client queries resolver ko bhejta hai. Tunneling ya DGA behavior mein long/high-entropy labels, rare domains ya unusual query cadence ho sakti hai; ye heuristics hain, verdict nahi.

### Simple analogy
Normal DNS queries chhote address lookups hain; DNS tunneling mein address book ke lookup channel ko extra data carry karne ke liye abuse kiya ja sakta hai.

## 3. Architecture / workflow
~~~text
tcpdump capture
   |
   v
PCAP
   |
   v
Scapy DNS parser
   |
   v
frequency/length/entropy checks
   |
   v
baseline comparison
   |
   v
report
~~~

## 4. Objectives from the supplied lab
- Capture and filter DNS traffic using tcpdump
- Analyze DNS query patterns for security anomalies
- Write Python scripts to parse DNS packet data
- Identify suspicious DNS behaviors indicating potential threats
- Detect DNS tunneling and DGA domains

## 5. Prerequisites from the supplied lab
- Basic understanding of DNS protocol and port 53
- Linux command-line proficiency
- Python programming fundamentals
- Familiarity with network packet analysis concepts

## 6. Source task map
Original task/subtask headings retained from the supplied material:
- Expected Outcomes
- Troubleshooting Tips
- Conclusion

## 7. Scripts and code — input, purpose, output
Yeh table source ke named scripts/configurations ko explain karti hai. File ka naam dekh kar hi script run na karein; neeche diye gaye input, side effects aur output ko pehle review karein.
| Script / artefact | Input | Purpose | Output |
|---|---|---|---|
| `dns_analyzer.py` | Input: DNS PCAP path (e.g. dns_capture.pcap). | DNS queries extract, qname counts aur top queried domains summarize karta hai. | Terminal summary or DNS analysis report. |
| `dns_tunneling_detector.py` | DNS PCAP path and tunable label/query thresholds. | Long labels, unusual query rates or high-entropy candidates flag karta hai. | Candidate-domain report; manual validation required. |
| `real-time DNS monitor` | Live interface DNS packets (port 53) and optional output path. | Queries observe aur timestamped event records produce karta hai. | Console or log file. |
| `baseline comparison/report scripts` | Normal-period DNS dataset and investigation-period dataset. | Volume, domain novelty and behavior differences compare karte hain. | Comparison table and comprehensive report. |

## 8. Key lab-safe code example
Neeche wala code is lab ke central workflow ka portfolio-safe, copy-ready example hai. Yeh destructive action ya unauthorized target access perform nahi karta.
~~~python
#!/usr/bin/env python3
import sys
from collections import Counter
from scapy.all import rdpcap, DNS, DNSQR

if len(sys.argv) != 2:
    raise SystemExit(f"Usage: {sys.argv[0]} <dns.pcap>")

counts = Counter()
for packet in rdpcap(sys.argv[1]):
    if packet.haslayer(DNS) and packet.haslayer(DNSQR):
        qname = packet[DNSQR].qname.decode(errors="replace").rstrip(".")
        counts[qname] += 1

print("Top DNS queries:")
for name, count in counts.most_common(20):
    print(f"{count:5d}  {name}")
~~~

### Code walkthrough
- **Input:** Input: DNS PCAP path (e.g. dns_capture.pcap).
- **Purpose:** DNS queries extract, qname counts aur top queried domains summarize karta hai.
- **Output:** Terminal summary or DNS analysis report.

## 9. Verification and output interpretation
`tcpdump -r dns_capture.pcap -nn 'port 53'` se raw capture inspect karein. `python3 dns_analyzer.py dns_capture.pcap` run karein aur DNS query count ko PCAP packet count se compare karein. Capture interface actual network interface ke mutabiq set ho.

## 10. SOC / enterprise application
DNS telemetry malware callbacks, DGA candidates aur data-exfiltration hypotheses investigate karne mein madad deti hai.

## 11. Limitations and security considerations
DNS-over-HTTPS/TLS traffic mein port-53 capture complete DNS visibility nahi deta. Long labels/entropy thresholds false positives create kar sakte hain; legitimate CDN, telemetry aur service-discovery traffic compare karein.

## 12. Knowledge check
1. PCAP file aur Zeek dns.log mein kya farq hai?
2. High entropy domain hamesha malicious kyun nahi hota?
3. Encrypted DNS visibility ko kaise affect karta hai?

## 13. Completion evidence
Apni lab run ke baad actual command output, timestamp, tool version, relevant screenshots/log excerpts, aur SHA-256 evidence (jahan applicable ho) attach karein. Expected output ko actual result claim na karein.

## 14. Source artefact inventory
- `dns_analyzer.py`
- `dns_monitor.py`
- `dns_tunneling_detector.py`
- `dns_baseline.py`
- `baseline.json`
- `dns_report.py`
- `report.json`

---
*Portfolio note: original material ke incomplete templates, version-sensitive commands aur unsafe operational steps ko review karke yeh teaching-oriented version banaya gaya hai. Jahan zaroori tha, defensive/local-only implementation use ki gayi hai.*