# ক্লাস ২৩: Red Team Operations — OSINT, Recon Framework, Physical, Ops Planning 🔴

> **লেভেল:** Advanced | **সময়:** ৫ ঘণ্টা | **পূর্বশর্ত:** সব আগের ক্লাস

---

## 🎯 এই ক্লাসে যা শিখব

- Red Team vs Penetration Test পার্থক্য
- OSINT Framework — complete methodology
- Target profiling (company + employees)
- Google dorking advanced
- Dark web ও leaked data research
- Physical security reconnaissance
- Social media intelligence (SOCMINT)
- Maltego — visual OSINT
- OSINT tools: Recon-ng, SpiderFoot

---

## 🔴 Red Team কী?

```
Penetration Test:
- Scope limited (find vulns in X)
- Usually no stealth requirement
- Report all findings
- Duration: weeks

Red Team Operation:
- Objective-based (reach DC, steal data)
- Stealth: don't get caught!
- Pass Blue Team (defenders)
- Duration: months
- Emulate real APT TTPs

Red Team Phases:
1. Reconnaissance (passive + active OSINT)
2. Initial Access (phishing, web exploit, physical)
3. Establish Foothold (C2, persistence)
4. Lateral Movement (pivot, escalate)
5. Objective Achievement (domain admin, data exfil)
6. Reporting + Debrief

MITRE ATT&CK Framework:
- 14 tactics, 200+ techniques
- Adversary behavior reference
- att&ck.mitre.org
```

---

## 🕵️ OSINT Methodology

```
OSINT Framework:
osintframework.com — categorized tools

Phase 1: Define Target (Company + Employees)
↓
Phase 2: Passive Recon (no direct contact)
  - Domain/IP discovery
  - Employee enumeration
  - Technology stack fingerpint
  - Social media presence
  - Job listings analysis
  - Dark web checks
↓
Phase 3: Active Recon
  - DNS brute force
  - Port scanning
  - Web crawling
↓
Phase 4: Data Correlation
  - Link all findings
  - Build target profile
  - Identify vulnerabilities

Key OSINT Sources:
- Shodan/Censys (infrastructure)
- LinkedIn (employees)
- GitHub (source code leaks)
- crt.sh (subdomains)
- WHOIS/RDAP (registrant info)
- Google/Bing dorking
- Hunter.io (emails)
- HaveIBeenPwned (breached accounts)
- Wayback Machine (old pages)
```

---

## 🔍 Google Dorking Mastery

```bash
# Google operators:
# site:       restrict to domain
# inurl:      URL contains
# intitle:    title contains
# intext:     page contains
# filetype:   specific file extension
# cache:      Google's cached version
# link:       pages linking to URL
# -           exclude term
# " "         exact phrase
# OR          either term
# *           wildcard

# ══════════════════════════════════════
# SENSITIVE FILE DISCOVERY
# ══════════════════════════════════════
site:target.com filetype:pdf "confidential"
site:target.com filetype:xlsx intitle:"password"
site:target.com filetype:sql
site:target.com filetype:env
site:target.com filetype:conf
site:target.com filetype:log
site:target.com ext:bak
site:target.com ext:php.bak
site:target.com ext:old

# ══════════════════════════════════════
# LOGIN PAGES
# ══════════════════════════════════════
site:target.com inurl:login | inurl:admin | inurl:portal
site:target.com intitle:"admin panel"
site:target.com inurl:wp-admin
site:target.com inurl:phpmyadmin

# ══════════════════════════════════════
# EMAIL HARVESTING
# ══════════════════════════════════════
"@target.com" filetype:pdf
"@target.com" filetype:xlsx
site:linkedin.com "target company" "email"

# ══════════════════════════════════════
# EXPOSED SERVICES
# ══════════════════════════════════════
intitle:"index of" site:target.com   # directory listing!
intext:"powered by" site:target.com  # technology fingerprint
site:target.com inurl:api            # API endpoints
site:target.com inurl:v1 | inurl:v2  # API versions

# ══════════════════════════════════════
# CODE REPOSITORIES
# ══════════════════════════════════════
site:github.com "target.com" password
site:github.com "target.com" secret
site:gitlab.com "target.com" api_key
site:bitbucket.org "target.com"

# ══════════════════════════════════════
# GOOGLE DORK DATABASE
# ══════════════════════════════════════
# Exploit-DB Google Hacking Database (GHDB):
# exploit-db.com/google-hacking-database

# Pagodo (automated dorking):
git clone https://github.com/opsdisk/pagodo
python3 pagodo.py -d target.com -g dorks/google_dorks_2024.txt -s -l 50
```

---

## 👥 Employee Profiling (LinkedIn OSINT)

