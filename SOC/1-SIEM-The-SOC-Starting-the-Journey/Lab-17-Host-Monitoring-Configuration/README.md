# Lab 17 — Host Monitoring Configuration

## 1. Problem and SOC scenario

An attacker or administrator can change sensitive files, execute unusual commands or alter system configuration without generating an obvious network alert. Host-based monitoring helps detect changes and suspicious activity on the endpoint itself.

## 2. Objectives

- Explain host-based intrusion detection.
- Configure Wazuh File Integrity Monitoring (FIM).
- Monitor sensitive directories and selected executables.
- Forward and investigate Wazuh alerts in Elastic/Kibana.

## 3. Core concepts

**HIDS** monitors activity from within a host. **FIM** records metadata and content changes for selected files. **Wazuh syscheck** performs file-integrity monitoring and produces alerts when monitored objects change. **auditd** records kernel-level audit events such as execution of a watched program.

## 4. Simple analogy

FIM is like a tamper-evident seal on a filing cabinet. It does not prevent every person from opening the cabinet, but it records when protected contents change.

## 5. Lab architecture

```text
RHEL 9.8 host (siem-test)
   |-- Wazuh syscheck / FIM
   |-- auditd watch rules
   |
/var/ossec/logs/alerts/alerts.json
   |
Filebeat (NDJSON)
   |
Logstash -> Elasticsearch -> Kibana
   |
SOC investigation
```

## 6. Practical implementation

### Task 1 — Back up the Wazuh configuration

```bash
sudo cp -a /var/ossec/etc/ossec.conf \
  "/root/ossec.conf.pre-lab17-$(date +%F-%H%M%S)"
```

### Task 2 — Configure monitored directories

The RHEL lab monitored important paths such as `/etc`, `/usr/bin`, `/usr/sbin`, `/bin`, `/sbin`, `/boot` and `/var/www`. Realtime monitoring was used for selected paths.

Example syscheck entries:

```xml
<syscheck>
  <disabled>no</disabled>
  <scan_on_start>yes</scan_on_start>
  <directories check_all="yes" realtime="yes">/etc</directories>
  <directories check_all="yes" realtime="yes">/var/www</directories>
  <directories check_all="yes">/usr/bin,/usr/sbin,/bin,/sbin,/boot</directories>
</syscheck>
```

Merge entries into the existing `<syscheck>` section; do not create duplicate top-level sections blindly. Large executable directories can be resource intensive, so scope monitoring carefully.

### Task 3 — Validate the manager state

```bash
sudo /var/ossec/bin/wazuh-control status
sudo systemctl status wazuh-manager --no-pager -l
sudo tail -n 80 /var/ossec/logs/ossec.log
```

The retained troubleshooting record showed that the manager's systemd start operation timed out while several Wazuh processes remained active. The systemd start timeout was increased from 45 seconds to 180 seconds during troubleshooting. A timed-out service state must be investigated; do not equate leftover processes with a healthy manager.

### Task 4 — Generate a safe FIM test

Use a dedicated lab file under the monitored web directory:

```bash
sudo mkdir -p /var/www
echo "SOC FIM test $(date -Is)" | sudo tee /var/www/soc-fim-test.txt
sudo sh -c 'echo "second change" >> /var/www/soc-fim-test.txt'
```

### Task 5 — Review Wazuh alerts

```bash
sudo tail -n 30 /var/ossec/logs/alerts/alerts.json
sudo stat /var/ossec/logs/alerts/alerts.json
```

The retained setup used `wazuh:wazuh` ownership and mode `640` for `alerts.json`. Confirm that Filebeat can read the file through its service permissions and SELinux policy.

### Task 6 — Investigate in Kibana

A lab search used:

```text
log_source:"wazuh" and rule.id:("550" or "553" or "554")
```

These Wazuh rule IDs correspond to file added/modified/deleted style FIM events in the tested workflow; inspect the event description and path before classifying the change.

## 7. Observed result and interpretation

The lab configured Wazuh FIM on RHEL, generated file changes and integrated Wazuh JSON alerts with Filebeat/Elastic. The exercise also exposed a Wazuh manager start-timeout issue that required service-level troubleshooting.

## 8. Verification

- Wazuh configuration accepted and manager processes are healthy.
- Test file is within an enabled monitored path.
- Wazuh alert contains the file path and event description.
- Alert JSON reaches Elasticsearch.
- Kibana search returns the expected FIM records.

## 9. Troubleshooting

- No alert: check syscheck path, scan timing, exclusions and manager logs.
- Manager timeout: inspect Wazuh process status and systemd timeout settings.
- Filebeat permission error: inspect ACL/owner/mode and SELinux audit logs.
- Kibana has data but no matching rule: verify `log_source` and `rule.id` mappings.

## 10. SOC application

FIM supports detection of unauthorized configuration changes, web-root tampering, executable replacement and changes to security-sensitive files.

## 11. Limitations and security considerations

FIM is not an antivirus engine. Changes can be legitimate patching or package updates. Tune exclusions carefully, protect the alert store and correlate file changes with package management, user sessions and process activity.

## 12. Knowledge check

1. What does FIM monitor?
2. Why should `/etc` and `/usr/bin` be treated differently from a temporary test directory?
3. Why is a systemd timeout not proof that all Wazuh processes are stopped?
