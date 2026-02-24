# ক্লাস ২৬: Pentest Report Writing — Structure, Screenshots, Risk Rating, Executive Summary 📋

> **লেভেল:** Professional | **সময়:** ৬ ঘণ্টা | **পূর্বশর্ত:** Basic security knowledge, technical writing

---

## 🎯 এই ক্লাসে যা শিখব

- Professional pentest report কেন গুরুত্বপূর্ণ
- Report structure ও sections
- Executive Summary writing
- Vulnerability documentation format
- CVSS scoring (v3.1)
- Risk rating methodology
- Evidence collection (screenshots, PoC)
- Remediation recommendations
- De-brief presentation
- Real report templates

---

## 📄 Report Structure Overview

```
PROFESSIONAL PENTEST REPORT STRUCTURE:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

 COVER PAGE           → Client, Date, Confidentiality
       ↓
 TABLE OF CONTENTS    → Clickable sections
       ↓
 EXECUTIVE SUMMARY    → Non-technical overview
 (2-3 pages)         → Business risk, top findings
                       → Overall security posture
                       → Key recommendations
       ↓
 ENGAGEMENT OVERVIEW
 (1-2 pages)         → Scope, methodology, timeline
                       → Testing environment
                       → Rules of engagement
       ↓
 FINDINGS SUMMARY     → Table of all findings
 (1 page)            → Severity distribution chart
                       → CVSS scores
       ↓
 DETAILED FINDINGS    → One section per vulnerability
 (bulk of report)    → Description, Impact, PoC, Fix
       ↓
 APPENDIX             → Tools used, raw output
                       → Remediation roadmap

Audience:
• Executive Summary → CEO, CISO, non-technical
• Technical Details → Dev/Ops/Security team
```

---

## 📊 CVSS v3.1 Scoring

```python
# ═══════════════════════════════════════════════
# CVSS v3.1 — Common Vulnerability Scoring System
# Score: 0.0 - 10.0
# ═══════════════════════════════════════════════

# SCORE RANGES:
# 0.1 - 3.9 → LOW
# 4.0 - 6.9 → MEDIUM
# 7.0 - 8.9 → HIGH
# 9.0 - 10.0 → CRITICAL

# CVSS VECTOR COMPONENTS:
# AV (Attack Vector):   N=Network, A=Adjacent, L=Local, P=Physical
# AC (Attack Complexity): L=Low, H=High
# PR (Privileges Required): N=None, L=Low, H=High
# UI (User Interaction): N=None, R=Required
# S  (Scope): U=Unchanged, C=Changed
# C  (Confidentiality Impact): N=None, L=Low, H=High
# I  (Integrity Impact): N, L, H
# A  (Availability Impact): N, L, H

# Examples:
cvss_examples = {
    "SQL Injection (auth bypass + data dump)": {
        "vector": "CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H",
        "score": 9.8,
        "severity": "CRITICAL",
        "notes": "Network exploitable, no auth required, all impacts high"
    },
    "Stored XSS": {
        "vector": "CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:L/I:L/A:N",
        "score": 5.4,
        "severity": "MEDIUM",
        "notes": "User interaction required, low privileges needed"
    },
    "IDOR (view other users' data)": {
        "vector": "CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N",
        "score": 6.5,
        "severity": "MEDIUM",
        "notes": "Auth needed, confidentiality only"
    },
    "RCE via File Upload": {
        "vector": "CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H",
        "score": 9.9,
        "severity": "CRITICAL",
        "notes": "Scope changed (impacts other systems)"
    },
    "Weak Password Policy": {
        "vector": "CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H",
        "score": 8.1,
        "severity": "HIGH",
        "notes": "High complexity (brute force needed)"
    },
}

for vuln, data in cvss_examples.items():
    print(f"[{data['severity']}] {data['score']} — {vuln}")
    print(f"  Vector: {data['vector']}")
    print()

# Calculate CVSS score online:
# → https://nvd.nist.gov/vuln-metrics/cvss/v3-calculator
```

