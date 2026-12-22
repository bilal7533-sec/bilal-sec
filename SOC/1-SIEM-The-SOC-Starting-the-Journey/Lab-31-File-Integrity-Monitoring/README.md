# Lab 31 — File Integrity Monitoring (FIM) with Wazuh and auditd

## 1. Problem and SOC scenario

An attacker or unapproved administrator may modify a sensitive file, binary, or configuration. File Integrity Monitoring (FIM) records additions, changes, or deletions so a SOC can identify unexpected modification and investigate the actor and process.

**Existing environment:** Wazuh already monitors `/etc` and `/var/www` in real time, plus selected system paths. The previous FIM lab also used auditd key `audit-wazuh-x` to watch `/usr/bin/curl`. The host runs RHEL 9.8 with SELinux Enforcing.

## 2. Concepts

- **Integrity:** confidence that a file has not changed unexpectedly.
- **Baseline:** known-good file metadata or hash.
- **FIM event:** a record of file addition, change, or deletion.
- **auditd:** Linux audit subsystem that records selected system actions.
- **Wazuh FIM:** endpoint monitoring and alerting for configured file paths.

Analogy: FIM is a tamper-evident seal on a cabinet. It records that the seal changed; an analyst still has to determine who changed it and whether the change was authorized.

## 3. Architecture and data flow

~~~text
RHEL file or directory
          |
          +--------------------------+
          |                          |
          v                          v
   Wazuh syscheck                 auditd watch
          |                          |
          v                          v
   Wazuh manager               audit log record
          |                          |
          +------------+-------------+
                       |
                       v
               Elastic / Kibana
                       |
                       v
              FIM alert investigation
                       |
                       v
          Verify actor, process, and change
~~~

## 4. Review the existing configuration first

~~~bash
# Confirm Wazuh and auditd service state.
sudo systemctl is-active wazuh-agent 2>/dev/null || true
sudo systemctl is-active wazuh-manager 2>/dev/null || true
sudo systemctl is-active auditd

# Review configured audit watches.
sudo auditctl -l

# Confirm the previous lab's audit key.
sudo auditctl -l | grep -F 'audit-wazuh-x'
~~~

The Wazuh manager previously needed a longer systemd startup timeout (180 seconds) in this environment. Do not change service timeout settings again unless a fresh startup failure is observed.

## 5. Add a safe, isolated auditd test watch

Do not edit `/etc/passwd` or a production executable for this demonstration. Create a dedicated temporary file instead.

~~~bash
sudo install -d -m 0750 /var/tmp/soc-lab31
echo 'baseline version 1' | sudo tee /var/tmp/soc-lab31/test-config.txt

# Watch writes and attribute changes on this test file.
sudo auditctl -w /var/tmp/soc-lab31/test-config.txt -p wa -k soc_lab31_fim

# Generate one controlled modification.
echo 'controlled change for Lab 31' | sudo tee -a /var/tmp/soc-lab31/test-config.txt

# Retrieve events for the test key.
sudo ausearch -k soc_lab31_fim -ts recent -i
~~~

Expected audit records include the watched path, operation, timestamp, and process/user metadata where available. Exact audit record types vary by kernel and audit rules.

Remove only the temporary watch after collecting evidence:

~~~bash
sudo auditctl -W /var/tmp/soc-lab31/test-config.txt -p wa -k soc_lab31_fim
sudo auditctl -l | grep -F soc_lab31_fim || echo 'Temporary watch removed'
~~~

## 6. Verify through Wazuh and Elastic

The earlier FIM integration used Wazuh rule IDs 550, 553, and 554, with an Elastic query:

~~~text
log_source:"wazuh" and rule.id:("550" or "553" or "554")
~~~

Use the same query only if those fields and rule IDs exist in the current data view. Inspect the raw record for the file path, rule description, agent/host, and timestamp. If the temporary file is not in Wazuh's configured syscheck scope, the auditd record can still verify the watch; do not assume Wazuh will alert on a path it does not monitor.

## 7. Results

**Previously observed:** Wazuh FIM was configured for `/etc` and `/var/www` in real time and selected system paths. The auditd watch key `audit-wazuh-x` existed for `/usr/bin/curl`. Wazuh FIM events were visible in Elastic using rule IDs 550, 553, and 554.

**Expected Lab 31 result:** the isolated `soc_lab31_fim` watch records the controlled change; Wazuh generates an additional alert only if the test path is deliberately included in its scope.

## 8. Troubleshooting and safeguards

- **auditd inactive:** inspect `systemctl status auditd` and `journalctl -u auditd`; do not disable SELinux to troubleshoot.
- **No audit result:** check `auditctl -l`, key name, and time range.
- **No Wazuh alert:** verify syscheck scope and agent-to-manager connectivity.
- **Duplicate watches:** inspect `auditctl -l` before adding another rule.
- **Cleanup:** remove the temporary audit rule and optionally remove the test directory after evidence has been saved.

## 9. SOC relevance and knowledge check

FIM can expose suspicious persistence, unauthorized configuration changes, and tampering. File-change telemetry is not automatically malicious; package updates and approved administration can also change files.

1. What is the difference between auditd and Wazuh FIM?
2. Why was a temporary file used instead of modifying `/etc/passwd`?
3. Which evidence helps decide whether a file change was authorized?

## 10. Summary

This lab reuses the already-configured Wazuh and auditd stack. It avoids reinstalling OSSEC/auditd and avoids modifying sensitive system files.