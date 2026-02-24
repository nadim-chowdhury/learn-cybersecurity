# ক্লাস ২৮: Penetration Test Report Writing — Executive to Technical 📄

> **লেভেল:** Master | **পূর্বশর্ত:** Penetration testing experience (v1-v4)

---

## 🎯 এই ক্লাসে যা শিখব

- Professional pentest report structure
- Executive summary writing
- Technical findings documentation
- CVSS scoring ও risk rating
- Remediation recommendations
- Proof-of-concept evidence formatting
- Client communication
- Report templates ও automation

---

## 📋 Report Structure

```
Penetration Test Report
├── Cover Page
├── Table of Contents
├── Executive Summary          ← C-suite audience (non-technical)
│   ├── Scope & Objectives
│   ├── Overall Risk Rating
│   ├── Key Findings Summary
│   └── Strategic Recommendations
├── Methodology                ← How testing was conducted
│   ├── Testing Approach (PTES/OWASP)
│   ├── Rules of Engagement
│   └── Tools Used
├── Technical Findings         ← Security engineers/developers
│   ├── Finding #1 (Critical)
│   ├── Finding #2 (High)
│   └── ...
├── Attack Narrative           ← Story of full compromise chain
├── Remediation Roadmap        ← Prioritized fix list
└── Appendices
    ├── Scope Details
    ├── Scan Output
    └── Tool References
```

---

## 📊 Executive Summary Template

```markdown
# Executive Summary

## Assessment Overview

[CompanyName] engaged [PentestFirm] to conduct an [Internal/External/Web App]
penetration test of [scope] between [date_start] and [date_end].
The primary objective was to identify exploitable vulnerabilities that could
lead to unauthorized access to critical systems and sensitive data.

## Overall Risk Rating: 🔴 CRITICAL

| Severity    | Count |
| ----------- | ----- |
| 🔴 Critical | 2     |
| 🟠 High     | 5     |
| 🟡 Medium   | 8     |
| 🟢 Low      | 4     |
| ℹ️ Info     | 12    |

## Key Findings Summary

During testing, the assessment team successfully:

- Gained **full domain compromise** (Domain Admin) via ADCS ESC1 attack
- Exfiltrated **sensitive HR data** (PII of 50,000+ employees)
- Demonstrated **3 critical RCEs** on internet-facing services

## Top 3 Critical Findings

1. **ADCS Misconfiguration (ESC1)** — Unauthenticated users can obtain
   Domain Admin tickets via vulnerable certificate template.
   _Immediate Action Required_

2. **SQL Injection in Login Portal** — Unauthenticated attacker can dump
   entire customer database including plaintext passwords.
   _Immediate Action Required_

3. **Unpatched Exchange Server (CVE-2024-XXXX)** — Remote code execution
   without authentication on mail server.
   _Immediate Action Required_

## Strategic Recommendations

1. **Immediate (0-7 days)**: Patch CVE-2024-XXXX, disable ESC1 template
2. **Short-term (1 month)**: Implement WAF, mandatory MFA
3. **Long-term (3-6 months)**: Zero Trust Architecture, EDR deployment
```

---

## 🔍 Technical Finding Template

````markdown
## Finding #1: SQL Injection in Authentication Endpoint

| Field          | Value                                           |
| -------------- | ----------------------------------------------- |
| **Severity**   | 🔴 Critical                                     |
| **CVSS Score** | 9.8 (AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H)       |
| **CWE**        | CWE-89: SQL Injection                           |
| **OWASP**      | A03:2021 – Injection                            |
| **ATT&CK**     | T1190 – Exploit Public-Facing App               |
| **Asset**      | https://app.target.com/login                    |
| **Risk**       | Full database compromise, authentication bypass |

### Description

The `/api/v1/login` endpoint is vulnerable to SQL injection via the
`username` parameter. User input is directly concatenated into a SQL
query without sanitization or parameterization, allowing an attacker
to manipulate the query logic.

### Vulnerable Code (Root Cause)

