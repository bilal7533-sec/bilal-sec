# Lab 17 — Lateral Movement and Pivoting: Defensive Analysis

**Method:** Zero-to-Understanding | **Source:** Al Razzaq, Lab 17

## 1. Problem / SOC scenario

SOC ko investigate karna hai ke ek compromised workstation se internal servers, admin shares ya privileged accounts tak possible access paths maujood hain ya nahi. Goal trust relationships aur unusual remote logons ko identify karna hai.

## 2. Core concept and analogy

**Lateral movement** ek host/account se doosre host/account tak access expand karna hai. **Pivoting** mein intermediate host/network path ko use karke doosre segment ya system tak reachability hasil ki jati hai. BloodHound Active Directory relationships aur potential attack paths visualize karta hai.

**Analogy:** Building ke ek room se doosre restricted room tak keys, doors aur permissions ka graph banana.

## 3. Workflow

~~~text
Authorized host / AD inventory
          ↓
Network and identity relationships
          ↓
BloodHound lab graph
          ↓
Potential privileged paths
          ↓
ACL/group membership validation
          ↓
Remediation recommendations
~~~

## 4. Objectives and source task map

- Network discovery and reconnaissance ka defensive purpose samajhna.
- AD relationships and privilege paths map karna.
- Synthetic BloodHound dataset ko inspect/visualize karna.
- Potential pivot points inventory se identify karna.
- Path validation and remediation report banana.

**Source tasks:** Network Discovery and Reconnaissance; PowerShell Lateral Movement Techniques; BloodHound Data Analysis; Custom Pivot Point Identification.

## 5. Script input → purpose → output

| Script / artefact | Input | Purpose | Output |
|---|---|---|---|
| Network reconnaissance script | Authorized lab subnet/inventory | Hosts and services inventory | Host inventory file |
| Original lateral-movement functions | Source described PowerShell remote execution patterns | Public version mock-event analysis se replace | No remote commands are sent |
| Synthetic AD dataset generator | Lab-only users, groups, computers and relationships | BloodHound graph learning ke liye dummy objects create | Synthetic JSON/CSV dataset |
| Attack-path analyzer | BloodHound-exported graph or lab relationship CSV | Privileged paths and nested groups review | Path-analysis report |
| Pivot-point scanner | Static topology CSV with reachability metadata | Candidate intermediate nodes identify | `pivot_candidates.csv` |
| Pivot execution plan | Approved graph findings and remediation owners | Defensive segmentation/permission review plan | Review checklist; no pivot execution |

## 6. Key code — static inventory review

~~~python
#!/usr/bin/env python3
import csv
import sys

if len(sys.argv) != 2:
    raise SystemExit(f"Usage: {sys.argv[0]} <lab-host-inventory.csv>")

with open(sys.argv[1], newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle))

print("Hosts flagged for access-path review:")
for row in rows:
    if row.get("admin_reachable", "").strip().lower() == "true":
        host = row.get("hostname", "unknown")
        network = row.get("management_network", "unspecified")
        print(f"{host}: review privileged path via {network}")

print("Inventory review only: no network connections were initiated.")
~~~

**Input:** CSV with columns `hostname`, `admin_reachable`, `management_network`.  
**Purpose:** Inventory metadata se candidate privileged access paths identify karna.  
**Output:** Flagged host/network rows on terminal; no network activity.

## 7. Verification

- BloodHound mein lab-generated dataset import karein; collection scope and timestamp note karein.
- CSV column names and values validate karein.
- Flagged AD relationship ko actual group membership, ACL and delegation setting se cross-check karein.
- Findings ko actual remote-logon telemetry (Windows Security logs, EDR) se corroborate karein.

## 8. SOC / enterprise application

SOC unusual remote logons, SMB/ADMIN$ access, WinRM/RDP activity, privileged group changes aur endpoint process telemetry correlate karta hai. BloodHound path potential risk dikhata hai, confirmed compromise nahi.

## 9. Limitations and safety

Original material mein remote execution/lateral movement functions describe kiye gaye hain. Public portfolio example static inventory/graph data analyze karta hai; remote movement, credential reuse ya pivot execution code include nahi. Directory collection sirf approved environment se karein aur exports mein sensitive identities redact karein.

## 10. Knowledge check

1. Lateral movement aur privilege escalation mein kya difference hai?
2. BloodHound graph path actual compromise kyun nahi hota?
3. Least privilege aur network segmentation attack paths ko kaise reduce karte hain?

## 11. Troubleshooting

- BloodHound graph empty: dataset format/version and import errors inspect karein.
- Unknown relationship: data freshness and collection scope verify karein.
- Inventory parser skips rows: CSV headers and boolean values normalize karein.
