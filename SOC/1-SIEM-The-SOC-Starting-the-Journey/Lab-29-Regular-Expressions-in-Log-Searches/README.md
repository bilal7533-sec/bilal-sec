# Lab 29 — Regular Expressions in Log Searches

## 1. Problem and SOC scenario

Security logs contain semi-structured text. An analyst may need to extract source IPs, usernames, error codes, or audit fields before building a query or parser. Regular expressions (regex) provide a repeatable way to locate text patterns.

**Environment fit:** RHEL 9.8 shell tools (grep, awk, Python 3) and Elasticsearch/Kibana 9.5.7. This lab does not require installing another parser or SIEM.

## 2. Concepts

- ^ and $: start and end of a line.
- [A-Z]: one uppercase letter.
- +: one or more of the previous token.
- {n,m}: repetition range.
- Capturing group (): retain a matched value for extraction.
- Regex validates a text shape; a second parser or IP library should validate the value itself.

Analogy: regex is a search stencil. It finds text matching a shape, but it does not automatically prove the value is meaningful.

## 3. Architecture and data flow

~~~text
RHEL / Wazuh / Snort raw event
              |
              v
        Sample log line
              |
              v
       grep -E / Python re
              |
              v
   Extract IP / user / error token
              |
              v
    Validate extracted value format
              |
              v
    Map to ECS field where suitable
              |
              v
      Kibana Discover / search
~~~

## 4. Prepare a safe sample file

~~~bash
mkdir -p ~/soc-lab29
cat > ~/soc-lab29/sample.log <<'EOF'
Dec 22 20:10:01 siem-test sshd[4101]: Failed password for invalid user test01 from 192.0.2.55 port 2201 ssh2 [error code: AUTH]
Dec 22 20:11:09 siem-test sshd[4102]: Accepted password for labuser from 192.168.40.128 port 2202 ssh2
Dec 22 20:12:10 siem-test audit[4103]: type=USER_END addr=198.51.100.25 res=success [error code: AUDIT]
Dec 22 20:13:01 siem-test app[4104]: user_id=user-123 request_id=ID-456 [error code: TIMEOUT]
EOF
~~~

These are synthetic records. The reserved addresses 192.0.2.0/24 and 198.51.100.0/24 are documentation ranges.

## 5. Extract common fields

~~~bash
# Find authentication failures or invalid usernames.
grep -En 'Failed password|Invalid user' ~/soc-lab29/sample.log

# Extract IPv4-shaped text values.
grep -Eo '([0-9]{1,3}\.){3}[0-9]{1,3}' ~/soc-lab29/sample.log

# Extract user IDs such as user-123 or ID-456.
grep -Eo '\b(user|ID)-[0-9]+\b' ~/soc-lab29/sample.log

# Extract error-code tokens.
grep -Eo '\[error code: *[A-Z]+\]' ~/soc-lab29/sample.log
~~~

The IPv4 regex above is a shape check only. Values such as 999.999.999.999 can match that expression even though they are not valid addresses.

Validate addresses with Python's standard ipaddress module:

~~~bash
python3 - <<'PY'
import ipaddress
import re
from pathlib import Path

text = (Path.home() / "soc-lab29" / "sample.log").read_text(encoding="utf-8")
pattern = re.compile(r"\b(?:[0-9]{1,3}\.){3}[0-9]{1,3}\b")

for candidate in pattern.findall(text):
    try:
        address = ipaddress.ip_address(candidate)
        print(candidate, "VALID", address.version)
    except ValueError:
        print(candidate, "INVALID")
PY
~~~

## 6. Extract audit addr= values with Python

~~~bash
python3 - <<'PY'
import ipaddress
import re

line = "type=USER_END addr=198.51.100.25 res=success"
match = re.search(r"\baddr=(?P<source_ip>(?:[0-9]{1,3}\.){3}[0-9]{1,3})\b", line)
if not match:
    raise SystemExit("No address found")

ip = ipaddress.ip_address(match.group("source_ip"))
print({"source.ip": str(ip)})
PY
~~~

This demonstrates extraction into a value that can later be mapped to ECS source.ip. It does not change the existing Filebeat pipeline from Lab 23.

## 7. Results

**Expected result from the synthetic sample:**
- Three IPv4-shaped values are extracted.
- user-123 and ID-456 are extracted as two ID tokens.
- Three error-code tokens (AUTH, AUDIT, TIMEOUT) are found.
- Python validates the three sample addresses and prints their IP version.
- The audit parser returns source.ip = 198.51.100.25.

The IP regex is not an address validator; the Python ipaddress module performs the semantic validation.

**Evidence status:** these are expected sample outputs from a new exercise; no parser deployment or production event transformation is recorded.

## 8. Troubleshooting

- **No matches:** check quoting, backslashes, and whether the input line contains carriage returns.
- **Too many matches:** anchor the regex or narrow the capture group.
- **Invalid IP passes regex:** use Python ipaddress.ip_address() or an equivalent validator.
- **Kibana regexp query differs:** Elasticsearch regexp queries use Lucene regular-expression syntax, not every PCRE feature. Test patterns on a controlled sample before use.

## 9. SOC relevance and knowledge check

Regex helps analysts investigate unstructured events and helps engineers build parsers, but overbroad patterns can produce incorrect fields.

1. Why does an IPv4-shaped regex not guarantee a valid IPv4 address?
2. What is the purpose of a named capturing group?
3. Why should a regex be tested against both valid and invalid sample lines?

## 10. Summary

This lab uses native RHEL tools and Python 3 to extract fields without adding a new logging platform. It prepares the concepts used by Grok in Lab 23 and future parser work.