```python
# ❌ Vulnerable implementation
query = f"SELECT * FROM users WHERE username='{username}' AND password='{password}'"
cursor.execute(query)
```
````

### Proof of Concept

**Step 1**: Navigate to https://app.target.com/login

**Step 2**: Enter the following in the username field:

```
' OR '1'='1'--
```

**Step 3**: Enter any password and click Login.

**Result**: Authentication bypassed — logged in as first user in database.

**Evidence**:

```
POST /api/v1/login HTTP/1.1
Host: app.target.com

username=' OR '1'='1'-- &password=anything

HTTP/1.1 200 OK
{"status":"success","token":"eyJhbGc...","role":"admin"}
```

**Step 4**: Full database dump via sqlmap:

```bash
sqlmap -u "https://app.target.com/login" \
       --data="username=test&password=test" \
       --level=5 --risk=3 --dump-all
```

**Result**: Successfully dumped 3 databases (users, products, financials)
containing 156,000 user records including bcrypt password hashes.

### Impact

- **Authentication Bypass**: Access any account without credentials
- **Data Exfiltration**: Full database dump (PII, financial data)
- **Privilege Escalation**: Admin account access
- **Business Impact**: GDPR violation, regulatory fines, reputational damage

### Remediation

**Immediate Fix**: Use parameterized queries / prepared statements:

```python
# ✅ Secure implementation
query = "SELECT * FROM users WHERE username = %s AND password = %s"
cursor.execute(query, (username, password))
```

**Additional Controls**:

1. Implement Web Application Firewall (WAF)
2. Database least-privilege (app user should not have DROP/CREATE rights)
3. Enable database activity monitoring
4. Implement input validation (whitelist approach)
5. Regular DAST scanning in CI/CD pipeline

### References

