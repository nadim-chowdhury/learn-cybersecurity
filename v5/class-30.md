# ক্লাস ৩০: Career Mastery — Google/Meta/Tesla Interview Prep, Portfolio, Salary 🚀

> **লেভেল:** All Levels | **সময়:** ৩ ঘণ্টা | **পূর্বশর্ত:** সব আগের ক্লাস

---

## 🎯 এই ক্লাসে যা শিখব

- Cybersecurity career paths
- Resume ও portfolio building
- Interview preparation (technical + behavioral)
- FAANG/MAANG security roles
- Certifications strategy
- Networking ও LinkedIn optimization
- Salary negotiation
- দেশ থেকে remote কাজ করার গাইড

---

## 🛤️ Career Paths

```
Offensive Security:
  Penetration Tester → Senior Pentester → Lead/Principal
  Bug Bounty Hunter → Full-time Bug Bounty
  Red Team Operator → Red Team Lead
  Exploit Developer → Vuln Research

Defensive Security:
  SOC Analyst L1 → L2 → L3 → SOC Manager
  Incident Responder → DFIR Lead
  Threat Intelligence Analyst
  Security Architect

Specialized:
  Malware Analyst → Reverse Engineering Lead
  Mobile Security Engineer
  Cloud Security Engineer (AWS/Azure/GCP)
  AppSec Engineer (at product companies)
  Blockchain Security
  AI/ML Security

Product Companies (highest pay!):
  Google → Security Engineer / Red Team
  Meta/Facebook → Red Team / AppSec
  Microsoft → MSRC Research / Security Engineering
  Amazon → AWS Security / Red Team
  Tesla → Vehicle Security / Red Team
  Apple → Platform Security
  Cloudflare → Security Research
  CrowdStrike → Threat Intelligence

Salary Ranges (USD, 2024):
  Entry Level (0-3 yrs):     $80K - $120K
  Mid Level   (3-6 yrs):    $120K - $200K
  Senior      (6-10 yrs):   $200K - $350K
  Staff/Lead  (10+ yrs):    $300K - $500K+
  FAANG:      +30-50% vs market
  RSA/Stock:  can double total comp
```

---

## 📜 Certifications Strategy

```
BEGINNER PATH:
  CompTIA Security+ (baseline, widely accepted)
  eJPT (eLearnSecurity Junior Pentester) → practical!

INTERMEDIATE:
  PNPT (TCM Security) → modern, practical, affordable
  CEH (EC-Council) → corporate demand, easier but less respected
  CompTIA CASP+ → advanced general

ADVANCED (DO THESE!):
  OSCP (OffSec Certified Professional) → GOLD STANDARD
    → Industry requirement for pentester jobs
    → 24-hour practical exam
    → Price: ~$1500, worth every penny

  OSWE (Web Expert) → Advanced Web AppSec
  OSED (Exploit Dev) → Windows exploit development
  OSEP (Evasion) → Red Team + AV bypass

CLOUD:
  AWS Certified Security Specialty
  Google Professional Cloud Security Engineer
  Azure Security Engineer Associate

DFIR:
  GCFE (GIAC Forensic Examiner)
  GCIH (Incident Handler)

CERTIFICATIONS RANKING ($ impact):
  OSCP >> OSWE > GSEC > CEH > Security+

RESOURCES:
  OSCP prep: HackTheBox, TryHackMe, PentesterLab
  Free: TryHackMe free rooms, HackTheBox starting point
  Paid: TCM Security, PortSwigger Web Academy (FREE!)
```

---

## 📄 Resume ও Portfolio

