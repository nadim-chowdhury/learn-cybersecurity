# ক্লাস ১৬: ওয়েব অ্যাপ্লিকেশন আর্কিটেকচার ও সিকিউরিটি টেস্টিং 🕸️

## 📌 এই ক্লাসে যা শিখবেন

- ওয়েব অ্যাপ টেস্টিং মেথডলজি
- OWASP Testing Guide
- Burp Suite অ্যাডভান্সড ব্যবহার
- রিকনেসান্স ও ইনফরমেশন গ্যাদারিং
- ম্যানুয়াল vs অটোমেটেড টেস্টিং

---

## ১. ওয়েব অ্যাপ পেনটেস্টিং মেথডলজি

```
Phase 1: Reconnaissance
├── প্যাসিভ — OSINT, DNS, WHOIS, Google Dorking
└── অ্যাক্টিভ — স্ক্যানিং, ক্রলিং, ফিঙ্গারপ্রিন্টিং

Phase 2: Mapping
├── অ্যাপ্লিকেশন ম্যাপিং — সব পেজ, ফিচার, ফর্ম
├── ফাংশনালিটি বুঝুন — লগইন, CRUD, ফাইল আপলোড
└── Entry Points — ইনপুট ফিল্ড, URL প্যারামিটার, হেডার

Phase 3: Discovery
├── ভালনারেবিলিটি চিহ্নিত করুন
├── ম্যানুয়াল টেস্টিং — Burp Suite দিয়ে
└── অটোমেটেড — স্ক্যানার দিয়ে

Phase 4: Exploitation
├── ভালনারেবিলিটি প্রমাণ করুন (PoC)
├── Impact দেখান
└── Data exfiltration, RCE, Privilege escalation

Phase 5: Reporting
├── Findings ডকুমেন্ট করুন
├── Risk rating দিন
└── Remediation সাজেশন দিন
```

---

## ২. রিকনেসান্স টেকনিক

### Google Dorking

```
site:target.com                    → শুধু target.com এর ফলাফল
site:target.com filetype:pdf       → PDF ফাইল খুঁজুন
site:target.com inurl:admin        → Admin প্যানেল
site:target.com intitle:"index of" → Directory listing
site:target.com ext:php            → PHP ফাইল
inurl:login site:target.com        → Login পেজ
"password" filetype:txt site:target.com → পাসওয়ার্ড ফাইল
```

### সাবডোমেইন এনিউমারেশন

```bash
# Subfinder
subfinder -d target.com -o subdomains.txt

# Amass
amass enum -d target.com

# Assetfinder
assetfinder --subs-only target.com

# crt.sh (Certificate Transparency)
curl -s "https://crt.sh/?q=%25.target.com&output=json" | jq -r '.[].name_value' | sort -u
```

### টেকনোলজি ডিটেকশন

```bash
# Wappalyzer / WhatWeb
whatweb http://target.com

# Nmap HTTP scripts
nmap --script http-enum,http-headers,http-title -p 80,443 target.com
```

---

## ৩. Burp Suite অ্যাডভান্সড

### Proxy — রিকোয়েস্ট ইন্টারসেপ্ট

```
১. Intercept ON করুন
২. Browser এ target ভিজিট করুন
৩. রিকোয়েস্ট দেখুন ও মডিফাই করুন
৪. Forward করুন বা Drop করুন

গুরুত্বপূর্ণ ট্যাব:
├── HTTP History → সব রিকোয়েস্ট/রেসপন্স
├── WebSocket History → WebSocket মেসেজ
└── Options → Proxy settings, Match & Replace rules
```

### Repeater — রিকোয়েস্ট পরিবর্তন ও পুনঃপাঠান

```
১. HTTP History থেকে রিকোয়েস্ট → Send to Repeater
২. প্যারামিটার পরিবর্তন করুন
৩. Send করুন
৪. Response বিশ্লেষণ করুন
৫. তুলনা করুন (Comparer)
```

### Intruder — অটোমেটেড অ্যাটাক

```
Attack Types:
├── Sniper → একটি পজিশনে একটি payload লিস্ট
├── Battering Ram → সব পজিশনে একই payload
├── Pitchfork → প্রতি পজিশনে আলাদা লিস্ট (parallel)
└── Cluster Bomb → সব কম্বিনেশন (cartesian product)
```

---

## ৪. ওয়েব অ্যাপ ফিঙ্গারপ্রিন্টিং

```bash
# HTTP Headers থেকে তথ্য
curl -I http://target.com
# Server: Apache/2.4.41
# X-Powered-By: PHP/7.4

# robots.txt ও sitemap.xml
curl http://target.com/robots.txt
curl http://target.com/sitemap.xml

# Common files/paths
/.git/HEAD
/.env
/wp-config.php.bak
/config.php
/.htaccess
/server-status
/phpinfo.php
```

---

## ৫. ল্যাব অনুশীলন

### ল্যাব: DVWA তে Burp Suite প্র্যাকটিস

```
১. DVWA চালু করুন (Docker বা VM)
২. Burp Suite Proxy সেটআপ করুন
৩. DVWA তে লগইন করুন (admin/password)
৪. Security Level: Low সেট করুন
৫. প্রতিটি পেজ ভিজিট করুন — Burp এ History দেখুন
৬. Login request Repeater এ পাঠান ও পরীক্ষা করুন
```

---

## ✅ চেকলিস্ট

- [ ] ওয়েব অ্যাপ টেস্টিং মেথডলজি বুঝি
- [ ] Google Dorking করতে পারি
- [ ] সাবডোমেইন এনিউমারেশন পারি
- [ ] Burp Suite Proxy, Repeater, Intruder ব্যবহার করতে পারি
- [ ] ওয়েব অ্যাপ ফিঙ্গারপ্রিন্টিং পারি

---

[⬅️ আগের ক্লাস](class-15.md) | [➡️ পরবর্তী ক্লাস: ক্লাস ১৭ — OWASP Top 10](class-17.md)
