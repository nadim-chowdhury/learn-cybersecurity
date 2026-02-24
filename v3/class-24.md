# ক্লাস ২৪: Threat Intelligence ও APT Analysis 🕵️

> **লেভেল:** Master | **প্রয়োজনীয় জ্ঞান:** Security basics, Malware analysis, Networking

---

## 🎯 এই ক্লাসে যা শিখবেন

- Threat Intelligence (CTI) fundamentals
- APT group profiling
- IOC (Indicator of Compromise) analysis
- MISP platform ব্যবহার
- Yara rule লেখা
- Threat Hunting techniques

---

## ১. CTI (Cyber Threat Intelligence) Framework

```
Intelligence Types:
├── Strategic: Management এর জন্য (threat landscape)
├── Tactical: Technical team এর জন্য (TTPs)
├── Operational: Current attack এর specific info
└── Technical: IOCs (IPs, hashes, domains)

Intelligence Cycle:
Plan → Collect → Process → Analyze → Disseminate → Feedback

Diamond Model:
├── Adversary (who?)
├── Capability (how?)
├── Infrastructure (where?)
└── Victim (target?)

Kill Chain (Lockheed Martin):
1. Reconnaissance
2. Weaponization
3. Delivery
4. Exploitation
5. Installation
6. Command & Control
7. Actions on Objectives
```

---

## ২. APT Group Profiling

```python
# APT Groups (Advanced Persistent Threats):

APT_PROFILES = {
    "APT29 (Cozy Bear)": {
        "origin": "Russia (SVR)",
        "targets": ["Government", "Defense", "Think Tanks"],
        "tools": ["SUNBURST", "SUNSPOT", "WellMess", "Cobalt Strike"],
        "ttps": ["T1566 Phishing", "T1195 Supply Chain", "T1078 Valid Accounts"],
        "notable": "SolarWinds Supply Chain Attack (2020)"
    },
    "APT41 (Double Dragon)": {
        "origin": "China (MSS)",
        "targets": ["Technology", "Healthcare", "Media"],
        "tools": ["MESSAGETAP", "CROSSWALK", "ShadowPad"],
        "ttps": ["T1036 Masquerading", "T1070 Log Clearing", "T1055 Injection"],
        "notable": "CitrixBleed exploit, Healthcare attacks"
    },
    "Lazarus Group (HIDDEN COBRA)": {
        "origin": "North Korea (RGB)",
        "targets": ["Financial", "Cryptocurrency", "Defense"],
        "tools": ["BLINDINGCAN", "HOPLIGHT", "WannaCry"],
        "ttps": ["T1204 User Execution", "T1059 Command Line"],
        "notable": "Bangladesh Bank Heist ($81M), WannaCry"
    },
    "FIN7": {
        "origin": "Criminal",
        "targets": ["Retail", "Hospitality", "Restaurant POS"],
        "tools": ["CARBANAK", "BATELEUR", "Cobalt Strike"],
        "ttps": ["T1566 Spearphishing", "T1543 Service Installation"],
        "notable": "Billion dollar retail theft"
    }
}

# APT information sources:
SOURCES = {
    "MITRE ATT&CK": "attack.mitre.org/groups/",
    "Mandiant": "mandiant.com/resources/research",
    "CrowdStrike": "crowdstrike.com/adversaries",
    "Recorded Future": "recordedfuture.com",
    "Threat Intelligence Team Reports": ["Cisco Talos", "Unit 42", "Secureworks CTU"]
}
```

---

## ৩. IOC Analysis — VirusTotal API

