# Lab 14 — XSS Testing and Output-Encoding Defenses

**Method:** Zero-to-Understanding | **Source:** Al Razzaq, Lab 14

## 1. Problem / SOC scenario

A local web page user-controlled input ko response mein display karti hai. Analyst ko samajhna hai ke browser input ko plain text render karta hai ya executable content context ban sakta hai.

## 2. Core concept and analogy

Cross-Site Scripting (XSS) tab hoti hai jab untrusted data browser mein executable context ke andar render ho jaye. Output encoding, safe DOM APIs and Content Security Policy defense-in-depth dete hain.

**Analogy:** Notice board par user ka text print karna safe hai; us text ko browser instruction samajh kar execute karna unsafe hai.

## 3. Workflow

~~~text
Local test app (DVWA)
      ↓
Harmless test input
      ↓
HTML response / DOM inspection
      ↓
Output encoding and safe DOM handling
      ↓
Regression validation
      ↓
Findings report
~~~

## 4. Objectives and source task map

- XSStrike environment/installation verify karna.
- Reflected/stored/DOM XSS concepts understand karna.
- Local-only test input and response context inspect karna.
- Python automation se test results organize karna.
- Context-aware output encoding apply aur verify karna.

**Source tasks:** Environment Setup and XSStrike Installation; Basic XSS Detection; Creating XSS Automation Scripts; Batch Testing and Analysis.

## 5. Script input → purpose → output

| Script / artefact | Input | Purpose | Output |
|---|---|---|---|
| `custom_payloads.txt` | Harmless non-executable text strings | Input reflection/context test cases document | Plain text fixture |
| XSStrike local test workflow | Localhost app URL and approved parameter | Response context inspect | Terminal findings; manual validation |
| `xss_automation.py` | Local test URL list and safe test values | Local test coverage automate | Structured test report |
| `batch_xss_test.py` | Local endpoint fixture and result file | Batch results summarize | Per-endpoint status |
| `xss_analyzer.py` | Saved response/test output | Reflection and encoding markers inspect | XSS analysis summary |

## 6. Key code — safe HTML text rendering

~~~php
<?php
$name = $_GET['name'] ?? '';
$safeName = htmlspecialchars(
    $name,
    ENT_QUOTES | ENT_SUBSTITUTE,
    'UTF-8'
);
echo '<p>Welcome, ' . $safeName . '</p>';
?>
~~~

**Input:** URL parameter `name`.  
**Purpose:** User-controlled text ko HTML text context mein encode karna.  
**Output:** Browser value ko text ke taur par display karta hai, markup ke taur par interpret nahi karta.

## 7. Verification

- Local browser/devtools mein original response aur DOM inspect karein.
- Harmless test string ko before/after encoding compare karein.
- HTML text, attribute, URL aur JavaScript contexts ke liye context-specific encoding choose karein.
- CSP violation reports supporting telemetry hain, encoding ka replacement nahi.

## 8. SOC / enterprise application

SOC reverse-proxy logs, application traces, CSP reports aur endpoint/browser telemetry correlate karke reflected input aur actual client-side execution mein farq assess karta hai.

## 9. Limitations and safety

Public version local-only testing and defensive code tak limited hai. Session theft, data exfiltration, account hijack ya third-party scanning steps include nahi hain. XSS scanner finding ko manually verify karein; reflection alone exploitable XSS ka proof nahi.

## 10. Knowledge check

1. Reflected aur stored XSS mein kya difference hai?
2. HTML escaping JavaScript context ke liye hamesha sufficient kyun nahi?
3. CSP output encoding ka replacement kyun nahi?

## 11. Troubleshooting

- Input reflect nahi: app route, parameter name and response template verify karein.
- Special characters corrupt: response charset UTF-8 check karein.
- Finding not reproducible: browser context, storage type and exact request note karein.
