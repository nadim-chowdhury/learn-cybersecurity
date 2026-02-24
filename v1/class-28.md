# ক্লাস ২৮: সোশ্যাল ইঞ্জিনিয়ারিং 🎭

## 📌 এই ক্লাসে যা শিখবেন

- সোশ্যাল ইঞ্জিনিয়ারিং কী ও কেন কাজ করে
- আক্রমণের ধরন (Phishing, Vishing, Pretexting)
- OSINT টুলস ও টেকনিক
- প্রতিরোধ ব্যবস্থা

---

## ১. সোশ্যাল ইঞ্জিনিয়ারিং কী?

মানুষের মনোবিজ্ঞান ব্যবহার করে তথ্য বা অ্যাক্সেস হাসিল করার কৌশল। এটি প্রায়ই সবচেয়ে কার্যকরী আক্রমণ পদ্ধতি কারণ — **মানুষই সবচেয়ে দুর্বল লিংক।**

### মনোবৈজ্ঞানিক নীতি

```
├── Authority → কর্তৃপক্ষের ভান
├── Urgency → জরুরি অবস্থা সৃষ্টি
├── Fear → ভয় দেখানো
├── Greed → লোভ দেখানো
├── Curiosity → কৌতুহল জাগানো
├── Helpfulness → সাহায্য করার ইচ্ছা কাজে লাগানো
└── Trust → বিশ্বাস অর্জন
```

---

## ২. আক্রমণের ধরন

### Phishing (ইমেইল)

```
├── Spear Phishing → নির্দিষ্ট ব্যক্তিকে টার্গেট
├── Whaling → উচ্চপদস্থ ব্যক্তি (CEO, CFO)
├── Clone Phishing → আসল ইমেইলের ক্লোন, ম্যালিশাস লিংক
├── BEC (Business Email Compromise) → কোম্পানির ইমেইল হাইজ্যাক
└── Pharming → DNS manipulation দিয়ে ভুয়া সাইটে নেওয়া
```

### অন্যান্য

```
├── Vishing → ফোন কলে তথ্য বের করা
├── Smishing → SMS দিয়ে ম্যালিশাস লিংক
├── Baiting → USB ড্রপ, লোভনীয় ডাউনলোড
├── Pretexting → মিথ্যা গল্প/পরিচয়
├── Tailgating → কারো পিছনে হেঁটে restricted area তে ঢোকা
├── Quid Pro Quo → "আমি IT Support, আপনার পাসওয়ার্ড দিন"
└── Watering Hole → ভিক্টিমের ভিজিট করা ওয়েবসাইট হ্যাক করা
```

---

## ৩. Phishing Toolkit

### GoPhish (ওপেন সোর্স Phishing ফ্রেমওয়ার্ক)

```bash
# ইনস্টল
wget https://github.com/gophish/gophish/releases/latest/download/gophish-v0.12.1-linux-64bit.zip
unzip gophish-*.zip
chmod +x gophish
./gophish

# Features:
├── ফিশিং ক্যাম্পেইন তৈরি
├── ইমেইল টেমপ্লেট
├── ল্যান্ডিং পেজ (ক্লোন)
├── ট্র্যাকিং (কে ক্লিক করেছে, কে credentials দিয়েছে)
└── রিপোর্টিং
```

### Social Engineering Toolkit (SET)

```bash
sudo setoolkit

# অপশন:
# 1) Social-Engineering Attacks
#   1) Spear-Phishing Attack
#   2) Website Attack Vectors
#     3) Credential Harvester
#   3) Mass Mailer Attack
```

---

## ৪. OSINT (Open Source Intelligence)

```bash
# ব্যক্তি সম্পর্কে তথ্য
├── Google → নাম, ইমেইল, ফোন সার্চ
├── LinkedIn → কর্মস্থল, পদবী
├── Facebook/Instagram → ব্যক্তিগত তথ্য
├── Twitter/X → মতামত, টেকনিক্যাল তথ্য
├── GitHub → কোড, ইমেইল, API keys
└── Hunter.io → কোম্পানির ইমেইল ফরম্যাট

# কোম্পানি সম্পর্কে তথ্য
├── WHOIS → ডোমেইন তথ্য
├── Shodan → ইন্টারনেট-সংযুক্ত ডিভাইস
├── Censys → ইন্টারনেট-ওয়াইড স্ক্যান
├── crt.sh → SSL certificates
└── Wayback Machine → পুরনো ওয়েবসাইট ভার্সন

# OSINT Tools
theHarvester -d target.com -b google,bing,linkedin
recon-ng
maltego
sherlock <username>    # সব সোশ্যাল মিডিয়ায় username খুঁজুন
```

---

## ৫. প্রতিরোধ

```
├── Security Awareness Training → নিয়মিত ট্রেনিং
├── Phishing Simulation → কর্মীদের টেস্ট করুন
├── Email Filtering → SPF, DKIM, DMARC
├── MFA → সব অ্যাকাউন্টে
├── Verify Identity → ফোন/ইমেইলে সরাসরি যোগাযোগ
├── Report Mechanism → সন্দেহজনক ইমেইল রিপোর্ট
└── Zero Trust → কাউকে বিশ্বাস না করা
```

---

## ✅ চেকলিস্ট

- [ ] সোশ্যাল ইঞ্জিনিয়ারিং কনসেপ্ট বুঝি
- [ ] Phishing এর বিভিন্ন ধরন জানি
- [ ] OSINT টুলস ব্যবহার করতে পারি
- [ ] GoPhish/SET সেটআপ করতে পারি
- [ ] প্রতিরোধ ব্যবস্থা জানি

---

**🎉 ফেজ ৪ সম্পন্ন! এখন অ্যাডভান্সড এক্সপ্লয়টেশন শিখবেন!**

---

[⬅️ আগের ক্লাস](class-27.md) | [➡️ পরবর্তী ক্লাস: ক্লাস ২৯ — Metasploit Framework](class-29.md)
