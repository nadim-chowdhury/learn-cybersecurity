# ক্লাস ১৪: নেটওয়ার্ক স্ক্যানিং ও এনিউমারেশন 🔍

## 📌 এই ক্লাসে যা শিখবেন

- স্ক্যানিং মেথডলজি
- Nmap অ্যাডভান্সড টেকনিক
- সার্ভিস এনিউমারেশন (SMB, FTP, SSH, HTTP, DNS)
- Masscan ও Rustscan
- NSE Scripts
- এনিউমারেশন অটোমেশন

---

## ১. স্ক্যানিং মেথডলজি

```
ধাপ ১: Host Discovery → কোন কোন হোস্ট অ্যাক্টিভ?
ধাপ ২: Port Scanning → কোন কোন পোর্ট খোলা?
ধাপ ৩: Service Detection → কোন সার্ভিস চলছে?
ধাপ ৪: OS Detection → কোন OS চলছে?
ধাপ ৫: Vulnerability Scanning → কোন দুর্বলতা আছে?
ধাপ ৬: Enumeration → বিস্তারিত তথ্য সংগ্রহ
```

---

## ২. Nmap অ্যাডভান্সড

### Host Discovery

```bash
# Ping sweep
nmap -sn 192.168.56.0/24

# ARP scan (লোকাল নেটওয়ার্ক)
nmap -PR 192.168.56.0/24

# TCP SYN ping
nmap -PS80,443 192.168.56.0/24

# No ping (ফায়ারওয়াল বাইপাস)
nmap -Pn 192.168.56.102
```

### Scan Types

```bash
# SYN Scan (স্টেলথ, ডিফল্ট)
nmap -sS 192.168.56.102

# TCP Connect (full connection)
nmap -sT 192.168.56.102

# UDP Scan
nmap -sU --top-ports 20 192.168.56.102

# FIN/Xmas/Null Scan (ফায়ারওয়াল বাইপাস)
nmap -sF 192.168.56.102
nmap -sX 192.168.56.102
nmap -sN 192.168.56.102

# Version Detection
nmap -sV --version-intensity 5 192.168.56.102

# Aggressive scan
nmap -A -T4 -p- 192.168.56.102
```

### NSE Scripts (Nmap Scripting Engine)

```bash
# ক্যাটাগরি অনুযায়ী
nmap --script auth 192.168.56.102       # Auth সম্পর্কিত
nmap --script vuln 192.168.56.102       # Vulnerability
nmap --script exploit 192.168.56.102    # Exploitation
nmap --script discovery 192.168.56.102  # Discovery

# নির্দিষ্ট স্ক্রিপ্ট
nmap --script smb-enum-shares 192.168.56.102
nmap --script http-enum 192.168.56.102
nmap --script ftp-anon 192.168.56.102
nmap --script ssh-brute 192.168.56.102
nmap --script dns-zone-transfer --script-args dns-zone-transfer.domain=target.com -p 53 ns.target.com
```

---

## ৩. সার্ভিস এনিউমারেশন

### FTP (Port 21)

```bash
# Anonymous login চেক
ftp 192.168.56.102
# Username: anonymous, Password: (blank)

# Nmap script
nmap --script ftp-anon,ftp-bounce,ftp-syst 192.168.56.102 -p 21

# Brute force
hydra -l admin -P /usr/share/wordlists/rockyou.txt ftp://192.168.56.102
```

### SSH (Port 22)

```bash
# Banner grab
nc 192.168.56.102 22

# Brute force
hydra -l root -P /usr/share/wordlists/rockyou.txt ssh://192.168.56.102

# Nmap scripts
nmap --script ssh-auth-methods,ssh2-enum-algos 192.168.56.102 -p 22
```

### SMB (Port 139/445)

```bash
# SMB Enumeration
smbclient -L //192.168.56.102 -N     # শেয়ার লিস্ট
smbmap -H 192.168.56.102              # শেয়ার পারমিশন
enum4linux -a 192.168.56.102          # সম্পূর্ণ এনিউমারেশন

# Nmap SMB scripts
nmap --script smb-enum-shares,smb-enum-users,smb-os-discovery 192.168.56.102 -p 445

# SMB শেয়ারে কানেক্ট
smbclient //192.168.56.102/share_name -N
```

### HTTP (Port 80/443)

```bash
# ডিরেক্টরি ব্রুট ফোর্স
gobuster dir -u http://192.168.56.102 -w /usr/share/wordlists/dirb/common.txt -x php,txt,html
feroxbuster -u http://192.168.56.102 -w /usr/share/seclists/Discovery/Web-Content/common.txt

# Nikto স্ক্যান
nikto -h http://192.168.56.102

# Technology detection
whatweb http://192.168.56.102
```

### DNS (Port 53)

```bash
# Zone Transfer
dig axfr @ns.target.com target.com
host -l target.com ns.target.com

# DNS Enumeration
dnsenum target.com
dnsrecon -d target.com
fierce --domain target.com
```

### SNMP (Port 161)

```bash
# Community string brute force
onesixtyone -c /usr/share/seclists/Discovery/SNMP/common-snmp-community-strings.txt 192.168.56.102

# SNMP Walk
snmpwalk -v2c -c public 192.168.56.102
```

---

## ৪. দ্রুত স্ক্যানার

### Masscan

```bash
# সবচেয়ে দ্রুত পোর্ট স্ক্যানার
masscan 192.168.56.0/24 -p0-65535 --rate 1000

# তারপর Nmap দিয়ে বিস্তারিত
nmap -sV -sC -p <open_ports> 192.168.56.102
```

### Rustscan

```bash
# Rust-based দ্রুত স্ক্যানার
rustscan -a 192.168.56.102 -- -sV -sC
```

---

## ৫. ল্যাব অনুশীলন

### ল্যাব: Metasploitable 2 সম্পূর্ণ এনিউমারেশন

```bash
# Step 1: পোর্ট স্ক্যান
nmap -sV -sC -A -p- 192.168.56.102 -oN full_scan.txt

# Step 2: প্রতিটি ওপেন সার্ভিস এনিউমারেট করুন
# FTP, SSH, Telnet, SMTP, HTTP, SMB, MySQL ইত্যাদি

# Step 3: রেজাল্ট ডকুমেন্ট করুন
# কোন সার্ভিস, কোন ভার্সন, কোন দুর্বলতা
```

---

## ✅ চেকলিস্ট

- [ ] Nmap এর বিভিন্ন scan type জানি
- [ ] NSE Scripts ব্যবহার করতে পারি
- [ ] FTP, SSH, SMB, HTTP, DNS এনিউমারেশন পারি
- [ ] Gobuster/Feroxbuster ব্যবহার করতে পারি
- [ ] Metasploitable 2 সম্পূর্ণ এনিউমারেট করেছি

---

[⬅️ আগের ক্লাস](class-13.md) | [➡️ পরবর্তী ক্লাস: ক্লাস ১৫ — ভালনারেবিলিটি অ্যাসেসমেন্ট](class-15.md)
