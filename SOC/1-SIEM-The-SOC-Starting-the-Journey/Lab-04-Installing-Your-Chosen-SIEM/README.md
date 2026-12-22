# Lab 4 — Installing Your Chosen SIEM

## 1. Problem and SOC scenario

After selecting a platform, the SOC engineer must deploy its components in a controlled way and prove that each service is healthy. A running container is only the first check; Elasticsearch, Logstash and Kibana must communicate correctly.

## 2. Objectives

- Understand the Elastic Stack components.
- Start and inspect the Docker-based Elastic deployment.
- Verify Elasticsearch, Logstash and Kibana independently.
- Identify common installation and connectivity failures.

## 3. Core concepts

**Elasticsearch** stores indexed documents and provides search APIs. **Logstash** receives and processes events before forwarding them. **Kibana** is the user interface for search, dashboards and security workflows. **Docker Compose** manages the related containers as one application.

## 4. Simple analogy

Elasticsearch is the records archive, Logstash is the mailroom that sorts and labels incoming documents, and Kibana is the office counter where analysts search and review records.

## 5. Deployment architecture

```text
Filebeat -> Logstash:5044 -> Elasticsearch:9200 <- Kibana:5601
```

The existing lab uses the `deviantony/docker-elk` deployment with Elastic Stack 9.5.7. The lab's local endpoint was configured over HTTP; this is not a recommendation for production transport.

## 6. Practical implementation

### Task 1 — Move to the deployment directory

```bash
cd /opt/enterprise-security-lab/docker-elk
ls -la
```

Confirm that the Compose file and environment configuration belong to this deployment before changing anything.

### Task 2 — Start the stack

```bash
docker compose up -d
docker compose ps
```

### Task 3 — Check service logs

```bash
docker compose logs --tail=80 elasticsearch
docker compose logs --tail=80 logstash
docker compose logs --tail=80 kibana
```

### Task 4 — Verify Elasticsearch

```bash
curl -u elastic http://localhost:9200/
curl -u elastic "http://localhost:9200/_cat/indices?v"
```

### Task 5 — Verify Logstash and Kibana

```bash
curl http://localhost:9600/
ss -lntp | grep -E ':(5044|5601|9200|9600)\b'
```

Then open `http://<SIEM-HOST>:5601` and sign in with the configured account.

## 7. Expected result and interpretation

The Compose services should show running/healthy states according to their health checks. Elasticsearch should return cluster information; Kibana should render its sign-in page; Logstash should report its API endpoint and configured pipeline.

The lab has used ports 5601, 9200, 9300, 5044 and 9600. Port availability alone does not prove that the pipeline can index a document.

## 8. Verification

- Elasticsearch API responds with authentication.
- Kibana loads and can connect to Elasticsearch.
- Logstash pipeline reports running.
- A test event can be ingested and searched.

## 9. Troubleshooting

- Elasticsearch not ready: inspect logs, memory and disk.
- Kibana encryption-key errors: configure persistent, strong Kibana encryption keys in the correct Kibana configuration; do not paste secrets into a public repository.
- Logstash connection errors: verify the Elasticsearch endpoint and service credentials.
- Container exits: inspect `docker compose logs <service>` before restarting repeatedly.

## 10. SOC application

A SOC analyst depends on ingestion reliability. An unhealthy Logstash pipeline can create visibility gaps even when Kibana itself is accessible.

## 11. Limitations and security considerations

Keep credentials out of Git, screenshots and terminal transcripts. Restrict service ports to trusted lab networks. Back up Elasticsearch data and deployment configuration before major changes. Do not copy the lab's HTTP-only local configuration into production.

## 12. Knowledge check

1. What is the responsibility of each Elastic Stack component?
2. How do you prove Elasticsearch is responding?
3. Why is a green container state not enough to prove successful ingestion?
