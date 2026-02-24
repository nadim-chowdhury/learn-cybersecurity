# ক্লাস ৯: ভার্চুয়ালাইজেশন ও হ্যাকিং ল্যাব সেটআপ 🖥️

## 📌 এই ক্লাসে যা শিখবেন

- ভার্চুয়ালাইজেশন কী ও কেন দরকার
- VirtualBox / VMware ইনস্টল ও কনফিগারেশন
- Kali Linux ইনস্টলেশন
- Vulnerable Machine সেটআপ
- নেটওয়ার্ক কনফিগারেশন
- সম্পূর্ণ হ্যাকিং ল্যাব তৈরি

---

## ১. ভার্চুয়ালাইজেশন কেন দরকার?

- **নিরাপদ পরিবেশ** — আপনার মূল সিস্টেমের ক্ষতি হবে না
- **একাধিক OS** — একই কম্পিউটারে Linux, Windows চালান
- **Snapshot** — ভুল হলে আগের অবস্থায় ফিরে যান
- **Isolated Network** — বাইরের নেটওয়ার্কে কোনো প্রভাব নেই
- **বিনামূল্যে** — VirtualBox সম্পূর্ণ ফ্রি

---

## ২. VirtualBox ইনস্টলেশন

### ডাউনলোড ও ইনস্টল

```
১. https://www.virtualbox.org/wiki/Downloads এ যান
২. আপনার OS অনুযায়ী ডাউনলোড করুন
৩. ইনস্টল করুন (ডিফল্ট সেটিংস রাখুন)
৪. Extension Pack ও ইনস্টল করুন

ন্যূনতম হার্ডওয়্যার:
├── RAM: 8GB+ (16GB রেকমেন্ডেড)
├── Storage: 100GB+ ফ্রি স্পেস
├── CPU: 4+ cores
└── VT-x/AMD-V enabled (BIOS এ)
```

---

## ৩. Kali Linux ইনস্টলেশন

### ধাপ ১: ডাউনলোড

```
https://www.kali.org/get-kali/#kali-virtual-machines
→ VirtualBox 64-bit pre-built image ডাউনলোড করুন
→ সাইজ: ~3.5 GB
→ Default credentials: kali / kali
```

### ধাপ ২: VM কনফিগারেশন

```
রেকমেন্ডেড সেটিংস:
├── RAM: 4GB (4096 MB)
├── CPU: 2 cores
├── Storage: 80GB
├── Network: NAT (ইন্টারনেট) + Host-Only (ল্যাব)
├── Video Memory: 128MB
└── Clipboard: Bidirectional
```

### ধাপ ৩: প্রথম বুট ও আপডেট

```bash
# পাসওয়ার্ড পরিবর্তন করুন
passwd

# সিস্টেম আপডেট
sudo apt update && sudo apt upgrade -y
sudo apt dist-upgrade -y
sudo apt autoremove -y

# গুরুত্বপূর্ণ টুল ইনস্টল
sudo apt install -y git vim tmux net-tools
```

---

## ৪. Vulnerable Machine সেটআপ

### Metasploitable 2 (⭐ অবশ্যই সেটআপ করুন!)

```
ডাউনলোড: https://sourceforge.net/projects/metasploitable/
→ Extract করুন
→ VirtualBox এ Import করুন
→ Network: Host-Only Adapter
→ Credentials: msfadmin / msfadmin
⚠️ কখনোই ইন্টারনেটে কানেক্ট করবেন না!
```

### DVWA (Damn Vulnerable Web Application)

```bash
# Kali তে Docker দিয়ে:
sudo apt install docker.io -y
sudo docker pull vulnerables/web-dvwa
sudo docker run -d -p 80:80 vulnerables/web-dvwa

# Browser: http://localhost
# Login: admin / password
```

### অন্যান্য Vulnerable VMs

```
├── VulnHub (vulnhub.com) → শত শত vulnerable VM
├── HackTheBox → HTB machines
├── TryHackMe → Attack Box (বিল্ট-ইন)
├── OWASP WebGoat → ওয়েব সিকিউরিটি প্র্যাকটিস
└── Hack The Box Academy → গাইডেড ল্যাব
```

---

## ৫. নেটওয়ার্ক কনফিগারেশন

