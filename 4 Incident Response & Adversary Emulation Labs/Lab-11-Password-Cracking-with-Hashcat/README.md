# Lab 11 — Password Hash Auditing with Hashcat

**Method:** Zero-to-Understanding | **Source:** Al Razzaq, Lab 11

## 1. Problem / SOC scenario

Security team ko apni password-storage policy ka audit karna hai. Synthetic sample hashes se samjha jata hai ke weak password choices aur fast hash algorithms attacker ke offline guessing risk ko kaise barhate hain.

## 2. Core concept

Hash function input ko fixed-length digest mein transform karta hai. Hashcat candidate passwords ko **authorized offline test hashes** ke against verify karta hai. Password storage ke liye salted, slow password-hashing algorithms such as Argon2id, bcrypt or scrypt use kiye jate hain.

**Analogy:** Hash ek one-way fingerprint hai; auditor candidate phrase ka fingerprint banata hai aur stored fingerprint ke saath compare karta hai.

## 3. Workflow

~~~text
Synthetic lab password
       ↓
Test hash generation
       ↓
Small toy wordlist
       ↓
Hashcat offline verification
       ↓
Recovered test value / benchmark
       ↓
Password-storage recommendations
~~~

## 4. Objectives and source task map

- Hashing aur password verification ka concept samajhna.
- Hashcat install/version/device verify karna.
- Sirf generated test hashes aur toy wordlist use karna.
- Wordlist/rules aur performance ka effect samajhna.
- Password storage recommendations document karna.

**Source task map:** Hashcat Setup; Hash Preparation; Dictionary/Rule/Brute-Force/Combination Approaches; GPU Performance; Analysis and Reporting.

## 5. Script input → purpose → output

| Script | Input | Purpose | Output |
|---|---|---|---|
| `custom_wordlist.txt` | Self-created dummy terms | Lab-only candidate set define | Plain-text toy wordlist |
| `custom.rule` | Lab-created word transformations | Candidate transformation rules demonstrate | Rule file |
| `performance_test.sh`, `benchmark.sh` | Synthetic hash and Hashcat device/mode | Controlled test throughput compare | Benchmark/timing report |
| `optimized_crack.sh` | Synthetic hash file, toy wordlist and hash mode | Offline verification of self-generated sample | Hashcat status and sample result |
| `analysis_report.sh`, `metrics.sh`, `validate_lab.sh` | Test output and timing results | Success-rate and lab checks | Metrics/validation report |

## 6. Key code — generate and verify one synthetic hash

~~~bash
#!/usr/bin/env bash
set -euo pipefail
mkdir -p hashcat-demo
cd hashcat-demo

# This password and hash are created solely for this exercise.
printf 'lab-only-pass\n' > sample-password.txt
md5sum sample-password.txt | awk '{print $1}' > sample-md5.txt
printf 'not-it\nlab-only-pass\nexample\n' > sample-wordlist.txt

# Hashcat mode 0 is MD5; MD5 is used here only as a teaching example.
hashcat -m 0 -a 0 sample-md5.txt sample-wordlist.txt \
  --potfile-path ./lab.pot
hashcat -m 0 sample-md5.txt --show --potfile-path ./lab.pot
~~~

**Input:** Generated hash file + tiny self-created wordlist.  
**Purpose:** Offline candidate matching demonstrate karna.  
**Output:** Hashcat status and, when matched, the synthetic sample password.

## 7. Verification

- `hashcat --version` and `hashcat -I` se version/device check karein.
- `hashcat -m 0 sample-md5.txt --show --potfile-path ./lab.pot` se test result verify karein.
- GPU/OpenCL support host par depend karta hai; CPU-only test bhi acceptable hai.
- Benchmark throughput ko production risk ka direct measure na samjhein.

## 8. Limitations / safety

Sirf self-generated sample hashes aur toy wordlists use karein. Leaked hashes, enterprise credential dumps ya kisi doosre user ke credentials par cracking na karein. MD5 demo password-storage recommendation nahi. Production systems mein Argon2id/bcrypt/scrypt with unique salts, secure parameters and rate-limited login flows use karein.

## 9. SOC / enterprise application

Credential exposure risk reviews, password policy improvements aur password reset scope planning mein password-storage concepts useful hain. SOC analyst ko password material collect/share nahi karna chahiye.

## 10. Knowledge check

1. Hashing aur encryption mein kya difference hai?
2. Salt aur slow password hashing kyun zaroori hain?
3. GPU benchmark recovered password ka proof kyun nahi hota?

## 11. Troubleshooting

- Hash mode error: test hash format aur selected mode check karein.
- No device detected: Hashcat device backend/driver availability verify karein.
- No match: wordlist contents and newline/encoding check karein.
