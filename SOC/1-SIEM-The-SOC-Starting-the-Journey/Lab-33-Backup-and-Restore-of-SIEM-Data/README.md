# Lab 33 — Backup and Restore of SIEM Data

## 1. Problem and SOC scenario

A SIEM stores investigation evidence, security events, data views, dashboards, and detection rules. A host failure, accidental deletion, or configuration mistake can remove important SOC capability. Backup is useful only when restoration has been tested.

**Environment fit:** Docker-based Elasticsearch/Kibana 9.5.7 in `/opt/enterprise-security-lab/docker-elk`. Confirm actual mounted paths before configuring snapshots; do not assume a host folder is visible inside the Elasticsearch container.

## 2. Concepts

- **Snapshot:** a supported Elasticsearch backup of selected indices or data streams.
- **Snapshot repository:** storage location registered with Elasticsearch.
- **Saved Objects export:** a separate export for Kibana objects such as dashboards, visualizations, and data views.
- **Restore test:** restore into an isolated name or test environment and verify document counts.

Analogy: a snapshot is a sealed copy of the filing cabinet; a saved-objects export is a copy of the filing system's labels and dashboards. Both matter, but they are not the same backup.

## 3. Architecture and data flow

~~~text
Elasticsearch indices / data streams
                 |
                 v
        Snapshot repository
                 |
                 v
     Host-mounted backup storage
                 |
                 v
        Snapshot verification

Kibana dashboards / data views / rules
                 |
                 v
          Saved Objects export
                 |
                 v
       Restricted backup directory

Snapshot + configuration export
                 |
                 v
        Isolated restore test
                 |
                 v
        Count / search validation
~~~

## 4. Back up Kibana configuration objects

In Kibana, open **Stack Management → Saved Objects**, select the required dashboards, visualizations, and data views, and export them. Export Elastic Security detection rules separately from the Security rules interface if the deployed version provides a dedicated export action.

Store the files in a restricted directory and record:
- export date/time (UTC);
- Kibana version;
- selected object names;
- operator;
- SHA-256 hashes.

~~~bash
sudo install -d -m 0700 /opt/enterprise-security-lab/backup/kibana
sudo find /opt/enterprise-security-lab/backup/kibana -maxdepth 1 -type f -ls
~~~

Copy the downloaded export files into this directory using your normal approved transfer method.

## 5. Preflight Elasticsearch snapshot storage

An `fs` snapshot repository requires a storage path mounted inside the Elasticsearch container and listed in the static Elasticsearch `path.repo` setting. A host directory that is not mounted into the container cannot be used.

~~~bash
cd /opt/enterprise-security-lab/docker-elk

# Identify the Elasticsearch container and its actual host/container mounts.
ES_CONTAINER=$(docker compose ps -q elasticsearch)
docker inspect "$ES_CONTAINER" \
  --format '{{range .Mounts}}{{println .Source "=>" .Destination}}{{end}}'

# Check whether path.repo is already configured in the running container.
docker compose exec elasticsearch \
  sh -c "grep -n -A3 -B2 'path.repo' /usr/share/elasticsearch/config/elasticsearch.yml || true"
~~~

**Stop here if the backup path is not mounted or `path.repo` is absent.** First make a copy of the Compose/config files, identify the actual configuration bind mount, add a dedicated host backup directory as a container mount, and add that container path to `path.repo`. Apply the change with a planned Elasticsearch container restart/recreation and verify cluster health afterward. Follow the official Elastic snapshot guide for the exact mounted-path requirements.

Do not run `docker compose down -v`; it can delete named data volumes.

## 6. Register and verify a filesystem repository

Only after the path is mounted and allowed by `path.repo`, register the repository. The path below is an example container path; replace it with the actual path verified in the preflight.

~~~bash
curl -u elastic -X PUT \
  'http://localhost:9200/_snapshot/soc-lab-repo?pretty' \
  -H 'Content-Type: application/json' \
  -d '{
    "type": "fs",
    "settings": {
      "location": "/usr/share/elasticsearch/backups",
      "compress": true
    }
  }'

curl -u elastic -X POST \
  'http://localhost:9200/_snapshot/soc-lab-repo/_verify?pretty'
~~~

Create a named snapshot for the known lab datasets:

~~~bash
curl -u elastic -X PUT \
  'http://localhost:9200/_snapshot/soc-lab-repo/soc-lab-20261222?wait_for_completion=true&pretty' \
  -H 'Content-Type: application/json' \
  -d '{
    "indices": "auth-lab1,threat-intel-feodo-lab,threat-intel-lab-events",
    "ignore_unavailable": true,
    "include_global_state": false
  }'
~~~

The list contains lab indices documented in this repository. Confirm they exist before snapshot creation. If additional Wazuh/Snort data streams are needed, identify their exact names from `_cat/indices` and add them intentionally.

## 7. Restore without overwriting the source

Use a test restore with renamed indices:

~~~bash
curl -u elastic -X POST \
  'http://localhost:9200/_snapshot/soc-lab-repo/soc-lab-20261222/_restore?wait_for_completion=true&pretty' \
  -H 'Content-Type: application/json' \
  -d '{
    "indices": "auth-lab1,threat-intel-feodo-lab,threat-intel-lab-events",
    "include_global_state": false,
    "rename_pattern": "(.+)",
    "rename_replacement": "restored_$1"
  }'
~~~

Verify the restored names and counts:

~~~bash
curl -u elastic 'http://localhost:9200/_cat/indices/restored-*?v'
curl -u elastic 'http://localhost:9200/restored-auth-lab1/_count?pretty'
~~~

Delete test-restored indices only after validation and only by exact index name. Never use a wildcard delete against production or shared data.

## 8. Results

**Previously observed:** the Elastic deployment is Docker-based and the relevant lab indices include `auth-lab1`, `threat-intel-feodo-lab`, and `threat-intel-lab-events`.

**Expected Lab 33 result:** a registered snapshot repository, a completed snapshot, a separate Kibana configuration export, and successful restoration under `restored_*` names with counts matching the source at backup time.

**Evidence boundary:** no snapshot repository, backup file, or restore test is recorded as completed yet. Do not report a successful restore until the API and count checks pass.

## 9. Troubleshooting and safeguards

- **Repository verification fails:** re-check container mount, permissions, path spelling, and static `path.repo`.
- **Repository path rejected:** the location is not under an allowed `path.repo` entry.
- **Restore conflicts:** use renamed indices and verify no `restored_*` index already exists.
- **Disk full:** check `df -h` on the host before snapshot creation.
- **Version mismatch:** restore into a compatible Elastic version and follow the supported upgrade/restore path.
- **Secrets:** never commit credentials, keystores, or private snapshot data to GitHub.

Official references:
- [Elastic filesystem snapshot repository requirements](https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/fs-repository-settings)
- [Elastic shared filesystem repository setup](https://www.elastic.co/docs/deploy-manage/tools/snapshot-and-restore/shared-file-system-repository)

## 10. SOC relevance and knowledge check

A backup is not proven until it is restorable. A SOC should protect the snapshots, configuration exports, credentials, and recovery procedure separately.

1. Why are Kibana Saved Objects and Elasticsearch snapshots different?
2. Why must `path.repo` and the Docker mount both be configured?
3. Why is a renamed restore safer than restoring over the source index?

## 11. Summary

This lab documents a safe backup path for the existing Docker deployment. Snapshot creation is intentionally gated on verifying the actual host/container mount and `path.repo`; this avoids commands that would fail or risk the existing Elasticsearch data volume.