### নেটওয়ার্ক মোড

```
NAT:
├── VM → ইন্টারনেট অ্যাক্সেস পায়
├── Host → VM অ্যাক্সেস করতে পারে না
└── ব্যবহার: আপডেট ডাউনলোড

Host-Only:
├── VM ↔ Host যোগাযোগ করতে পারে
├── VM ↔ VM যোগাযোগ করতে পারে
├── ইন্টারনেট নেই
└── ব্যবহার: হ্যাকিং ল্যাব ⭐

Internal Network:
├── শুধু VM ↔ VM
├── Host অ্যাক্সেস নেই
└── ব্যবহার: সম্পূর্ণ আইসোলেটেড ল্যাব

Bridged:
├── VM নেটওয়ার্কে আলাদা ডিভাইসের মতো থাকে
├── নিজের IP পায়
└── ব্যবহার: বাস্তব নেটওয়ার্ক টেস্টিং
```

### হ্যাকিং ল্যাব নেটওয়ার্ক ডিজাইন

```
┌──────────────────────────────────────────┐
│            Host-Only Network              │
│           192.168.56.0/24                │
│                                           │
│  ┌─────────┐  ┌──────────┐  ┌─────────┐ │
│  │  Kali   │  │Metasploit│  │  DVWA   │ │
│  │  .101   │  │able  .102│  │  .103   │ │
│  └─────────┘  └──────────┘  └─────────┘ │
│                                           │
│  ┌─────────┐  ┌──────────┐               │
│  │ Windows │  │  Other   │               │
│  │  .104   │  │ VMs .105 │               │
│  └─────────┘  └──────────┘               │
└──────────────────────────────────────────┘
```

---

## ৬. VirtualBox Networking সেটআপ

```
১. Host-Only Network তৈরি:
   File → Host Network Manager → Create
   IPv4: 192.168.56.1
   DHCP: Enable (192.168.56.100-200)

২. Kali VM নেটওয়ার্ক সেটআপ:
   Adapter 1: NAT (ইন্টারনেট এর জন্য)
   Adapter 2: Host-Only (ল্যাব এর জন্য)

৩. Metasploitable VM:
   Adapter 1: Host-Only (শুধু ল্যাব!)
   ⚠️ NAT দেবেন না!

৪. IP চেক:
   Kali: ip addr show
   Metasploitable: ifconfig
```

---

## ৭. Snapshots (⭐ গুরুত্বপূর্ণ!)

```
Snapshot = সিস্টেমের একটি ছবি সেভ করা

কখন Snapshot নেবেন:
├── ফ্রেশ ইনস্টলের পর
├── গুরুত্বপূর্ণ কনফিগারেশনের পর
├── নতুন টুল ইনস্টলের আগে
└── কোনো এক্সপেরিমেন্টের আগে

VirtualBox: Machine → Take Snapshot
VMware: VM → Snapshot → Take Snapshot
```

---

## ৮. ল্যাব অনুশীলন

### ল্যাব ১: সম্পূর্ণ ল্যাব সেটআপ

```
১. VirtualBox ইনস্টল করুন
২. Kali Linux VM সেটআপ করুন
৩. Metasploitable 2 সেটআপ করুন
৪. Host-Only নেটওয়ার্ক কনফিগার করুন
৫. Kali থেকে Metasploitable পিং করুন
৬. দুটো VM এর Snapshot নিন
```

### ল্যাব ২: প্রথম স্ক্যান

```bash
# Kali থেকে চালান:
# Metasploitable এর IP খুঁজুন
sudo netdiscover -i eth1

# পোর্ট স্ক্যান
nmap -sV 192.168.56.102
```

---

## ✅ চেকলিস্ট

- [ ] VirtualBox ইনস্টল করেছি
- [ ] Kali Linux VM চালু করেছি
- [ ] Metasploitable 2 সেটআপ করেছি
- [ ] Host-Only নেটওয়ার্ক কনফিগার করেছি
- [ ] VM গুলো একে অপরকে পিং করতে পারছে
- [ ] Snapshot নিয়েছি

---

[⬅️ আগের ক্লাস](class-8.md) | [➡️ পরবর্তী ক্লাস: ক্লাস ১০ — Kali Linux ও সিকিউরিটি টুলস](class-10.md)
