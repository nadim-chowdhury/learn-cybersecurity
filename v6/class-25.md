# ক্লাস ২৫: Purple Teaming — Detection Engineering, Sigma Rules, Atomic Red Team 🟣

> **লেভেল:** Advanced | **সময়:** ৮ ঘণ্টা | **পূর্বশর্ত:** Windows/Linux admin, SIEM basics, security fundamentals

---

## 🎯 এই ক্লাসে যা শিখব

- Purple Team কী এবং Red+Blue collaboration
- MITRE ATT&CK framework (offensive + defensive mapping)
- Atomic Red Team — automated attack simulation
- Detection engineering — কীভাবে Sigma rules লেখে
- SIEM (Splunk/Elastic) দিয়ে threat hunting
- Windows Event logs — attack indicators
- Sysmon configuration for detection
- Alert tuning ও false positive reduction
- Detection-as-Code (DaC) workflow

---

## 🟣 Purple Team Concept

```
RED TEAM          BLUE TEAM          PURPLE TEAM
──────────        ─────────          ───────────
Attack            Defend             Collaborative!
Simulate APT      Detect/Respond     Attack → Check detection
Evade SOC         Build rules        Fix gap → Retest

Purple Team Process:
1. Red executes atomic attack (Atomic Red Team)
2. Blue checks: "Did SIEM detect it?"
3. If YES → document detection coverage ✓
4. If NO → write/fix detection rule → retest
5. Repeat for all MITRE ATT&CK techniques

Goal: Maximize detection coverage across ATT&CK matrix!
```

---

## 🎯 MITRE ATT&CK Framework

```bash
# ═══════════════════════════════════════════════
# MITRE ATT&CK — Adversary Tactics, Techniques & Procedures
# https://attack.mitre.org
# ═══════════════════════════════════════════════

# 14 Tactics (WHY):
# TA0001: Initial Access
# TA0002: Execution
# TA0003: Persistence
# TA0004: Privilege Escalation
# TA0005: Defense Evasion
# TA0006: Credential Access
# TA0007: Discovery
# TA0008: Lateral Movement
# TA0009: Collection
# TA0010: Exfiltration
# TA0011: Command and Control
# TA0040: Impact

# Techniques (HOW):
# T1059    → Command and Scripting Interpreter
# T1059.001 → PowerShell
# T1059.003 → Windows Command Shell
# T1055    → Process Injection
# T1003    → OS Credential Dumping
# T1078    → Valid Accounts
# T1110    → Brute Force

# Navigator — visualize coverage:
# https://mitre-attack.github.io/attack-navigator/
# Create layers showing which techniques you detect!

# ATT&CK Python library:
pip install mitreattack-python

python3 << 'EOF'
from mitreattack.stix20 import MitreAttackData

mitre = MitreAttackData("enterprise-attack.json")
technique = mitre.get_object_by_attack_id("T1059.001", "technique")
print(f"Technique: {technique['name']}")
print(f"Description: {technique['description'][:200]}")
print(f"Platforms: {technique['x_mitre_platforms']}")
EOF
```

---

## ⚛️ Atomic Red Team

```powershell
# ═══════════════════════════════════════════════
# ATOMIC RED TEAM — Attack simulation library
# github.com/redcanaryco/atomic-red-team
# Each ATT&CK technique has "atomic tests"
# ═══════════════════════════════════════════════

# Install Invoke-AtomicRedTeam (PowerShell):
Install-Module -Name invoke-atomicredteam -Scope CurrentUser -Force
Import-Module invoke-atomicredteam

# List available tests for a technique:
Invoke-AtomicTest T1059.001 -ShowDetailsBrief
# Output:
# T1059.001-1   Execute a command via PowerShell
# T1059.001-2   Run a .ps1 script
# T1059.001-3   Base64-encoded PowerShell

# Run specific atomic test:
Invoke-AtomicTest T1059.001 -TestNumbers 1

# Run all tests for credential dumping:
Invoke-AtomicTest T1003.001  # LSASS Memory

# Check prerequisites:
Invoke-AtomicTest T1059.001 -GetPrereqs

# Run and get results:
Invoke-AtomicTest T1003.001 -TestNumbers 1 -LoggingModule "Attire-ExecutionLogger"

# Cleanup after test:
Invoke-AtomicTest T1059.001 -TestNumbers 1 -Cleanup

# ─────────────────────────────────────────────
# Popular techniques to test:
# ─────────────────────────────────────────────

# T1136.001 - Create local account:
Invoke-AtomicTest T1136.001 -TestNumbers 1

# T1547.001 - Registry Run Keys persistence:
Invoke-AtomicTest T1547.001

# T1566.001 - Phishing attachment (macro):
Invoke-AtomicTest T1566.001

# T1021.001 - Remote Desktop Protocol:
Invoke-AtomicTest T1021.001

# T1110.001 - Password brute force:
Invoke-AtomicTest T1110.001

# After running: Did your SIEM alert?
# → YES: Document coverage
# → NO: Write a Sigma rule!
```