```markdown
# RESUME STRUCTURE (1 page!):

---

[NAME] | [EMAIL] | [GITHUB] | [LINKEDIN] | [LOCATION]

SUMMARY
Offensive security professional with X years experience in
penetration testing, web application security, and red team operations.
Bug Bounty Hall of Fame: [Programs]. OSCP certified.

SKILLS
Pentesting: Burp Suite, Metasploit, Nmap, Cobalt Strike, Sliver
Languages: Python, Bash, Go, PowerShell, C
Web: SQLi, XSS, SSRF, IDOR, OAuth, JWT
AD: BloodHound, Kerberoasting, DCSync, Golden Ticket
Cloud: AWS, Azure (security focus)

CERTIFICATIONS

- OSCP — Offensive Security (2024)
- PNPT — TCM Security (2023)
- AWS Security Specialty (2024)

EXPERIENCE
[Job Title] | [Company] | [Date Range]
• Led external penetration tests for 20+ Fortune 500 clients
• Discovered critical RCE in [Client] application, preventing $2M breach
• Automated recon pipeline reducing assessment time by 40%

NOTABLE ACHIEVEMENTS
• Bug Bounty: $50,000+ earned on HackerOne (Top 100, 2023)
• CTF: Top 10 at HackTheBox Business CTF 2023
• CVE-2024-XXXXX: Discovered vulnerability in [Software]
• Open Source: author of [Tool] (1000+ GitHub stars)

EDUCATION
BSc Computer Science | University Name | 2022

---

# PORTFOLIO (GitHub):

github.com/yourusername/
├── hacking-tools/ # custom tools you wrote
├── ctf-writeups/ # CTF solutions with explanation
├── bug-bounty-writeups/ # (anonymized) findings
├── security-research/ # research blog/papers
└── certifications/ # cert screenshots

# Blog (differentiator!):

yourdomain.com/blog
→ Write about CTF solutions
→ Bug bounty writeups
→ Security research
→ Tool tutorials

Platforms:

- Medium (medium.com)
- Dev.to
- Personal site (GitHub Pages / Hashnode)
```

---

## 🎤 Interview Preparation

```bash
# ══════════════════════════════════════
# TECHNICAL INTERVIEW TOPICS
# ══════════════════════════════════════
# Web Security:

Q: "Explain how SQL injection works and how to prevent it."
A: # User input concatenated directly into SQL query
   # Prevention: Parameterized queries / prepared statements
   # Example: SELECT * FROM users WHERE id = ?
   # (parameter bound separately, not string concat)
   # Also: input validation, WAF, error handling

Q: "What is CSRF and how do you prevent it?"
A: # Cross-Site Request Forgery: malicious site sends requests
   # to another site where victim is authenticated
   # Victim's browser includes auth cookies automatically
   # Prevention: CSRF tokens, SameSite cookies, Referer check

Q: "What's the difference between authentication and authorization?"
A: # Authentication = WHO are you? (login)
   # Authorization = WHAT can you do? (permissions)
   # IDOR is an authorization vuln (access others' resources)

# ══════════════════════════════════════
# NETWORK/SYSTEM TOPICS
# ══════════════════════════════════════
Q: "What happens when you type google.com in browser?"
A: # 1. DNS resolution: browser → OS cache → resolver → root → TLD → google NS
   # 2. TCP 3-way handshake (SYN, SYN-ACK, ACK)
   # 3. TLS handshake (if HTTPS)
   # 4. HTTP request sent
   # 5. Server responds
   # 6. Browser renders

Q: "What is the difference between TCP and UDP?"
A: # TCP: reliable, ordered, connection-oriented (3-way handshake)
   #      Used: HTTP, HTTPS, SSH, SMTP
   #      ACK for every packet, retransmits on loss
   # UDP: unreliable, connectionless, faster
   #      Used: DNS, DHCP, VoIP, gaming
   #      Fire and forget, no retransmit

Q: "How does TLS work?"
A: # 1. Client Hello: cipher suites, TLS version
   # 2. Server Hello: chosen cipher, certificate
   # 3. Certificate verification (CA chain)
   # 4. Key exchange (ECDHE/DHE for forward secrecy)
   # 5. Session keys established
   # 6. Encrypted communication begins

# ══════════════════════════════════════
# PRACTICAL SCENARIOS
# ══════════════════════════════════════
Q: "You're on a pentesting engagement.
    You have low-priv shell on Linux server.
    What's your next step?"
A: # 1. Stabilize shell (pty, stty fix)
   # 2. Enum: whoami, hostname, uname -r, id
   # 3. Run linpeas.sh
   # 4. Check: sudo -l, suid binaries, cron jobs, writable scripts
   # 5. Check /etc/passwd, /etc/shadow (if readable)
   # 6. Look for internal services, network neighbors
   # 7. Privesc based on findings

Q: "You discover credentials in a pentest. What do you do?"
A: # 1. Document immediately (timestamp, location, type)
   # 2. Test scope: what do they access?
   # 3. Check password reuse (spray internal systems carefully)
   # 4. Report credentials to client immediately if critical
   # 5. Don't store credentials after engagement
   # 6. Include in report with severity/impact

# ══════════════════════════════════════
# BEHAVIORAL INTERVIEW (STAR method)
# ══════════════════════════════════════
# Situation, Task, Action, Result

# "Tell me about a complex security finding you discovered."
S: "During a web app pentest for a financial client..."
T: "They asked us to test their new payment API..."
A: "I found a chain: IDOR → Access any account → price manipulation"
R: "Critical finding, saved estimated $2M in potential fraud losses"

# "Describe a time you had to communicate a complex
#  technical finding to a non-technical stakeholder."
# Focus on: simplification, business impact, empathy

# "Tell me about a time you worked under extreme time pressure."
# CTF example: "24-hour DEF CON qualifier..." works great!
```

