# 4 — Incident Response & Adversary Emulation Labs

**Learning approach:** Zero-to-Understanding

## Purpose

Is track ka maqsad commands ya tools yaad karna nahi, balkay incident ko samajhna, relevant evidence collect karna, detections validate karna, controlled lab scenarios chalana aur investigation ko professional report mein convert karna hai.

Har lab ka flow:

1. Problem aur SOC scenario
2. Core concept + simple analogy
3. Architecture / workflow
4. Source objectives, prerequisites aur task map
5. Practical commands / scripts
6. Har script ka input, purpose aur expected output
7. Output interpretation aur independent verification
8. SOC / enterprise application
9. Limitations, safety aur troubleshooting
10. Knowledge check

## Lab index

| # | Lab | Focus |
|---:|---|---|
| 01 | [Incident Response Lifecycle](Lab-01-Incident-Response-Lifecycle/README.md) | SOC ko ek Linux server par unusual CPU usage, temporary directory mein unknown files aur suspicious authentication/network entries… |
| 02 | [Live System Analysis (Linux)](Lab-02-Live-System-Analysis-Linux/README.md) | Live Linux host par analyst ko current users, running processes, network sockets, file activity aur audit events ko ek evidence sn… |
| 03 | [Memory Forensics with Volatility](Lab-03-Memory-Forensics-with-Volatility/README.md) | Incident ke waqt host par suspicious process ya network session active hai. Disk logs se har detail nahi milti, is liye RAM image … |
| 04 | [Network Forensics with Zeek](Lab-04-Network-Forensics-with-Zeek/README.md) | Network sensor par bohat saari connections generate ho rahi hain. SOC ko DNS, HTTP, connection aur notice logs se suspicious host/… |
| 05 | [Incident Detection with Suricata](Lab-05-Incident-Detection-with-Suricata/README.md) | Network IDS ko suspicious traffic identify karna hai. Analyst Suricata signatures aur EVE JSON alerts inspect karke incident triag… |
| 06 | [Analyzing DNS Traffic](Lab-06-Analyzing-DNS-Traffic/README.md) | DNS traffic mein unusual query frequency, very long subdomain labels ya unexpected domains detect karne hain. SOC PCAP se patterns… |
| 07 | [OSINT with theHarvester](Lab-07-OSINT-with-theHarvester/README.md) | Incident response team ko apne organization ke approved domain ka public-facing footprint samajhna hai—public email references, su… |
| 08 | [Web Reconnaissance with Maltego](Lab-08-Web-Reconnaissance-with-Maltego/README.md) | Analyst domain, subdomain, email aur infrastructure entities ke darmiyan relationships visual form mein map karna chahta hai. |
| 09 | [Scanning & Enumeration with Nmap](Lab-09-Scanning-Enumeration-with-Nmap/README.md) | Incident ke dauran analyst ko authorized lab network par active hosts, open ports aur services identify karke asset exposure compa… |
| 10 | [SMB Scanning with Enum4Linux](Lab-10-SMB-Scanning-with-Enum4Linux/README.md) | Windows/Samba lab server par SMB shares, domain/workgroup metadata aur exposed user/group information ka authorized assessment kar… |
| 11 | [Password Cracking with Hashcat](Lab-11-Password-Cracking-with-Hashcat/README.md) | Security team apne generated test hashes se verify karna chahti hai ke weak passwords aur fast unsalted hashes kitne asani se gues… |
| 12 | [Brute-Force and Credential Stuffing](Lab-12-Brute-Force-and-Credential-Stuffing/README.md) | Authentication logs mein repeated failures, many usernames aur distributed source IPs nazar aate hain. Analyst ko credential attac… |
| 13 | [SQL Injection Testing and Defensive Remediation (sqlmap)](Lab-13-SQL-Injection-with-sqlmap/README.md) | Local intentionally vulnerable application mein query parameter validation aur parameterized-query controls assess karne hain; obj… |
| 14 | [XSS Testing and Output-Encoding Defenses (XSStrike)](Lab-14-XSS-Vulnerabilities-with-XSStrike/README.md) | Local test web page untrusted input ko response mein render karti hai. Analyst reflected/stored/DOM XSS risk aur output encoding v… |
| 15 | [Web Shell Persistence and Detection](Lab-15-Web-Shell-Persistence-and-Detection/README.md) | Web root mein unexpected PHP/script file ya web access log mein command-like request patterns detect karne hain. Analyst file inte… |
| 16 | [Privilege Escalation Risk and Windows Credential Protection (Mimikatz Context)](Lab-16-Privilege-Escalation-with-Mimikatz/README.md) | Windows host par credential exposure aur privilege escalation risk assess karna hai, aur defensive controls ki state collect karni… |
| 17 | [Lateral Movement and Pivoting](Lab-17-Lateral-Movement-and-Pivoting/README.md) | Analyst ko understand karna hai ke compromised workstation se internal services/identity relationships tak risk paths kaise ban sa… |
| 18 | [C2 Behavior, Evasion Signals and Detection (Sliver Context)](Lab-18-Evasion-with-Sliver-C2/README.md) | Defenders ko suspicious repeated outbound sessions, beacon-like timing aur unexpected persistence indicators identify karne hain. … |
| 19 | [Incident Recovery Playbooks with SOAR](Lab-19-Incident-Recovery-Playbooks-with-SOAR/README.md) | SOC mein repeatable malware/phishing alerts aate hain. Analyst manual repetitive steps ko playbook mein encode karna chahta hai ta… |
| 20 | [Final Incident Response Simulation](Lab-20-Final-Incident-Response-Simulation/README.md) | Final exercise mein endpoint, network aur SIEM signals ko combine kar ke controlled synthetic incident triage, containment, recove… |

