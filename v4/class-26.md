# ক্লাস ২৬: Detection Engineering — SIEM Rules, Sigma, Splunk, ELK Stack 🛡️

> **লেভেল:** Elite | **পূর্বশর্ত:** Linux, networking, basic SOC knowledge

---

## 🎯 এই ক্লাসে যা শিখব

- Detection Engineering fundamentals
- Sigma rule writing (universal SIEM format)
- Splunk SPL queries
- Elastic/ELK Stack detection
- MITRE ATT&CK mapping
- Detection pipeline architecture
- Alert tuning ও false positive reduction
- Threat hunting workflows

---

## 🏗️ Detection Engineering Architecture

```
Log Sources → Ingestion → Normalization → Detection → Alert → Response

Log Sources:
- Windows Event Logs (Sysmon, Security, System)
- Linux auditd / syslog
- Network: Zeek, Suricata, fw logs
- Cloud: CloudTrail, Azure Monitor, GCP Audit
- Endpoint: EDR telemetry (CrowdStrike, SentinelOne)
- Application: web server, database logs

SIEM Platforms:
- Splunk Enterprise Security
- Elastic SIEM (ELK Stack)
- Microsoft Sentinel
- IBM QRadar
- Chronicle (Google)
```

---

## 📝 Sigma Rules

```yaml
# Sigma: vendor-agnostic detection rule format
# https://github.com/SigmaHQ/sigma

# Example 1: Mimikatz lsass dump detection
title: LSASS Memory Dump via Task Manager
id: a3a05a0c-cedf-4b17-bea3-36f1b0aee7c7
status: stable
description: Detects LSASS memory dump via Task Manager or procdump
references:
  - https://attack.mitre.org/techniques/T1003/001/
author: Security Team
date: 2024/01/01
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
      - "0x1010"
      - "0x1410"
      - "0x147a"
      - "0x1fffff"
  filter_legit:
    SourceImage|contains:
      - '\MsMpEng.exe'
      - '\csrss.exe'
      - '\wininit.exe'
  condition: selection and not filter_legit
falsepositives:
  - Legitimate security tools
  - Antivirus software
level: high
```

```yaml
# Example 2: PowerShell Download Cradle
title: PowerShell Download Cradle
id: b9fd3b1a-e1be-4e2f-8c2e-6c8b3d84a7f1
status: experimental
description: Detects PowerShell downloading payloads from internet
tags:
  - attack.execution
  - attack.t1059.001
logsource:
  category: process_creation
  product: windows
detection:
  selection:
    Image|endswith: '\powershell.exe'
    CommandLine|contains:
      - "DownloadString"
      - "DownloadFile"
      - "Invoke-WebRequest"
      - "iwr "
      - "wget "
      - "curl "
      - "Net.WebClient"
      - "Start-BitsTransfer"
  selection_suspicious:
    CommandLine|contains:
      - "http://"
      - "https://"
  condition: selection and selection_suspicious
falsepositives:
  - Software deployment scripts
  - IT admin scripts
level: medium
```

```yaml
# Example 3: Lateral Movement — PsExec
title: PsExec Service Installation
id: c7f6d3a2-9871-4b3e-a8c4-2f1e9d7b6c3a
status: stable
description: Detects PsExec service installation indicating lateral movement
references:
    - https://attack.mitre.org/techniques/T1021/002/
tags:
    - attack.lateral_movement
    - attack.t1021.002
logsource:
    product: windows
    service: system
detection:
    selection:
        Provider_Name: 'Service Control Manager'
        EventID: 7045
        ServiceName: 'PSEXESVC'
    condition: selection
level: high

---

# Sigma to backend conversion
# pip install sigma-cli

# Convert to Splunk SPL
sigma convert -t splunk -r rules/windows/lsass_dump.yml

# Convert to Elastic
sigma convert -t elasticsearch -r rules/windows/lsass_dump.yml

# Convert to QRadar
sigma convert -t qradar -r rules/windows/lsass_dump.yml

# Batch convert entire ruleset
sigma convert -t splunk rules/windows/*.yml > splunk_rules.txt
```

---

## 🔍 Splunk SPL Detection Queries

