# ক্লাস ২৮: Bug Bounty Mastery — Strategy ও $100K+ Earning 💰

> **লেভেল:** Master | **প্রয়োজনীয় জ্ঞান:** Web, Mobile, API, Cloud security

---

## 🎯 এই ক্লাসে যা শিখবেন

- Bug Bounty program selection strategy
- High-value vulnerability hunting
- Recon automation workflow
- Report writing (that gets paid!)
- Duplicate avoidance
- Top bug bounty hunter tips

---

## ১. Program Selection Strategy

```
Target Selection Matrix:

High ROI Programs:
├── Large scope ("*.company.com" — আরো attack surface)
├── High bounty $/vRating ($1000+ for critical)
├── Responsive (< 7 days SLA)
├── Low duplicate rate (new program = fresh!)
└── Permissive rules (testing allowed)

Platforms:
├── HackerOne: hackerone.com/programs
├── Bugcrowd: bugcrowd.com
├── Intigriti: intigriti.com (EU)
├── Synack: Red Team (invitation only, high pay)
└── Immunefi: blockchain/crypto ($1M+ bounties!)

AVOID initially:
├── Tiny scope (only main domain)
├── Low maxBounty ($100 for critical? No!)
├── Old programs (high duplicate rate)
└── Restrictive ToS

Sweet spot: New programs (6 months old), large scope, reasonable bounty
```

---

## ২. Recon Automation

```bash
#!/bin/bash
# full_recon.sh — automated bug bounty recon

TARGET=$1
echo "[*] Starting recon for: $TARGET"

# ─── Subdomain Enumeration ────────────────────────────────
echo "[1] Subdomain enum..."
subfinder -d $TARGET -all -silent > subs_subfinder.txt
assetfinder --subs-only $TARGET > subs_assetfinder.txt
amass enum -passive -d $TARGET > subs_amass.txt

cat subs_*.txt | sort -u > all_subs.txt
echo "[+] Found $(wc -l < all_subs.txt) unique subdomains"

# ─── Live Hosts Filter ────────────────────────────────────
echo "[2] Live host check..."
cat all_subs.txt | httpx -silent -status-code -title -tech-detect > live_hosts.txt
echo "[+] Live: $(wc -l < live_hosts.txt)"

# ─── Interesting Endpoints ────────────────────────────────
echo "[3] URL discovery..."
cat all_subs.txt | gau --threads 10 > all_urls.txt
katana -list all_subs.txt -d 5 -silent >> all_urls.txt
sort -u all_urls.txt > urls_unique.txt

# ─── Juicy Files ──────────────────────────────────────────
echo "[4] Sensitive files..."
cat urls_unique.txt | grep -E "\.(config|env|bak|log|sql|json|yaml)$" > sensitive_files.txt

# ─── Screenshots ─────────────────────────────────────────
echo "[5] Screenshots..."
gowitness file -f live_hosts.txt -P screenshots/

# ─── Nuclei Scan ─────────────────────────────────────────
echo "[6] Vulnerability scan..."
nuclei -l live_hosts.txt -t exposures/ -t misconfiguration/ -o nuclei_results.txt

echo "[+] Recon complete!"
```

```python
#!/usr/bin/env python3
# js_secret_finder.py — JavaScript সে secrets খুঁজুন

import re, requests, sys
from urllib.parse import urljoin

def find_js_secrets(url):
    """JavaScript file এ API keys, secrets খুঁজুন"""
    patterns = {
        "AWS Access Key": r"AKIA[0-9A-Z]{16}",
        "AWS Secret": r"[aA]ws[_-]?[sS]ecret[_-]?[kK]ey[\"']?\s*[:=]\s*[\"']([A-Za-z0-9/+]{40})[\"']",
        "GitHub Token": r"gh[pousr]_[A-Za-z0-9]{36}",
        "Stripe Key": r"sk_live_[0-9a-zA-Z]{24}",
        "Generic Secret": r"[sS]ecret[_-]?[kK]ey[\"']?\s*[:=]\s*[\"']([A-Za-z0-9!@#$%^&*]{16,})[\"']",
        "Bearer Token": r"[bB]earer\s+([A-Za-z0-9._-]{20,})",
        "Private Key": r"-----BEGIN [A-Z]+ PRIVATE KEY-----",
    }

    try:
        r = requests.get(url, timeout=10)
        for name, pattern in patterns.items():
            matches = re.findall(pattern, r.text)
            for match in matches:
                print(f"[!] {name} in {url}: {match[:30]}...")
    except: pass

def crawl_js(base_url):
    r = requests.get(base_url, timeout=10)
    js_files = re.findall(r'src="([^"]+\.js[^"]*)"', r.text)
    for js in js_files:
        full_url = urljoin(base_url, js)
        find_js_secrets(full_url)

crawl_js(sys.argv[1])
```

