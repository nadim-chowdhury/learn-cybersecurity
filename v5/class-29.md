# ক্লাস ২৯: Bug Bounty — Methodology, Report Writing, $100K+ Earning Strategy 💰

> **লেভেল:** Intermediate-Advanced | **সময়:** ৫ ঘণ্টা | **পূর্বশর্ত:** Web Hacking (ক্লাস ০৯-১৪)

---

## 🎯 এই ক্লাসে যা শিখব

- Bug Bounty কী এবং কতটা উপার্জন সম্ভব?
- HackerOne, Bugcrowd, Intigriti, প্রাইভেট প্রোগ্রাম
- Hunter methodology (recon → attack)
- Automation framework
- High payout vulnerabilities
- Report writing (accept rate maximize)
- Duplicate avoid করার tips
- Bug Bounty tools stack

---

## 💰 Bug Bounty Overview

```
Bug Bounty Platforms:
- HackerOne (h1.com)         → biggest, company-friendly
- Bugcrowd (bugcrowd.com)   → second biggest
- Intigriti (intigriti.com)  → European, growing fast
- Synack (invite-only)       → vetted researchers, high pay
- YesWeHack (French)
- Open Bug Bounty (free/sponsored)

Payout Ranges:
- P1 Critical: $5,000 - $300,000
- P2 High:     $1,000 - $25,000
- P3 Medium:   $250  - $5,000
- P4 Low:      $50   - $500
- Informational: $0

Top Earners (HackerOne Hall of Fame):
- @haxta4ok00:   ~$2M lifetime
- @sam_curry:    $400k+
- @xbow:         AI-assisted, millions

Why Bug Bounty?
✓ Unlimited earning potential
✓ Remote work (from Bangladesh!)
✓ Build reputation → get hired
✓ Legal hacking
✗ Inconsistent income (variable)
✗ Competitive (duplicates)
✗ Takes time to ramp up
```

---

## 🎯 Methodology

```bash
# ══════════════════════════════════════
# PHASE 1: PROGRAM SELECTION
# ══════════════════════════════════════
# Choose programs wisely!
# New programs = fewer duplicates
# Large scope = more targets
# High payout table = better money

# HackerOne: programs sorted by "Newest"
# Bugcrowd: "Recently Added" filter
# Check: Response time, Resolution time, Payout

# ══════════════════════════════════════
# PHASE 2: RECONNAISSANCE
# ══════════════════════════════════════
# Subdomain enumeration (CRITICAL!!):
subfinder -d target.com -o subs.txt
assetfinder --subs-only target.com >> subs.txt
amass enum -passive -d target.com >> subs.txt
sort -u subs.txt > unique_subs.txt

# Filter live hosts:
cat unique_subs.txt | httpx -silent -o live.txt

# Get all URLs:
cat live.txt | waybackurls > urls.txt
cat live.txt | gau >> urls.txt
cat live.txt | hakrawler -d 3 >> urls.txt

# Port scan on found assets:
cat unique_subs.txt | dnsx -silent | naabu -top-ports 1000 -o open_ports.txt

# Technology fingerprint:
httpx -l live.txt -tech-detect -o tech.txt
webanalyze -host target.com -crawl 2

# ══════════════════════════════════════
# PHASE 3: VULNERABILITY SCANNING
# ══════════════════════════════════════
# Run nuclei (automated vuln scanner):
nuclei -l live.txt -t vulnerabilities/ -o nuclei_results.txt
nuclei -l live.txt -t exposures/ -o exposed_files.txt
nuclei -l live.txt -t cves/ -o cves.txt -severity critical,high

# Check for common issues:
# XSS:
cat urls.txt | gf xss | qsreplace "FUZZ" | \
    httpx -mr "<title>XSS</title>" -silent

# Open redirect:
cat urls.txt | gf redirect | qsreplace "https://evil.com" | \
    httpx -silent -fr -mr "evil.com"

# SSRF:
cat urls.txt | gf ssrf | qsreplace "http://BURP_COLLABORATOR"

# SQLi:
cat urls.txt | gf sqli | sqlmap --batch

# ══════════════════════════════════════
# PHASE 4: MANUAL TESTING
# ══════════════════════════════════════
# Focus areas (highest payout):
# 1. Authentication flows
# 2. Authorization (IDOR, privilege escalation)
# 3. API endpoints
# 4. File upload
# 5. OAuth/SSO implementation
# 6. Password reset flow
# 7. 2FA bypass
# 8. Race conditions (multi-threaded testing)
```

---

## 🤖 Automation Stack