```bash
# ══════════════════════════════════════
# LINKEDIN RECON
# ══════════════════════════════════════
# Find all employees at company:
site:linkedin.com/in "Target Company"

# Find specific roles:
site:linkedin.com/in "Target Company" "Security Engineer"
site:linkedin.com/in "Target Company" "DevOps"

# Email format guess:
# John Smith → jsmith@company.com, john.smith@company.com
# Verify with hunter.io!

# ══════════════════════════════════════
# EMAIL TOOLS
# ══════════════════════════════════════
# Hunter.io:
curl "https://api.hunter.io/v2/domain-search?domain=target.com&api_key=KEY"
# Returns: all found emails + confidence + sources

# theHarvester (covered in class 15):
theHarvester -d target.com -b linkedin -l 500

# PhoneBook.cz (massive email database):
# phonebook.cz → search domain

# Dehashed (leaked credentials):
# dehashed.com → search email/username/domain
# Find old passwords from breaches!

# ══════════════════════════════════════
# GITHUB RECON
# ══════════════════════════════════════
# Search GitHub for sensitive info:
# github.com → Search → "target.com" password

# GitHub API:
curl "https://api.github.com/search/code?q=target.com+password" \
    -H "Authorization: token YOUR_TOKEN"

# Tools:
# truffleHog (git secret scanning):
trufflehog github --org=target-org  # scan entire org
trufflehog git https://github.com/target/repo  # specific repo

# Gitrob:
gitrob analyze target-org

# gitleaks:
gitleaks detect --source=/path/to/repo

# ══════════════════════════════════════
# EMPLOYEE SOCIAL MEDIA
# ══════════════════════════════════════
# Twitter/X: Find employees who tweet about work
# Instagram: Photos of office (badge, screen, layout)
# Facebook: Personal info → security questions!

# Username check across platforms:
# Sherlock:
python3 sherlock target_username

# WhatsMyName:
python3 whatsmyname.py -u username
```

---

## 🌑 Dark Web ও Breach Data Research

```bash
# ══════════════════════════════════════
# CHECKING BREACHED CREDENTIALS
# ══════════════════════════════════════
# HaveIBeenPwned API:
curl "https://haveibeenpwned.com/api/v3/breachedaccount/victim@target.com" \
    -H "hibp-api-key: YOUR_KEY"

# HaveIBeenPwned range (k-anonymity):
# Hash email, check first 5 chars:
python3 - <<'EOF'
import hashlib, requests
email = "victim@target.com"
h = hashlib.sha1(email.encode()).hexdigest().upper()
prefix, suffix = h[:5], h[5:]
r = requests.get(f"https://api.pwnedpasswords.com/range/{prefix}")
for line in r.text.splitlines():
    if line.split(':')[0] == suffix:
        print(f"Password in {line.split(':')[1]} breaches!")
EOF

# Dehashed (commercial):
curl "https://api.dehashed.com/search?query=domain:target.com" \
    -u email:apikey -H "Accept: application/json"

# ══════════════════════════════════════
# DARK WEB MONITORING (OSINT only)
# ══════════════════════════════════════
# Tor browser → onion sites (legal to browse)
# Paste sites: 0bin.net, pastebin.tor2web

# DarkSearch.io (dark web search engine):
# darksearch.io → search: "target.com"

# IntelligenceX:
# intelx.io → search company name, domain, email
# Has dark web ও breach data

# ══════════════════════════════════════
# PASTE SITE MONITORING
# ══════════════════════════════════════
# Pastebin, hastebin, GitHub Gist — credentials posted!

# PasteHunter:
git clone https://github.com/kevthehermit/PasteHunter
python3 pastehunter.py -s target  # monitor for target mentions
```

---

## 🏢 Physical Reconnaissance

```bash
# Physical recon → find entry points before engagement

# ══════════════════════════════════════
# GOOGLE MAPS / STREET VIEW
# ══════════════════════════════════════
# Identify:
# - Building entrances (single? multiple?)
# - Card readers (type?)
# - Badge colors from employee photos
# - Parking (tailgating opportunity)
# - Smoking areas (easy access point)
# - CCTV camera positions

# ══════════════════════════════════════
# EMPLOYEE BADGE RECON
# ══════════════════════════════════════
# LinkedIn profile photos → often shows badge!
# Conference talks on YouTube → badge visible
# Company events photos → badge system type (HID? RFID?)

# RFID badge cloning:
# Proxmark3 → clone HID/MIFARE badges
proxmark3> hw tune               # tune antenna
proxmark3> hf search             # scan for HID cards
proxmark3> lf hid read           # read HID
proxmark3> lf hid clone <card_id> # clone to blank card

# ══════════════════════════════════════
# DUMPSTER DIVING (legal in many places)
# ══════════════════════════════════════
# Corporate trash →
# - Old org charts (names + titles)
# - Shredded documents (reconstruct!)
# - Outdated equipment (hard drives!)
# - Post-it notes with passwords
# - Receipts (supplier relationships)

# ══════════════════════════════════════
# WARDRIVING
# ══════════════════════════════════════
kismet -c wlan0mon               # detect WiFi networks near office
# Map WiFi: SSID, BSSID, channel, security type

# ══════════════════════════════════════
# VEHICLE INTELLIGENCE
# ══════════════════════════════════════
# Parking lot → employee bumper stickers
# Identify: executives (reserved spots)
# Cars with university stickers → hire from that school
```