- [OWASP SQL Injection Prevention Cheat Sheet](https://owasp.org/cheat-sheets/SQL_Injection_Prevention_Cheat_Sheet.txt)
- [CWE-89](https://cwe.mitre.org/data/definitions/89.html)

````

---

## 🗺️ Attack Narrative

```markdown
## Attack Chain Narrative

### Phase 1: Initial Reconnaissance (Day 1)
Using open-source intelligence (OSINT), the team identified:
- 3 externally exposed subdomains running outdated software
- Employee email addresses via LinkedIn (used for later phishing simulation)
- Technology stack exposed via job postings (PHP 7.2, Apache 2.4.41)

### Phase 2: Initial Access (Day 2)
Exploited **CVE-2024-XXXX** (Apache RCE) on `legacy.target.com`:
````

Target: legacy.target.com (Apache 2.4.41)
Exploit: Remote code execution via path traversal
Result: Shell as www-data (low-privilege)

````

### Phase 3: Privilege Escalation (Day 2)
From www-data shell → root via misconfigured sudo:
```bash
# Found via: sudo -l
(ALL) NOPASSWD: /usr/bin/python3
# Exploit:
sudo python3 -c 'import os; os.system("/bin/bash")'
# Result: root shell
````

### Phase 4: Lateral Movement (Day 3)

Credential found in `/var/www/html/config.php`:

```
DB_PASSWORD=SuperSecret123!
```

Password reused → Domain Admin account `admin@target.local`

### Phase 5: Full Domain Compromise (Day 3)

Using Domain Admin credentials → full AD compromise:

- DCSync attack → all domain hashes extracted
- 3 of 5 "sensitive" servers accessed
- HR database dumped (50,000 employee PII records)

**Total time from initial access to domain compromise: 8 hours**

````

---

## 🤖 Report Automation

```python
#!/usr/bin/env python3
"""Pentest Report Generator (Markdown → PDF)"""

import json
from datetime import datetime
from pathlib import Path

class PentestReport:

    def __init__(self, config: dict):
        self.client = config["client"]
        self.start_date = config["start_date"]
        self.end_date = config["end_date"]
        self.scope = config["scope"]
        self.findings = config.get("findings", [])
        self.assessor = config.get("assessor", "Security Team")

    def cvss_to_severity(self, score: float) -> str:
        if score >= 9.0: return "🔴 Critical"
        if score >= 7.0: return "🟠 High"
        if score >= 4.0: return "🟡 Medium"
        if score >= 0.1: return "🟢 Low"
        return "ℹ️ Informational"

    def generate_executive_summary(self) -> str:
        counts = {"Critical":0, "High":0, "Medium":0, "Low":0, "Info":0}
        for f in self.findings:
            sev = self.cvss_to_severity(f["cvss"]).split(" ")[-1]
            counts[sev] = counts.get(sev, 0) + 1

        summary = f"""## Executive Summary

**Assessment Period**: {self.start_date} to {self.end_date}
**Scope**: {self.scope}
**Assessor**: {self.assessor}

### Risk Summary

| Severity    | Count |
|-------------|-------|
| 🔴 Critical | {counts.get('Critical', 0)} |
| 🟠 High     | {counts.get('High', 0)} |
| 🟡 Medium   | {counts.get('Medium', 0)} |
| 🟢 Low      | {counts.get('Low', 0)} |
| ℹ️ Info     | {counts.get('Info', 0)} |

"""
        return summary

    def generate_findings_section(self) -> str:
        output = "## Technical Findings\n\n"

        # Sort by CVSS score (highest first)
        sorted_findings = sorted(self.findings, key=lambda x: x["cvss"], reverse=True)

        for i, finding in enumerate(sorted_findings, 1):
            severity = self.cvss_to_severity(finding["cvss"])
            output += f"""### Finding #{i}: {finding['title']}

| Field     | Value                |
|-----------|----------------------|
| Severity  | {severity}           |
| CVSS      | {finding['cvss']}    |
| Asset     | {finding['asset']}   |

**Description**: {finding['description']}

**Remediation**: {finding['remediation']}

---

"""
        return output

    def generate_report(self, output_file: str):
        report = f"""# Penetration Test Report
## {self.client} — Confidential

Generated: {datetime.now().strftime('%Y-%m-%d')}

---

{self.generate_executive_summary()}

{self.generate_findings_section()}
"""
        Path(output_file).write_text(report)
        print(f"[+] Report saved: {output_file}")

        # Convert to PDF (requires pandoc + wkhtmltopdf)
        import subprocess
        pdf_file = output_file.replace(".md", ".pdf")
        subprocess.run(["pandoc", output_file, "-o", pdf_file, "--pdf-engine=wkhtmltopdf"])
        print(f"[+] PDF saved: {pdf_file}")


# Example usage
report = PentestReport({
    "client": "Acme Corporation",
    "start_date": "2024-01-15",
    "end_date": "2024-01-19",
    "scope": "External network + Web applications",
    "assessor": "RedTeam Security",
    "findings": [
        {
            "title": "SQL Injection in Login Portal",
            "cvss": 9.8,
            "asset": "https://app.acme.com/login",
            "description": "Unauthenticated SQL injection allows full DB dump",
            "remediation": "Use parameterized queries; implement WAF"
        },
        {
            "title": "Weak Password Policy",
            "cvss": 5.3,
            "asset": "Corporate VPN",
            "description": "Passwords as short as 6 characters accepted",
            "remediation": "Enforce minimum 14-character passwords + MFA"
        }
    ]
})
report.generate_report("acme_pentest_report.md")
````

---

## ✅ চেকলিস্ট

- [ ] Professional report structure জানি (exec → technical)
- [ ] Executive summary লিখতে পারি (non-technical audience)
- [ ] Technical finding template সঠিকভাবে পূরণ করতে পারি
- [ ] CVSS score calculate ও justify করতে পারি
- [ ] PoC evidence properly document করতে পারি
- [ ] Attack narrative chronologically লিখতে পারি
- [ ] Report automation script তৈরি করেছি
- [ ] একটি সম্পূর্ণ sample report তৈরি করেছি