---

## 📝 Vulnerability Finding Template

````markdown
# ═══════════════════════════════════════════════

# VULNERABILITY FINDING TEMPLATE

# ═══════════════════════════════════════════════

## Finding #001: SQL Injection in Login Endpoint

**Severity:** CRITICAL  
**CVSS Score:** 9.8 (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H)  
**Affected URL:** `https://target.com/api/v1/login`  
**CVE Reference:** N/A (discovered during engagement)  
**CWE:** CWE-89 (SQL Injection)

---

### Description

The `/api/v1/login` endpoint is vulnerable to SQL Injection
in the `username` parameter. An unauthenticated attacker can
craft a malicious SQL query to bypass authentication and gain
administrative access to the application.

### Impact

- **Authentication Bypass:** Attacker can log in as any user,
  including administrators, without knowing their password.
- **Data Exfiltration:** All user records including PII (names,
  emails, hashed passwords) can be extracted.
- **Database Compromise:** The database server can be compromised
  depending on configuration (e.g., `xp_cmdshell` on MSSQL).

### Technical Details

**Request:**

```http
POST /api/v1/login HTTP/1.1
Host: target.com
Content-Type: application/json

{"username": "admin' OR '1'='1'--", "password": "anything"}
```
````

**Response (showing successful auth bypass):**

```json
{ "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...", "role": "admin" }
```

**sqlmap Confirmation:**

```bash
sqlmap -u https://target.com/api/v1/login \
    --data='{"username":"*","password":"test"}' \
    --dbms=mysql --dbs
# [INFO] parameter 'username' is injectable → MySQL
# Database: production_db
# Tables: users, orders, credit_cards
```

### Proof of Concept

1. Navigate to `https://target.com/login`
2. Enter username: `admin' OR '1'='1'--`
3. Enter any password
4. Click "Login"
5. Observe: Successful login as `admin@target.com`

**Screenshot:** [0001_sqli_login_bypass.png]

### Remediation

**Immediate (1-2 days):**

- Implement parameterized queries / prepared statements
- Never concatenate user input directly into SQL strings

**Short-term (1 week):**

- Apply input validation and sanitization
- Deploy WAF with SQL injection rules

**Long-term:**

- ORM framework (SQLAlchemy, Hibernate)
- Regular DAST scanning in CI/CD pipeline

**Secure Code Example:**

```python
# Vulnerable:
query = f"SELECT * FROM users WHERE username='{username}'"

# Fixed (parameterized):
cursor.execute("SELECT * FROM users WHERE username = %s", (username,))
```

**OWASP Reference:** https://owasp.org/www-community/attacks/SQL_Injection

---

````

---

## 🏢 Executive Summary Template

