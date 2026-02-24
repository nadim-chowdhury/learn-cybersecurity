# ক্লাস ২৭: Malware Analysis — Static, Dynamic, Sandbox, YARA Rules 🦠

> **লেভেল:** Advanced | **সময়:** ৫ ঘণ্টা | **পূর্বশর্ত:** RE (ক্লাস ২৫), Windows basics

---

## 🎯 এই ক্লাসে যা শিখব

- Malware analysis methodology
- Safe lab setup (isolation!)
- Static analysis: strings, PE header, YARA
- Dynamic analysis: Process Monitor, Wireshark, Regshot
- Automated sandboxes: Any.run, Cuckoo, Triage
- YARA rule writing
- Common malware families analysis
- Reverse engineering malware

---

## ⚠️ Safe Lab Setup

```
CRITICAL: NEVER analyze malware on your main machine!

Safe Analysis Lab:
1. VMware/VirtualBox VM (Windows 10)
2. Snapshot BEFORE analysis → restore after!
3. Network: Host-Only or Isolated (not internet!)
   - Or: INetSim (fake internet services)
4. Shared folders: DISABLED
5. VM additions/tools: be careful (some malware detect VM)

Tools to install in VM:
- Process Monitor (Sysinternals)
- Process Hacker
- Wireshark
- Regshot (registry diff)
- x64dbg debugger
- PEStudio, PEBear (static analysis)
- FakeNet-NG (network simulation)

Isolation network setup:
Host-Only adapter → VM sees no internet
INetSim (on kali): simulate DNS, HTTP, SMTP
  sudo apt install inetsim
  sudo inetsim  # everything resolves to your kali IP!
```

---

## 🔍 Static Analysis

```bash
# ══════════════════════════════════════
# BASIC TRIAGE
# ══════════════════════════════════════
# File type:
file malware.exe
# PE32+ executable, Microsoft Windows

# Hashes (for threat intel lookup):
md5sum malware.exe
sha256sum malware.exe
# Look up on: VirusTotal, MalwareBazaar, AnyRun

# Entropy (packed/encrypted = high entropy):
python3 -c "
import math
data = open('malware.exe', 'rb').read()
freq = [data.count(bytes([i])) for i in range(256)]
entropy = -sum((f/len(data)) * math.log2(f/len(data)) for f in freq if f)
print(f'Entropy: {entropy:.2f}')
# Normal: ~6-7 | Packed/encrypted: ~7.5-8.0
"

# ══════════════════════════════════════
# STRINGS ANALYSIS
# ══════════════════════════════════════
strings malware.exe > strings.txt
strings -l 6 malware.exe | grep -i "http\|ftp\|irc\|cmd\|powershell\|reg\|hkcu\|temp"

# Interesting strings to look for:
# URLs/IPs: C2 servers
# Registry keys: persistence
# File paths: dropped files
# Error messages: debug artifacts
# Crypto: "AES", "RC4", encrypted strings
# Mutex names: malware fingerprint!
# Process names: what it injects into
# User-agent strings: network communication

# FLOSS (FireEye Labs Obfuscated String Solver):
# Finds deobfuscated strings (XOR encoded etc)
pip3 install floss
floss malware.exe   # finds all obfuscated strings!

# ══════════════════════════════════════
# PE HEADER ANALYSIS
# ══════════════════════════════════════
# PEStudio (GUI, Windows):
# - Imports (what API it uses)
# - Sections (suspicious names, high entropy)
# - Resources (embedded PE files)
# - Certificate (signed? stolen cert?)
# - VirusTotal score

# PEfile (Python):
python3 << 'EOF'
import pefile

pe = pefile.PE('malware.exe')

print("=== IMPORTS ===")
if hasattr(pe, 'DIRECTORY_ENTRY_IMPORT'):
    for entry in pe.DIRECTORY_ENTRY_IMPORT:
        print(f"\n{entry.dll.decode()}")
        for imp in entry.imports:
            if imp.name:
                print(f"  {imp.name.decode()}")

print("\n=== SECTIONS ===")
for section in pe.sections:
    name = section.Name.rstrip(b'\x00').decode()
    print(f"{name}: entropy={section.get_entropy():.2f}, "
          f"virtual_size={hex(section.Misc_VirtualSize)}")

print("\n=== EXPORTS ===")
if hasattr(pe, 'DIRECTORY_ENTRY_EXPORT'):
    for exp in pe.DIRECTORY_ENTRY_EXPORT.symbols:
        print(f"  {exp.name}")
EOF

# Suspicious imports to look for:
# VirtualAlloc/VirtualAllocEx    → allocate executable memory
# WriteProcessMemory             → code injection
# CreateRemoteThread             → inject into other process
# NtUnmapViewOfSection           → process hollowing
# SetWindowsHookEx               → keylogger
# RegSetValueEx                  → registry persistence
# InternetOpen/HttpOpenRequest    → C2 communication
# WinExec/ShellExecute           → execute commands
# CryptEncrypt/CryptDecrypt       → encryption
# FindFirstFile/FindNextFile      → file enumeration
```