```python
#!/usr/bin/env python3
# ioc_analysis.py — automated IOC checking

import requests, json, time

VT_API_KEY = "YOUR_VT_API_KEY"
BASE = "https://www.virustotal.com/api/v3"
HEADERS = {"x-apikey": VT_API_KEY}

def check_hash(file_hash):
    r = requests.get(f"{BASE}/files/{file_hash}", headers=HEADERS)
    data = r.json()
    if "data" in data:
        stats = data["data"]["attributes"]["last_analysis_stats"]
        name = data["data"]["attributes"].get("meaningful_name", "Unknown")
        print(f"\n[+] File: {name}")
        print(f"    Malicious: {stats['malicious']}/{stats['malicious']+stats['undetected']}")
        family = data["data"]["attributes"].get("popular_threat_category", [])
        if family: print(f"    Family: {family[0]['value']}")
    return r.json()

def check_domain(domain):
    r = requests.get(f"{BASE}/domains/{domain}", headers=HEADERS)
    data = r.json()
    if "data" in data:
        cats = data["data"]["attributes"].get("categories", {})
        stats = data["data"]["attributes"]["last_analysis_stats"]
        print(f"\n[+] Domain: {domain}")
        print(f"    Malicious: {stats['malicious']}")
        print(f"    Categories: {list(cats.values())[:3]}")
    return r.json()

def check_ip(ip):
    r = requests.get(f"{BASE}/ip_addresses/{ip}", headers=HEADERS)
    data = r.json()
    if "data" in data:
        country = data["data"]["attributes"].get("country", "Unknown")
        stats = data["data"]["attributes"]["last_analysis_stats"]
        owner = data["data"]["attributes"].get("as_owner", "Unknown")
        print(f"\n[+] IP: {ip} | Country: {country} | Owner: {owner}")
        print(f"    Malicious: {stats['malicious']}")
    return r.json()

# IOC list থেকে bulk check:
iocs = {
    "hashes": ["e3b0c44298fc1c149afbf4c8996fb924"],
    "domains": ["evil-c2.com", "malware-delivery.net"],
    "ips": ["1.2.3.4", "5.6.7.8"]
}
for h in iocs["hashes"]: check_hash(h); time.sleep(15)
for d in iocs["domains"]: check_domain(d); time.sleep(15)
for ip in iocs["ips"]: check_ip(ip); time.sleep(15)
```

---

## ৪. YARA Rule Writing

```yara
/*
 * YARA rule — malware detect করুন
 * File: malware_detect.yar
 */

rule APT29_SUNBURST_Backdoor {
    meta:
        author = "Your Name"
        description = "Detect SUNBURST malware (SolarWinds)"
        date = "2024-01-01"
        hash = "d0d626deb3f9484e649294a8dfa814c5568f846d5aa02d4cdad5d041a29d5600"
        reference = "https://www.mandiant.com/resources/evasive-attacker-leverages-solarwinds-supply-chain-compromises-with-sunburst-backdoor"

    strings:
        $domain_gen = "avsvmcloud.com" wide ascii
        $process_check = "MicrosoftSkyDrive.exe" wide ascii
        $hash_func = { 89 C8 C1 E8 0D 31 C1 89 C8 }  // custom hash function
        $av_check1 = "carbonblack" wide ascii nocase
        $config = "solarwinds.businesslayerprotocol" wide ascii

    condition:
        uint16(0) == 0x5A4D and  // MZ header = PE file
        filesize < 1MB and
        ($domain_gen or $config) and
        any of ($av_check*)
}

rule Generic_Ransomware {
    meta:
        description = "Generic ransomware indicator"

    strings:
        $ext1 = ".encrypted" wide ascii
        $ext2 = ".locked" wide ascii
        $ransom1 = "YOUR FILES HAVE BEEN ENCRYPTED" wide ascii nocase
        $ransom2 = "bitcoin" wide ascii nocase
        $ransom3 = "decrypt" wide ascii nocase
        $api1 = "CryptEncrypt" wide ascii
        $api2 = "CryptGenRandom" wide ascii
        $delete_shadow = "vssadmin delete shadows" wide ascii nocase

    condition:
        uint16(0) == 0x5A4D and
        2 of ($ransom*) and
        ($delete_shadow or all of ($api*))
}

rule Suspicious_PowerShell {
    meta:
        description = "Obfuscated PowerShell detection"

    strings:
        $b64 = "-EncodedCommand"
        $nop = "-NoProfile"
        $bypass = "-ExecutionPolicy Bypass" nocase
        $download = "DownloadString" nocase
        $iex = "IEX" nocase

    condition:
        4 of them
}
```