---

## 📋 Sigma Rule Writing

```yaml
# ═══════════════════════════════════════════════
# SIGMA — Generic signature format for SIEM
# Write once → convert to Splunk/Elastic/QRadar/etc.
# ═══════════════════════════════════════════════

# ─────────────────────────────────────────────
# Rule 1: Detect PowerShell encoded command
# ─────────────────────────────────────────────
title: PowerShell Encoded Command Execution
id: abc12345-1234-1234-1234-abcdef123456
status: stable
description: Detects PowerShell execution with encoded command parameter
  (common in malware and post-exploitation tools)
references:
  - https://attack.mitre.org/techniques/T1059/001/
author: YourName
date: 2024/01/01
tags:
  - attack.execution
  - attack.t1059.001
logsource:
  category: process_creation
  product: windows
detection:
  selection:
    Image|endswith:
      - '\powershell.exe'
      - '\pwsh.exe'
    CommandLine|contains|all:
      - '-en'   # -EncodedCommand (and common shortcuts)
  selection_flags:
    CommandLine|contains:
      - ' -e '
      - ' -en '
      - ' -enc '
      - ' -enco'
  condition: selection and selection_flags
falsepositives:
  - Legitimate software using encoded commands (some installers)
level: medium

# ─────────────────────────────────────────────
# Rule 2: LSASS Memory Access (Credential Dumping)
# ─────────────────────────────────────────────
title: LSASS Memory Access by Non-System Process
id: def67890-5678-5678-5678-def678901234
status: stable
description: Detects access to LSASS memory - sign of credential dumping
references:
  - https://attack.mitre.org/techniques/T1003/001/
tags:
  - attack.credential_access
  - attack.t1003.001
logsource:
  category: process_access
  product: windows
detection:
  selection:
    TargetImage|endswith: '\lsass.exe'
    GrantedAccess|contains:
      - '0x1010'   # PROCESS_VM_READ + PROCESS_QUERY_INFORMATION
      - '0x1410'
      - '0x1438'
      - '0x143a'
      - '0x1fffff' # Full access
  filter_legitimate:
    SourceImage|startswith:
      - 'C:\Windows\System32\'
      - 'C:\Windows\SysWOW64\'
    SourceImage|endswith:
      - '\csrss.exe'
      - '\werfault.exe'
  condition: selection and not filter_legitimate
falsepositives:
  - Security products (AV/EDR) also access LSASS
level: high

# ─────────────────────────────────────────────
# Rule 3: Suspicious Scheduled Task Creation
# ─────────────────────────────────────────────
title: Scheduled Task Created by Non-Standard Process
id: aaa11111-aaaa-aaaa-aaaa-aaaaaaaaaaaa
status: experimental
tags:
  - attack.persistence
  - attack.t1053.005
logsource:
  category: process_creation
  product: windows
detection:
  selection:
    CommandLine|contains:
      - 'schtasks'
      - '/Create'
  suspicious_parent:
    ParentImage|endswith:
      - '\powershell.exe'
      - '\cmd.exe'
      - '\wscript.exe'
      - '\cscript.exe'
      - '\mshta.exe'
  condition: selection and suspicious_parent
level: medium
falsepositives:
  - Legitimate software installation scripts
```

---

## 🔄 Sigma Rule Conversion & Deployment