---

## ৩. High-Value Vulnerability Target

```python
# Bug Bounty তে সবচেয়ে ভালো bounty দেয় এমন vulnerabilities:

HIGH_VALUE_BUGS = {
    "Account Takeover (ATO)": {
        "bounty": "$5,000 - $50,000+",
        "how": ["OAuth token theft", "Email header injection", "Password reset race"],
        "priority": "🔥🔥🔥"
    },
    "SSRF to Internal": {
        "bounty": "$3,000 - $20,000",
        "how": ["AWS IMDS", "Internal API access", "S3 bucket access"],
        "priority": "🔥🔥🔥"
    },
    "SQL Injection (RCE/Data Dump)": {
        "bounty": "$5,000 - $25,000",
        "how": ["SQLMap", "Manual bypass", "Blind time-based"],
        "priority": "🔥🔥🔥"
    },
    "Subdomain Takeover": {
        "bounty": "$1,000 - $5,000",
        "how": ["dangling DNS", "Unclaimed S3/GitHub/Heroku"],
        "priority": "🔥🔥"
    },
    "Exposed Admin Panel": {
        "bounty": "$2,000 - $15,000",
        "how": ["Recon", "Path traversal", "Default creds"],
        "priority": "🔥🔥🔥"
    },
    "Remote Code Execution": {
        "bounty": "$10,000 - $100,000+",
        "how": ["Deserialization", "SSTI", "File upload"],
        "priority": "🔥🔥🔥"
    },
    "Authentication Bypass": {
        "bounty": "$3,000 - $20,000",
        "how": ["JWT attack", "OAuth bypass", "SAML XSW"],
        "priority": "🔥🔥🔥"
    }
}

# Avoid LOW bounty bugs (time waste):
LOW_VALUE_BUGS = [
    "Self XSS (can't affect others)",
    "Missing security headers alone",
    "CSRF without impact",
    "Clickjacking on non-sensitive pages",
    "Rate limiting missing (without practical impact)",
]
```

---

## ৪. Report Writing — Getting Paid

````markdown
# Bug Bounty Report Template

## Title

[Severity] Endpoint: Short description of vulnerability

Example: [Critical] POST /api/v2/transfer: Authentication bypass allows
unauthorized money transfer

## Summary

2-3 sentences: কী হলো, কীভাবে হলো, impact কী?

"The /api/v2/transfer endpoint lacks server-side authorization,
allowing any authenticated user to initiate fund transfers from
other users' accounts by simply modifying the account_id parameter."

## Impact

- What can an attacker do?
- Real-world consequence:
  "An attacker can steal funds from any user account without
  authorization, potentially leading to financial loss for users."

## Severity

[Critical / High / Medium / Low]
CVSS Score: 9.1 Critical
CVSS Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N

## Steps to Reproduce

1. Login as user alice@test.com (low-privilege)
2. Navigate to /account/transfer
3. Submit transfer:
   - account_id: bob@test.com → **Change to: victim@target.com**
   - amount: 100
4. Observe: $100 transferred from victim's account!

### Request

```http
POST /api/v2/transfer HTTP/1.1
Host: target.com
Authorization: Bearer ALICE_TOKEN
Content-Type: application/json

{"from_account":"alice","to_account":"victim@target.com","amount":100}
```
````

### Response (200 OK):

```json
{ "status": "success", "transaction_id": "TXN123", "amount_transferred": 100 }
```

## Proof of Concept

[Video/Screenshot showing working exploit]
[Proof that victim account was affected]

