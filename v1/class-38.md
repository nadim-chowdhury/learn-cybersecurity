# ক্লাস ৩৮: ফিশিং ক্যাম্পেইন ডিজাইন 🎣

## 📌 এই ক্লাসে যা শিখবেন

- প্রফেশনাল ফিশিং ক্যাম্পেইন পরিকল্পনা
- ইমেইল ইনফ্রাস্ট্রাকচার সেটআপ
- Payload Delivery
- GoPhish অ্যাডভান্সড ব্যবহার

---

## ১. ফিশিং ক্যাম্পেইন পরিকল্পনা

```
Pre-engagement:
├── Target organization OSINT
├── কর্মীদের নাম ও ইমেইল সংগ্রহ
├── কোম্পানির ইমেইল format বুঝুন (first.last@company.com)
├── Pretexts ডিজাইন (কোন গল্প ব্যবহার করবেন)
└── আইনি অনুমতি নিশ্চিত করুন!

কার্যকরী Pretexts:
├── IT Department → "Password reset required"
├── HR → "Updated benefits enrollment"
├── Finance → "Invoice attached"
├── CEO → "Urgent: Board meeting doc"
├── Vendor → "Account update needed"
└── Training → "Mandatory security training"
```

---

## ২. ইমেইল ইনফ্রাস্ট্রাকচার

```
Components:
├── Domain → target এর কাছাকাছি ডোমেইন কিনুন (typosquatting)
├── VPS → MailServer (Postfix/sendmail)
├── SPF Record → TXT "v=spf1 ip4:<VPS_IP> -all"
├── DKIM → ইমেইল signing
├── DMARC → Policy
└── SSL Certificate → Let's Encrypt

Domain Selection:
├── Lookalike: g00gle.com, microsft.com
├── Typosquatting: gooogle.com
├── Homograph: gοοgle.com (Greek 'o')
└── Similar TLD: company.co, company.net
```

---

## ৩. GoPhish — ফিশিং ফ্রেমওয়ার্ক

```bash
# সেটআপ
./gophish
# https://localhost:3333 → Admin Panel
# Default: admin / <console output password>

# ধাপ:
# 1. Sending Profile → SMTP server configure
# 2. Landing Page → নকল login page (HTML import)
# 3. Email Template → ফিশিং ইমেইল ডিজাইন
# 4. Users & Groups → Target ইমেইল লিস্ট
# 5. Campaign → সব একত্রে → Launch!

# Tracking:
├── Email Sent ✉️
├── Email Opened 👁️
├── Link Clicked 🖱️
├── Data Submitted 📝 (credentials)
└── Email Reported 🚨
```

---

## ৪. Payload Types

```
Document-based:
├── Macro-enabled Office docs (.xlsm, .docm)
├── HTML smuggling
├── OneNote (.one) attachments
├── ISO/IMG files (Mark-of-the-Web bypass)
└── LNK (shortcut) files

Link-based:
├── Credential harvesting page
├── Browser exploit delivery
├── OAuth consent phishing
├── QR code phishing (Quishing)
└── MFA fatigue (push notification spam)
```

---

## ✅ চেকলিস্ট

- [ ] ফিশিং ক্যাম্পেইন পরিকল্পনা করতে পারি
- [ ] ইমেইল infrastructure বুঝি (SPF, DKIM, DMARC)
- [ ] GoPhish সেটআপ ও ব্যবহার পারি
- [ ] বিভিন্ন payload types জানি

---

[⬅️ আগের ক্লাস](class-37.md) | [➡️ পরবর্তী ক্লাস: ক্লাস ৩৯ — Evasion Techniques](class-39.md)