```bash
# ══════════════════════════════════════
# INSTALL TOOLS
# ══════════════════════════════════════
# Go tools:
go install github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
go install github.com/projectdiscovery/httpx/cmd/httpx@latest
go install github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
go install github.com/projectdiscovery/naabu/v2/cmd/naabu@latest
go install github.com/tomnomnom/waybackurls@latest
go install github.com/hakluke/hakrawler@latest
go install github.com/lc/gau/v2/cmd/gau@latest
go install github.com/tomnomnom/assetfinder@latest
go install github.com/tomnomnom/gf@latest
go install github.com/ameenmaali/qsreplace@latest
go install github.com/ffuf/ffuf/v2@latest

# Python tools:
pip3 install dirsearch arjun shodan

# ══════════════════════════════════════
# AUTOMATION SCRIPT
# ══════════════════════════════════════
cat > bug_bounty_recon.sh << 'SCRIPT'
#!/bin/bash
TARGET=$1
OUTDIR="${TARGET}_recon"
mkdir -p $OUTDIR

echo "[*] Running subfinder..."
subfinder -d $TARGET -o $OUTDIR/subs.txt -silent

echo "[*] Running assetfinder..."
assetfinder --subs-only $TARGET >> $OUTDIR/subs.txt

echo "[*] Running amass..."
amass enum -passive -d $TARGET -o $OUTDIR/amass.txt
cat $OUTDIR/amass.txt >> $OUTDIR/subs.txt

# Dedupe:
sort -u $OUTDIR/subs.txt > $OUTDIR/unique_subs.txt
echo "[+] Found $(wc -l < $OUTDIR/unique_subs.txt) subdomains"

# Live check:
echo "[*] Checking live hosts..."
cat $OUTDIR/unique_subs.txt | httpx -silent -o $OUTDIR/live.txt
echo "[+] $(wc -l < $OUTDIR/live.txt) live hosts"

# URL collection:
echo "[*] Collecting URLs..."
cat $OUTDIR/live.txt | waybackurls > $OUTDIR/urls.txt
cat $OUTDIR/live.txt | gau >> $OUTDIR/urls.txt
sort -u $OUTDIR/urls.txt > $OUTDIR/unique_urls.txt
echo "[+] $(wc -l < $OUTDIR/unique_urls.txt) unique URLs"

# Nuclei scan:
echo "[*] Running nuclei..."
nuclei -l $OUTDIR/live.txt -t ~/nuclei-templates/ \
    -severity critical,high,medium \
    -o $OUTDIR/nuclei_results.txt -silent

echo "[+] DONE! Results in $OUTDIR/"
SCRIPT
chmod +x bug_bounty_recon.sh
./bug_bounty_recon.sh target.com
```

---

## 🏆 High Payout Vulnerabilities

```bash
# ══════════════════════════════════════
# P1 CRITICAL ($5K-$100K+)
# ══════════════════════════════════════
# 1. SQL Injection → DB dump / auth bypass
# 2. Account Takeover (ATO)
# 3. Remote Code Execution (RCE)
# 4. SSRF → Internal cloud metadata
# 5. Privilege escalation to admin
# 6. Authentication bypass
# 7. XXE with file read / SSRF

# ══════════════════════════════════════
# HIGH VALUE TECHNIQUES
# ══════════════════════════════════════

# OAUTH MISCONFIGURATIONS:
# → Account takeover via OAuth!
# Check redirect_uri: can you change domain?
# Try: redirect_uri=https://evil.com
# Check state parameter: if missing → CSRF possible
# Implicit flow with token in URL → steal via Referer

# IDOR (Insecure Direct Object Reference):
# Change ID in request → access other users' data
# GET /api/user/12345/profile
#     → /api/user/12346/profile  ← different user!
# POST /change-email {"user_id": 12345}
#     → change to admin's user_id!

# HTTP Parameter Pollution:
# site.com/api/transfer?amount=100&amount=0
# Which amount wins? Depends on backend!

# Race Condition (high payout!):
# Turbo Intruder in Burp Suite
# Send transfer request 100× simultaneously
# → Multiple transfers from single balance!

# Mass Assignment:
# POST /api/register {"name":"user","email":"..."}
# Try adding: {"role":"admin"} or {"verified":true}

# SAML Attacks:
# Check: signed? Full response signed or just assertion?
# Signature wrapping attack
# Comment in SAML assertion: <!-- !--admin-->

# Subdomain Takeover:
# DNS → CNAME → unclaimed service!
# CNAME to AWS S3, GitHub Pages, Heroku...
# Claim that service → you control subdomain!

# subdomain.target.com → CNAME → target.s3-website.amazonaws.com
# If S3 bucket doesn't exist → claim it!
```

---

## 📝 Bug Report Writing

````markdown
# EXCELLENT REPORT TEMPLATE:

## Vulnerability: [Clear, Concise Title]

SQL Injection in /api/search endpoint leading to database dump

## Severity: Critical/High/Medium/Low

**Critical** — CVSS 9.8

## Description

A SQL injection vulnerability exists in the `query` parameter of the
`/api/search` endpoint. This allows an unauthenticated attacker to
extract all database contents including user credentials and PII.

