# ক্লাস ৪৮: রিপোর্ট রাইটিং ও ডকুমেন্টেশন 📝

## 📌 এই ক্লাসে যা শিখবেন

- পেনটেস্ট রিপোর্ট কাঠামো
- ভালো রিপোর্ট লেখার নিয়ম
- Bug Bounty রিপোর্ট
- রিপোর্ট টেমপ্লেট

---

## ১. পেনটেস্ট রিপোর্ট Structure

```markdown
1. Cover Page
   - কোম্পানির নাম, তারিখ, রিপোর্ট টাইপ

2. Executive Summary (ম্যানেজমেন্টের জন্য)
   - সংক্ষিপ্ত সারাংশ (non-technical)
   - Overall risk rating
   - Key findings summary
   - Top recommendations

3. Scope & Methodology
   - টেস্ট করা সিস্টেম/অ্যাপ
   - Testing methodology (OWASP, PTES)
   - সময়কাল
   - সীমাবদ্ধতা

4. Findings (প্রতিটি vulnerability এর জন্য)
   - Title
   - Severity (Critical/High/Medium/Low/Info)
   - CVSS Score
   - Description
   - Impact
   - Steps to Reproduce (PoC)
   - Evidence (Screenshots)
   - Recommendation / Remediation
   - References (CVE, OWASP)

5. Appendix
   - Tool output
   - Full scan results
   - Methodology details
```

---

## ২. Finding Template

```markdown
### [CRITICAL] SQL Injection in Login Form

**Severity:** Critical (CVSS 9.8)
**URL/Endpoint:** POST /api/login
**Parameter:** username

**Description:**
Login form এর username parameter এ SQL injection vulnerability
পাওয়া গেছে। এর মাধ্যমে attacker সমস্ত database data access করতে পারে।

**Impact:**

- সম্পূর্ণ database access (সকল user credentials)
- Data breach
- Administrative access
- সম্ভাব্য Remote Code Execution

**Steps to Reproduce:**

1. Login page এ যান: https://target.com/login
2. Username ফিল্ডে ইনপুট: `admin' OR 1=1 --`
3. যেকোনো password দিন
4. Admin হিসেবে login হয়ে যাবে

**Evidence:**
[Screenshot/Request-Response]

**Recommendation:**

1. Parameterized queries / Prepared statements ব্যবহার করুন
2. Input validation implement করুন
3. WAF deploy করুন
4. Database user কে least privilege দিন

**References:**

- OWASP: https://owasp.org/www-community/attacks/SQL_Injection
- CWE-89: SQL Injection
```

---

## ৩. Bug Bounty রিপোর্ট

```markdown
## Title

[Critical] Account Takeover via IDOR on /api/users/{id}/password

## Summary

The API endpoint `/api/users/{id}/password` allows any authenticated
user to change another user's password by modifying the user ID parameter.

## Severity

Critical (P1)

## Steps to Reproduce

1. Login as User A (user_id: 100)
2. Intercept the password change request in Burp Suite
3. Change the user_id from 100 to 101 (User B's ID)
4. Forward the request
5. User B's password is now changed
6. Login as User B with the new password

## Impact

Complete account takeover of any user, including admin accounts.

## Proof of Concept

[Video/Screenshots demonstrating the attack]

## Remediation

Implement server-side authorization checks to verify that the
authenticated user can only modify their own password.
```

---

## ৪. রিপোর্টিং Tips

```
✅ করবেন:
├── Clear, concise writing
├── Step-by-step reproduction
├── Screenshots ও evidence
├── Impact properly explain
├── Actionable remediation
├── CVSS scoring
└── Professional tone

❌ করবেন না:
├── অতিরিক্ত technical jargon
├── Vague descriptions
├── Missing PoC
├── Overrated severity
├── Automated tool output paste
└── Unprofessional language
```

---

## ✅ চেকলিস্ট

- [ ] Pentest report structure জানি
- [ ] Finding template ব্যবহার করতে পারি
- [ ] Bug bounty report লিখতে পারি
- [ ] CVSS scoring করতে পারি
- [ ] Professional রিপোর্ট লিখতে পারি

---

[⬅️ আগের ক্লাস](class-47.md) | [➡️ পরবর্তী ক্লাস: ক্লাস ৪৯ — সার্টিফিকেশন রোডম্যাপ](class-49.md)
