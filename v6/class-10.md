# ক্লাস ১০: Nuclei Mastery — Template Writing, Automation, Custom Detection 🚀

> **লেভেল:** Intermediate-Advanced | **সময়:** ৫ ঘণ্টা | **পূর্বশর্ত:** Web basics, YAML basics

---

## 🎯 এই ক্লাসে যা শিখব

- Nuclei কী ও কেন এটি সবচেয়ে powerful scanner
- Nuclei rapid installation ও basic scanning
- Template structure (YAML)
- Custom template লেখা: HTTP, DNS, TCP, Headless
- Matcher types: status, word, regex, binary, DSL
- Extractors: JSON, regex, xpath
- Variables, flow control, conditions
- Automation pipeline: subfinder + httpx + nuclei
- Bug bounty-specific templates

---

## 🚀 Nuclei Overview & Installation

```bash
# ══════════════════════════════════════
# WHAT IS NUCLEI?
# ══════════════════════════════════════
# Nuclei = YAML-based vulnerability scanner
# Community templates: 7000+ (github.com/projectdiscovery/nuclei-templates)
# Speed: extremely fast (concurrent, HTTP pipelining)
# Used by: HackerOne, Bugcrowd, Synack, every serious hacker!

# ══════════════════════════════════════
# INSTALLATION
# ══════════════════════════════════════
# Method 1: Go install (easiest):
go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
nuclei -update-templates   # download all community templates

# Method 2: Binary:
curl -L https://github.com/projectdiscovery/nuclei/releases/latest/download/nuclei_linux_amd64.zip -o nuclei.zip
unzip nuclei.zip && mv nuclei /usr/local/bin/
nuclei -version

# Install companion tools:
go install github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
go install github.com/projectdiscovery/httpx/cmd/httpx@latest
go install github.com/projectdiscovery/naabu/cmd/naabu@latest

# ══════════════════════════════════════
# BASIC USAGE
# ══════════════════════════════════════
# Scan single target:
nuclei -u https://target.com

# Scan with specific tags:
nuclei -u https://target.com -tags cve,rce,sqli

# Scan list of targets:
nuclei -l targets.txt -t nuclei-templates/

# Scan only critical/high:
nuclei -u https://target.com -severity critical,high

# Fast scan (top templates):
nuclei -u https://target.com -t cves/ -t exposures/ -t misconfiguration/

# Output to file:
nuclei -u https://target.com -o results.txt -j  # JSON output

# Exclude noisy templates:
nuclei -u https://target.com -exclude-tags dos,fuzzing,brute-force

# Rate limiting (be nice!):
nuclei -u https://target.com -rate-limit 100 -concurrency 25 -timeout 5
```

---

## 📝 Template Structure

```yaml
# ══════════════════════════════════════
# BASIC TEMPLATE SKELETON
# ══════════════════════════════════════
id: my-custom-template     # unique identifier (lowercase, hyphens)

info:
  name: My Custom Detection
  author: your-github-handle
  severity: medium          # info, low, medium, high, critical
  description: |
    What this detects and why it matters.
  reference:
    - https://example.com/cve-link
  tags: custom,web,disclosure

# HTTP request:
http:
  - method: GET
    path:
      - "{{BaseURL}}/admin"
      - "{{BaseURL}}/.env"
      - "{{BaseURL}}/config.php"

    matchers:
      - type: word
        words:
          - "DB_PASSWORD"
          - "APP_SECRET"
        condition: or   # any of these words = match

    matchers-condition: and  # ALL matchers must match

---

# ══════════════════════════════════════
# MATCHER TYPES
# ══════════════════════════════════════
# 1. STATUS CODE matcher:
matchers:
  - type: status
    status:
      - 200
      - 302

# 2. WORD matcher (look for strings in response):
matchers:
  - type: word
    part: body            # body, header, response
    words:
      - "password"
      - "secret"
    case-insensitive: true
    condition: or

# 3. REGEX matcher:
matchers:
  - type: regex
    part: body
    regex:
      - "(?i)mysql.*error"
      - "[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}"

# 4. Binary matcher (for binary responses):
matchers:
  - type: binary
    binary:
      - "504B0304"   # ZIP magic bytes
      - "FFD8FF"     # JPEG magic bytes

# 5. DSL matcher (powerful expressions!):
matchers:
  - type: dsl
    dsl:
      - "status_code == 200 && contains(body, 'password')"
      - "len(body) > 1000 && contains(header, 'X-Frame-Options')==false"
```

---

## 🎯 Custom Templates (Practical Examples)