```bash
# YARA scan:
yara -r malware_detect.yar /path/to/scan/

# Python দিয়ে:
pip3 install yara-python
python3 -c "
import yara, glob
rules = yara.compile('malware_detect.yar')
for f in glob.glob('/tmp/samples/*'):
    matches = rules.match(f)
    if matches: print(f'{f}: {matches}')
"
```

---

## ৫. MISP (Threat Sharing Platform)

```bash
# MISP = Malware Information Sharing Platform
# IOCs share করার open source platform

# Docker দিয়ে MISP:
git clone https://github.com/MISP/misp-docker
cd misp-docker
docker-compose up -d

# MISP API:
pip3 install pymisp

python3 << 'EOF'
from pymisp import PyMISP
import datetime

misp = PyMISP("https://your-misp-instance", "API_KEY", ssl=False)

# Event তৈরি করুন:
event = misp.new_event(
    distribution=0,  # 0=org only, 3=all
    threat_level_id=2,  # 1=High, 2=Medium, 3=Low
    analysis=1,       # 0=Initial, 1=Ongoing, 2=Complete
    info="APT29 Campaign — Target Corp attack",
    date=datetime.date.today()
)

# IOC add করুন:
misp.add_attribute(event["Event"]["id"], {
    "category": "Network activity",
    "type": "ip-dst",
    "value": "192.168.1.100",
    "comment": "C2 server"
})

# Export IOCs:
events = misp.search(tags=["APT29"])
for e in events:
    print(e["Event"]["info"])
EOF
```

---

## ৬. Threat Hunting

```python
# Threat Hunting = proactively খোঁজুন (alert এর আগেই)
# "Assume compromised" mindset

# ─── Hypothesis-Based Hunting ─────────────────────────────
# Hypothesis: APT21 LOLBin ব্যবহার করছে

# Windows Event Log search (Splunk/Elastic):
# Source: Windows Security Event 4688 (process creation)
# Query:
"""
index=windows EventCode=4688
| search CommandLine="*certutil*" OR CommandLine="*mshta*" OR CommandLine="*regsvr32*"
| table _time, host, Account_Name, CommandLine
| sort -_time
"""

# ─── PowerShell: Suspicious process দেখুন ────────────────
Get-WinEvent -FilterHashtable @{
    LogName='Security'; Id=4688
} | Where-Object {
    $_.Properties[5].Value -match "certutil|mshta|regsvr32"
} | Select-Object TimeCreated,
    @{N="User";E={$_.Properties[1].Value}},
    @{N="Process";E={$_.Properties[5].Value}}

# ─── Network-based Hunting ────────────────────────────────
# Zeek (network log analysis):
cat /var/log/zeek/dns.log | zeek-cut query answers | \
  awk '{print length($1), $0}' | sort -rn | head -20
# Unusually long DNS query = DNS tunneling!

# Beaconing detection (regular interval traffic):
cat /var/log/zeek/conn.log | zeek-cut id.resp_h duration | \
  sort | uniq -c | sort -rn | head -20
# Same IP, same interval = C2 beaconing!
```

---

## ✅ চেকলিস্ট

- [ ] APT29, APT41, Lazarus profiling বুঝি
- [ ] VirusTotal API দিয়ে IOC check করেছি
- [ ] YARA rule কমপক্ষে ২টি লিখেছি
- [ ] YARA দিয়ে sample scan করেছি
- [ ] MISP setup করেছি (Docker)
- [ ] Threat hunting query লিখেছি
- [ ] MITRE ATT&CK Navigator ব্যবহার করেছি
- [ ] AlienVault OTX বা ThreatFox দেখেছি

---

[⬅️ Class 23: Wireless/IoT](class-23.md) | [🏠 হোম](README.md) | [➡️ Class 25: Cryptography for Hackers](class-25.md)
