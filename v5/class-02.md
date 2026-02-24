# ক্লাস ০২: Nmap Mastery — Scanning, NSE Scripts, Timing, Evasion 🗺️

> **লেভেল:** Intermediate | **সময়:** ৩ ঘণ্টা | **পূর্বশর্ত:** ক্লাস ০১ সম্পন্ন

---

## 🎯 এই ক্লাসে যা শিখব

- Nmap এর সব scan type ও কখন কোনটি ব্যবহার করব
- NSE (Nmap Scripting Engine) — scripts ব্যবহার ও লেখা
- Timing templates ও performance tuning
- Output formats ও parsing
- Firewall/IDS evasion techniques
- Practical recon workflow
- Rustscan (faster alternative)

---

## 🔍 Nmap Scan Types — কখন কোনটি?

```bash
# ══════════════════════════════════════
# HOST DISCOVERY (প্রথমে কোন host আছে?)
# ══════════════════════════════════════

# Ping scan only (no port scan)
nmap -sn 192.168.1.0/24
# -sn = no port scan, just host discovery
# Result: কোন কোন IP up আছে

# Aggressive host discovery (firewall থাকলে)
nmap -sn -PS22,80,443 -PE -PP 192.168.1.0/24
# -PS = TCP SYN ping to ports
# -PE = ICMP echo
# -PP = ICMP timestamp

# ARP scan (Local network → fastest)
nmap -sn --send-eth 192.168.1.0/24
# ARP দিয়ে scan, ICMP block থাকলেও কাজ করে

# ══════════════════════════════════════
# PORT SCANNING TYPES
# ══════════════════════════════════════

# Default scan (SYN scan, root প্রয়োজন)
sudo nmap -sS 10.10.10.1
# SYN → SYN-ACK → RST (stealthy, half-open)

# TCP Connect scan (root ছাড়া)
nmap -sT 10.10.10.1
# Full TCP handshake → logs-এ ধরা পড়তে পারে

# UDP scan (ধীর, কিন্তু important)
sudo nmap -sU -p 53,67,68,69,123,161,500 10.10.10.1
# UDP services: DNS(53), SNMP(161), DHCP(67/68)

# Version detection
nmap -sV 10.10.10.1
# Service version fingerprint করে

# OS detection
sudo nmap -O 10.10.10.1
# TTL, TCP window size থেকে OS guess করে

# Script scan (default scripts)
nmap -sC 10.10.10.1
# /usr/share/nmap/scripts/default/ চালায়

# Aggressive scan (all-in-one)
sudo nmap -A 10.10.10.1
# = -sV -sC -O --traceroute

# All ports (65535)
nmap -p- 10.10.10.1
# সময় লাগে! Fast করতে:
nmap -p- --min-rate 5000 10.10.10.1
```

---

## 📊 Practical Scan Workflow (Real Engagement)

```bash
# ══════════════════════════════════════
# STEP 1: পাওয়া গেলে fast broad scan দিন
# ══════════════════════════════════════
TARGET="10.10.10.1"

# সব 65535 port দ্রুত check করুন (SYN, no service detect)
sudo nmap -p- --min-rate 10000 -oA ports_$TARGET $TARGET
# --min-rate 10000 = প্রতি সেকেন্ড কমপক্ষে 10000 packet

# অথবা rustscan দিয়ে (অনেক faster!)
rustscan -a $TARGET --ulimit 5000 -- -sV -sC -oA rustscan_$TARGET

# ══════════════════════════════════════
# STEP 2: শুধু open ports-এ detailed scan
# ══════════════════════════════════════

# প্রথম scan থেকে open ports বের করুন
PORTS=$(grep "open" ports_${TARGET}.gnmap | grep -oP '\d+(?=/open)' | paste -sd,)
echo "Open ports: $PORTS"

# ঐ ports-এ service + script scan
sudo nmap -p$PORTS -sV -sC --script=vuln -oA detailed_$TARGET $TARGET

# ══════════════════════════════════════
# STEP 3: Results analyze করুন
# ══════════════════════════════════════
cat detailed_$TARGET.nmap
```