---

## 🔧 Maltego — Visual OSINT

```bash
# Maltego: Graph-based OSINT tool
# Connects entities: person ↔ email ↔ domain ↔ IP ↔ phone

# Install: maltego.com (free community edition)

# Key transforms:
# Domain → DNS / IP / WHOIS
# Email → Breach data / Social media
# Person → LinkedIn / Twitter
# Phone → Carrier / Location
# IP → Organization / Geolocation

# Workflow example:
# 1. Create Person entity: "John Smith"
# 2. Run transform: Find email addresses
# 3. Run transform: Find social media profiles
# 4. Run transform: Find associated domains
# 5. Each finding becomes entity → expand!

# Community transforms:
# Shodan transform (requires API key)
# VirusTotal transform
# HaveIBeenPwned transform

# Alternative: Spiderfoot
python3 -m pip install spiderfoot
python3 sf.py -l 127.0.0.1:5001   # web UI
# Then: http://127.0.0.1:5001
# Scan target.com → 200+ modules auto-run
```

---

## 📊 Recon-ng Framework

```bash
# Recon-ng: Modular OSINT framework (like Metasploit for OSINT)

recon-ng       # start

# Workspace:
workspaces create target-corp
workspaces select target-corp

# Add seeds:
db insert domains domain=target.com
db insert companies company="Target Corp" domain=target.com

# List modules:
marketplace search

# Install module:
marketplace install recon/domains-hosts/google_site_web

# Use module:
modules load recon/domains-hosts/google_site_web
options set SOURCE target.com
run

# Key modules:
# recon/domains-hosts/findsubdomains         # subdomain discovery
# recon/domains-contacts/hunter_io           # email harvesting (need API key)
# recon/hosts-hosts/shodan_hostname          # Shodan lookup
# recon/profiles-contacts/linkedin_auth      # LinkedIn auth users

# Show data:
db query SELECT * FROM hosts
db query SELECT * FROM contacts
db query SELECT * FROM domains

# Export:
reporting/json -f report.json
reporting/html -f report.html
```

---

## 🎩 Pro Tips

```bash
# Tip 1: Automate OSINT with SpiderFoot
# 200+ data sources, visual graph
python3 sf.py -q target.com -o report.json \
    -m sfp_shodan,sfp_hunter,sfp_github,sfp_certspotter

# Tip 2: Job listings = technology mapping
# "We use AWS, Kubernetes, Terraform, Python"
# → Attack surface known!
# LinkedIn jobs: site:linkedin.com "Target Corp" jobs "python"
# Indeed: indeed.com "Target Corp" engineer

# Tip 3: GitHub org leak check
# github.com/{org_name} → list all public repos
# Look for: .env, config.yml, secrets, db passwords

# Tip 4: Certificate transparency = subdomain goldmine
curl "https://crt.sh/?q=%.target.com&output=json" | \
    jq -r '.[].name_value' | sort -u | grep -v '\*' > subs.txt

# Tip 5: Tech stack recon
# BuiltWith: builtwith.com/target.com
# Wappalyzer browser extension
# Nmap + whatweb:
whatweb target.com -v

# Tip 6: OSINT for BugBounty
# Tools: amass, subfinder, httpx, nuclei, gau, waybackurls
cat subs.txt | httpx -silent | nuclei -t vulnerabilities/
```

---

## ✅ চেকলিস্ট

- [ ] Google dorking করে sensitive files পেয়েছি
- [ ] theHarvester দিয়ে employee emails collect করেছি
- [ ] GitHub-এ credential leak খুঁজেছি (trufflehog)
- [ ] HaveIBeenPwned দিয়ে breached accounts check করেছি
- [ ] Maltego দিয়ে entity graph তৈরি করেছি
- [ ] Recon-ng workspace সেটআপ করেছি
- [ ] SpiderFoot auto-scan করেছি
- [ ] Physical recon checklist prepare করেছি