---

## 🔬 Dynamic Analysis

```bash
# ══════════════════════════════════════
# PROCESS MONITOR (ProcMon) SETUP
# ══════════════════════════════════════
# Download Sysinternals Suite
# Filters:
# Process Name → is → malware.exe → Include
# Operation → is not → ReadFile → Exclude  (reduce noise)

# What to monitor:
# Registry: CreateKey, SetValue, DeleteKey
# File: CreateFile, WriteFile
# Network: (use Wireshark for this)
# Process: CreateProcess, LoadImage

# ══════════════════════════════════════
# REGSHOT (Registry Snapshot)
# ══════════════════════════════════════
# 1. Take 1st shot BEFORE running malware
# 2. Run malware, wait 30-60 seconds
# 3. Take 2nd shot AFTER
# 4. Compare → shows all registry changes!
# Reveals: persistence keys, config data

# ══════════════════════════════════════
# PROCESS HACKER (Advanced Task Manager)
# ══════════════════════════════════════
# Shows:
# - Process tree (parent-child)
# - Memory regions (look for injected code!)
# - Network connections per process
# - Loaded DLLs
# - Thread list

# Suspicious indicators:
# - Hollow process (legit.exe with malware memory)
# - Process injection (cmd.exe without cmd.exe parent)
# - Multiple svchost.exe with different parent
# - Memory region: RWX (execute+write = shellcode!)

# ══════════════════════════════════════
# WIRESHARK NETWORK
# ══════════════════════════════════════
# Capture while running malware
# Key filters:
# dns                      → DNS queries (C2 domain!)
# http                     → HTTP C2 traffic
# tcp.flags.syn == 1       → new connections
# ip.dst != YOUR_GATEWAY   → going outside

# Common C2 protocols:
# HTTP GET/POST: most common
# DNS: data exfil in subdomains
# ICMP: data in ping
# IRC: old botnets
# HTTPS: encrypted (use FakeNet to decrypt in lab)

# ══════════════════════════════════════
# FAKENET-NG (Fake Internet)
# ══════════════════════════════════════
# Simulates real internet services in lab:
pip3 install fakenet
sudo fakenet    # runs DNS, HTTP, SMTP servers

# Malware tries to connect to C2 → FakeNet responds
# FakeNet logs show: what domain/IP malware contacts!
```

---

## 🤖 Automated Sandboxes

