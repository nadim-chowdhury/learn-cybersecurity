# ক্লাস ৩: অপারেটিং সিস্টেম — Linux ও Windows 🖥️

## 📌 এই ক্লাসে যা শিখবেন

- অপারেটিং সিস্টেম কী ও কিভাবে কাজ করে
- Linux ও Windows আর্কিটেকচার
- ফাইল সিস্টেম, প্রসেস ম্যানেজমেন্ট
- ইউজার ও পারমিশন সিস্টেম
- হ্যাকিংয়ে OS বোঝার গুরুত্ব

---

## ১. অপারেটিং সিস্টেম কী?

OS হলো হার্ডওয়্যার ও সফটওয়্যারের মধ্যে সেতু। এটি রিসোর্স ম্যানেজমেন্ট, প্রসেস ম্যানেজমেন্ট, মেমোরি ম্যানেজমেন্ট, ফাইল ম্যানেজমেন্ট ও সিকিউরিটি পরিচালনা করে।

### হ্যাকিংয়ে OS জানা কেন জরুরি?

- সিস্টেমের দুর্বলতা খুঁজতে OS internals জানতে হয়
- Privilege Escalation করতে OS এর পারমিশন সিস্টেম বুঝতে হয়
- Post-exploitation এ OS এর ফাইল সিস্টেম জানা দরকার
- Forensics এ OS artifacts বিশ্লেষণ করতে হয়

---

## ২. Linux আর্কিটেকচার

### Linux কেন হ্যাকারদের পছন্দ?

- **ওপেন সোর্স** — কোড দেখা ও পরিবর্তন করা যায়
- **কাস্টমাইজেবল** — পুরো OS নিজের মতো সাজানো যায়
- **পাওয়ারফুল CLI** — অটোমেশন ও স্ক্রিপ্টিং সহজ
- **সিকিউরিটি টুলস** — বেশিরভাগ হ্যাকিং টুল Linux এ তৈরি
- **সার্ভার OS** — বিশ্বের ৯০%+ সার্ভার Linux চালায়

### Linux ফাইল সিস্টেম হায়ারার্কি

```
/               → Root directory (সবকিছুর শুরু)
├── /bin        → Essential binaries (ls, cp, cat)
├── /boot       → Boot loader files
├── /dev        → Device files
├── /etc        → Configuration files ⭐
├── /home       → User home directories
├── /lib        → Libraries
├── /media      → Removable media mount
├── /mnt        → Temporary mount point
├── /opt        → Optional software
├── /proc       → Process information ⭐
├── /root       → Root user's home ⭐
├── /sbin       → System binaries
├── /tmp        → Temporary files ⭐
├── /usr        → User programs
└── /var        → Variable data (logs, www) ⭐
```

### গুরুত্বপূর্ণ ফাইল (হ্যাকিংয়ের জন্য!)

```bash
/etc/passwd     → ইউজার ইনফো (সবাই পড়তে পারে)
/etc/shadow     → পাসওয়ার্ড হ্যাশ (শুধু root)
/etc/hosts      → Local DNS entries
/etc/crontab    → Scheduled tasks
/etc/sudoers    → Sudo privileges
/var/log/       → System logs
/tmp/           → World-writable temp directory
/proc/version   → Kernel version
```

### Linux পারমিশন সিস্টেম

```
-rwxrw-r-- 1 user group 1024 Jan 1 12:00 file.txt
│├──┤├─┤├─┤
│ │   │  │
│ │   │  └── Others: r-- (read only)
│ │   └───── Group:  rw- (read, write)
│ └───────── Owner:  rwx (read, write, execute)
└──────────── File type: - (regular file)

নম্বর সিস্টেম:
r = 4, w = 2, x = 1
chmod 755 = rwxr-xr-x
chmod 644 = rw-r--r--
chmod 777 = rwxrwxrwx (⚠️ বিপজ্জনক!)
```

### SUID, SGID, Sticky Bit

```bash
# SUID: ফাইল ওনারের পারমিশনে রান হয়
chmod u+s file     # -rwsr-xr-x
# SUID বাইনারি খুঁজুন (Privilege Escalation!)
find / -perm -4000 -type f 2>/dev/null

# SGID: গ্রুপের পারমিশনে রান
chmod g+s file     # -rwxr-sr-x

# Sticky Bit: শুধু ওনার ডিলিট করতে পারে
chmod +t directory  # drwxrwxrwt
```

---

## ৩. Linux ইউজার ম্যানেজমেন্ট

```bash
# ইউজার তৈরি
sudo useradd -m username
sudo passwd username

# ইউজার ইনফো দেখুন
id username
whoami
cat /etc/passwd | grep username

# /etc/passwd ফরম্যাট:
# username:x:UID:GID:comment:home:shell
# root:x:0:0:root:/root:/bin/bash

# গ্রুপ
groups username
cat /etc/group

# sudo ইউজার
sudo usermod -aG sudo username
```