## Lab execution rules

- Yeh repository learning aur authorized lab use ke liye hai. Apne isolated VM, localhost application ya organization-approved test range ka use karein.
- Public IPs, third-party domains, production accounts, real password hashes, personal data aur customer systems par testing sirf written authorization ke saath ho.
- Har report mein **Observed**, **Synthetic/Lab-generated**, aur **Inferred** evidence ko separate label karein.
- Evidence preserve karein: timestamp, original file, SHA-256 hash, hostname, tool version, collector and custody notes.
- SIEM/IDS alert ko compromise ka automatic proof na samjhein. Raw event, endpoint context, owner confirmation aur false-positive analysis zaroor karein.
- Tool versions, plugin names, log paths aur distro package names different environments mein vary kar sakte hain. Run se pehle `--help`, service status aur config-test command verify karein.

## Public portfolio safety note

Original course outline mein kuch adversary-emulation topics credentials, exploit automation, web-shell execution, remote movement, covert C2, evasion aur persistence se related the. Public portfolio version mein in topics ko **defensive analysis, localhost-only validation, inert markers, synthetic logs aur mock datasets** tak constrain kiya gaya hai. Deployable credential theft, web-shell, C2 implant, stealth/persistence ya unauthorized access code intentionally include nahi kiya gaya.

## Suggested lab sequence

Start Lab 1–3 se incident process aur evidence skills build karein; Labs 4–6 network telemetry; Labs 7–10 reconnaissance and asset visibility; Labs 11–18 credential/web/AD/C2 risk ko defensive lens se samjhein; Labs 19–20 orchestration aur end-to-end response exercise complete karein.

## Completion standard

Lab tab complete samjhein jab aap:

- command/script ka input explain kar saken;
- expected output aur actual observed output compare kar saken;
- error ka likely root cause identify kar saken;
- evidence aur findings ko reproduce kar saken;
- false positives aur implementation limitations explain kar saken;
- SOC ticket/report mein scope, impact, timeline, action aur next step document kar saken.

---
**Learning rule:** Pehle problem samjho, phir tool, uske baad command run karo.