---

## 📝 Output Formats

```bash
# -oN : Normal (human readable)
# -oX : XML (machine readable, used by other tools)
# -oG : Grepable (easy grep/awk)
# -oA : All three at once (BEST PRACTICE!)

nmap -sV -oA scan_result $TARGET
# Creates: scan_result.nmap, scan_result.xml, scan_result.gnmap

# Extract info from grepable output
grep "80/open" scan_result.gnmap | awk '{print $2}'  # hosts with port 80
grep "open" scan_result.gnmap | grep -v "#"          # all open ports

# Convert XML to HTML report
xsltproc scan_result.xml -o report.html
firefox report.html

# Parse with python
python3 << 'EOF'
import xml.etree.ElementTree as ET

tree = ET.parse('scan_result.xml')
root = tree.getroot()

for host in root.findall('.//host'):
    ip = host.find('.//address[@addrtype="ipv4"]').get('addr')
    for port in host.findall('.//port[@protocol="tcp"]'):
        state = port.find('state').get('state')
        if state == 'open':
            portid = port.get('portid')
            service = port.find('service')
            name = service.get('name', '') if service is not None else ''
            version = service.get('version', '') if service is not None else ''
            print(f"{ip}:{portid} — {name} {version}")
EOF
```

---

## 🔧 NSE Scripts — Nmap Scripting Engine

```bash
# Scripts কোথায়?
ls /usr/share/nmap/scripts/ | wc -l   # 600+ scripts!

# Category অনুযায়ী scripts
nmap --script-help all | grep -A2 "Categories:"

# ══════════════════════════════════════
# Script categories:
# auth      → authentication testing
# brute     → brute force attacks
# default   → -sC দিলে এগুলো চলে
# discovery → info gathering
# exploit   → exploitation
# fuzzer    → fuzzing
# intrusive → potentially harmful
# malware   → malware detection
# safe      → safe to run
# version   → service detection
# vuln      → vulnerability detection
# ══════════════════════════════════════

# Specific script চালান
nmap --script=http-title -p80 $TARGET

# Multiple scripts
nmap --script="http-*" -p80,443 $TARGET  # সব http scripts

# Script with arguments
nmap --script=http-brute --script-args \
  userdb=/usr/share/wordlists/metasploit/unix_users.txt,\
  passdb=/usr/share/wordlists/rockyou.txt \
  -p80 $TARGET

# ══════════════════════════════════════
# Most Useful Scripts by Service
# ══════════════════════════════════════

# HTTP/HTTPS
nmap --script=http-headers,http-methods,http-robots.txt,\
  http-sitemap-generator,http-enum,\
  http-sql-injection,http-xssed \
  -p80,443,8080,8443 $TARGET

# SMB (Windows file sharing)
nmap --script=smb-enum-shares,smb-enum-users,smb-vuln-ms17-010,\
  smb-security-mode,smb-os-discovery,smb2-security-mode \
  -p445 $TARGET
# smb-vuln-ms17-010 = EternalBlue (WannaCry)!

# FTP
nmap --script=ftp-anon,ftp-bounce,ftp-brute,ftp-syst \
  -p21 $TARGET
# ftp-anon: anonymous login check করে

# SSH
nmap --script=ssh-auth-methods,ssh-brute,ssh-hostkey,ssh2-enum-algos \
  -p22 $TARGET

# MySQL/MSSQL/PostgreSQL
nmap --script=mysql-info,mysql-empty-password,mysql-enum,\
  mysql-brute,mysql-databases,mysql-users \
  -p3306 $TARGET

nmap --script=ms-sql-info,ms-sql-empty-password,ms-sql-xp-cmdshell \
  -p1433 $TARGET

# SNMP (UDP!)
sudo nmap -sU --script=snmp-brute,snmp-info,snmp-interfaces,\
  snmp-sysdescr,snmp-win32-users \
  -p161 $TARGET

# DNS
nmap --script=dns-zone-transfer,dns-recursion,dns-brute \
  -p53 $TARGET

# Vulnerability scan
nmap --script=vuln -p- $TARGET   # সব vuln scripts
```

