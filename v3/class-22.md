# ক্লাস ২২: OSINT Mastery — Advanced Intelligence Gathering 🔍

> **লেভেল:** Master | **প্রয়োজনীয় জ্ঞান:** Internet knowledge, Google-fu basics

---

## 🎯 এই ক্লাসে যা শিখবেন

- Google Dorking advanced techniques
- Social media OSINT (LinkedIn, Twitter/X)
- Domain ও email reconnaissance
- Dark web intelligence
- OSINT automation (Python)
- Corporate reconnaissance workflow

---

## ১. Advanced Google Dorking

```bash
# ─── File Discovery ───────────────────────────────────────
site:target.com filetype:pdf "confidential"
site:target.com filetype:xlsx "password"
site:target.com filetype:sql "dump"
site:target.com ext:env OR ext:config OR ext:bak

# ─── Exposed Admin Pages ─────────────────────────────────
site:target.com inurl:admin
site:target.com inurl:login intext:"forgot password"
site:target.com intitle:"phpMyAdmin" "Welcome to phpMyAdmin"

# ─── Sensitive Data ───────────────────────────────────────
site:target.com "not for distribution"
site:target.com "internal use only"
site:target.com "salary" filetype:xlsx

# ─── Technology Fingerprinting ────────────────────────────
site:target.com "Powered by" OR "Built with"
site:target.com intext:"wp-content"       # WordPress
site:target.com intext:"sharepoint"       # SharePoint

# ─── Code Repositories ───────────────────────────────────
site:github.com "target.com" password
site:github.com "target.com" "secret_key"
site:pastebin.com "target.com"

# ─── Job Postings (tech stack reveal!) ────────────────────
site:linkedin.com/jobs "target company" "Java Spring" AWS
# → কী technology ব্যবহার করছে জানা যায়!
```

---

## ২. Email ও Domain Reconnaissance

```bash
# ─── Email Pattern Discovery ──────────────────────────────
# Hunter.io:
curl "https://api.hunter.io/v2/domain-search?domain=target.com&api_key=KEY"

# emailfinder:
pip3 install emailfinder
emailfinder -d target.com

# theHarvester:
theHarvester -d target.com -b google,bing,linkedin,twitter -l 500

# ─── Email Verification ──────────────────────────────────
# verify-email.org, hunter.io verify
# SMTP verify (manual):
telnet mail.target.com 25
HELO test.com
MAIL FROM: test@test.com
RCPT TO: alice@target.com
# 250 = valid, 550 = invalid

# ─── DNS Reconnaissance ───────────────────────────────────
nmap -sn target.com  # ping sweep
dig target.com ANY       # all DNS records
dig txt target.com       # SPF, DKIM records
dig mx target.com        # Mail servers
dig ns target.com        # Name servers

# Subdomain bruteforce:
subfinder -d target.com -all -o subdomains.txt
amass enum -d target.com -o amass_output.txt
gobuster dns -d target.com -w /usr/share/wordlists/subdomains-top1mil.txt

# ─── Shodan (Internet-exposed devices) ────────────────────
shodan search "org:Target Company"
shodan search "hostname:target.com"
shodan search "ssl.cert.subject.cn:target.com"
shodan host TARGET_IP

# ─── Certificate Transparency ────────────────────────────
# crt.sh — SSL certificate database
curl "https://crt.sh/?q=%25.target.com&output=json" | python3 -m json.tool
# → আগে unknown subdomains খুঁজুন!
```

---

## ৩. Social Media OSINT

```python
#!/usr/bin/env python3
# linkedin_osint.py — LinkedIn employee enumeration

import requests, json, time

# LinkedIn OSINT tools:
# - linkedin2username: email format generate করে
# - CrossLinked: scrape without API
# - LinkedInSpy

# ─── CrossLinked দিয়ে ────────────────────────────────────
# python3 CrossLinked.py "Target Company" {first}.{last}@target.com
# → employee list + email addresses!

# ─── Twitter/X OSINT ─────────────────────────────────────
# twint (archived但 still works):
# twint -u target_user --following
# twint -s "target.com" --since 2023-01-01

# Useful Twitter searches:
# from:@ceo_handle → recent tweets
# "@target_company" filter:links → mentions with links
# "@target_company" fired OR "let go" → disgruntled employees?

# ─── Facebook OSINT ───────────────────────────────────────
# Maltego transforms → social network graph
# Intelligence X: intelx.io

# ─── GitHub OSINT ─────────────────────────────────────────
import requests

def github_org_scan(org_name):
    headers = {"Authorization": f"token YOUR_GITHUB_TOKEN"}

    # Repositories:
    repos = requests.get(
        f"https://api.github.com/orgs/{org_name}/repos?per_page=100",
        headers=headers
    ).json()

    for repo in repos:
        print(f"\n[+] Repo: {repo['name']}")

        # Commits:
        commits = requests.get(
            f"https://api.github.com/repos/{org_name}/{repo['name']}/commits?per_page=30",
            headers=headers
        ).json()

        for commit in commits:
            if "author" in commit["commit"] and commit["commit"]["author"]:
                email = commit["commit"]["author"]["email"]
                name = commit["commit"]["author"]["name"]
                if "@" in email:
                    print(f"  Email: {email} ({name})")

github_org_scan("target-company")
```

