# Lab 37 — Onboarding a New Log Source with Filebeat 9.5.7

## 1. Problem and SOC scenario

A SIEM cannot detect activity it never receives. Onboarding a new log source means selecting the source, collecting records, parsing them, confirming delivery, and validating the fields in Kibana.

**Environment fit:** Filebeat 9.5.7 is already active on RHEL 9.8 `siem-test`. The existing output/pipeline must be preserved; this lab adds one isolated JSON test source rather than reinstalling Filebeat.

## 2. Concepts

- **Log source:** a file or service that produces event records.
- **Collector/agent:** reads and forwards records.
- **Parser:** converts structured or raw text into searchable fields.
- **Validation:** proves records arrived with useful fields and timestamps.

Analogy: onboarding a source is connecting a new sensor to the SOC control room and checking that its readings arrive with the correct labels.

## 3. Architecture and data flow

~~~text
Synthetic application JSON log
             |
             v
/var/log/soc-lab37/*.json
             |
             v
    Filebeat 9.5.7 filestream
             |
             v
 Existing Filebeat output
 (do not replace output settings)
             |
             v
Elasticsearch / current ingest path
             |
             v
 Kibana Discover: lab.name = soc-lab37
~~~

## 4. Create a JSON log file larger than the default scan threshold

Filebeat's filestream input uses file fingerprinting. By default, a file generally needs to exceed 1024 bytes before it is harvested. Generate enough safe sample data so the first test does not appear empty.

~~~bash
sudo install -d -m 0750 /var/log/soc-lab37

sudo python3 - <<'PY'
import json
from datetime import datetime, timezone
from pathlib import Path

path = Path("/var/log/soc-lab37/events.json")
now = datetime.now(timezone.utc).isoformat()
with path.open("w", encoding="utf-8") as f:
    for i in range(1, 13):
        event = {
            "@timestamp": now,
            "event": {
                "kind": "event",
                "category": ["authentication"],
                "action": "login_test",
                "outcome": "failure" if i <= 5 else "success"
            },
            "user": {"name": f"soc-test-{i:02d}"},
            "source": {"ip": "192.0.2.55"},
            "message": "Synthetic Lab 37 onboarding event " + ("x" * 140),
            "lab": {"name": "soc-lab37"}
        }
        f.write(json.dumps(event) + "\n")
PY

sudo wc -c /var/log/soc-lab37/events.json
sudo head -n 2 /var/log/soc-lab37/events.json
~~~

The source IP is a reserved documentation address and the identities are synthetic.

## 5. Add a filestream input without replacing existing settings

First back up the current configuration:

~~~bash
sudo cp -a /etc/filebeat/filebeat.yml \
  "/etc/filebeat/filebeat.yml.lab37.$(date +%Y%m%d%H%M%S).bak"

sudo grep -n '^filebeat.inputs:' /etc/filebeat/filebeat.yml
~~~

Edit the existing `filebeat.inputs` list with `sudo nano /etc/filebeat/filebeat.yml`. If the key already exists, append this item under that same list; do not create a second top-level `filebeat.inputs:` key.

~~~yaml
  - type: filestream
    id: soc-lab37-json
    enabled: true
    paths:
      - /var/log/soc-lab37/*.json
    parsers:
      - ndjson:
          target: ""
          add_error_key: true
    fields:
      lab:
        name: soc-lab37
    fields_under_root: true
    tags: ["soc-lab37"]
~~~

Do not change the existing `output.elasticsearch`, `output.logstash`, credentials, SSL settings, or data-stream settings.

Validate before restarting:

~~~bash
sudo filebeat test config -c /etc/filebeat/filebeat.yml -e
sudo filebeat test output -c /etc/filebeat/filebeat.yml -e
~~~

Only if both tests succeed, restart Filebeat:

~~~bash
sudo systemctl restart filebeat
sudo systemctl is-active filebeat
sudo journalctl -u filebeat --since '5 minutes ago' --no-pager
~~~

## 6. Verify delivery

In Kibana Discover, use the existing data view that receives Filebeat events and search:

~~~text
tags: "soc-lab37"
~~~

Or search the root field:

~~~text
lab.name: "soc-lab37"
~~~

The exact index/data-stream name depends on the current Filebeat output and ingest pipeline. The environment has previously used `logs-generic-default`, but verify the latest destination instead of assuming it.

## 7. Results

**Previously observed:** Filebeat 9.5.7 was active and delivering to the Elastic environment; the `logs-generic-default` data stream and an agent UUID were recorded in earlier work.

**Expected Lab 37 result:** Filebeat configuration tests pass, the service remains active, and the 12 synthetic records become searchable with `tags=soc-lab37` and `lab.name=soc-lab37`.

**Not evidenced:** this new input has not yet been applied or verified in the retained session.

## 8. Troubleshooting and safeguards

- **YAML error:** ensure the input is indented under the existing list and there is only one top-level key.
- **Service fails after restart:** restore the timestamped backup and inspect `journalctl -u filebeat`.
- **No documents:** confirm file size exceeds the fingerprint threshold, permissions allow Filebeat to read it, and the output test passes.
- **Duplicate events:** keep the filestream `id` stable; changing or omitting it can cause duplicate ingestion.
- **Data is in another index:** identify the actual output target and create/refresh the corresponding Kibana data view.

Official reference: [Elastic Filebeat filestream input](https://www.elastic.co/docs/reference/beats/filebeat/filebeat-input-filestream).

## 9. SOC relevance and knowledge check

Log-source onboarding creates visibility. A successful service restart alone is not proof of ingestion; the analyst must find the expected records and fields in Elasticsearch.

1. Why should the existing output block remain unchanged?
2. Why must each filestream input have a stable unique ID?
3. What proves that the source is onboarded end to end?

## 10. Summary

This lab adds one JSON filestream input to the active Filebeat 9.5.7 agent while preserving the existing output path. It avoids the older Filebeat `log` input and does not install another agent.