---

## 🔥 NSE Script লেখা (Custom)

```lua
-- /usr/share/nmap/scripts/my-banner-grab.nse
-- নিজের NSE script তৈরি করুন

description = [[
Custom banner grabber — TCP port-এ connect করে banner collect করে।
]]

-- Script metadata
categories = {"discovery", "safe"}

-- Required libraries
local nmap = require "nmap"
local shortport = require "shortport"
local comm = require "comm"
local stdnse = require "stdnse"

-- কোন port-এ চলবে?
portrule = shortport.port_or_service(
  {21, 22, 23, 25, 80, 110, 143, 443},
  {"ftp", "ssh", "telnet", "smtp", "http", "pop3", "imap", "https"}
)

-- Main function
action = function(host, port)
  -- Connect করুন
  local socket = nmap.new_socket()
  socket:set_timeout(3000)

  local status, err = socket:connect(host.ip, port.number)
  if not status then
    return nil
  end

  -- Banner read করুন
  local status2, data = socket:receive_lines(1)
  socket:close()

  if status2 then
    -- Clean করুন ও return করুন
    data = data:gsub("\r\n", " "):gsub("\n", " ")
    return stdnse.format_output(true, "Banner: " .. data)
  end
end

-- Run: nmap --script=my-banner-grab -p21,22 TARGET
```

---

## ⚡ Timing Templates ও Performance

```bash
# -T0: Paranoid (IDS bypass, অনেক ধীর)
#   5 min between probes
# -T1: Sneaky (IDS evasion, ধীর)
#   15 sec between probes
# -T2: Polite (bandwidth conscious)
#   0.4 sec between probes
# -T3: Normal (default)
# -T4: Aggressive (fast networks) ← CTF/Lab এ ব্যবহার করুন
# -T5: Insane (very fast, may miss)

# Performance tuning (fine-grained)
nmap -p- \
  --min-rate 5000 \        # কমপক্ষে 5000 packets/sec
  --max-retries 1 \        # retry কম করুন
  --min-parallelism 100 \  # parallel probes
  -T4 \
  $TARGET

# Bandwidth control
nmap --max-rate 100 $TARGET   # 100 packets/sec max (stealth)
```

---

## 🕵️ Firewall ও IDS Evasion

```bash
# ══════════════════════════════════════
# TECHNIQUE 1: Fragment packets (IDS bypass)
# ══════════════════════════════════════
sudo nmap -f $TARGET        # 8-byte fragments
sudo nmap -ff $TARGET       # 16-byte fragments
sudo nmap --mtu 24 $TARGET  # Custom MTU (multiple of 8)

# ══════════════════════════════════════
# TECHNIQUE 2: Decoy scanning
# (multiple fake source IPs)
# ══════════════════════════════════════
sudo nmap -D RND:10 $TARGET         # 10 random decoys
sudo nmap -D 1.2.3.4,5.6.7.8,ME $TARGET  # specific decoys + real

# ══════════════════════════════════════
# TECHNIQUE 3: Source port manipulation
# ══════════════════════════════════════
sudo nmap --source-port 53 $TARGET  # DNS port থেকে (firewall allow করে)
sudo nmap --source-port 80 $TARGET  # HTTP port থেকে

# ══════════════════════════════════════
# TECHNIQUE 4: Slow scan (rate limit)
# ══════════════════════════════════════
nmap -T0 --max-rate 1 $TARGET  # 1 packet/sec (IDS threshold এর নিচে)

# ══════════════════════════════════════
# TECHNIQUE 5: Idle/Zombie scan
# (আপনার IP expose হয় না!)
# ══════════════════════════════════════
sudo nmap -sI zombie_host $TARGET
# zombie_host: low traffic machine (printer, IoT)

# ══════════════════════════════════════
# TECHNIQUE 6: Data length padding
# ══════════════════════════════════════
nmap --data-length 25 $TARGET  # random data append করে signature ভাঙে

# ══════════════════════════════════════
# TECHNIQUE 7: MAC address spoofing
# ══════════════════════════════════════
sudo nmap --spoof-mac Apple $TARGET  # Apple MAC prefix ব্যবহার করে
sudo nmap --spoof-mac 0 $TARGET      # Random MAC
```

