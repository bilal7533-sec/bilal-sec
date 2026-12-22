# Lab 2 — Preparing the Lab Environment

## 1. Problem and SOC scenario

A SIEM lab is only useful when its host, network, storage and access paths are understood. An undocumented IP address or an undersized VM can look like a SIEM failure when the real problem is the lab environment.

## 2. Objectives

- Inspect the host's operating system and resources.
- Record IP addressing, routes, DNS and listening services.
- Confirm network reachability to the SIEM components.
- Establish safe lab boundaries and a repeatable baseline.

## 3. Core concepts

A virtual machine (VM) is an isolated computer implemented in software. CPU and RAM determine how much work it can handle; disk space determines how much operating system, index and log data it can retain.

NAT allows a VM to reach external networks through its hypervisor. Bridged networking places it on the same network as other physical devices. Host-only networking isolates traffic to the host and selected VMs.

## 4. Simple analogy

A lab VM is a rented office. CPU and RAM are its working capacity, disk is its filing cabinet, its IP address is its street address, and firewall rules are its doors.

## 5. Environment architecture

The current SOC practice environment centers on RHEL 9.8 host `siem-test`, observed at `192.168.40.128/24`, with Docker-hosted Elasticsearch, Logstash and Kibana. Confirm current values instead of assuming a DHCP address has not changed.

## 6. Practical implementation

### Task 1 — Record operating system and hardware

```bash
hostnamectl
cat /etc/os-release
lscpu
free -h
df -hT
```

### Task 2 — Record networking

```bash
ip -br address
ip route
cat /etc/resolv.conf
ss -lntup
```

Record the interface, IPv4 address/prefix, default gateway, DNS resolver and services listening on relevant ports.

### Task 3 — Check SIEM service exposure

```bash
docker compose ps
sudo firewall-cmd --list-all
```

Run `docker compose ps` from the Elastic deployment directory. The firewall command applies to RHEL systems using firewalld; do not assume UFW is installed.

### Task 4 — Test connectivity

```bash
ping -c 3 <DEFAULT-GATEWAY>
curl -I --connect-timeout 5 http://localhost:5601
curl -u elastic --connect-timeout 5 http://localhost:9200/
```

Replace the gateway placeholder with the value shown by `ip route`. Elasticsearch prompts for the password.

## 7. Expected result and interpretation

You should obtain a host baseline, a valid route, and a response from local SIEM services when they are running. A listening port proves a process has bound a socket; it does not prove authentication, ingestion or dashboard functionality.

## 8. Verification checklist

- Hostname and OS version recorded.
- CPU, RAM and disk capacity recorded.
- Interface, IP, gateway and DNS recorded.
- SIEM service state and listening ports checked.
- A snapshot or backup taken before major configuration changes.

## 9. Troubleshooting

- No default route: inspect the VM network adapter and DHCP/static configuration.
- DNS failure: test the configured resolver and gateway before changing DNS.
- Kibana unavailable: check container status and logs before opening firewall ports.
- Disk pressure: inspect `df -hT` and Elasticsearch data storage before adding more test data.

## 10. SOC and enterprise application

SOC engineers document data-source addresses, permitted collection paths, firewall dependencies and system capacity so that a monitoring failure can be distinguished from a security event.

## 11. Limitations and security considerations

Do not expose Elasticsearch or Kibana directly to the public internet. Use least-privilege firewall rules, authentication, protected credentials and backups. Resource values in a personal lab are not production sizing guidance.

## 12. Summary and knowledge check

1. What is the difference between NAT and bridged networking?
2. Which command shows the default route?
3. Why is a reachable TCP port not enough to prove that SIEM ingestion works?
