# � Cybersecurity Master Book v3 — Elite Level

> **লক্ষ্য:** World-Class Offensive Security Professional হওয়া  
> **ভাষা:** বাংলা | **লেভেল:** Master → Elite  
> **পূর্বশর্ত:** v1 ও v2 সম্পন্ন করুন

---

## 🎯 এই বই কার জন্য?

এই v3 বই তাদের জন্য যারা:

- v1 ও v2 শেষ করেছেন
- Real-world penetration testing করতে চান
- Bug Bounty বা Red Team career করতে চান
- Zero-day research করতে আগ্রহী
- World-class cybersecurity expert হতে চান

---

## 📚 ক্লাস তালিকা

### 🔴 Exploit Development

| #                 | বিষয়                                         | লেভেল  |
| ----------------- | --------------------------------------------- | ------ |
| [01](class-01.md) | Advanced Buffer Overflow — ASLR/NX/PIE Bypass | Master |
| [02](class-02.md) | ROP Chains — Return Oriented Programming      | Master |
| [03](class-03.md) | Heap Exploitation — UAF, Double Free, Tcache  | Elite  |
| [04](class-04.md) | Browser Exploitation — V8 Type Confusion      | Elite  |
| [05](class-05.md) | Linux Kernel LPE — Dirty COW, UAF, eBPF       | Elite  |

### � Reverse Engineering ও Malware

| #                 | বিষয়                                       | লেভেল  |
| ----------------- | ------------------------------------------- | ------ |
| [06](class-06.md) | IDA Pro ও Ghidra Mastery                    | Master |
| [07](class-07.md) | Windows Internals for Hackers               | Master |
| [08](class-08.md) | Advanced Malware Analysis — Unpacking, APT  | Master |
| [09](class-09.md) | Custom C2 Framework Development (Go)        | Elite  |
| [10](class-10.md) | AV/EDR Evasion — Syscalls, AMSI, ETW Bypass | Elite  |

### �️ Advanced Web ও API

| #                 | বিষয়                                         | লেভেল  |
| ----------------- | --------------------------------------------- | ------ |
| [11](class-11.md) | Deserialization, SSTI, XXE, Request Smuggling | Master |
| [12](class-12.md) | OAuth 2.0, JWT ও SSO Attack Techniques        | Master |
| [13](class-13.md) | GraphQL ও Modern API Security                 | Master |
| [14](class-14.md) | Advanced SQL Injection — Blind, OOB, NoSQL    | Master |
| [15](class-15.md) | Race Conditions ও Business Logic Exploits     | Master |

### ☁️ Cloud Security

| #                 | বিষয়                                  | লেভেল  |
| ----------------- | -------------------------------------- | ------ |
| [16](class-16.md) | AWS Pentesting — IAM, S3, Lambda, IMDS | Master |
| [17](class-17.md) | Azure ও GCP Hacking — Identity Attacks | Master |
| [18](class-18.md) | Kubernetes Security — Container Escape | Elite  |

### 🏰 Active Directory

| #                 | বিষয়                                             | লেভেল |
| ----------------- | ------------------------------------------------- | ----- |
| [19](class-19.md) | AD Attacks — Kerberoasting, DCSync, Golden Ticket | Elite |
| [20](class-20.md) | AD Persistence — DCShadow, Diamond Ticket         | Elite |

### � Red Team ও OSINT

| #                 | বিষয়                                         | লেভেল  |
| ----------------- | --------------------------------------------- | ------ |
| [21](class-21.md) | Red Team Infrastructure, Phishing, Pivoting   | Elite  |
| [22](class-22.md) | OSINT Mastery — Google Dorking, Automation    | Master |
| [23](class-23.md) | Wireless ও IoT — WiFi, BLE, Firmware Analysis | Master |

### 🧠 Intelligence ও Cryptography

| #                 | বিষয়                                      | লেভেল  |
| ----------------- | ------------------------------------------ | ------ |
| [24](class-24.md) | Threat Intelligence ও APT Analysis         | Master |
| [25](class-25.md) | Cryptography for Hackers — Applied Attacks | Master |

### 🎯 Zero-Day ও Research

| #                 | বিষয়                                   | লেভেল |
| ----------------- | --------------------------------------- | ----- |
| [26](class-26.md) | Fuzzing ও Vulnerability Discovery       | Elite |
| [27](class-27.md) | CVE Research ও Full Exploit Development | Elite |

### 💰 Career ও Community

| #                 | বিষয়                                  | লেভেল    |
| ----------------- | -------------------------------------- | -------- |
| [28](class-28.md) | Bug Bounty Mastery — Strategy ও $100K+ | Master   |
| [29](class-29.md) | CTF Mastery ও Competitive Hacking      | Master   |
| [30](class-30.md) | Becoming World-Class — Career Roadmap  | Capstone |

---

## 🛠️ Lab Setup

```bash
# প্রয়োজনীয় tools:
sudo apt update && sudo apt install -y \
  gdb gdb-peda pwndbg \
  python3-pip radare2 \
  aircrack-ng nmap masscan \
  docker.io

pip3 install pwntools capstone ropper impacket bloodhound

# Vulnerable labs:
# ├── DVWA, bWAPP (web)
# ├── VulnHub (offline VMs)
# ├── HackTheBox (online)
# ├── CloudGoat (AWS)
# └── Kubernetes Goat
```

---

## 📈 Learning Path

```
v1 (Fundamentals) → v2 (Intermediate) → v3 (Master)
                                              ↓
                                    Bug Bounty / Red Team
                                              ↓
                                       CVE Research
                                              ↓
                                    World-Class Expert 🌟
```

---

## ⚠️ Ethics Disclaimer

এই বইয়ের সব কৌশল শুধুমাত্র **authorized testing** এর জন্য।  
CTF, Bug Bounty (in-scope), ও authorized pentesting এর বাইরে ব্যবহার **illegal**।  
**Always hack with permission. Always disclose responsibly.**

---

_v3 — 30 Advanced Classes | বাংলা | Master → Elite Level_
