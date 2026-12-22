# Lab 16 — Privilege Escalation Risk and Windows Credential Protection

**Method:** Zero-to-Understanding | **Source:** Al Razzaq, Lab 16 (Privilege Escalation with Mimikatz)

## 1. Problem / SOC scenario

Windows endpoint par credential material exposure aur privilege escalation risk assess karna hai. Defensive analyst ko host protection settings, local administrators, security events aur hardening state inspect karni hai.

## 2. Core concept and analogy

Mimikatz Windows authentication/credential material risks ko demonstrate karne ke liye known tool hai. Defensive focus LSASS protection, Credential Guard, Defender status, least privilege, patching aur detection telemetry par hai.

**Analogy:** Credentials ko open desk par chhorne ke bajaye locked vault, restricted access aur monitoring use karna.

## 3. Workflow

~~~text
Windows endpoint baseline
        ↓
Credential-protection settings review
        ↓
Local privilege / group audit
        ↓
Security event review
        ↓
Hardening recommendations
        ↓
Verification report
~~~

## 4. Objectives and source task map

- Windows lab environment and tools identify karna.
- Credential exposure and privilege escalation risk samajhna.
- Host, local group and security settings enumerate karna.
- Credential-protection controls verify karna.
- Monitoring and hardening status report generate karna.

**Source tasks:** Environment Preparation and Mimikatz Setup; Simulated Credential Environment; Credential Extraction with Mimikatz; PowerShell Automation for Privilege Escalation; Defensive Measures Implementation.

## 5. Script input → purpose → output

| Script / artefact | Input | Purpose | Output |
|---|---|---|---|
| Original credential extraction workflow | Source material described simulated Windows credential data | Public version read-only protection audit se replace | No credential dumping/extraction |
| PowerShell system enumeration | Current Windows host/security settings | OS build, local admins and protection controls collect | CSV/TXT system audit |
| Security hardening checklist | Approved policy values and host scope | Existing controls compare and recommendations list | Hardening checklist |
| Monitoring script | Windows event log time window and detection criteria | Credential-access telemetry review | Event review report |

## 6. Key code — read-only Windows protection audit

~~~powershell
$ErrorActionPreference = 'Stop'
$OutFile = Join-Path $PWD 'windows-credential-protection-audit.csv'

$lsaPath = 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa'
$lsa = Get-ItemProperty -Path $lsaPath -ErrorAction SilentlyContinue
$defender = Get-MpComputerStatus -ErrorAction SilentlyContinue
$deviceGuard = Get-CimInstance -ClassName Win32_DeviceGuard -Namespace 'root\Microsoft\Windows\DeviceGuard' -ErrorAction SilentlyContinue

[pscustomobject]@{
  ComputerName = $env:COMPUTERNAME
  RunAsPPL = $lsa.RunAsPPL
  CredentialGuardConfigured = ($deviceGuard.SecurityServicesConfigured -join ';')
  AntivirusEnabled = $defender.AntivirusEnabled
  RealTimeProtection = $defender.RealTimeProtectionEnabled
} | Export-Csv -NoTypeInformation -Path $OutFile

Write-Host "Audit written to $OutFile"
~~~

**Input:** Current Windows host registry/security state; no credential material is read.  
**Purpose:** Selected protections ka read-only posture audit.  
**Output:** CSV with computer name, LSA protection, Credential Guard configuration and Defender status.

## 7. Verification

- Elevated PowerShell session mein script run karein.
- CSV columns/values inspect karein.
- Settings ko Group Policy/MDM and OS edition/version ke against verify karein.
- Missing cmdlet/property ko automatically disabled state na samjhein; support check karein.

## 8. SOC / enterprise application

SOC credential-access alerts ko process creation, LSASS access telemetry, Defender alerts, Windows event logs and account activity ke saath correlate karta hai. Local admin membership and privileged logons review karna least privilege enforce karta hai.

## 9. Limitations and safety

Credential extraction, LSASS dumping aur password/hash recovery instructions public version mein intentionally excluded hain. Script read-only posture audit hai; security policy changes se pehle change approval and recovery plan chahiye.

## 10. Knowledge check

1. LSASS protection ka objective kya hai?
2. Credential Guard aur password complexity mein kya difference hai?
3. Missing PowerShell property automatically disabled control prove karti hai?

## 11. Troubleshooting

- `Get-MpComputerStatus` unavailable: Defender module/OS edition verify karein.
- Device Guard query empty: namespace availability and elevation check karein.
- Registry property missing: policy state ko GPO/MDM se corroborate karein.