```bash
# ═══════════════════════════════════════════════
# SIGMA TOOLS
# ═══════════════════════════════════════════════

# Install sigmac (sigma converter):
pip install sigmatools
# or newer:
pip install pySigma

# Convert to Splunk:
sigmac -t splunk rule.yml
# Output: (winlog.channel:"Microsoft-Windows-Sysmon/Operational"
#          AND winlog.event_data.TargetImage:"*\\lsass.exe")

# Convert to Elastic (KQL):
sigmac -t es-qs rule.yml

# Convert to QRadar AQL:
sigmac -t qradar rule.yml

# Convert to Microsoft Sentinel (KQL):
sigmac -t ala rule.yml

# Deploy to Elastic SIEM:
# 1. Convert rule to KQL
# 2. Kibana → Security → Detection Rules → Create from KQL
# 3. Set schedule (every 5 minutes)
# 4. Set severity, MITRE tags

# ═══════════════════════════════════════════════
# SYSMON CONFIGURATION FOR PURPLE TEAM
# (Use SwiftOnSecurity's config as baseline)
# ═══════════════════════════════════════════════

# Download:
wget https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml

# Deploy:
Sysmon64.exe -accepteula -i sysmonconfig-export.xml

# Key Sysmon events:
# Event ID 1:  Process creation
# Event ID 3:  Network connection
# Event ID 7:  Image loaded (DLL)
# Event ID 8:  CreateRemoteThread
# Event ID 10: ProcessAccess (LSASS dumping!)
# Event ID 11: FileCreate
# Event ID 12/13/14: Registry
# Event ID 15: FileCreateStreamHash (ADS)
# Event ID 17/18: Pipe events
# Event ID 22: DNS query
```

---

## 🔍 Threat Hunting Queries

```
# ═══════════════════════════════════════════════
# SPLUNK THREAT HUNTING QUERIES
# ═══════════════════════════════════════════════

# 1. Find Base64-encoded PowerShell:
index=windows source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
EventCode=1
(CommandLine="*-e *" OR CommandLine="*-enc*" OR CommandLine="*-EncodedCommand*")
Image="*\\powershell.exe"
| rex field=CommandLine "(?i)-en[a-z]* (?P<encoded>[A-Za-z0-9+/=]+)"
| eval decoded=base64decode(encoded)
| table _time, Image, CommandLine, decoded, ComputerName

# 2. Find process injection (CreateRemoteThread):
index=windows EventCode=8
| where SourceImage != TargetImage
| where NOT match(SourceImage, "(?i)\\\\(csrss|wininit|svchost|lsass)\.exe$")
| table _time, SourceImage, TargetImage, StartAddress, ComputerName

# 3. LSASS access:
index=windows EventCode=10
TargetImage="*\\lsass.exe"
| where NOT match(SourceImage, "(?i)\\\\(csrss|werfault|mssense|svchost)\.exe")
| table _time, SourceImage, GrantedAccess, CallTrace, ComputerName

# 4. Unusual parent-child process:
index=windows EventCode=1
ParentImage="*\\winword.exe" (Image="*\\cmd.exe" OR Image="*\\powershell.exe")
| table _time, Image, CommandLine, ParentImage, ComputerName

# 5. DNS to newly registered domains:
index=dns
| lookup newly_registered_domains domain AS query OUTPUT risk
| where risk="high"
| stats count by query, src_ip
| sort -count

# 6. Lateral movement via SMB:
index=windows EventCode=4648
LogonType=3
| where NOT (AccountName="*$")  # Exclude computer accounts
| stats count by src_ip, TargetServerName, AccountName
| where count > 5
```

---

## ✅ চেকলিস্ট

- [ ] Atomic Red Team install করেছি ও T1059.001 test run করেছি
- [ ] SIEM-এ alert আসে কিনা check করেছি
- [ ] একটি Sigma rule লিখেছি (PowerShell encoded command)
- [ ] Sigma rule Splunk/Elastic format-এ convert করেছি
- [ ] Sysmon install ও SwiftOnSecurity config deploy করেছি
- [ ] Threat hunting query লিখে LSASS access খুঁজেছি
- [ ] MITRE ATT&CK Navigator-এ coverage layer তৈরি করেছি
- [ ] Purple team exercise: attack → detect → fix cycle সম্পন্ন করেছি
