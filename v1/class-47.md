# ক্লাস ৪৭: CTF (Capture The Flag) কম্পিটিশন ও প্র্যাকটিস 🏁

## 📌 এই ক্লাসে যা শিখবেন

- CTF কী ও প্রকারভেদ
- CTF ক্যাটাগরি ও টুলস
- জনপ্রিয় CTF প্ল্যাটফর্ম
- প্র্যাকটিস স্ট্র্যাটেজি

---

## ১. CTF প্রকারভেদ

```
Jeopardy Style:
├── বিভিন্ন ক্যাটাগরিতে challenges
├── প্রতিটি challenge এ flag (flag{...})
├── বেশি পয়েন্ট = বেশি কঠিন
└── সবচেয়ে সাধারণ format

Attack-Defense:
├── প্রতিটি টিমের নিজস্ব সার্ভার
├── নিজের সার্ভার defend + অন্যদের attack
└── Real-time scoring

King of the Hill:
├── একটি মেশিন control করুন
├── যে বেশিক্ষণ control রাখে সে জেতে
└── TryHackMe KOTH
```

---

## ২. CTF ক্যাটাগরি ও টুলস

### Web Exploitation

```
├── SQLi, XSS, SSRF, LFI, RFI
├── Burp Suite, browser DevTools
└── PayloadsAllTheThings (GitHub)
```

### Cryptography

```
├── RSA, AES, XOR, Hashing
├── CyberChef → encode/decode
├── RsaCtfTool → RSA attack automation
└── hashcat / john → hash cracking
```

### Binary Exploitation (Pwn)

```
├── Buffer Overflow, ROP, Format String
├── GDB + pwndbg/GEF → debugging
├── pwntools (Python) → exploit scripting
└── Ghidra → reverse engineering
```

### Reverse Engineering

```
├── x86/x64 assembly বুঝা
├── Ghidra, IDA → disassembly
├── radare2 / Cutter
├── ltrace, strace → system call trace
└── angr → symbolic execution
```

### Forensics

```
├── Disk forensics, Memory forensics, Network forensics
├── Volatility → Memory analysis
├── Autopsy → Disk forensics
├── Wireshark → Network analysis
├── Steghide → Steganography
└── ExifTool → Metadata
```

### Miscellaneous

```
├── OSINT challenges
├── Steganography
├── Scripting/Programming
└── Blockchain/Smart Contracts
```

---

## ৩. জনপ্রিয় CTF প্ল্যাটফর্ম

| প্ল্যাটফর্ম             | বিশেষত্ব                     | লেভেল             |
| ----------------------- | ---------------------------- | ----------------- |
| **TryHackMe**           | Guided, beginner-friendly ⭐ | শুরু              |
| **HackTheBox**          | Realistic machines ⭐        | মধ্যম-অ্যাডভান্সড |
| **PicoCTF**             | Students, beginner           | শুরু              |
| **OverTheWire**         | Wargames, Linux              | শুরু              |
| **CTFtime.org**         | CTF events listing           | সব                |
| **VulnHub**             | Downloadable VMs             | মধ্যম             |
| **Root Me**             | Web, System, Crypto          | সব                |
| **PortSwigger Academy** | Web security                 | সব                |

---

## ৪. প্র্যাকটিস পাথ

```
Level 1 (Beginner):
├── OverTheWire Bandit → Linux basics
├── PicoCTF → Mixed challenges
├── TryHackMe learning paths
└── DVWA → Web basics

Level 2 (Intermediate):
├── TryHackMe → Offensive Pentesting path
├── HackTheBox → Easy-Medium machines
├── PortSwigger → All labs
└── VulnHub → Beginner-friendly VMs

Level 3 (Advanced):
├── HackTheBox → Hard-Insane machines
├── CTFtime → Live CTF competitions
├── pwnable.kr → Binary exploitation
└── CryptoHack → Cryptography
```

---

## ✅ চেকলিস্ট

- [ ] CTF format ও category বুঝি
- [ ] TryHackMe/HackTheBox অ্যাকাউন্ট আছে
- [ ] OverTheWire Bandit সম্পন্ন করেছি
- [ ] CTFtime এ live CTF participate করেছি

---

[⬅️ আগের ক্লাস](class-46.md) | [➡️ পরবর্তী ক্লাস: ক্লাস ৪৮ — রিপোর্ট রাইটিং](class-48.md)