```bash
# ══════════════════════════════════════
# ONLINE SANDBOXES (FREE)
# ══════════════════════════════════════
# ANY.RUN: app.any.run (interactive!)
# - Upload file → runs in VM
# - See processes, registry, network in REAL TIME
# - Interactive: can type, click!
# - Free tier: public samples

# Triage: tria.ge
# - Fast automated analysis
# - Good network analysis
# - YARA detection

# JoeSandbox: joesandbox.com
# - Very detailed report
# - Behavior analysis
# - IOC extraction

# VirusTotal (multi-engine AV + sandbox):
# virustotal.com → scan file / URL / hash
# Community comments often valuable!

# Hybrid Analysis: hybrid-analysis.com
# - CrowdStrike Falcon sandbox
# - YARA-compatible IOCs

# ══════════════════════════════════════
# CUCKOO SANDBOX (SELF-HOSTED)
# ══════════════════════════════════════
# Install (complex, Docker recommended):
git clone https://github.com/cuckoosandbox/cuckoo
pip install cuckoo

# Or Docker version:
git clone https://github.com/blacktop/docker-cuckoo
cd docker-cuckoo && docker-compose up

# Submit sample:
cuckoo submit malware.exe
cuckoo submit --url http://malicious.com

# View report:
http://localhost:8000  # web interface

# Reports include:
# - Process tree
# - API calls
# - Network
# - Dropped files
# - Memory dumps
# - Screenshots
```

---

## 📝 YARA Rule Writing

```bash
# YARA: Pattern matching for malware families
# "If file contains X AND Y AND Z → it's FamilyName"

# ══════════════════════════════════════
# YARA RULE SYNTAX
# ══════════════════════════════════════
cat > ransomware.yar << 'EOF'
rule Ransomware_WannaCry {
    meta:
        description = "WannaCry Ransomware"
        author = "Your Name"
        date = "2024-01-01"
        reference = "https://..."

    strings:
        $wannacry1 = "WANNACRY" nocase      // string match
        $wannacry2 = { 57 41 4E 4E 41 43 52 59 } // hex bytes
        $url = "http://www.iuqerfsodp9ifjaposdfjhgosurijfaewrwergwea.com"
        $msg = "Ooops, your files have been encrypted!" wide

        // Regex:
        $btc_addr = /1[13][a-km-zA-HJ-NP-Z0-9]{25,34}/

    condition:
        2 of ($wannacry*) and $url
        // or: all of them
        // or: any of ($wannacry*, $url)
        // or: filesize < 5MB and $wannacry1 at 0
}
EOF

# ══════════════════════════════════════
# SCAN WITH YARA
# ══════════════════════════════════════
yara ransomware.yar malware.exe       # scan file
yara -r ransomware.yar /path/to/dir/ # recursive scan
yara ransomware.yar -p 4 /samples/   # 4 threads

# ══════════════════════════════════════
# YARA RULE CONDITIONS
# ══════════════════════════════════════
# all of them                = all strings must match
# any of them                = any one must match
# 2 of ($s*)                 = 2 of strings starting with $s
# $s1 at 0                   = $s1 at file start
# $s1 in (0..100)            = in first 100 bytes
# $s1 before $s2             = $s1 appears before $s2
# filesize < 1MB             = file size condition
# pe.imphash() == "abc..."   = PE import hash
# pe.is_dll()                = is a DLL
# pe.sections[0].name == ".text"  = section name

# ══════════════════════════════════════
# YARAIFY (generate from sample)
# ══════════════════════════════════════
# YARAify: yaraify.abuse.ch → submit sample → get YARA rule suggestion

# yarGen (automated rule generation):
pip3 install yarGen
python3 yarGen.py -m /path/to/malware/ -o generated_rules.yar
```

---

## 🔭 IOC Extraction

