# Lab 15 — Web Shell Persistence and Detection

**Method:** Zero-to-Understanding | **Source:** Al Razzaq, Lab 15

## 1. Problem / SOC scenario

A web server ke document root mein unexpected server-side script ya recent file changes detect hoti hain. Analyst ko file integrity, ownership, web access logs aur service context inspect karna hai.

## 2. Core concept and analogy

Web shell unauthorized server-side script hoti hai jo web request ke through command execution enable kar sakti hai. Defensive workflow ka focus detection, evidence preservation, approved quarantine aur service recovery hai.

**Analogy:** Building ke maintenance entrance par unauthorized control panel ka pata lagana—defender ko panel deploy karne ki zarurat nahi; usay identify aur remove karna hai.

## 3. Workflow

~~~text
Web-root baseline
      ↓
File / permission / hash review
      ↓
Access and error log correlation
      ↓
Evidence preservation
      ↓
Analyst verification and quarantine
      ↓
Service validation and monitoring
~~~

## 4. Objectives and source task map

- Isolated Apache/PHP lab environment samajhna.
- Web shell indicators and persistence risk identify karna.
- File-based and log-based detection scripts implement karna.
- Evidence preserve karke approved quarantine/remediation practice karna.
- Verification and monitoring report create karna.

**Source tasks:** Setting Up the Test Environment; Creating Web Shell Examples; Testing and Generating Activity; Creating Detection Scripts; Removal and Remediation; Monitoring Dashboard.

## 5. Script input → purpose → output

| Script / artefact | Input | Purpose | Output |
|---|---|---|---|
| File-based detection script | Web root path e.g. `/var/www/html` | Recent script files, risky function references and unusual permissions identify | Candidate list with hash/timestamps |
| Log analysis script | Apache/Nginx access and error logs | Unusual POST paths, request bursts and suspicious parameters review | `web_access_analysis.txt` |
| Real-time monitoring template | Approved web root and file events | New/changed server-side files par alert | Monitoring log |
| Removal/remediation workflow | Manually verified file list and evidence directory | Approved quarantine and incident documentation | Quarantine evidence and action log |
| Verification/dashboard script | Service status, web-root baseline, detection log | Post-remediation checks summarize | Service/security report |

## 6. Key code — candidate file detection only

~~~bash
#!/usr/bin/env bash
set -euo pipefail
WEBROOT="${1:-/var/www/html}"
OUT="${2:-webroot-review.txt}"

if [[ ! -d "$WEBROOT" ]]; then
  echo "Missing web root: $WEBROOT" >&2
  exit 2
fi

find "$WEBROOT" -type f \( -name '*.php' -o -name '*.phtml' -o -name '*.phar' \) -print0 |
while IFS= read -r -d '' file; do
  if grep -Eiq 'eval[[:space:]]*\(|base64_decode[[:space:]]*\(|shell_exec[[:space:]]*\(|system[[:space:]]*\(' "$file"; then
    printf '%s\t' "$file"
    sha256sum "$file"
  fi
done > "$OUT"

echo "Review candidates saved to $OUT (manual validation required)."
~~~

**Input:** Optional web-root path; default `/var/www/html`.  
**Purpose:** Risky function patterns wali PHP-like files ko review candidates ke taur par flag karna.  
**Output:** Candidate filepath and SHA-256; files are not modified.

## 7. Verification

- Dedicated test directory mein benign PHP files create karke scanner output compare karein.
- File owner, permissions, modified time, hash and deployment/package history inspect karein.
- Access-log request path/IP/time ko file timestamps se correlate karein.
- Quarantine ke baad web service health and application behavior verify karein.

## 8. SOC / enterprise application

Web-shell investigation mein file hash, web-server process, request path, source IP, account, deployment timeline aur outbound connections correlate hote hain. Unexpected file event ko change record se compare karein.

## 9. Limitations and safety

Source material mein web-shell examples, including command-execution/stealth/deployment variants, thay. Public version mein deployable shell code aur command execution payloads include nahi hain. Detection regex legitimate code ko bhi flag kar sakti hai; manually validate karein. Evidence preserve kiye baghair file delete na karein.

## 10. Knowledge check

1. Web shell aur legitimate admin endpoint mein kaise farq karein?
2. Hash quarantine se pehle kyun save karna hai?
3. Risky function match true positive ka proof kyun nahi?

## 11. Troubleshooting

- No candidates: web root scope, file extension and case sensitivity check karein.
- Permission denied: appropriate read access verify; production permissions change na karein.
- False positives: code owner, package manifest and deployment history verify karein.