```yaml
# ══════════════════════════════════════
# EXAMPLE 1: .ENV FILE EXPOSURE
# ══════════════════════════════════════
id: env-file-exposure

info:
  name: Laravel/PHP .env File Exposure
  author: yourgithub
  severity: critical
  tags: config,exposure,laravel

http:
  - method: GET
    path:
      - "{{BaseURL}}/.env"
      - "{{BaseURL}}/.env.backup"
      - "{{BaseURL}}/.env.local"
      - "{{BaseURL}}/.env.production"

    stop-at-first-match: true

    matchers-condition: and
    matchers:
      - type: status
        status:
          - 200
      - type: word
        words:
          - "APP_KEY="
          - "DB_PASSWORD="
          - "AWS_SECRET"
        condition: or
        part: body

---
# ══════════════════════════════════════
# EXAMPLE 2: DETECT SQL INJECTION (ERROR-BASED)
# ══════════════════════════════════════
id: sqli-error-based-detect

info:
  name: SQL Injection Error-Based Detection
  severity: high
  tags: sqli,injection

http:
  - method: GET
    path:
      - "{{BaseURL}}/{{path}}?{{param}}=%27" # single quote

    payloads:
      path:
        - search
        - products
        - users
      param:
        - id
        - q
        - search
        - category

    attack: clusterbomb # all combinations

    matchers:
      - type: regex
        part: body
        regex:
          - "(?i)(sql syntax|mysql_fetch|ORA-[0-9]{4,}|microsoft.*sql.*server|unclosed quotation mark)"
          - "(?i)warning.*mysql.*|valid.*mysql.*result"

---
# ══════════════════════════════════════
# EXAMPLE 3: SPRING BOOT ACTUATOR EXPOSURE
# ══════════════════════════════════════
id: springboot-actuator-exposed

info:
  name: Spring Boot Actuator Endpoints Exposed
  severity: medium
  tags: springboot,exposure,java

http:
  - method: GET
    path:
      - "{{BaseURL}}/actuator"
      - "{{BaseURL}}/actuator/env"
      - "{{BaseURL}}/actuator/health"
      - "{{BaseURL}}/actuator/info"
      - "{{BaseURL}}/actuator/beans"
      - "{{BaseURL}}/actuator/mappings"
      - "{{BaseURL}}/actuator/logfile"

    matchers-condition: and
    matchers:
      - type: status
        status:
          - 200
      - type: word
        words:
          - '"status"'
          - '"components"'
        condition: or

---
# ══════════════════════════════════════
# EXAMPLE 4: CUSTOM HEADER INJECTION CHECK
# ══════════════════════════════════════
id: ssrf-via-referer

info:
  name: SSRF via Referer/X-Forwarded-Host
  severity: medium
  tags: ssrf,oast

http:
  - method: GET
    path:
      - "{{BaseURL}}"

    headers:
      Referer: "https://{{interactsh-url}}"
      X-Forwarded-Host: "{{interactsh-url}}"
      X-Forwarded-For: "{{interactsh-url}}"

    matchers:
      - type: word
        part: interactsh_protocol
        words:
          - "http"
          - "dns"
        condition: or

---
# ══════════════════════════════════════
# EXAMPLE 5: EXTRACTORS
# ══════════════════════════════════════
id: api-key-extractor

info:
  name: API Key Extractor from Response
  severity: info

http:
  - method: GET
    path:
      - "{{BaseURL}}/config.js"
      - "{{BaseURL}}/static/app.js"

    matchers:
      - type: regex
        regex:
          - "[\"']?(api_key|apiKey|API_KEY)[\"']?\\s*[:=]\\s*[\"']([a-zA-Z0-9_\\-]{20,})[\"']"

    extractors:
      - type: regex
        part: body
        regex:
          - "[\"']?(api_key|apiKey)[\"']?\\s*[:=]\\s*[\"']([a-zA-Z0-9_\\-]{20,})[\"']"
        group: 2 # capture group 2 = the actual key value
        name: api_key
```

---

## 🤖 Automation Pipeline