---

## 🌐 Networking ও LinkedIn

```markdown
# LINKEDIN OPTIMIZATION:

- Headline: Senior Penetration Tester | Bug Bounty Hunter | OSCP | Top 100 HackerOne
- Summary: 200 words max, achievement-focused, numbers!
- Skills: Endorsements matter → ask colleagues
- Certifications section: add all certs with issuer + date
- Featured: link to best blog posts, tools, CVEs
- Posts: weekly security tips, writeups → algorithm loves activity

# WHO TO CONNECT WITH:

- Security recruiters (HackerOne, CrowdStrike, Synack etc.)
- Security engineers at target companies
- CTF teammates
- Conference presenters (DEF CON, Black Hat)

# ENGAGEMENT:

- Comment on security posts intelligently
- Share your CTF writeups
- Post about certifications earned

# COMMUNITIES (Discord/Slack/Reddit):

- TryHackMe Discord
- HackTheBox Discord
- TCM Security Discord
- r/netsec, r/AskNetsec
- DEFCON groups
- Local OWASP chapter
```

---

## 💵 Salary Negotiation

```bash
# Research before negotiation:
# levels.fyi → real compensation data (FAANG)
# glassdoor.com → company-specific salaries
# linkedin.com/salary → role + location
# h1bdata.us → visa salary disclosures (public!)

# NEGOTIATION TIPS:

# 1. Never be first to name a number:
# "What's your budget range for this role?"
# "I'm more interested in learning about the entire package"

# 2. Have competing offer (best leverage!):
# Apply to multiple companies simultaneously
# "I have an offer from [Competitor] for $180K.
#  Can you match or beat that?"

# 3. Total comp > base salary
# Consider: base + bonus + RSU/stock + benefits
# FAANG RSU can be 50-100% of base!

# 4. Negotiate everything:
# Sign-on bonus, extra vacation, remote work, equipment

# 5. "I need time to consider" always works:
# "That's exciting! I need a few days to review
#  with my family. Can I get back to you by [date]?"

# 6. Don't accept on the call!
```

---

## 🌏 Remote Work from Bangladesh

```bash
# HOW TO GET REMOTE SECURITY JOBS:

# Step 1: Build strong portfolio
# - Personal blog with security writeups
# - Bug bounty hall of fame
# - CTF achievements on CTFtime.org
# - GitHub with tools/scripts
# - OSCP certification (non-negotiable for most)

# Step 2: Apply on platforms:
# - LinkedIn (with "Open to Remote Work")
# - Glassdoor
# - HackerOne Jobs (jobs.hackerone.com)
# - Synack (elite platform, application-based)
# - Remoteok.io (filter by security)
# - Weworkremotely.com
# - AngelList/Wellfound (startups)

# Step 3: Time zones (important!)
# US companies often want overlap
# EST = Bangladesh +11h (night)
# PST = Bangladesh +14h (deeper night)
# European companies (CET): BD +5h → manageable!
# Target: UK, Europe, or "fully async" companies

# Step 4: Payment methods
# Payoneer: good for freelance
# Wise (TransferWise): low fees
# Deel: contractor management (companies use it)
# Cryptocurrency: some companies pay in crypto

# Step 5: Freelance security work
# Toptal.com (application-based, premium)
# Upwork (competitive, build reputation first)
# Freelancer.com
# HackerOne Security Assessment Services

# Step 6: Tax & Legal
# Register as sole proprietor/freelancer
# Consult CA for export income tax rules
# Keep contracts and invoices properly

# Success Stories from Bangladesh:
# Many Bangladeshi security researchers on:
# - HackerOne Hall of Fame
# - Active CTF teams (team Bd, etc.)
# - Working remote for European startups
```

