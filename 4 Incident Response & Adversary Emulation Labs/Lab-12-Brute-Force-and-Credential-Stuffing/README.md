# Lab 12 — Brute-Force and Credential-Stuffing Detection

**Method:** Zero-to-Understanding | **Source:** Al Razzaq, Lab 12

## 1. Problem / SOC scenario

SSH/web authentication logs mein repeated failures, multiple usernames aur distributed source IPs nazar aate hain. SOC ko credential attack patterns detect karne aur rate-limiting/lockout defenses verify karne hain.

## 2. Core concept

- **Brute force:** password candidates ko repeatedly try karna.
- **Credential stuffing:** pehle exposed credentials ko different services par reuse karna.
- **Password spraying:** few common candidates ko many accounts par try karna.

Defender failed logins, source/account distribution, failure-to-success sequence, MFA outcomes and lockout events analyze karta hai.

**Analogy:** Brute force ek lock par multiple keys try karna; credential stuffing mein pehle se exposed key copies ko multiple doors par try kiya jata hai.

## 3. Workflow

~~~text
Authentication logs / synthetic events
              ↓
Failure and success extraction
              ↓
Per-IP and per-account aggregation
              ↓
Threshold / time-window analysis
              ↓
Rate-limit and lockout review
              ↓
SOC incident summary
~~~

## 4. Objectives and source task map

- Brute-force/credential-stuffing concepts samajhna.
- Authentication test environment and logs configure karna.
- Failure patterns and thresholds analyze karna.
- Defensive scripts se log patterns group karna.
- Fail2Ban/rate-limiting controls verify karna.

**Source task map:** Hydra Setup and Target Configuration; Authentication Test Cases; Automation/Analysis Scripts; Rate Limiting and Fail2Ban Defense.

## 5. Script input → purpose → output

| Script / artefact | Input | Purpose | Output |
|---|---|---|---|
| Original Hydra test workflow | Original course described target/test-account parameters | Public portfolio mein credential-guessing execution replaced by offline log analysis | No authentication attempts are sent |
| `analyze_results.sh` | auth.log or synthetic event fixture | Failure counts and account/source aggregation | CSV/text report |
| `test_rate_limit.sh` | Local app metrics or synthetic test events | Rate-limit/lockout behavior verify | Pass/fail test summary |
| Defensive log analyzer | SSH/authentication log path | Failed authentication entries group | Source/account counts |
| Fail2Ban verification | Existing jail configuration and status | Active jails, counters and recent bans verify | Fail2Ban status evidence |

## 6. Key code — defensive authentication failure analyzer

~~~bash
#!/usr/bin/env bash
set -euo pipefail
LOG="${1:-/var/log/auth.log}"
OUT="${2:-auth-failure-report.txt}"

if [[ ! -r "$LOG" ]]; then
  echo "Cannot read log: $LOG" >&2
  exit 2
fi

grep -Ei 'Failed password|authentication failure|Invalid user' "$LOG" |
awk '{
  ip="unknown"; user="unknown";
  for (i=1; i<=NF; i++) {
    if ($i=="from" && i<NF) ip=$(i+1);
    if ($i=="for" && i<NF) user=$(i+1);
  }
  print ip "," user
}' | sort | uniq -c | sort -nr > "$OUT"

printf 'Defensive summary saved: %s\n' "$OUT"
~~~

**Input:** Argument 1 = readable authentication log; optional argument 2 = report path.  
**Purpose:** Failed-login messages ko source/account pairs ke hisaab se aggregate karna.  
**Output:** Count-sorted text report. Log-format differences parser results ko affect kar sakte hain.

## 7. Verification

- Synthetic fixture mein known IP/user failure entries add karke expected counts compare karein.
- Real host par `journalctl -u ssh -S today` or distro-specific auth log inspect karein.
- `fail2ban-client status` se active jails/counters check karein.
- Failure ke baad successful login, MFA result aur account owner context verify karein.

## 8. Limitations / safety

Public repository mein Hydra credential guessing ya credential-stuffing execution automation include nahi hai. Analyzer logs read karta hai; kisi account ko authenticate karne ki koshish nahi karta. Password spraying/guessing tests sirf approved localhost training app aur documented test accounts par, rate limit ke under karein.

## 9. SOC / enterprise application

SOC analyst failures ko source IP, username, MFA telemetry, geo/context, success event aur endpoint identity se correlate karta hai. False positives monitoring agents, users mistyping passwords, stale services aur NAT gateways se aa sakte hain.

## 10. Knowledge check

1. Credential stuffing aur brute force mein kya difference hai?
2. Successful login ke baad previous failures kyun investigate karte hain?
3. Account lockout ke operational side effects kya ho sakte hain?

## 11. Troubleshooting

- Empty report: correct auth log path, permissions and message format check karein.
- Source IP unknown: distro log format or PAM message parse rule inspect karein.
- Fail2Ban no jail: service status and jail configuration verify karein.
