# ক্লাস ১৭: OWASP Top 10 — ওয়েব অ্যাপ্লিকেশনের সবচেয়ে সাধারণ দুর্বলতা 🔟

## 📌 এই ক্লাসে যা শিখবেন

- OWASP কী ও কেন গুরুত্বপূর্ণ
- OWASP Top 10 (2021) সকল ক্যাটাগরি
- প্রতিটি দুর্বলতার উদাহরণ ও প্রতিকার

---

## OWASP Top 10 — 2021

### A01: Broken Access Control 🔓

```
বর্ণনা: ইউজার অনুমোদিত সীমার বাইরে কাজ করতে পারে

উদাহরণ:
├── IDOR: /api/user/123 → /api/user/456 (অন্যের ডেটা দেখা)
├── Forced Browsing: /admin পেজে সাধারণ ইউজার অ্যাক্সেস
├── HTTP Method Bypass: GET না পারলে PUT/DELETE চেষ্টা
└── Privilege Escalation: role=user → role=admin

প্রতিকার:
├── Server-side access control
├── JWT/Session verification প্রতিটি endpoint এ
├── Deny by default
└── Rate limiting
```

### A02: Cryptographic Failures 🔐

```
বর্ণনা: সংবেদনশীল ডেটা সঠিকভাবে এনক্রিপ্ট না করা

উদাহরণ:
├── HTTP (HTTPS না) ব্যবহার
├── দুর্বল algorithm (MD5, SHA1, DES)
├── Hardcoded keys/passwords
└── পাসওয়ার্ড plaintext এ সংরক্ষণ

প্রতিকার:
├── সবসময় HTTPS ব্যবহার
├── শক্তিশালী algorithm (AES-256, bcrypt)
├── Keys/secrets সিকিউরলি সংরক্ষণ
└── পাসওয়ার্ড hash + salt
```

### A03: Injection 💉

```
বর্ণনা: অবিশ্বস্ত ডেটা ইন্টারপ্রেটারে পাঠানো

ধরন: SQL, NoSQL, OS Command, LDAP, XPath
(বিস্তারিত ক্লাস ১৮ এ)

প্রতিকার:
├── Parameterized queries
├── Input validation
├── WAF ব্যবহার
└── Least privilege
```

### A04: Insecure Design 📐

```
বর্ণনা: ডিজাইন লেভেলের ত্রুটি

উদাহরণ:
├── Password reset এ security question দুর্বল
├── Rate limiting নেই
├── Business logic flaws
└── Missing threat modeling

প্রতিকার:
├── Threat modeling
├── Secure design patterns
├── Security requirements
└── Code review
```

### A05: Security Misconfiguration ⚙️

```
বর্ণনা: সিকিউরিটি সেটিংস সঠিকভাবে কনফিগার না করা

উদাহরণ:
├── Default credentials (admin/admin)
├── Unnecessary features enabled
├── Directory listing on
├── Stack trace/error details visible
├── Missing security headers
└── Cloud storage publicly accessible (S3 buckets)

প্রতিকার:
├── Hardening guide follow
├── Default credentials পরিবর্তন
├── Unnecessary features বন্ধ
└── Regular security audit
```

### A06: Vulnerable & Outdated Components 📦

```
বর্ণনা: পুরনো ও known vulnerable লাইব্রেরি ব্যবহার

উদাহরণ:
├── Log4j (CVE-2021-44228)
├── jQuery < 3.5.0
├── Spring4Shell
└── পুরনো WordPress plugins

প্রতিকার:
├── ডিপেন্ডেন্সি আপডেট রাখুন
├── SCA tools ব্যবহার (Snyk, Dependabot)
├── Unused dependencies সরান
└── SBOM (Software Bill of Materials)
```

### A07: Identification & Authentication Failures 🔑

```
বর্ণনা: দুর্বল authentication mechanism

উদাহরণ:
├── Brute force protection নেই
├── দুর্বল পাসওয়ার্ড পলিসি
├── Session fixation
├── Credential stuffing vulnerability
└── MFA নেই

প্রতিকার:
├── MFA implement
├── Account lockout / rate limiting
├── Strong password policy
└── Session management সঠিক
```

### A08: Software & Data Integrity Failures 🔄

```
বর্ণনা: সফটওয়্যার আপডেট ও CI/CD পাইপলাইনের integrity ভেরিফাই না করা

উদাহরণ:
├── SolarWinds attack (supply chain)
├── Insecure deserialization
├── CI/CD pipeline poisoning
└── Auto-update without verification

প্রতিকার:
├── Digital signatures verify
├── Trusted repositories
├── CI/CD pipeline security
└── Deserialization validation
```

### A09: Security Logging & Monitoring Failures 📋

```
বর্ণনা: পর্যাপ্ত logging ও monitoring নেই

উদাহরণ:
├── Login attempts log না করা
├── Error না log করা
├── No alerting system
└── Logs tamper-able

প্রতিকার:
├── সব গুরুত্বপূর্ণ event log করুন
├── Centralized logging (ELK Stack, Splunk)
├── Alert system সেটআপ
└── Log integrity protection
```

### A10: Server-Side Request Forgery (SSRF) 🌐

```
বর্ণনা: সার্ভার দিয়ে ইন্টারনাল রিসোর্সে অ্যাক্সেস

উদাহরণ:
├── http://internal-server:8080/admin → ইন্টারনাল সার্ভিসে অ্যাক্সেস
├── file:///etc/passwd → লোকাল ফাইল পড়া
├── http://169.254.169.254/ → AWS metadata (⭐ Cloud হ্যাকিংয়ে গুরুত্বপূর্ণ!)
└── Internal port scanning

প্রতিকার:
├── Input validation (URL whitelist)
├── ইন্টারনাল নেটওয়ার্ক segmentation
├── WAF rules
└── IMDS v2 ব্যবহার (AWS)
```

---

## প্র্যাকটিস রিসোর্স

```
PortSwigger Web Security Academy (ফ্রি!):
https://portswigger.net/web-security

DVWA: http://localhost (Docker)
OWASP Juice Shop: https://owasp.org/www-project-juice-shop/
bWAPP: http://www.itsecgames.com/
WebGoat: https://owasp.org/www-project-webgoat/
```

---

## ✅ চেকলিস্ট

- [ ] OWASP Top 10 এর সব ক্যাটাগরি বলতে পারি
- [ ] প্রতিটি vulnerability এর উদাহরণ দিতে পারি
- [ ] প্রতিটির প্রতিকার জানি
- [ ] PortSwigger Lab এ প্র্যাকটিস শুরু করেছি

---

[⬅️ আগের ক্লাস](class-16.md) | [➡️ পরবর্তী ক্লাস: ক্লাস ১৮ — SQL Injection](class-18.md)