---

## 📅 6-Month Action Plan

```markdown
# MONTH 1-2: FOUNDATION

- [ ] Complete this entire v5 book (classes 01-30)
- [ ] Install Kali Linux, setup proper lab
- [ ] Complete TryHackMe: Jr Pentester path
- [ ] Start HackTheBox Starting Point (free)
- [ ] Create GitHub with first security tool/script
- [ ] Setup LinkedIn properly

# MONTH 3-4: CERTIFICATIONS + PRACTICE

- [ ] Study for eJPT → get certified
- [ ] Complete 10+ HackTheBox Easy machines
- [ ] Participate in 2 CTFs on CTFtime.org
- [ ] Join a CTF team
- [ ] Start OSCP prep (TJNull's OSCP list)
- [ ] Start Bug Bounty (HackerOne/Bugcrowd)
- [ ] Write 4 blog posts (CTF writeups)

# MONTH 5-6: SPECIALIZATION + JOB HUNTING

- [ ] Specialize: Web AppSec or Red Team
- [ ] Submit 5+ bug bounty reports
- [ ] Complete 20+ HTB machines
- [ ] Book OSCP exam date
- [ ] Apply to 20+ security roles
- [ ] Network: 5+ security people connected/week
- [ ] Attend local OWASP/security meetup (online ok)
- [ ] Submit CVE (even minor one!)

# OUTCOME:

# After 6 months → ready for:

# - Junior Pentester role ($60K-90K)

# - Bug Bounty side income ($500-$5K/month)

# - Contributing to security community
```

---

## 🎩 Final Pro Tips

```bash
# Tip 1: Specialize early
# "Web AppSec" specialist > "General Security" generalist
# Deep expertise → higher pay, less competition

# Tip 2: "T-shaped" skills
# Deep in ONE area + broad awareness of all
# Pentester who knows coding → more effective
# Pentester who knows cloud → in-demand

# Tip 3: Soft skills = biggest differentiator
# Technical skills → get interview
# Communication skills → get the job!
# Practice explaining security concepts simply

# Tip 4: Contribute open source
# Fix bug in popular security tool → PR merged
# GitHub contribution graph = visual portfolio

# Tip 5: CVE = major credibility boost
# Find vulnerability → responsibly disclose → CVE assigned
# Even old software CVE shows research capability

# Tip 6: Global community
# Security is GLOBAL → language barrier matters less
# Technical blog in English → global audience

# Tip 7: Never stop learning
# Security changes fast → new CVEs, new techniques daily
# Follow: @SecurityWeekly, daily swig, krebs on security
# Podcasts: Smashing Security, Darknet Diaries, Risky Business

# Tip 8: Be ethical, always
# Unauthorized testing = crime in most countries
# Always get written permission!
# Reputation in security community = everything
```

---

## ✅ Final Checklist

- [ ] এই সম্পূর্ণ কোর্স (৩০ ক্লাস) complete করেছি
- [ ] Kali Linux + proper lab সেটআপ করেছি
- [ ] 10+ HackTheBox/TryHackMe machines compromise করেছি
- [ ] 2+ CTF-এ অংশগ্রহণ করেছি
- [ ] প্রথম bug bounty report submit করেছি
- [ ] GitHub portfolio তৈরি করেছি (tools + writeups)
- [ ] LinkedIn optimize করেছি
- [ ] eJPT বা PNPT certification নিয়েছি
- [ ] OSCP-এর দিকে aim করছি
- [ ] Security community-তে active হয়েছি

## 🌟 আমাদের চূড়ান্ত লক্ষ্য

বাংলাদেশ থেকে world-class security researcher হওয়া সম্পূর্ণ সম্ভব।
তোমার পথ:

```
আজ (Student)
  ↓ 6 months
Junior Pentester / Bug Hunter
  ↓ 1-2 years
Mid-level Security Engineer
  ↓ 3-5 years
Senior Security Engineer / Red Team Lead
  ↓ 5+ years
Security Principal / CISO / Independent Researcher
```

**শুরু করো আজ। দেরি না করে।** 🚀
