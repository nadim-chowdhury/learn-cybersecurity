# ক্লাস ১৫: ভালনারেবিলিটি অ্যাসেসমেন্ট 🔎

## 📌 এই ক্লাসে যা শিখবেন

- ভালনারেবিলিটি অ্যাসেসমেন্ট মেথডলজি
- Nessus, OpenVAS ব্যবহার
- ম্যানুয়াল ভালনারেবিলিটি রিসার্চ
- CVE ডেটাবেস ও Searchsploit
- রিপোর্টিং

---

## ১. ভালনারেবিলিটি অ্যাসেসমেন্ট কী?

সিস্টেম, নেটওয়ার্ক বা অ্যাপ্লিকেশনের দুর্বলতা **চিহ্নিত, শ্রেণীবদ্ধ ও অগ্রাধিকার নির্ধারণ** করার প্রক্রিয়া।

```
VA vs Pentest:
├── VA → শুধু দুর্বলতা খুঁজে বের করা
└── Pentest → দুর্বলতা exploit করে প্রমাণ করা

VA প্রক্রিয়া:
১. Scope নির্ধারণ
২. Information Gathering
৩. Vulnerability Scanning
৪. Analysis ও Validation
৫. Reporting ও Remediation
```

---

## ২. Nessus (সবচেয়ে জনপ্রিয় VA Scanner)

### ইনস্টলেশন

```bash
# https://www.tenable.com/products/nessus/nessus-essentials থেকে ডাউনলোড
# Nessus Essentials ফ্রি (১৬টি IP স্ক্যান)

# ইনস্টল
sudo dpkg -i Nessus-*.deb
sudo systemctl start nessusd
# Browser: https://localhost:8834
```

### স্ক্যান পদ্ধতি

```
Scan Types:
├── Basic Network Scan → সাধারণ নেটওয়ার্ক স্ক্যান
├── Advanced Scan → কাস্টম কনফিগারেশন
├── Web Application → ওয়েব অ্যাপ স্ক্যান
├── Credentialed Scan → লগইন credentials সহ (বেশি সঠিক)
└── Compliance Scan → পলিসি কমপ্লায়েন্স চেক
```

---

## ৩. OpenVAS (ফ্রি বিকল্প)

```bash
# Kali তে ইনস্টল
sudo apt install openvas -y
sudo gvm-setup
sudo gvm-start

# Browser: https://localhost:9392
# Credentials: admin / (setup এ দেওয়া password)
```

---

## ৪. ম্যানুয়াল Vulnerability Research

### Searchsploit (Exploit-DB অফলাইন)

```bash
# সার্চ
searchsploit vsftpd 2.3.4
searchsploit apache 2.4
searchsploit wordpress 5.0

# Exploit দেখুন
searchsploit -x exploits/unix/remote/12345.py

# Exploit কপি
searchsploit -m exploits/unix/remote/12345.py
```

### অনলাইন রিসোর্স

```
├── NVD (nvd.nist.gov) → National Vulnerability Database
├── CVE (cve.mitre.org) → CVE catalog
├── Exploit-DB (exploit-db.com) → Exploit Database
├── VulnHub (vulnhub.com) → Vulnerable VMs
├── Packet Storm (packetstormsecurity.com) → Security tools/exploits
└── GitHub → PoC (Proof of Concept) exploits
```

---

## ৫. Vulnerability Scoring

### CVSS v3.1 (Common Vulnerability Scoring System)

```
Score Ranges:
├── 0.0       → None
├── 0.1 - 3.9 → Low
├── 4.0 - 6.9 → Medium
├── 7.0 - 8.9 → High
└── 9.0 - 10.0 → Critical

Metrics:
├── Attack Vector (AV) → Network/Adjacent/Local/Physical
├── Attack Complexity (AC) → Low/High
├── Privileges Required (PR) → None/Low/High
├── User Interaction (UI) → None/Required
├── Scope (S) → Changed/Unchanged
├── Confidentiality (C) → None/Low/High
├── Integrity (I) → None/Low/High
└── Availability (A) → None/Low/High
```

---

## ৬. ল্যাব অনুশীলন

### ল্যাব: Metasploitable 2 Vulnerability Assessment

```bash
# Step 1: Nmap দিয়ে সার্ভিস detect
nmap -sV -sC -A 192.168.56.102 -oN initial_scan.txt

# Step 2: প্রতিটি সার্ভিসের ভার্সন নোট করুন
# Step 3: Searchsploit দিয়ে exploit খুঁজুন
searchsploit vsftpd 2.3.4
searchsploit samba 3.0

# Step 4: Nessus/OpenVAS দিয়ে অটোমেটেড স্ক্যান
# Step 5: Findings রিপোর্ট তৈরি করুন
```

### সিম্পল VA রিপোর্ট ফরম্যাট

```markdown
# Vulnerability Assessment Report

## Target: 192.168.56.102

## Date: YYYY-MM-DD

### Critical Findings

| #   | Vulnerability         | CVSS | Service  | Remediation |
| --- | --------------------- | ---- | -------- | ----------- |
| 1   | vsftpd 2.3.4 Backdoor | 10.0 | FTP/21   | আপডেট করুন  |
| 2   | Unreal IRCd Backdoor  | 10.0 | IRC/6667 | আপডেট করুন  |

### High Findings

...

### Recommendations

1. সকল সফটওয়্যার আপডেট করুন
2. অপ্রয়োজনীয় সার্ভিস বন্ধ করুন
3. ফায়ারওয়াল কনফিগার করুন
```

---

## ✅ চেকলিস্ট

- [ ] VA ও Pentest এর পার্থক্য বুঝি
- [ ] Nessus বা OpenVAS ব্যবহার করতে পারি
- [ ] Searchsploit দিয়ে exploit খুঁজতে পারি
- [ ] CVSS স্কোরিং বুঝি
- [ ] একটি VA রিপোর্ট লিখতে পারি

---

**🎉 ফেজ ২ সম্পন্ন! এখন ওয়েব অ্যাপ্লিকেশন সিকিউরিটিতে যাওয়ার সময়!**

---

[⬅️ আগের ক্লাস](class-14.md) | [➡️ পরবর্তী ক্লাস: ক্লাস ১৬ — ওয়েব অ্যাপ্লিকেশন আর্কিটেকচার](class-16.md)
