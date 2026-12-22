# 1 — SIEM: The SOC Starting the Journey

This learning track introduces Security Information and Event Management (SIEM) from the ground up. It uses the **Zero-to-Understanding Method**: understand the security problem, learn the concepts, follow the data flow, implement the lab, interpret the results, and validate the outcome.

## Learning approach

Every lab should explain:

- The real-world problem and SOC scenario.
- The core concepts and a simple analogy.
- The architecture and data flow.
- What each command or configuration does and why it is needed.
- Expected output and how to interpret it.
- Verification, troubleshooting, and security considerations.
- What was actually achieved versus what remains outside the lab scope.
- A short knowledge check to confirm understanding.

See the [Zero-to-Understanding Method](../README.md) for the full learning framework.

## Labs

| Lab | Title | Main skills |
|---|---|---|
| [Lab 23](Lab-23-Threat-Intelligence-Feeds/README.md) | Threat Intelligence Feeds — SIEM Integration & IOC Correlation | Feed ingestion, Elasticsearch mapping, IOC enrichment, Grok parsing, Kibana investigation, Elastic Security detection |

## Lab environment

The Lab 23 implementation documented here used:

- RHEL 9.8 as the lab host.
- Elastic Stack 9.5.7, including Elasticsearch, Logstash, and Kibana.
- Filebeat for log collection.
- Elasticsearch ingest pipelines and Enrich Processor for enrichment.
- Elastic Security for scheduled detection.

Environment details are recorded for reproducibility. They should not be interpreted as a production architecture recommendation.
