# Lab 04 — Network Forensics with Zeek

**Learning method:** Zero-to-Understanding
**Track:** Incident Response & Adversary Emulation
**Source alignment:** Al Razzaq source material, Lab 4

## 1. Problem / SOC scenario
Network sensor par bohat saari connections generate ho rahi hain. SOC ko DNS, HTTP, connection aur notice logs se suspicious host/domain/activity reconstruct karni hai.

## 2. Core concept
Zeek network security monitor hai jo packets ko high-level protocol logs/events mein convert karta hai. Scripts event handlers ke zariye policy dete hain; Zeek notices analyst ko noteworthy behavior highlight karte hain.

### Simple analogy
Packet capture raw conversation ki recording hai; Zeek us recording ka structured transcript aur index banata hai.

## 3. Architecture / workflow
~~~text
Authorized interface/PCAP
   |
   v
Zeek protocol analyzers
   |
   v
conn/dns/http/ssl logs
   |
   v
custom policy scripts
   |
   v
timeline and report
~~~

## 4. Objectives from the supplied lab
- Install and configure Zeek (formerly Bro) on a Linux system
- Capture and analyze network traffic using Zeek
- Understand Zeek's log structure and data formats
- Write custom Zeek scripts to filter and detect malicious traffic patterns
- Analyze network connections, DNS queries, and HTTP traffic
- Create detection rules for common attack patterns
- Generate forensic reports from Zeek logs

## 5. Prerequisites from the supplied lab
- Basic understanding of networking concepts (TCP/IP, DNS, HTTP)
- Familiarity with Linux command line operations
- Knowledge of network security fundamentals
- Understanding of log analysis concepts
- Basic scripting knowledge (helpful but not required)

## 6. Source task map
Original task/subtask headings retained from the supplied material:
- CONCLUSION
- Troubleshooting Tips
- Conclusion

## 7. Scripts and code — input, purpose, output
Yeh table source ke named scripts/configurations ko explain karti hai. File ka naam dekh kar hi script run na karein; neeche diye gaye input, side effects aur output ko pehle review karein.
| Script / artefact | Input | Purpose | Output |
|---|---|---|---|
| `local.zeek` | Local site settings and interface policy. | Zeek ko local lab traffic analyze karne ke liye configure karta hai. | Zeek configuration and generated protocol logs. |
| `malicious_domains.zeek / port_scan_detector.zeek / suspicious_user_agents.zeek` | DNS, connection and HTTP events from monitored traffic. | Known lab indicators, scan-like connection patterns aur suspicious user-agent strings flag karte hain. | notice.log aur detection notices. |
| `comprehensive_detection.zeek` | Zeek event stream and local detection thresholds. | Multiple detection rules ko combined policy mein run karta hai. | notice.log and associated protocol logs. |
| `generate_test_traffic.sh` | Only lab-owned endpoints and pre-defined benign traffic. | Detection rules test karne ke liye predictable events generate karta hai. | Zeek conn/dns/http logs. |
| `forensic_analysis.py / timeline_analysis.sh / generate_final_report.sh` | Zeek logs (conn.log, dns.log, http.log, notice.log). | Top talkers, timeline, suspicious event summary aur final report banate hain. | Per-analysis TXT/CSV and final report. |

## 8. Key lab-safe code example
Neeche wala code is lab ke central workflow ka portfolio-safe, copy-ready example hai. Yeh destructive action ya unauthorized target access perform nahi karta.
~~~zeek
@load base/frameworks/notice

module Local;

export {
  redef enum Notice::Type += { Watched_Domain };
  const watched_domains: set[string] = { "example.test" } &redef;
}

event dns_request(c: connection, msg: dns_msg, query: string,
                  qtype: count, qclass: count)
  {
  if (query in watched_domains)
    NOTICE([$note=Watched_Domain,
            $msg=fmt("Lab watched DNS query: %s", query),
            $conn=c]);
  }
~~~

### Code walkthrough
- **Input:** Local site settings and interface policy.
- **Purpose:** Zeek ko local lab traffic analyze karne ke liye configure karta hai.
- **Output:** Zeek configuration and generated protocol logs.

## 9. Verification and output interpretation
Lab PCAP ya approved interface par Zeek run karein; `conn.log`, `dns.log`, `http.log` aur `notice.log` check karein. Script load errors ko `zeek -C -r sample.pcap local.zeek malicious_domains.zeek` jaise local PCAP run se isolate kar sakte hain; event signatures installed Zeek version ke mutabiq verify karein.

## 10. SOC / enterprise application
Zeek useful network telemetry provide karta hai aur SIEM mein ingestion ke baad multi-source timeline/correlation ke liye kaam aata hai.

## 11. Limitations and security considerations
Capture sirf authorized network/interface se karein. PCAPs mein usernames, URLs aur internal addresses ho sakte hain. Domain lists aur user-agent matches heuristic signals hain; allowlists, DNS context aur endpoint evidence se validate karein.

## 12. Knowledge check
1. Zeek log aur packet capture mein kya farq hai?
2. Notice event ko incident ke taur par classify karne se pehle kya validate karenge?
3. DNS log ko conn.log ke saath correlate karne ka faida kya hai?

## 13. Completion evidence
Apni lab run ke baad actual command output, timestamp, tool version, relevant screenshots/log excerpts, aur SHA-256 evidence (jahan applicable ho) attach karein. Expected output ko actual result claim na karein.

## 14. Source artefact inventory
- `local.zeek`
- `malicious_domains.zeek`
- `port_scan_detector.zeek`
- `suspicious_user_agents.zeek`
- `comprehensive_detection.zeek`
- `generate_test_traffic.sh`
- `forensic_analysis.py`
- `timeline_analysis.sh`
- `network_timeline.txt`
- `generate_final_report.sh`

---
*Portfolio note: original material ke incomplete templates, version-sensitive commands aur unsafe operational steps ko review karke yeh teaching-oriented version banaya gaya hai. Jahan zaroori tha, defensive/local-only implementation use ki gayi hai.*