```markdown
# ═══════════════════════════════════════════════
# EXECUTIVE SUMMARY TEMPLATE
# Non-technical audience — business language!
# ═══════════════════════════════════════════════

## Executive Summary

### Engagement Overview

[Company Name] engaged [Pentesting Firm] to conduct a Web Application
Penetration Test of their e-commerce platform between January 15-30, 2024.
The objective was to identify security vulnerabilities before they could
be exploited by malicious actors.

### Overall Security Posture

**Overall Risk Rating: HIGH** ⚠️

The assessment revealed significant security vulnerabilities that pose
a substantial risk to [Company Name]'s operations, customer data, and
regulatory compliance. Immediate remediation is strongly recommended.

### Findings Summary

| Severity  | Count | Examples                                    |
|-----------|-------|---------------------------------------------|
| Critical  | 2     | SQL Injection, Unauthenticated RCE           |
| High      | 4     | IDOR, Stored XSS, Weak Session Management   |
| Medium    | 7     | CSRF, Missing Security Headers, XXE          |
| Low       | 5     | Information Disclosure, Version Exposure     |
| Info      | 3     | Recommendations for hardening                |
| **Total** | **21**|                                             |

### Business Risk

The most critical finding — SQL Injection in the login system —
allows an attacker to access ALL customer data (including 850,000
user accounts with payment information), potentially resulting in:

- **Financial Impact:** Regulatory fines under GDPR up to 4% of
  annual revenue (~$2.4M based on reported revenue)
- **Reputational Damage:** Customer data breach notification required
- **Legal Exposure:** Class action lawsuit risk from affected users

### Top 3 Priority Recommendations

1. **CRITICAL — Fix SQL Injection (within 48 hours):** Implement
   parameterized queries in the login and search functionality.
   Development time: ~4 hours.

2. **HIGH — Address Direct Object References (within 1 week):**
   Implement proper authorization checks so users can only access
   their own data. Estimated development time: 3-5 days.

3. **HIGH — Update TLS Configuration (within 1 week):** Disable
   TLS 1.0/1.1 and weak cipher suites to prevent cryptographic
   downgrade attacks.

### Positive Findings

- HTTPS enforced across all pages
- Password hashing using bcrypt (correct)
- Two-factor authentication available (though not enforced)
````

---

## 🛠️ Evidence Collection Best Practices

```bash
# ═══════════════════════════════════════════════
# EVIDENCE COLLECTION DURING TESTING
# ═══════════════════════════════════════════════

# 1. Burp Suite logging:
# → Project → Project Options → Misc → Logging → enable
# → Saves all requests/responses to file
burpsuite --project-file pentest_target_20240115.burp

# 2. Terminal session logging:
# Log entire terminal session:
script -a pentest_$(date +%Y%m%d).log
# Everything typed + output is saved!
exit  # Stop logging

# 3. Screenshot tool:
# Linux: gnome-screenshot, flameshot, scrot
flameshot gui  # Interactive screenshot with annotations

# 4. Screenshot naming convention:
# FINDINGID_DESCRIPTION_STEP.png
# 0001_sqli_login_bypass_step1.png
# 0001_sqli_login_bypass_request.png
# 0001_sqli_login_bypass_response.png

# 5. Organize evidence:
mkdir -p pentest_CLIENTNAME_20240115/{evidence,screenshots,tools,reports}

# 6. Video PoC for complex exploits:
# OBS Studio or ffmpeg:
ffmpeg -f x11grab -r 25 -s 1920x1080 -i :0 -vcodec libx264 \
    evidence/0002_rce_exploit_poc.mp4

# 7. Hash all evidence for integrity:
sha256sum evidence/* > evidence_hashes.txt
# Proves evidence wasn't modified after collection!

# 8. Self-contained PoC script:
cat > poc_0001_sqli.py << 'EOF'
#!/usr/bin/env python3
"""
PoC: SQL Injection in /api/v1/login
CVSS: 9.8 CRITICAL
"""
import requests

TARGET = "https://target.com/api/v1/login"
payload = {"username": "admin' OR '1'='1'--", "password": "x"}

r = requests.post(TARGET, json=payload)
print(f"Status: {r.status_code}")
if r.status_code == 200 and "token" in r.text:
    print("[!] VULNERABLE: Auth bypassed!")
    print(f"Token: {r.json().get('token', 'N/A')[:50]}")
else:
    print("[+] Not vulnerable (patched)")
EOF
python3 poc_0001_sqli.py
```

---

## ✅ চেকলিস্ট

- [ ] CVSS v3.1 calculator ব্যবহার করে 5টি vulnerability score করেছি
- [ ] একটি finding সম্পূর্ণ template দিয়ে লিখেছি
- [ ] Executive Summary (non-technical) draft করেছি
- [ ] Burp Suite project logging enable করেছি
- [ ] Screenshot naming convention ব্যবহার করেছি
- [ ] Evidence directory structure তৈরি করেছি
- [ ] SHA256 hash দিয়ে evidence হিউ integrity protect করেছি
- [ ] একটি self-contained PoC script লিখেছি