---

## ⚡ RustScan — Nmap এর চেয়ে ১০০x দ্রুত

```bash
# Install
wget https://github.com/RustScan/RustScan/releases/latest/download/rustscan_2.3.0_amd64.deb
sudo dpkg -i rustscan_2.3.0_amd64.deb

# Basic usage
rustscan -a $TARGET                    # Default scan
rustscan -a $TARGET -p 1-10000        # Port range
rustscan -a $TARGET --ulimit 5000     # More open files (faster)
rustscan -a 192.168.1.0/24           # Network scan

# RustScan → Nmap pipeline (best combo!)
rustscan -a $TARGET --ulimit 5000 -- -sV -sC -oA full_scan
# '--' এর পরে সব argument Nmap-এ যাবে

# Multiple targets
rustscan -a 192.168.1.1,192.168.1.2,192.168.1.3

# From file
rustscan -a $(cat targets.txt | tr '\n' ',')
```

---

## 🎩 Pro Tips

```bash
# Tip 1: সবসময় -oA দিয়ে output save করুন
nmap -sV -oA scan_$(date +%Y%m%d)_$TARGET $TARGET

# Tip 2: Specific vuln check করুন (targeted)
nmap --script=smb-vuln-ms17-010 -p445 $TARGET
nmap --script=http-shellshock -p80 $TARGET
nmap --script=ssl-heartbleed -p443 $TARGET

# Tip 3: Script args help
nmap --script-help http-brute

# Tip 4: Network sweep quick
nmap -sn 10.10.10.0/24 | grep "Nmap scan report" | awk '{print $NF}'

# Tip 5: NSE script update
sudo nmap --script-updatedb

# Tip 6: Service version intensity
nmap -sV --version-intensity 9 $TARGET  # Maximum fingerprinting (9)
nmap -sV --version-light $TARGET        # Faster, less accurate

# Tip 7: Reason দেখুন — কেন port open/closed?
nmap --reason -p80 $TARGET

# Tip 8: Traceroute + OS
nmap -A --traceroute $TARGET
```

---

## 🧪 Lab Practice

```bash
# Lab 1: চালু করুন Metasploitable 3 VM
# আপনার network-এ find করুন
nmap -sn 192.168.1.0/24

# Lab 2: ঐ target-এ full recon
TARGET="<metasploitable_ip>"
rustscan -a $TARGET --ulimit 5000 -- -sV -sC -A -oA lab_$(date +%Y%m%d)
cat lab_*.nmap

# Lab 3: SMB vulnerability check
nmap --script=smb-vuln-ms17-010,smb-security-mode -p445 $TARGET

# Lab 4: HTTP enumeration
nmap --script=http-enum,http-robots.txt,http-title,http-headers -p80 $TARGET

# Lab 5: All vulnerabilities
nmap --script=vuln -p- $TARGET | tee vuln_scan.txt
```

---

## ✅ চেকলিস্ট

- [ ] SYN, TCP Connect, UDP scan-এর পার্থক্য বুঝেছি
- [ ] `-p-`, `-sV`, `-sC`, `-A` flag জানি
- [ ] Practical scan workflow (3-step) করতে পারি
- [ ] NSE scripts ব্যবহার করতে পারি (HTTP, SMB, FTP)
- [ ] Output XML parse করতে পারি
- [ ] Firewall evasion techniques জানি (decoy, fragment)
- [ ] RustScan install করে ব্যবহার করেছি
- [ ] একটি Lab target-এ full Nmap recon করেছি
