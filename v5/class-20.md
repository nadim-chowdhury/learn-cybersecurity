# ক্লাস ২০: Password Attacks — Hashcat Mastery, John, Rules, Rainbow Tables 🔑

> **লেভেল:** Intermediate | **সময়:** ৪ ঘণ্টা | **পূর্বশর্ত:** Linux basics, ক্লাস ০১

---

## 🎯 এই ক্লাসে যা শিখব

- Hash identification
- Hashcat — GPU cracking mastery
- John the Ripper — versatile cracker
- Rule-based attacks (most powerful!)
- Mask attacks (pattern-based)
- Rainbow tables
- Online hash cracking
- Real-world scenarios: SAM, Shadow, NTDS, ZIP, SSH

---

## 🔎 Hash Identification

```bash
# Tools to identify hash type:

# hashid:
hashid '$2y$10$abc...'    # bcrypt
hashid '5f4dcc3b5aa765d61d8327def'  # MD5

# hash-identifier:
hash-identifier
# Paste hash → shows possible types

# hashcat --identify (v6.2.5+):
hashcat --identify '5f4dcc3b5aa765d61d8327def'

# Common hash formats:
# MD5:     32 hex chars  → -m 0
# SHA1:    40 hex chars  → -m 100
# SHA256:  64 hex chars  → -m 1400
# bcrypt:  $2y$... or $2b$... → -m 3200
# NTLM:    32 hex (no salt) → -m 1000
# NTLMv1:  challenge format → -m 5500
# NTLMv2:  challenge format → -m 5600
# WPA2:    PMKID/handshake → -m 22000
# SHA512crypt: $6$... → -m 1800
# MD5crypt: $1$... → -m 500
# NetNTLM: user::dom:chal:... → -m 5600

# Quick reference:
echo -n "password" | md5sum     # MD5
echo -n "password" | sha1sum    # SHA1
echo -n "password" | sha256sum  # SHA256
```

---

## ⚡ Hashcat Mastery

```bash
# ══════════════════════════════════════
# ATTACK MODES (-a)
# ══════════════════════════════════════
# -a 0 = Dictionary attack (wordlist)
# -a 1 = Combination attack (wordlist1 + wordlist2)
# -a 3 = Mask/Brute force attack
# -a 6 = Hybrid (wordlist + mask)
# -a 7 = Hybrid (mask + wordlist)

# ══════════════════════════════════════
# DICTIONARY ATTACK (-a 0)
# ══════════════════════════════════════
hashcat -a 0 -m 0 hashes.txt rockyou.txt            # MD5
hashcat -a 0 -m 1000 hashes.txt rockyou.txt          # NTLM
hashcat -a 0 -m 3200 hashes.txt rockyou.txt          # bcrypt
hashcat -a 0 -m 1800 hashes.txt rockyou.txt          # sha512crypt

# Status during cracking:
# p = pause/resume
# s = show status
# q = quit

# ══════════════════════════════════════
# RULE ATTACK (most powerful!)
# ══════════════════════════════════════
# Rules transform wordlist entries:
# -r rules/best64.rule  (64 best rules)
hashcat -a 0 -m 1000 hashes.txt rockyou.txt \
    -r /usr/share/hashcat/rules/best64.rule

# Stack multiple rules:
hashcat -a 0 -m 1000 hashes.txt rockyou.txt \
    -r /usr/share/hashcat/rules/best64.rule \
    -r /usr/share/hashcat/rules/toggles5.rule

# Built-in rules (in /usr/share/hashcat/rules/):
# best64.rule        - 64 best transformations
# rockyou-30000.rule - 30000 rules from rockyou analysis
# dive.rule          - Deep/comprehensive
# T0XlC.rule         - Complex transformations
# d3ad0ne.rule       - d3ad0ne's famous rules
# OneRuleToRuleThemAll.rule  - THE best single rulesets

# Custom rule examples:
# l = lowercase all
# u = uppercase all
# c = capitalize first
# $ = append char ($1 = append "1")
# ^ = prepend char (^! = prepend "!")
# d = duplicate (passpass)
# [ = remove first char
# ] = remove last char
# r = reverse (passap → ssap)

# Custom rule file (my_rules.rule):
cat > my_rules.rule << 'EOF'
:              # original as-is
c              # Capitalize
l              # lowercase
u              # UPPERCASE
$1             # append 1
$!             # append !
$123           # append 123
$2024          # append year
^!             # prepend !
c$1$2$3        # Capitalize + 123
l$1$2$3        # lower + 123
EOF

hashcat -a 0 -m 1000 hashes.txt words.txt -r my_rules.rule

# ══════════════════════════════════════
# MASK ATTACK (-a 3)
# ══════════════════════════════════════
# Mask characters:
# ?l = lowercase letters (a-z)
# ?u = uppercase letters (A-Z)
# ?d = digits (0-9)
# ?s = special chars (!@#$ etc)
# ?a = all printable
# ?b = all bytes (0x00-0xFF)

# 8-digit PIN (bank ATM):
hashcat -a 3 -m 1000 hashes.txt ?d?d?d?d?d?d?d?d

# Common corporate pattern (Pass1234!):
hashcat -a 3 -m 1000 hashes.txt ?u?l?l?l?d?d?d?d?s

# Specific known structure:
hashcat -a 3 -m 1000 hashes.txt Admin?d?d?d?d!

# Known charset:
hashcat -a 3 -m 1000 hashes.txt -1 '!@#$%' Password?1

# Increment mode (try all lengths):
hashcat -a 3 -m 1000 hashes.txt ?a?a?a?a?a?a?a?a --increment --increment-min 4

# ══════════════════════════════════════
# HYBRID ATTACK (-a 6 and -a 7)
# ══════════════════════════════════════
# Wordlist + mask (append digits to words):
hashcat -a 6 -m 1000 hashes.txt rockyou.txt ?d?d?d?d
# "password" + "1234" → "password1234"

# Mask + wordlist (prepend to words):
hashcat -a 7 -m 1000 hashes.txt ?d?d rockyou.txt
# "12" + "password" → "12password"

# ══════════════════════════════════════
# COMBINATION ATTACK (-a 1)
# ══════════════════════════════════════
# Combine two wordlists:
hashcat -a 1 -m 1000 hashes.txt words1.txt words2.txt
# "hello" + "world" → "helloworld"

# ══════════════════════════════════════
# PERFORMANCE OPTIMIZATION
# ══════════════════════════════════════
# Show GPU info:
hashcat -I

# Workload profiles:
hashcat -a 0 -m 1000 hashes.txt rockyou.txt -w 3  # -w 3 = high performance

# Multiple GPUs:
hashcat -a 0 -m 1000 hashes.txt rockyou.txt -d 1,2  # GPU 1 and 2

# CPU only (slower):
hashcat -a 0 -m 1000 hashes.txt rockyou.txt -D 1

# Temperature limit (prevent GPU damage):
hashcat -a 0 -m 1000 hashes.txt rockyou.txt \
    --gpu-temp-abort=90  # stop if temp > 90°C

# Resume session:
hashcat --session=mycrack -a 0 -m 1000 hashes.txt rockyou.txt
hashcat --session=mycrack --restore  # resume!

# ══════════════════════════════════════
# OUTPUT ও POTFILE
# ══════════════════════════════════════
# Show cracked (from potfile):
hashcat -m 1000 hashes.txt --show

# Custom output format:
hashcat -m 1000 hashes.txt --show -o cracked.txt --outfmt 2
# outfmt: 0=hash, 1=plain, 2=hash:plain, 3=hex_plain, etc

# Clear potfile (re-crack everything):
hashcat --potfile-path=myproject.pot -a 0 -m 1000 hashes.txt rockyou.txt
```