```spl
/* Splunk SPL — Security Detection Queries */

/* 1. LSASS Access (Credential Dump) */
index=windows source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
EventCode=10 TargetImage="*\\lsass.exe"
NOT SourceImage IN ("*\\MsMpEng.exe", "*\\csrss.exe", "*\\wininit.exe")
| eval risk_score=case(
    GrantedAccess IN ("0x1FFFFF", "0x147A"), 90,
    GrantedAccess IN ("0x1410", "0x1010"), 70,
    true(), 40
)
| table _time, ComputerName, SourceImage, GrantedAccess, risk_score
| sort -risk_score

/* 2. Beaconing Detection (C2 traffic) */
index=network sourcetype=zeek_conn
| bin _time span=1h
| stats count AS conn_count,
        dc(id.orig_p) AS unique_src_ports,
        avg(duration) AS avg_dur,
        stdev(duration) AS stddev_dur
    by _time, id.orig_h, id.resp_h, id.resp_p
| where conn_count > 10 AND stddev_dur < 2
| eval beacon_score = (conn_count / 10) * (1 / (stddev_dur + 0.1))
| where beacon_score > 5
| sort -beacon_score

/* 3. Pass-the-Hash Detection */
index=windows source="WinEventLog:Security"
EventCode=4624 Logon_Type=3
NOT Account_Name="*$"
| eval ntlm_used=if(Authentication_Package="NTLM", 1, 0)
| where ntlm_used=1
| stats count by Account_Name, Source_Network_Address, ComputerName
| where count > 5
| table Account_Name, Source_Network_Address, ComputerName, count

/* 4. DNS Tunneling Detection */
index=network sourcetype=zeek_dns
| eval query_length=len(query)
| stats avg(query_length) AS avg_len,
        stdev(query_length) AS std_len,
        count AS query_count,
        dc(query) AS unique_queries
    by src_ip, answers{}.rrname
| where avg_len > 50 AND unique_queries > 100
| eval tunnel_score = avg_len * (unique_queries / 100)
| sort -tunnel_score

/* 5. Kerberoasting Detection */
index=windows source="WinEventLog:Security"
EventCode=4769
Ticket_Options="0x40810000"
Ticket_Encryption_Type="0x17"
NOT Account_Name="*$"
| stats count by Account_Name, Client_Address, Service_Name
| where count > 3
| table Account_Name, Client_Address, Service_Name, count
```

---

## 🦉 Elastic SIEM (EQL & KQL)

```python
# Elastic EQL (Event Query Language) — correlation queries

# 1. Process injection sequence
"""
sequence by host.name [
  process where process.name == "powershell.exe"
    and process.args : ("*DownloadString*", "*IEX*", "*Invoke-Expression*")
] [
  process where process.parent.name == "powershell.exe"
    and process.name in ("cmd.exe", "wscript.exe", "mshta.exe")
] [
  network where process.name == "cmd.exe"
    and network.direction == "outgoing"
]
"""

# 2. KQL (Kibana Query Language) examples
KQL_QUERIES = {
    "mimikatz_strings": """
        process.command_line : ("*sekurlsa*" OR "*kerberos*" OR "*lsadump*" OR "*privilege::debug*")
    """,

    "suspicious_encoded_ps": """
        process.name : "powershell.exe" AND
        process.command_line : ("*-enc*" OR "*-EncodedCommand*" OR "*-e *") AND
        process.command_line : ("*JAAB*" OR "*JAB*" OR "*SQBFAFg*")
    """,

    "lateral_movement_smb": """
        event.category : "network" AND
        destination.port : 445 AND
        NOT source.ip : "10.0.0.0/8" AND
        NOT source.ip : "192.168.0.0/16"
    """,

    "persistence_registry": """
        registry.path : (
            "HKLM\\SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Run*" OR
            "HKCU\\SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Run*" OR
            "HKLM\\SYSTEM\\CurrentControlSet\\Services\\*"
        ) AND event.type : "change"
    """
}
```

---

## 🎯 MITRE ATT&CK Detection Coverage

