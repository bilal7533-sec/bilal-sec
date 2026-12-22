# Lab 10 — SMB Scanning with Enum4Linux

**Method:** Zero-to-Understanding | **Source:** Al Razzaq, Lab 10

## 1. Problem / SOC scenario

Windows/Samba file server par analyst ko exposed shares, workgroup/domain information aur accessible metadata inspect karna hai. Objective authorized SMB exposure review hai.

## 2. Core concept

SMB (Server Message Block) file/printer sharing aur remote service communication ke liye use hota hai. Enum4Linux Samba/Windows SMB services se enumeratable metadata collect karta hai. Anonymous aur authenticated results different ho sakte hain.

**Analogy:** Office cabinet inventory — kaun si cabinet maujood hai aur kis role ko access hai.

## 3. Architecture / workflow

~~~text
Authorized SMB test server
          ↓
Enum4Linux enumeration
          ↓
Raw command output
          ↓
Python result parser
          ↓
Share/user/group review
          ↓
Access-control recommendations
~~~

## 4. Objectives and source tasks

- SMB protocol aur Enum4Linux ka purpose samajhna.
- Local/authorized SMB service identify karna.
- Shares, users, groups aur system metadata enumerate karna.
- Python se raw results organize aur analyze karna.
- Findings aur recommended access controls document karna.

**Source task map:** SMB Enumeration with Enum4Linux; Setting Up a Local SMB Service for Testing; Automated SMB Enumeration; Analyze Enumeration Results; Security Considerations.

## 5. Script input → purpose → output

| Script / artefact | Input | Purpose | Output |
|---|---|---|---|
| `enum4linux` | Authorized SMB hostname/IP and selected options | SMB shares and server metadata request | Terminal output or saved text file |
| `smb_network_scanner.py` | Approved host or target-list file | Lab endpoints ka SMB exposure inventory | Per-host result files and summary |
| `analyze_smb_results.py` | Directory with raw Enum4Linux outputs | Share/user/group lines parse and group | Structured analysis report |
| `advanced_smb_analyzer.py` | Raw output or local SMB endpoint metadata | Findings classify and recommendations generate | Advanced assessment report |

## 6. Key code — safe raw-output summary parser

~~~python
#!/usr/bin/env python3
import re
import sys
from pathlib import Path

if len(sys.argv) != 2:
    raise SystemExit(f"Usage: {sys.argv[0]} <enum4linux-output.txt>")

text = Path(sys.argv[1]).read_text(encoding="utf-8", errors="replace")
share_lines = [
    line for line in text.splitlines()
    if re.search(r"share|sharename", line, re.IGNORECASE)
]
user_lines = [
    line for line in text.splitlines()
    if re.search(r"user|username", line, re.IGNORECASE)
]

print(f"Share-related lines: {len(share_lines)}")
print(f"User-related lines: {len(user_lines)}")
print("\nReview candidates in the raw file before classifying them.")
~~~

**Input:** Argument 1 = saved Enum4Linux text output.  
**Purpose:** Share/user-related lines ka quick inventory banana; ye parser heuristic hai, definitive parser nahi.  
**Output:** Terminal par line counts. Original raw evidence unchanged rehti hai.

## 7. Verification

- `enum4linux --help` se installed version aur supported switches verify karein.
- SMB service ko sirf dedicated lab VM/localhost par run karein.
- Raw output preserve karein aur parser ke findings original text se cross-check karein.
- Anonymous access, share permissions aur write access ko owner-approved test account ke through validate karein.

## 8. SOC / enterprise application

SMB enumeration incident response mein exposed shares, anonymous access aur unnecessary file-sharing services identify karne mein useful hai. Access review ko AD group membership aur share/NTFS ACLs ke saath correlate karein.

## 9. Limitations and safety

SMB results mein usernames, group names aur internal host metadata ho sakta hai. Public portfolio par real internal names/IPs publish na karein. Enumeration sirf authorized systems par karein.

## 10. Knowledge check

1. SMB ka main purpose kya hai?
2. Anonymous enumeration aur authenticated enumeration mein kya farq hai?
3. Share permissions aur file-system permissions dono kyun check karne chahiye?

## 11. Troubleshooting

- No SMB response: service state, TCP 445 reachability and firewall inspect.
- Access denied: anonymous enumeration disabled ho sakti hai; approved lab account use karein.
- Empty parser result: raw output version/format aur parser assumptions compare karein.