## Steps to Reproduce

1. Navigate to https://target.com/api/search
2. Send the following request:

```http
GET /api/search?query=test' UNION SELECT 1,username,password FROM users-- HTTP/1.1
Host: target.com
```
````

3. Observe that the response contains all usernames and hashed passwords

## Proof of Concept

[Screenshot showing database content in response]
[Video of full exploitation if complex]

## Impact

- Attacker can dump entire database (50,000+ user records)
- Contains: emails, hashed passwords, PII
- If passwords reused → account takeover across services

## Remediation

Use parameterized queries / prepared statements:

```python
cursor.execute("SELECT * FROM products WHERE name = ?", (query,))
```

## CVSS Score

CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H = 9.8 CRITICAL

---

# REPORT TIPS:

# ✓ Clear title → first impressions matter

# ✓ Step-by-step → triager can reproduce easily

# ✓ Proof: screenshot/video = faster acceptance

# ✓ Real impact assessment (not "could")

# ✓ Fix suggestion = shows expertise

# ✗ "This could potentially maybe..." = weak

# ✗ Wall of text = no screenshots = rejected

# ✗ Purely theoretical = low priority

````

---

## 🚫 Avoid Duplicates

```bash
# Duplicate = someone already found and reported
# = $0 and wasted time!

# HOW TO AVOID:
# 1. Check program's resolved/disclosed reports FIRST
# 2. Check Hacktivity on HackerOne
# programs.hackerone.com/target → Activity
#
# 3. Check disclosed reports:
# h1.com/hacktivity?order_direction=DESC&order_field=latest_disclosable_activity_at&filter=type%3Aall&queryString=disclosed%3Atrue+program%3Atarget
#
# 4. Check bug bounty write-ups:
# site:medium.com "target.com" bug bounty
# site:github.com "target.com" writeup
#
# 5. Be specific with vulnerabilities
# "SQLi in /api/search" (unique) >
# "XSS in search" (likely found before)
#
# 6. Focus on unique/new attack surface:
# New subdomains, New features, API versions
# Mobile apps often less tested!
````

---

## 📱 Mobile App Testing

```bash
# Android APK testing:
# Download APK: (from device or APKPure)
adb pull /data/app/com.target.app-1/base.apk

# Decompile:
apktool d base.apk -o decoded/
jadx base.apk -d jadx_output/   # Java decompile

# Static analysis:
# Search for hardcoded secrets:
grep -r "api_key\|secret\|password\|token" jadx_output/

# Find endpoints:
grep -r "http\|https\|api" jadx_output/ | grep -v ".png\|.jpg"

# Dynamic analysis (with proxy):
# Set proxy in device: Burp 127.0.0.1:8080
# Install Burp cert on device
# Or: use Objection + Frida for SSL pinning bypass

# Frida SSL Pinning bypass:
pip3 install frida objection
objection -g com.target.app explore
# In objection:
android sslpinning disable

# THEN all traffic through Burp!

# iOS:
# Frida + Objection same approach
# BinaryCookies, plist files, Keychain analysis
```

---

## 🎩 Pro Tips

```bash
# Tip 1: Private programs = GOLD
# HackerOne: private invites come after reputation builds
# One RCE in public → get lots of private invites
# Private programs: LESS competition, often higher pay

# Tip 2: Scope expansion thinking
# "scope says *.target.com"
# → What else uses target.com infrastructure?
# → Mobile apps, APIs, acquired companies, cloud assets

# Tip 3: Follow new features
# Twitter/Blog of companies
# When new feature launches → first to test!
# Often buggy = easy finds!

# Tip 4: Chained vulnerabilities = higher payout
# SSRF → Internal Cloud Metadata → Credentials → RCE
# Better than single low-severity bug

# Tip 5: Collaborator for SSRF/XXE
# Burp Collaborator (Pro), interact.sh, canarytokens.org
# Use to confirm out-of-band vulnerabilities

# Tip 6: Use GitHub for target research
# site:github.com "api.target.com"
# site:github.com "target.com" "access_token"
# Often developers commit secrets!

# Tip 7: Hall of Fame ≠ Money
# Some programs only give acknowledgement
# Check payout table before investing time!
```

---

## ✅ চেকলিস্ট

- [ ] HackerOne ও Bugcrowd account তৈরি করেছি
- [ ] একটা public bug bounty program scope বিশ্লেষণ করেছি
- [ ] Subdomain enumeration চালিয়েছি (subfinder + httpx)
- [ ] Nuclei দিয়ে automated scan করেছি
- [ ] IDOR manually test করেছি
- [ ] OAuth flow analysis করেছি
- [ ] প্রথম bug report submit করেছি (Hall of Fame বা bounty)
- [ ] Automation script সেটআপ করেছি
