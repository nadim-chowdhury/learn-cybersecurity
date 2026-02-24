# ক্লাস ৮: সিকিউরিটি কনসেপ্টস ও CIA Triad 🔒

## 📌 এই ক্লাসে যা শিখবেন

- CIA Triad (Confidentiality, Integrity, Availability)
- AAA Framework (Authentication, Authorization, Accounting)
- Defense in Depth
- Threat Modeling ও Risk Assessment
- Security Policies ও Compliance
- Common Vulnerabilities (CVE, CWE)

---

## ১. CIA Triad

সাইবার সিকিউরিটির তিনটি মূল স্তম্ভ:

### 🔐 Confidentiality (গোপনীয়তা)

শুধুমাত্র অনুমোদিত ব্যক্তিই তথ্য দেখতে পারবে।

- **প্রয়োগ:** Encryption, Access Control, Data Classification
- **আক্রমণ:** Data breach, Sniffing, Social Engineering
- **উদাহরণ:** রোগীর মেডিকেল রেকর্ড শুধু ডাক্তার দেখতে পারবে

### ✅ Integrity (অখণ্ডতা)

তথ্য অননুমোদিতভাবে পরিবর্তন করা যাবে না।

- **প্রয়োগ:** Hashing, Digital Signatures, Version Control
- **আক্রমণ:** Man-in-the-Middle, SQL Injection, File tampering
- **উদাহরণ:** ব্যাংক ট্রান্সফারের পরিমাণ পথে পরিবর্তন হবে না

### 🟢 Availability (প্রাপ্যতা)

তথ্য ও সিস্টেম সবসময় পাওয়া যাবে।

- **প্রয়োগ:** Redundancy, Backup, Load Balancing, DDoS protection
- **আক্রমণ:** DoS/DDoS, Ransomware, Hardware failure
- **উদাহরণ:** ওয়েবসাইট ২৪/৭ চালু থাকবে

---

## ২. AAA Framework

### Authentication (প্রমাণীকরণ) — "আপনি কে?"

```
পদ্ধতি:
├── Something you KNOW → পাসওয়ার্ড, PIN
├── Something you HAVE → Smart card, OTP, Security key
├── Something you ARE  → Fingerprint, Face ID
└── MFA (Multi-Factor) → উপরের ২+ পদ্ধতি একসাথে
```

### Authorization (অনুমোদন) — "আপনি কী করতে পারবেন?"

```
মডেল:
├── DAC (Discretionary) → ওনার পারমিশন দেয়
├── MAC (Mandatory)     → সিস্টেম পারমিশন নিয়ন্ত্রণ করে
├── RBAC (Role-Based)   → Role অনুযায়ী পারমিশন
└── ABAC (Attribute)    → Attribute অনুযায়ী পারমিশন
```

### Accounting (হিসাব) — "কী করেছেন?"

```
├── Logging → সব কার্যকলাপ রেকর্ড
├── Auditing → লগ বিশ্লেষণ
└── Monitoring → রিয়েল-টাইম নজরদারি
```

---

## ৩. Defense in Depth (গভীর প্রতিরক্ষা)

একাধিক স্তরে সিকিউরিটি প্রয়োগ:

```
Layer 1: Physical Security     → ডেটা সেন্টার নিরাপত্তা, ক্যামেরা
Layer 2: Perimeter Security    → ফায়ারওয়াল, IDS/IPS
Layer 3: Network Security      → VPN, Segmentation, VLAN
Layer 4: Endpoint Security     → Antivirus, EDR, Patching
Layer 5: Application Security  → WAF, Secure Coding, Input Validation
Layer 6: Data Security         → Encryption, DLP, Backup
Layer 7: User Security         → Training, MFA, Access Control
```

---

## ৪. Threat Modeling

### STRIDE Model

| থ্রেট                      | বর্ণনা             | CIA প্রভাব      |
| -------------------------- | ------------------ | --------------- |
| **S**poofing               | পরিচয় জালিয়াতি   | Authentication  |
| **T**ampering              | ডেটা পরিবর্তন      | Integrity       |
| **R**epudiation            | অস্বীকার করা       | Non-repudiation |
| **I**nformation Disclosure | তথ্য ফাঁস          | Confidentiality |
| **D**enial of Service      | সেবা বন্ধ করা      | Availability    |
| **E**levation of Privilege | অধিক ক্ষমতা পাওয়া | Authorization   |

### Risk Assessment

```
Risk = Threat × Vulnerability × Impact

Risk Levels:
├── Critical → তাৎক্ষণিক ব্যবস্থা নিন
├── High     → দ্রুত ব্যবস্থা নিন
├── Medium   → পরিকল্পনা করুন
├── Low      → পর্যবেক্ষণ করুন
└── Info     → নথিভুক্ত করুন
```

---

## ৫. Vulnerability Databases

### CVE (Common Vulnerabilities and Exposures)

```
ফরম্যাট: CVE-YEAR-NUMBER
উদাহরণ: CVE-2021-44228 (Log4Shell)

ওয়েবসাইট: https://cve.mitre.org
NVD: https://nvd.nist.gov

CVSS Score (Common Vulnerability Scoring System):
├── 0.0      → None
├── 0.1-3.9  → Low
├── 4.0-6.9  → Medium
├── 7.0-8.9  → High
└── 9.0-10.0 → Critical
```

### CWE (Common Weakness Enumeration)

```
সাধারণ CWE:
├── CWE-79   → XSS
├── CWE-89   → SQL Injection
├── CWE-200  → Information Exposure
├── CWE-287  → Improper Authentication
├── CWE-306  → Missing Authentication
├── CWE-434  → Unrestricted File Upload
└── CWE-798  → Hardcoded Credentials
```

---

## ৬. Security Frameworks

| Framework    | উদ্দেশ্য                        |
| ------------ | ------------------------------- |
| NIST CSF     | সাইবার সিকিউরিটি ফ্রেমওয়ার্ক   |
| ISO 27001    | ইনফরমেশন সিকিউরিটি ম্যানেজমেন্ট |
| MITRE ATT&CK | আক্রমণ টেকনিক ম্যাপিং           |
| OWASP        | ওয়েব অ্যাপ সিকিউরিটি           |
| PCI DSS      | পেমেন্ট কার্ড সিকিউরিটি         |
| GDPR         | ডেটা প্রাইভেসি (EU)             |
| HIPAA        | হেলথকেয়ার ডেটা সিকিউরিটি       |

### MITRE ATT&CK Framework (⭐ অত্যন্ত গুরুত্বপূর্ণ!)

```
Tactics (কী করতে চায়):
├── Reconnaissance
├── Resource Development
├── Initial Access
├── Execution
├── Persistence
├── Privilege Escalation
├── Defense Evasion
├── Credential Access
├── Discovery
├── Lateral Movement
├── Collection
├── Command and Control
├── Exfiltration
└── Impact

ওয়েবসাইট: https://attack.mitre.org
```

---

## ✅ চেকলিস্ট

- [ ] CIA Triad ব্যাখ্যা করতে পারি
- [ ] AAA Framework বুঝি
- [ ] Defense in Depth কনসেপ্ট বুঝি
- [ ] STRIDE threat model জানি
- [ ] CVE ও CVSS কী বলতে পারি
- [ ] MITRE ATT&CK সম্পর্কে ধারণা আছে

---

[⬅️ আগের ক্লাস](class-7.md) | [➡️ পরবর্তী ক্লাস: ক্লাস ৯ — ভার্চুয়ালাইজেশন ও ল্যাব সেটআপ](class-9.md)