```bash
# ══════════════════════════════════════
# FULL RECON + SCAN PIPELINE
# ══════════════════════════════════════
TARGET="target.com"

# 1. Find subdomains:
subfinder -d $TARGET -silent -o subdomains.txt
echo $TARGET >> subdomains.txt

# 2. Check which are alive:
httpx -l subdomains.txt -silent -o alive.txt \
    -status-code -title -tech-detect -web-server

# 3. Quick port scan:
naabu -l subdomains.txt -p 80,443,8080,8443,3000,5000,4000 \
    -silent -o ports.txt

# 4. Nuclei scan:
nuclei -l alive.txt \
    -t cves/ \
    -t exposures/ \
    -t misconfiguration/ \
    -t technologies/ \
    -t vulnerabilities/ \
    -severity medium,high,critical \
    -rate-limit 150 \
    -bulk-size 25 \
    -o nuclei_results.json \
    -j  # JSON format

# 5. Parse results:
cat nuclei_results.json | python3 -c "
import sys, json
for line in sys.stdin:
    r = json.loads(line)
    if r.get('info', {}).get('severity') in ['high', 'critical']:
        print(f\"[{r['info']['severity'].upper()}] {r['info']['name']} → {r['host']}\")
"

# ══════════════════════════════════════
# CONTINUOUS SCANNING (CRON JOB)
# ══════════════════════════════════════
cat > /usr/local/bin/daily-scan.sh << 'BASH'
#!/bin/bash
TARGET="$1"
DATE=$(date +%Y%m%d)
OUTPUT="/results/$TARGET/$DATE"
mkdir -p $OUTPUT

# Discover
subfinder -d $TARGET -silent | \
httpx -silent | \
nuclei -t cves/ -t exposures/ -severity high,critical \
    -o $OUTPUT/nuclei.json -j

# Alert on new findings:
if [ -s $OUTPUT/nuclei.json ]; then
    # Send Telegram notification:
    curl -s -X POST "https://api.telegram.org/bot$BOT_TOKEN/sendMessage" \
        -d "chat_id=$CHAT_ID" \
        -d "text=🚨 NEW FINDING on $TARGET! Check $OUTPUT/nuclei.json"
fi
BASH
chmod +x /usr/local/bin/daily-scan.sh

# Add to cron (run daily at 2 AM):
(crontab -l; echo "0 2 * * * /usr/local/bin/daily-scan.sh target.com") | crontab -

# ══════════════════════════════════════
# BUG BOUNTY AUTOMATION
# ══════════════════════════════════════
# Fast scan on new program targets:
cat > bb_scan.sh << 'BASH'
#!/bin/bash
set -e

SCOPE_FILE="$1"  # file with IPs/domains

echo "[*] Running BB scan on $SCOPE_FILE"

# Passive recon
subfinder -dL $SCOPE_FILE -all -o subs_passive.txt
cat $SCOPE_FILE >> subs_passive.txt

# Active:
dnsx -l subs_passive.txt -silent -o subs_resolved.txt

# HTTP probing:
httpx -l subs_resolved.txt -silent -o alive_with_meta.txt \
    -status-code -title -method -content-length -tech-detect

# Nuclei:
nuclei -l alive_with_meta.txt \
    -t ~/nuclei-templates/cves/ \
    -t ~/nuclei-templates/exposures/configs/ \
    -t ~/nuclei-templates/misconfiguration/ \
    -t ~/my-custom-templates/ \
    -severity high,critical \
    -rl 100 -bs 20 -o bb_results.json -j 2>/dev/null

# Summary:
TOTAL=$(cat bb_results.json 2>/dev/null | wc -l)
echo "[*] Done! Found $TOTAL potential issues"
cat bb_results.json | python3 -c "
import sys,json
for l in sys.stdin:
    r=json.loads(l)
    print(f'[{r[\"info\"][\"severity\"]}] {r[\"info\"][\"name\"]} - {r[\"host\"]}')
"
BASH
chmod +x bb_scan.sh
```

---

## 🎩 Pro Tips

```bash
# Tip 1: nuclei-templates GitHub = your toolkit
git clone https://github.com/projectdiscovery/nuclei-templates
# Update regularly:
nuclei -update-templates

# Tip 2: Custom templates folder
mkdir ~/my-nuclei-templates
# Put company-specific, program-specific templates here
nuclei -t ~/my-nuclei-templates/ -l targets.txt

# Tip 3: Use interactsh for OOB (out-of-band) detection
# Interactsh built into Nuclei:
nuclei -u target.com -t blind-ssrf/ -interactsh-server https://interactsh.com

# Tip 4: Rate limit matters!
# Bug bounty: keep rate-limit low (50-100 req/s) or you'll be banned!
# Internal lab: can go higher (500+)
nuclei -rl 50 -bs 10   # gentle

# Tip 5: Validate findings manually
# Nuclei generates false positives
# Always manually verify before reporting!
# True positive rate improves with better matcher conditions

# Tip 6: Technology-specific scans
# After detecting tech (httpx -tech-detect):
# Target is WordPress?
nuclei -u target.com -tags wordpress
# Target is Drupal?
nuclei -u target.com -tags drupal
# Target is Jira?
nuclei -u target.com -tags jira,atlassian
```

---

## ✅ চেকলিস্ট

- [ ] Nuclei install করেছি ও `nuclei -u testphp.vulnweb.com` চালিয়েছি
- [ ] Custom .env exposure detection template লিখেছি
- [ ] Custom SQLi error-based detection template লিখেছি
- [ ] subfinder + httpx + nuclei pipeline চালিয়েছি
- [ ] Nuclei JSON output parse করে high/critical filter করেছি
- [ ] interactsh দিয়ে OOB detection template লিখেছি
- [ ] নিজের bug bounty automation script তৈরি করেছি
