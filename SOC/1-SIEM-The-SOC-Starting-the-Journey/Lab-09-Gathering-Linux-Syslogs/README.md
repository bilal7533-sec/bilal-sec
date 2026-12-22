# Lab 9 — Gathering Linux Syslogs

## 1. Problem and SOC scenario

Linux servers record authentication, service, kernel and application activity. A SOC analyst needs those records centrally so SSH failures, service changes and system warnings can be correlated with other security telemetry.

## 2. Objectives

- Understand Linux syslog and journald.
- Identify important RHEL and Ubuntu log locations.
- Generate a safe test message.
- Forward and verify logs in the SIEM.

## 3. Core concepts

**Syslog** is a common message format and transport convention. **rsyslog** receives and routes messages. **journald** stores systemd journal records. Filebeat can read log files and forward events to Logstash.

On RHEL, authentication events commonly appear in `/var/log/secure` and general system messages in `/var/log/messages`. On Ubuntu, authentication records commonly appear in `/var/log/auth.log`.

## 4. Simple analogy

The Linux host is a branch office. Journald and rsyslog are its local filing clerks. Filebeat copies selected records to the central SOC archive.

## 5. Architecture

```text
Linux service / sshd / auditd
            |
       journald / rsyslog
            |
      /var/log/* files
            |
          Filebeat
            |
      Logstash:5044
            |
      Elasticsearch
            |
          Kibana
```

## 6. Practical implementation

### Task 1 — Identify logs

```bash
sudo systemctl status rsyslog --no-pager
sudo journalctl -n 30 --no-pager
sudo tail -n 30 /var/log/secure
sudo tail -n 30 /var/log/messages
```

The final two paths are typical on RHEL. If using Ubuntu, inspect `/var/log/auth.log` and `/var/log/syslog` where present.

### Task 2 — Generate a test syslog message

```bash
logger -p user.info "SOC-LAB-09 syslog test from $(hostname)"
```

Find it locally:

```bash
sudo journalctl -t logger -n 10 --no-pager
sudo grep -F "SOC-LAB-09" /var/log/messages
```

The second command is applicable when rsyslog writes the message to that file.

### Task 3 — Forward through the existing shipper

In this lab, Filebeat already collects selected RHEL files and sends events to the local Docker-ELK Logstash Beats listener on TCP 5044. Verify the Filebeat configuration and output instead of adding a second, conflicting forwarding path.

```bash
sudo filebeat test config -e
sudo filebeat test output -e
sudo journalctl -u filebeat -n 50 --no-pager
```

### Task 4 — Search in Kibana

Search for the distinctive string `SOC-LAB-09` in the correct data view and time window. Expand the event and inspect its host, timestamp and message.

## 7. Expected result and interpretation

The message should first be visible locally and then appear in Elasticsearch/Kibana. These are two separate checks: local generation and remote ingestion.

## 8. Verification and troubleshooting

- If the message is absent locally, inspect journald/rsyslog configuration.
- If it is local but absent remotely, inspect Filebeat inputs and Logstash output.
- If the event is indexed but hard to find, check the data view and time field.
- Avoid enabling multiple shippers for the same file unless duplicate collection is intentional.

## 9. SOC application

Linux authentication and system logs support investigations into brute force, unexpected service changes, user creation, privilege use and system instability.

## 10. Limitations and security considerations

Logs can be rotated, dropped or modified if storage and permissions are weak. Forward important records to a protected collector and monitor ingestion delay. Never treat an example log line as proof of malicious activity.

## 11. Summary and knowledge check

1. What is the difference between journald and rsyslog?
2. Which file commonly contains RHEL SSH authentication records?
3. Why must local and remote visibility be verified separately?