## Recommendations

1. Add server-side authorization: verify `from_account` == authenticated user
2. Add rate limiting on transfer endpoint
3. Log suspicious transfer patterns

## Supporting Materials

- Screenshot 1: Transfer from alice to victim
- Screenshot 2: Victim account balance decreased
- Video: poc_transfer_bypass.mp4

````

---

## ৫. Duplicate Avoidance

```bash
# Duplicate = অন্য কেউ আগে report করেছে → $0!

# ─── Check before reporting ───────────────────────────────
# HackerOne:
# Program এর "resolved" reports দেখুন (similar bugs?)
# Program এর disclosed reports পড়ুন

# ─── First mover advantage strategy ───────────────────────
# New program (< 3 months) → low duplicate chance!
# New feature → just released → likely not tested
# New API endpoint → gau/katana দিয়ে খুঁজুন

# ─── Automation → Speed ───────────────────────────────────
# Program adds new scope → immediately recon করুন!
# Monitor: scope changes in program policy

# ─── Variation hunting ────────────────────────────────────
# একটি bug পেলে → বিভিন্ন endpoint এ একই bug খুঁজুন
# "Variant analysis" → sibling vulnerabilities
````

---

## ৬. Top Bug Bounty Tools

```bash
# Essential toolkit:

# Recon:
pip3 install subfinder amass
go install github.com/tomnomnom/assetfinder@latest
go install github.com/lc/gau/v2/cmd/gau@latest
go install github.com/projectdiscovery/katana/cmd/katana@latest
go install github.com/projectdiscovery/httpx/cmd/httpx@latest
go install github.com/projectdiscovery/nuclei/v2/cmd/nuclei@latest
go install github.com/sensepost/gowitness@latest

# Exploitation:
# Burp Suite Pro (essential!)
# sqlmap, ffuf, dalfox, jwt_tool, gf

# Secret finding:
go install github.com/gitleaks/gitleaks@latest
pip3 install truffleHog

# Update nuclei templates:
nuclei -update-templates

# ─── GF (grep fast) patterns ─────────────────────────────
# github.com/tomnomnom/gf
go install github.com/tomnomnom/gf@latest
# Interesting params:
cat urls.txt | gf sqli  # SQLi params
cat urls.txt | gf ssrf  # SSRF params
cat urls.txt | gf xss   # XSS params
cat urls.txt | gf redirect  # open redirect
```

---

## ৭. Hall of Fame ও Notable Hunters

```
Top Bug Bounty Hunters (Study Their Approach):

1. @hacker_ (Hacker101/HackerOne)
   - Focus: Logic flaws, account takeover
   - Earning: $1M+

2. @jackds (Geekboy/Jackds)
   - Focus: Subdomain takeover, recon-heavy

3. @payloadartist (Prateek Tiwari)
   - Skill: IDOR, Business Logic
   - Blog: payloadartist.com

4. @ngylam (Nguyễn Lâm Thành)
   - Focus: Web vulnerabilities, OSCP/OSED certified

Real Bounty Reports to Read:
├── Shopify: hackerone.com/hacktivity?typ=all&filter=program%3AShopify
├── GitLab: hackerone.com/gitlab → disclosed reports
├── Twitter/X: hackerone.com/twitter → disclosed
└── BugCrowd: bugcrowd.com/programs → hall of fame

YouTube Resources:
├── NahamSec (Live Hacking)
├── STÖK (methodology)
├── Hacker101 (free training)
└── InsiderPhd (beginner to advanced)
```

---

## ✅ চেকলিস্ট

- [ ] HackerOne/Bugcrowd account তৈরি করেছি
- [ ] ১টি program select করে recon করেছি
- [ ] Automated recon pipeline setup করেছি
- [ ] Bug bounty report template বুঝি
- [ ] GF patterns install করেছি
- [ ] Nuclei templates update করেছি
- [ ] ১টি disclosed report পড়েছি (methodology শিখেছি)
- [ ] প্রথম valid bug report submit করেছি!

---

[⬅️ Class 27: CVE Research](class-27.md) | [🏠 হোম](README.md) | [➡️ Class 29: CTF ও Competitive Hacking](class-29.md)