```python
#!/usr/bin/env python3
"""Map detections to MITRE ATT&CK"""

# ATT&CK coverage mapping
DETECTION_COVERAGE = {
    "T1003.001": {  # OS Credential Dumping: LSASS
        "technique": "LSASS Memory Dump",
        "tactic": "Credential Access",
        "detections": ["lsass_access_rule", "procdump_detection"],
        "data_sources": ["Sysmon Event 10", "Windows Security 4656"],
        "coverage": "HIGH"
    },
    "T1059.001": {  # PowerShell
        "technique": "PowerShell Execution",
        "tactic": "Execution",
        "detections": ["ps_download_cradle", "ps_encoded_command"],
        "data_sources": ["PowerShell Logs 4103/4104", "Sysmon Event 1"],
        "coverage": "HIGH"
    },
    "T1021.002": {  # SMB/Windows Admin Shares
        "technique": "SMB Lateral Movement",
        "tactic": "Lateral Movement",
        "detections": ["psexec_service_install", "admin_share_access"],
        "data_sources": ["Windows Security 7045", "Network flow"],
        "coverage": "MEDIUM"
    },
    "T1071.004": {  # DNS C2
        "technique": "DNS Tunneling",
        "tactic": "Command and Control",
        "detections": ["dns_tunnel_detection"],
        "data_sources": ["Zeek DNS", "Windows DNS debug"],
        "coverage": "MEDIUM"
    },
}

def print_coverage_report():
    print(f"{'Technique':<15} {'Name':<35} {'Coverage':<10} {'Detections'}")
    print("-" * 90)
    for tid, data in DETECTION_COVERAGE.items():
        names = ", ".join(data["detections"])
        print(f"{tid:<15} {data['technique']:<35} {data['coverage']:<10} {names}")

print_coverage_report()
```

---

## 🔭 Threat Hunting Workflow

```bash
# Hypothesis-driven threat hunting

# Hunt 1: Beaconing C2 traffic
# Hypothesis: Compromised host is beaconing to C2 every N minutes

# Step 1: Collect network connection data
# Zeek conn.log / firewall logs

# Step 2: Calculate inter-connection intervals (periodicity)
zeek-cut ts id.orig_h id.resp_h id.resp_p < conn.log | \
    awk '{print $1, $2, $3, $4}' | \
    sort | uniq -c | sort -rn | head -50

# Step 3: Statistical analysis in Python
python3 - <<'EOF'
import pandas as pd
import numpy as np

df = pd.read_csv("conn.log", sep="\t", names=["ts","src","dst","dport"])
df["ts"] = pd.to_datetime(df["ts"], unit="s")

# Group by src→dst pair, analyze timing
for (src, dst), group in df.groupby(["src", "dst"]):
    if len(group) < 10:
        continue
    intervals = group["ts"].diff().dt.total_seconds().dropna()
    cv = intervals.std() / intervals.mean()  # Coefficient of variation

    # Low CV = periodic = potential beacon
    if cv < 0.2 and 10 < intervals.mean() < 3600:
        print(f"[BEACON?] {src} → {dst} | interval={intervals.mean():.0f}s | CV={cv:.3f}")
EOF

# Hunt 2: Suspicious process ancestry
# Hypothesis: Malware spawned from Office or browser

# Sysmon + Splunk query
index=windows EventCode=1
| eval ancestry=parent_process_name+">"+process_name
| search ancestry IN (
    "WINWORD.EXE>powershell.exe",
    "EXCEL.XLS>cmd.exe",
    "chrome.exe>powershell.exe",
    "iexplore.exe>wscript.exe"
)
| table _time, ComputerName, ancestry, CommandLine
```

---

## ✅ চেকলিস্ট

- [ ] Sigma rule লিখতে পারি (process, network, registry)
- [ ] অন্তত ৫টি Splunk SPL detection query লিখেছি
- [ ] EQL দিয়ে attack sequence correlate করতে পারি
- [ ] MITRE ATT&CK-এ detection coverage map করতে পারি
- [ ] Beaconing detection algorithm implement করেছি
- [ ] False positive tuning strategy জানি
- [ ] Threat hunting hypothesis তৈরি ও investigate করতে পারি
- [ ] Detection engineering pipeline design করতে পারি