---

## 🗝️ John the Ripper

```bash
# ══════════════════════════════════════
# JOHN BASICS
# ══════════════════════════════════════
# Auto-detect hash format:
john hashes.txt

# Show cracked:
john hashes.txt --show

# Specific format:
john hashes.txt --format=NT          # NTLM
john hashes.txt --format=md5crypt    # $1$...
john hashes.txt --format=bcrypt      # $2y$...
john hashes.txt --format=sha512crypt # $6$...

# List all formats:
john --list=formats | grep -i "ntlm\|md5\|sha"

# ══════════════════════════════════════
# JOHN ATTACKS
# ══════════════════════════════════════
# Wordlist:
john hashes.txt --wordlist=rockyou.txt

# With rules:
john hashes.txt --wordlist=rockyou.txt --rules

# Incremental (brute force):
john hashes.txt --incremental=All
john hashes.txt --incremental=Digits

# Single crack (username → password guessing):
john hashes.txt --single

# ══════════════════════════════════════
# FORMAT CONVERSION TOOLS
# ══════════════════════════════════════
# /etc/shadow → john format:
unshadow /etc/passwd /etc/shadow > john_shadow.txt
john john_shadow.txt --wordlist=rockyou.txt

# Windows SAM:
samdump2 SYSTEM SAM > sam_hashes.txt
john sam_hashes.txt --format=NT --wordlist=rockyou.txt

# SSH private key:
ssh2john id_rsa > id_rsa.hash
john id_rsa.hash --wordlist=rockyou.txt

# ZIP file:
zip2john protected.zip > zip.hash
john zip.hash --wordlist=rockyou.txt

# RAR:
rar2john protected.rar > rar.hash
john rar.hash --wordlist=rockyou.txt

# PDF:
pdf2john protected.pdf > pdf.hash
john pdf.hash --wordlist=rockyou.txt

# KeePass:
keepass2john database.kdbx > keepass.hash
john keepass.hash --wordlist=rockyou.txt

# Office files:
office2john document.docx > office.hash
john office.hash --wordlist=rockyou.txt
```

---

## 🌈 Rainbow Tables