---

## ৪. Linux প্রসেস ম্যানেজমেন্ট

```bash
# রানিং প্রসেস দেখুন
ps aux
ps aux | grep apache

# রিয়েল-টাইম প্রসেস মনিটর
top
htop

# প্রসেস কিল করুন
kill PID
kill -9 PID    # Force kill
killall processname

# ব্যাকগ্রাউন্ডে রান
command &
nohup command &

# সার্ভিস ম্যানেজমেন্ট
systemctl status service_name
systemctl start service_name
systemctl stop service_name
systemctl enable service_name
```

---

## ৫. Windows আর্কিটেকচার

### Windows ফাইল সিস্টেম

```
C:\                    → System drive
├── Windows\           → OS files
│   ├── System32\      → Core system files ⭐
│   └── Temp\          → Temp files
├── Users\             → User profiles
│   ├── Administrator\ → Admin profile
│   └── [username]\    → User profile
├── Program Files\     → 64-bit programs
├── Program Files (x86)\ → 32-bit programs
└── ProgramData\       → Hidden app data
```

### গুরুত্বপূর্ণ Windows ফাইল/লোকেশন

```
C:\Windows\System32\config\SAM   → Password hashes ⭐
C:\Windows\System32\drivers\etc\hosts → Local DNS
C:\Windows\repair\SAM            → Backup SAM
C:\Windows\System32\config\SYSTEM → System key
C:\Users\[user]\AppData\         → Application data
```

### Windows Registry

```
রেজিস্ট্রি হলো Windows এর কনফিগারেশন ডেটাবেস।

গুরুত্বপূর্ণ Registry Hives:
├── HKEY_LOCAL_MACHINE (HKLM) → System-wide settings
├── HKEY_CURRENT_USER (HKCU)  → Current user settings
├── HKEY_USERS (HKU)          → All user settings
├── HKEY_CLASSES_ROOT (HKCR)  → File associations
└── HKEY_CURRENT_CONFIG       → Hardware profile

Autorun Locations (Persistence!):
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
```

### Windows ইউজার ও গ্রুপ

```cmd
:: ইউজার দেখুন
net user
net user [username]

:: অ্যাডমিন গ্রুপ দেখুন
net localgroup Administrators

:: ইউজার তৈরি
net user newuser password123 /add
net localgroup Administrators newuser /add

:: পাসওয়ার্ড পলিসি
net accounts
```

### Windows PowerShell (হ্যাকিংয়ে অত্যন্ত গুরুত্বপূর্ণ!)

```powershell
# সিস্টেম ইনফো
Get-ComputerInfo
systeminfo

# প্রসেস
Get-Process
Get-Process | Where-Object {$_.CPU -gt 10}

# সার্ভিস
Get-Service
Get-Service | Where-Object {$_.Status -eq "Running"}

# নেটওয়ার্ক
Get-NetTCPConnection
Get-NetIPAddress

# ফাইল সার্চ
Get-ChildItem -Path C:\ -Recurse -Filter "*.txt" -ErrorAction SilentlyContinue
```

---

## ৬. ল্যাব অনুশীলন

### ল্যাব ১: Linux ফাইল সিস্টেম এক্সপ্লোর

```bash
# ইউজার ইনফো
cat /etc/passwd
cat /etc/shadow  # root লাগবে

# সিস্টেম ইনফো
uname -a
cat /proc/version
cat /etc/os-release

# SUID ফাইল খুঁজুন
find / -perm -4000 -type f 2>/dev/null

# World-writable ফাইল
find / -perm -o+w -type f 2>/dev/null

# Cron jobs
cat /etc/crontab
ls -la /etc/cron.*
```

### ল্যাব ২: Windows তথ্য সংগ্রহ

```cmd
:: সিস্টেম ইনফো
systeminfo
hostname
whoami /all
whoami /priv

:: নেটওয়ার্ক
ipconfig /all
netstat -an
arp -a
route print

:: ইউজার ও গ্রুপ
net user
net localgroup
net localgroup Administrators
```

---

## ✅ চেকলিস্ট

- [ ] Linux ফাইল সিস্টেম হায়ারার্কি জানি
- [ ] Linux পারমিশন সিস্টেম (rwx, chmod) বুঝি
- [ ] SUID/SGID কী ও কেন গুরুত্বপূর্ণ জানি
- [ ] Windows ফাইল সিস্টেম ও Registry বুঝি
- [ ] প্রসেস ম্যানেজমেন্ট বেসিকস জানি
- [ ] দুটো OS এই বেসিক কমান্ড চালাতে পারি

---

[⬅️ আগের ক্লাস](class-2.md) | [➡️ পরবর্তী ক্লাস: ক্লাস ৪ — Linux কমান্ড লাইন মাস্টারি](class-4.md)