---

## ৪. Dark Web Intelligence

```bash
# Dark Web (.onion) OSINT:

# ─── Tor Browser Setup ────────────────────────────────────
# torsocks বা Tor network:
sudo apt install tor torsocks
systemctl start tor

# torsocks করুন:
torsocks curl http://darkwebsite.onion/

# ─── Dark Web Search Engines ─────────────────────────────
# Ahmia.fi → clear web frontend for Tor
# Torch → dark web search
# Not Evil → dark web Google

# ─── Data Breach Monitoring ──────────────────────────────
# haveibeenpwned.com API:
curl "https://haveibeenpwned.com/api/v3/breachedaccount/alice@target.com" \
  -H "hibp-api-key: YOUR_KEY"

# IntelligenceX (intelx.io):
# Leaked data search: email, domain, IP

# Dehashed:
curl "https://api.dehashed.com/search?query=domain:target.com" \
  -u "email:api_key"

# ─── Paste Sites Monitoring ──────────────────────────────
# pastebin.com, paste.ee, gist.github.com
# pwnbin: pastebin monitor
python3 pwnbin.py -k "target.com"
```

---

## ৫. OSINT Automation Framework

```python
#!/usr/bin/env python3
# corp_recon.py — Automated corporate reconnaissance

import subprocess, json, os

TARGET = "target.com"
OUTPUT_DIR = f"recon_{TARGET}"
os.makedirs(OUTPUT_DIR, exist_ok=True)

def run(cmd, output_file):
    print(f"[*] Running: {cmd}")
    result = subprocess.run(cmd.split(), capture_output=True, text=True)
    with open(f"{OUTPUT_DIR}/{output_file}", "w") as f:
        f.write(result.stdout)
    return result.stdout

# 1. Subdomain enumeration:
run(f"subfinder -d {TARGET} -silent", "subdomains.txt")
run(f"amass enum -passive -d {TARGET}", "amass_subdomains.txt")

# 2. Certificate transparency:
os.system(f"curl 'https://crt.sh/?q=%25.{TARGET}&output=json' > {OUTPUT_DIR}/crt.json")

# 3. Email harvesting:
run(f"theHarvester -d {TARGET} -b google,bing -l 200 -f {OUTPUT_DIR}/emails", "emails.html")

# 4. Shodan query:
import shodan
api = shodan.Shodan("YOUR_SHODAN_KEY")
results = api.search(f"hostname:{TARGET}")
with open(f"{OUTPUT_DIR}/shodan.json", "w") as f:
    json.dump(results, f, indent=2)

# 5. DNS records:
for rtype in ["A", "MX", "NS", "TXT", "AAAA", "CNAME"]:
    run(f"dig {TARGET} {rtype} +short", f"dns_{rtype.lower()}.txt")

print(f"\n[+] Recon complete! Results: {OUTPUT_DIR}/")
```

---

## ৬. Maltego ও Link Analysis

```
Maltego = OSINT visualization tool (entity graph)

Key Transforms:
├── Domain → IP → Hosting → Other domains
├── Email → Social profiles → Colleagues
├── Company → Employees → Contact info
└── IP → Shodan → Services → Vulnerabilities

Useful Transforms:
├── Shodan (IPs, services)
├── Have I Been Pwned (breaches)
├── VirusTotal (malware, relationships)
├── Censys (certificate, IP data)
└── Pipl/Spokeo (person lookup)

Free alternative: SpiderFoot
spiderfoot -s target.com -m sfp_shodan,sfp_hunter,sfp_github
```

---

## ✅ চেকলিস্ট

- [ ] Advanced Google Dork দিয়ে sensitive file খুঁজেছি
- [ ] Subdomain enum করেছি (subfinder + amass)
- [ ] Certificate transparency search করেছি
- [ ] LinkedIn employee list তৈরি করেছি
- [ ] GitHub org scan করে emails পেয়েছি
- [ ] Shodan দিয়ে IP/port scan করেছি
- [ ] theHarvester দিয়ে emails collected করেছি
- [ ] Automated recon script লিখেছি

---

[⬅️ Class 21: Red Team Ops](class-21.md) | [🏠 হোম](README.md) | [➡️ Class 23: Wireless ও IoT Hacking](class-23.md)
