# Lab 13 — SQL Injection Testing and Defensive Remediation

**Method:** Zero-to-Understanding | **Source:** Al Razzaq, Lab 13

## 1. Problem / SOC scenario

A web application's URL parameter database query mein use hota hai. SOC aur AppSec team ko verify karna hai ke untrusted input SQL query structure ko modify to nahi kar sakta, aur detection/remediation evidence kaise collect karna hai.

## 2. Core concept and analogy

SQL injection tab hoti hai jab application user input ko SQL instructions ke saath unsafe concatenate karti hai. **Prepared statements** query structure aur untrusted data ko separate rakhte hain.

**Analogy:** Form par type ki hui value ko data rehna chahiye; unsafe application us value ko database command samajh leti hai.

## 3. Workflow

~~~text
Local intentionally vulnerable application
       ↓
Safe test input and response inspection
       ↓
Application / database logs
       ↓
Prepared-statement remediation
       ↓
Repeat same local test
       ↓
Evidence and report
~~~

## 4. Objectives and source task map

- Local vulnerable application and database lab setup.
- SQL injection concept aur safe detection indicators samajhna.
- Input validation, error handling aur prepared statements inspect karna.
- Test results automate/parse aur report banana.
- Defensive controls verify karna.

**Source tasks:** Environment Setup and Vulnerable Application; Basic SQL Injection with sqlmap; Advanced Techniques; Automation Scripts; Defensive Measures; Documentation and Reporting.

## 5. Script input → purpose → output

| Script / artefact | Input | Purpose | Output |
|---|---|---|---|
| `sqli_detect.sh` | Local app test URL and parameter | Local response/error indicators capture | Detection summary |
| `batch_test.sh` | List of local lab URLs and benign test cases | Approved endpoints ka repeatable validation | Per-endpoint results |
| `generate_report.sh` | Test outputs and remediation notes | Findings/status consolidate | SQLi assessment report |
| `post_test.txt` / request fixtures | Harmless local test values | Repeatable request input | Test fixture |
| sqlmap workflow | Original source describes URL/request options | Defensive rewrite mein local authorized validation only | Local response evidence; no data extraction |

## 6. Key code — secure PHP query pattern

~~~php
<?php
$id = filter_input(INPUT_GET, 'id', FILTER_VALIDATE_INT);
if ($id === false || $id === null || $id < 1) {
    http_response_code(400);
    exit('Invalid id');
}

$stmt = $pdo->prepare(
    'SELECT id, title FROM products WHERE id = :id'
);
$stmt->execute(['id' => $id]);
$rows = $stmt->fetchAll(PDO::FETCH_ASSOC);
?>
~~~

**Input:** HTTP GET parameter `id`.  
**Purpose:** Integer validation plus parameterized SQL query.  
**Output:** Valid integer ke matching records; invalid input par HTTP 400.

## 7. Verification and output interpretation

- Test only a local DVWA/Juice Shop or intentionally vulnerable app.
- Application log, HTTP response and database error handling inspect karein.
- Fix ke baad same benign test repeat karein.
- HTTP 500 ya unusual response apne aap SQLi proof nahi; reproduce and correlate logs.

## 8. SOC / enterprise application

SOC web access logs, WAF events, application traces, database audit logs and identity context correlate karta hai. Attempted input aur successful database access separate findings hain.

## 9. Limitations and safety

Original material mein database enumeration/data extraction aur WAF-evasion themes hain; public portfolio version mein woh operational instructions omit kiye gaye hain. Safe localhost validation and prepared-statement remediation retained hai. Third-party/public websites par sqlmap run na karein.

## 10. Knowledge check

1. Prepared statement user input ko SQL syntax se kaise separate karta hai?
2. HTTP 500 SQL injection ka conclusive proof kyun nahi?
3. WAF aur prepared statement ka role alag kaise hai?

## 11. Troubleshooting

- Database connection failure: local DB status and app config check karein.
- Parameter always rejected: input validation type/range verify karein.
- Error details visible: production mein verbose DB errors end user ko expose na karein.
