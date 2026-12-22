# Lab 28 — Simple Log Forensics on RHEL 9.8

## 1. Problem and SOC scenario

After an alert, an analyst must reconstruct what happened from original log records. Log forensics requires a scoped time window, careful filtering, preserved timestamps, and evidence that can be reproduced.

**Environment fit:** RHEL 9.8 uses `/var/log/secure` for traditional SSH/authentication messages when rsyslog is configured. The host also uses journald, auditd, Wazuh, and Elastic ingestion.

## 2. Concepts

- **Timeline:** an ordered sequence of events using a consistent timezone.
- **Evidence preservation:** saving relevant original records without changing the source.
- **Correlation:** comparing records from authentication, audit, Wazuh, and IDS sources.
- **Chain of custody:** recording who collected evidence, when, from which host, and how it was protected.

Analogy: log forensics is reconstructing an incident from CCTV timestamps, access records, and witness notes. One source alone may not tell the full story.

## 3. Architecture and data flow

~~~text
RHEL journald / secure / audit logs
               |
               v
        Time-window selection
               |
               v
      Read-only filtering (grep/awk)
               |
               v
     Extract timestamp / user / IP
               |
               v
       Correlate with Wazuh alerts
               |
               v
       Compare Elastic event timeline
               |
               v
        Evidence package + findings
~~~

## 4. Collect evidence safely

~~~bash
# Record collection metadata first.
date -u +'%Y-%m-%dT%H:%M:%SZ'
hostnamectl --static
timedatectl status

# Review recent SSH service events.
sudo journalctl -u sshd --since '2 hours ago' --utc --no-pager

# Inspect traditional RHEL authentication logs if present.
sudo test -f /var/log/secure && \
  sudo grep -Ei 'Failed password|Invalid user|Accepted password|session opened' /var/log/secure

# Review the pre-existing audit watch key from the host-monitoring lab.
sudo ausearch -k audit-wazuh-x -ts recent -i
~~~

Choose a specific start and end time based on the alert. Use `journalctl --since` and `--until` for reproducible boundaries. Do not change system time to reproduce an event.

For a working copy, preserve source ownership and timestamps where possible:

~~~bash
mkdir -p ~/soc-lab28-evidence
sudo journalctl -u sshd --since '2 hours ago' --utc --no-pager \
  > ~/soc-lab28-evidence/sshd-window.txt
sha256sum ~/soc-lab28-evidence/sshd-window.txt \
  > ~/soc-lab28-evidence/SHA256SUMS
~~~

The hash records the collected copy's integrity; it does not prove the original log was never modified.

## 5. Filter and extract

~~~bash
# Find suspicious authentication terms in the collected copy.
grep -Ei 'Failed password|Invalid user|authentication failure' \
  ~/soc-lab28-evidence/sshd-window.txt

# Count repeated messages by source IP where the standard sshd text exists.
grep 'Failed password' ~/soc-lab28-evidence/sshd-window.txt \
grep 'Failed password' ~/soc-lab28-evidence/sshd-window.txt | grep -Eo 'from ([0-9]{1,3}\.){3}[0-9]{1,3}' | sort | uniq -c | sort -nr
~~~

Then compare the same time range in Kibana Discover. Search for the user, source IP, host, and related Wazuh rule IDs. The earlier Wazuh FIM lab used rule IDs 550, 553, and 554 for file-change activity; those IDs are not authentication verdicts.

## 6. Results and interpretation

**Previously observed environment:** RHEL host `siem-test`, Wazuh FIM/audit monitoring, and Elastic Discover are available. The audit key `audit-wazuh-x` was used for a watch on `/usr/bin/curl`.

**Expected Lab 28 result:** a time-bounded evidence file, a SHA-256 hash, a list of suspicious authentication records, and a concise timeline. No new forensic case output is claimed as already collected.

A source IP appearing in a failed-login record is an indicator to investigate; it is not attribution of a human attacker.

## 7. Troubleshooting and controls

- **No `/var/log/secure`:** rely on `journalctl`; check rsyslog configuration before assuming the file should exist.
- **No output from `ausearch`:** verify auditd is running and the watch was active during the selected period.
- **Timezone mismatch:** use UTC consistently and record the host timezone.
- **Fields differ in Kibana:** inspect the raw document; do not assume every source uses identical ECS field names.
- **Evidence file is empty:** widen the time window only with a documented reason.

Do not edit, truncate, or rotate original evidence files as part of the investigation.

## 8. SOC relevance and knowledge check

Forensic discipline supports incident scoping, root-cause analysis, audit defensibility, and escalation.

1. Why should the analyst record time and timezone before filtering?
2. What does a SHA-256 hash prove—and what does it not prove?
3. Why is an authentication failure not enough to attribute an attack?

## 9. Summary

This lab replaces Ubuntu-specific `/var/log/auth.log` examples with the RHEL 9.8 `journalctl` and `/var/log/secure` workflow. It reuses the existing Wazuh audit key and Elastic view without altering source logs.