```bash
# Rainbow tables: Pre-computed hash→plaintext mappings
# Fast lookup but large storage requirement

# Download rainbow tables:
# https://ophcrack.sourceforge.io/tables.php
# https://project-rainbowcrack.com/table.htm

# Ophcrack (Windows NTLM with rainbow tables):
sudo apt install ophcrack -y
# GUI tool → load .ntds file + rainbow tables → crack

# RainbowCrack:
rcrack . -h HASH_VALUE     # lookup single hash
rcrack . -l hash_list.txt  # lookup list

# Hashcat rainbow (hash + salt) - NOT traditional rainbow:
# Rainbow tables don't work with salted hashes!
# bcrypt, sha512crypt, md5crypt = salted → rainbow useless

# ══════════════════════════════════════
# ONLINE RAINBOW TABLES
# ══════════════════════════════════════
# crackstation.net (MD5, SHA1, SHA256, NTLM)
# hashes.com
# hashes.org
# md5decrypt.net
```

---

## 🎯 Real-World Scenarios

```bash
# ══════════════════════════════════════
# SCENARIO 1: Windows Machine (NTLM)
# ══════════════════════════════════════
# Dumped SAM: administrator:500:NO PASSWORD:HASH:::
# Extract NTLM hash: HASH part

hashcat -a 0 -m 1000 ntlm.hash rockyou.txt -r rules/best64.rule
john ntlm.hash --format=NT --wordlist=rockyou.txt

# ══════════════════════════════════════
# SCENARIO 2: Linux /etc/shadow (sha512)
# ══════════════════════════════════════
# root:$6$salt$LONG_HASH:...
# Extract full hash: $6$salt$LONG_HASH

hashcat -a 0 -m 1800 shadow.hash rockyou.txt
john shadow.hash --format=sha512crypt --wordlist=rockyou.txt

# ══════════════════════════════════════
# SCENARIO 3: NTDS.dit (Active Directory)
# ══════════════════════════════════════
# Extract from NTDS:
impacket-secretsdump -ntds ntds.dit -system SYSTEM LOCAL

# Get: administrator:500:LM:NTLM:::
# Extract NTLM hash → crack
hashcat -a 0 -m 1000 ad_hashes.txt rockyou.txt \
    -r /usr/share/hashcat/rules/best64.rule

# ══════════════════════════════════════
# SCENARIO 4: NTLMv2 (Responder capture)
# ══════════════════════════════════════
# user::DOMAIN:challenge:response:challenge (from Responder log)
hashcat -a 0 -m 5600 ntlmv2.hash rockyou.txt

# ══════════════════════════════════════
# SCENARIO 5: WPA2 WiFi
# ══════════════════════════════════════
hashcat -a 0 -m 22000 wifi.hc22000 rockyou.txt \
    -r rules/best64.rule

# ══════════════════════════════════════
# SCENARIO 6: ZIP/RAR protected file
# ══════════════════════════════════════
zip2john secret.zip > zip.hash
hashcat -a 0 -m 17200 zip.hash rockyou.txt  # WinZip AES
hashcat -a 0 -m 13600 zip.hash rockyou.txt  # WinZip Legacy
```

---

## 🎩 Pro Tips

```bash
# Tip 1: Generate custom wordlists
# CeWL (website wordlist):
cewl https://target.com -m 6 -w custom_wordlist.txt
# Then add rules on top!

# CUPP (targeted wordlist):
git clone https://github.com/Mebus/cupp
python3 cupp.py -i  # interactive, build wordlist from target info

# Crunch (pattern-based):
crunch 8 8 0123456789 -o digits8.txt  # 8-digit numbers
crunch 6 10 abc -o output.txt          # 6-10 char, a/b/c only

# Tip 2: Mask attack on known pattern
# "Summer2024!" type password?
hashcat -a 3 -m 1000 hashes.txt ?u?l?l?l?l?l?d?d?d?d?s
# Capitalize + 5 lower + 4 digits + special

# Tip 3: Prince attack (generates candidates from wordlist)
# Download prince: PRINCE Processor
./pp64.bin rockyou.txt | hashcat -a 0 -m 1000 hashes.txt

# Tip 4: Statistics-based cracking
# Analyze target's password patterns from leaked DB
# Use Pipal for analysis:
python3 pipal.py leaked_passwords.txt

# Tip 5: Expand wordlists
# Merge wordlists:
cat rockyou.txt password_2023.txt | sort -u > combined.txt

# Tip 6: Benchmark your GPU
hashcat -b -m 1000   # NTLM benchmark
hashcat -b -m 3200   # bcrypt benchmark
# Tip: NTLM = billions/sec; bcrypt = thousands/sec (slow by design!)
```

---

## ✅ চেকলিস্ট

- [ ] hashid দিয়ে hash type identify করেছি
- [ ] hashcat dictionary attack করে NTLM crack করেছি
- [ ] best64.rule ব্যবহার করে rule attack করেছি
- [ ] Mask attack দিয়ে 8-digit PIN crack করেছি
- [ ] John দিয়ে SSH private key crack করেছি
- [ ] zip2john → john দিয়ে ZIP crack করেছি
- [ ] CeWL দিয়ে custom wordlist বানিয়েছি
- [ ] CUPP দিয়ে targeted wordlist বানিয়েছি
