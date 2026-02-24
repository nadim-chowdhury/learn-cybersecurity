# ক্লাস ৪৬: Bug Bounty হান্টিং 🐛💰

## 📌 এই ক্লাসে যা শিখবেন

- Bug Bounty কী ও কিভাবে শুরু করবেন
- জনপ্রিয় প্ল্যাটফর্ম
- Bug Bounty মেথডলজি
- টিপস ও ট্রিকস

---

## ১. Bug Bounty Platforms

| প্ল্যাটফর্ম         | বিশেষত্ব                       |
| ------------------- | ------------------------------ |
| **HackerOne**       | সবচেয়ে বড়, FAANG programs ⭐ |
| **Bugcrowd**        | দ্বিতীয় বৃহত্তম               |
| **Intigriti**       | ইউরোপ-ভিত্তিক                  |
| **YesWeHack**       | ফ্রান্স-ভিত্তিক                |
| **Synack**          | Private, invitation-only       |
| **Open Bug Bounty** | XSS/CSRF focused               |

---

## ২. শুরু করার গাইড

```
Step 1: Fundamentals শিখুন (ক্লাস ১-৪৫!)
Step 2: PortSwigger Web Security Academy সম্পন্ন করুন
Step 3: HackerOne/Bugcrowd এ account তৈরি
Step 4: সহজ programs দিয়ে শুরু (large scope, অনেক asset)
Step 5: VDP (Vulnerability Disclosure Program) দিয়ে শুরু
Step 6: Public → Private programs

শুরুতে কোন bugs খুঁজবেন:
├── IDOR → সবচেয়ে সাধারণ ও সহজ
├── XSS → Reflected ও Stored
├── Open Redirect
├── Information Disclosure
├── SSRF
├── Subdomain Takeover
└── Business Logic Flaws
```

---

## ৩. Bug Bounty Recon Workflow

```bash
# ১. সাবডোমেইন সংগ্রহ
subfinder -d target.com -o subs.txt
amass enum -passive -d target.com >> subs.txt
cat subs.txt | sort -u > all_subs.txt

# ২. লাইভ চেক
cat all_subs.txt | httpx -sc -title -tech-detect -o live.txt

# ৩. URL সংগ্রহ
cat all_subs.txt | waybackurls | sort -u > urls.txt
cat all_subs.txt | gau >> urls.txt

# ৪. JavaScript endpoints
cat urls.txt | grep ".js$" | httpx -mc 200 | xargs -I{} python3 linkfinder.py -i {}

# ৫. Parameter discovery
cat urls.txt | grep "=" | sort -u > params.txt

# ৬. Nuclei scanning
nuclei -l live.txt -t cves/ -t vulnerabilities/ -o nuclei_results.txt

# ৭. Subdomain takeover check
subjack -w all_subs.txt -t 20 -o takeover.txt
```

---

## ৪. Payout Ranges (সাধারণত)

| Severity                 | Bounty Range       |
| ------------------------ | ------------------ |
| Critical (RCE, SQLi)     | $5,000 - $100,000+ |
| High (SSRF, Auth Bypass) | $2,000 - $20,000   |
| Medium (XSS, CSRF)       | $500 - $5,000      |
| Low (Info Disclosure)    | $100 - $1,000      |

---

## ৫. টিপস

```
├── Scope মনোযোগ দিয়ে পড়ুন
├── Out of scope দুর্বলতা রিপোর্ট করবেন না
├── Impact দেখান — শুধু PoC যথেষ্ট নয়
├── Duplicate এড়াতে দ্রুত রিপোর্ট করুন
├── নতুন features launch হলে তাড়াতাড়ি টেস্ট করুন
├── Automation ব্যবহার করুন কিন্তু ম্যানুয়াল টেস্টিং ও করুন
├── অন্যদের writeups পড়ুন → হ্যাকার ব্লগ, Medium
└── ধৈর্য রাখুন — প্রথম bounty পেতে সময় লাগে
```

---

## ✅ চেকলিস্ট

- [ ] Bug Bounty platforms এ sign up করেছি
- [ ] Recon workflow তৈরি করেছি
- [ ] প্রথম program টার্গেট করেছি
- [ ] রিপোর্ট ফরম্যাট জানি

---

[⬅️ আগের ক্লাস](class-45.md) | [➡️ পরবর্তী ক্লাস: ক্লাস ৪৭ — CTF কম্পিটিশন](class-47.md)