```bash
# IOC = Indicator of Compromise
# Used to detect malware infections in environments

# Types of IOCs:
# - File hashes (MD5, SHA256)
# - File names / paths
# - Registry keys
# - Network: IPs, domains, URLs
# - Mutex names
# - User-agent strings

# ══════════════════════════════════════
# IOC EXTRACTION TOOLS
# ══════════════════════════════════════
# IOCExtract (regex-based):
pip3 install ioc-extractor
ioc-extractor strings.txt   # extract URLs, IPs, hashes from text

# CAPA (behavioral IOCs):
pip3 install capa
capa malware.exe  # Shows: what capabilities does the malware have?
# Output: T1059 - Command and Scripting Interpreter, etc.

# Manalyze:
# ~/manalyze/bin/manalyze malware.exe

# ══════════════════════════════════════
# THREAT INTEL LOOKUP
# ══════════════════════════════════════
# VirusTotal API:
VT_KEY="your_api_key"
curl "https://www.virustotal.com/api/v3/files/HASH" \
    -H "x-apikey: $VT_KEY"

# AlienVault OTX:
# otx.alienvault.com/browse/pulses

# MISP (Malware Info Sharing Platform):
# Self-hosted threat intel platform

# Abuse.ch feeds:
# bazaar.abuse.ch/browse/   → current malware
# URLhaus: urlhaus.abuse.ch → malicious URLs
# Feodo tracker: feodotracker.abuse.ch → botnet IPs
```

---

## 📊 Common Malware Analysis: Ransomware

```python
# Common ransomware behaviors to look for:

analysis_checklist = {
    "file_operations": [
        "Enumerate user files (FindFirstFile/FindNextFile)",
        "Read file content (ReadFile)",
        "Encrypt content (CryptEncrypt or custom)",
        "Write encrypted back (WriteFile)",
        "Delete original (DeleteFile) or just overwrite",
        "Drop ransom note (CreateFile + WriteFile)"
    ],
    "persistence": [
        "Add to Run key (RegSetValueEx)",
        "Scheduled task (schtasks /create)",
        "Startup folder copy"
    ],
    "network": [
        "Public IP discovery (api.ipify.org)",
        "Key exchange with C2",
        "Victim ID registration",
        "Payment site URL in ransom note"
    ],
    "shadow_copies": [
        "vssadmin delete shadows /all /quiet",
        "wmic shadowcopy delete",
        "Prevent recovery!"
    ],
    "lateral_movement": [
        "SMB shares enumeration (NetShareEnum)",
        "Spread to network shares"
    ]
}

# Behavioral analysis priorities:
print("1. Check network: What C2 does it phone home to?")
print("2. Check persistence: How does it survive reboot?")
print("3. Check file ops: What file extensions does it target?")
print("4. Check crypto: What key exchange? (weak = decryptable!)")
```

---

## 🎩 Pro Tips

```bash
# Tip 1: Flare-VM (Windows analysis toolkit)
# github.com/mandiant/flare-vm
# One-click install of all analysis tools on Windows

# Tip 2: REMnux (Linux analysis distro)
# remux.org → pre-installed all Linux tools
# Download OVA and import to VirtualBox

# Tip 3: VirusTotal BEFORE analysis
# Always check hash first — may already be analyzed!
sha256sum malware.exe | awk '{print $1}' > hash.txt
# Search on virustotal.com

# Tip 4: Memory analysis
# Dump VM memory while malware running:
# Volatility3: memory forensics
pip3 install volatility3
vol -f memory.dmp windows.pslist    # process list
vol -f memory.dmp windows.netscan   # network connections
vol -f memory.dmp windows.malfind   # find injected code!

# Tip 5: Don't run unknown malware outside VM!
# Even in VM: disable shared folders + clipboard sharing

# Tip 6: Community resources
# MalwareBazaar: bazaar.abuse.ch (real malware samples)
# theZoo: github.com/ytisf/theZoo (archived samples)
# ANY.RUN shared: app.any.run/tasks/public
```

---

## ✅ চেকলিস্ট

- [ ] Isolated analysis VM সেটআপ করেছি (snapshot নিয়েছি)
- [ ] Static analysis করেছি: strings, PE imports, entropy
- [ ] ProcMon দিয়ে dynamic behavior ক্যাপচার করেছি
- [ ] Regshot দিয়ে registry changes দেখেছি
- [ ] Wireshark দিয়ে network traffic ক্যাপচার করেছি
- [ ] ANY.RUN-এ sample submit করে report দেখেছি
- [ ] Custom YARA rule লিখেছি এবং scan করেছি
- [ ] IOC extract করেছি এবং VirusTotal-এ check করেছি
