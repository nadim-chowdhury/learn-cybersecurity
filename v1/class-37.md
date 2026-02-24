# ক্লাস ৩৭: OSINT ও অ্যাডভান্সড রিকনেসান্স 🔍

## 📌 এই ক্লাসে যা শিখবেন

- OSINT Framework ও মেথডলজি
- ব্যক্তি ও সংস্থার তথ্য সংগ্রহ
- টেকনিক্যাল রিকনেসান্স
- Dark Web ও Breach Data

---

## ১. OSINT Framework

```
People OSINT:
├── Google → নাম, ইমেইল, ফোন
├── LinkedIn → কর্মস্থল, skills, connections
├── GitHub → কোড, ইমেইল (git log)
├── Sherlock → username সার্চ সব প্ল্যাটফর্মে
├── Hunter.io → কোম্পানি ইমেইল ফরম্যাট
├── Phonebook.cz → ফোন নম্বর সার্চ
└── Pipl/Maltego → সমন্বিত তথ্য

Infrastructure OSINT:
├── Shodan → ইন্টারনেট-connected ডিভাইস
├── Censys → SSL certs, open ports
├── WHOIS → ডোমেইন registration
├── crt.sh → Certificate Transparency logs
├── SecurityTrails → DNS history
├── Wayback Machine → পুরনো website ভার্সন
├── DNSDumpster → DNS enumeration
└── BuiltWith → Technology stack
```

---

## ২. টেকনিক্যাল রিকনেসান্স

```bash
# সাবডোমেইন সংগ্রহ (একাধিক সোর্স)
subfinder -d target.com -o subs.txt
amass enum -passive -d target.com -o amass.txt
assetfinder --subs-only target.com >> subs.txt
cat subs.txt | sort -u > all_subs.txt

# লাইভ সাবডোমেইন চেক
cat all_subs.txt | httpx -o live_subs.txt

# স্ক্রিনশট
gowitness file -f live_subs.txt

# JavaScript থেকে endpoints
# LinkFinder, JSParser
python3 linkfinder.py -i https://target.com -o results.html

# Wayback Machine URLs
waybackurls target.com | sort -u > wayback.txt

# Parameter discovery
paramspider -d target.com

# Google Dorking Automation
# theHarvester
theHarvester -d target.com -b google,bing,linkedin,twitter -l 500
```

---

## ৩. Credential OSINT

```
Breach Databases:
├── Have I Been Pwned (haveibeenpwned.com) → ইমেইল check
├── DeHashed (dehashed.com) → Credentials search
├── IntelligenceX (intelx.io) → Pastes, leaks
├── Breach Forums → Underground (সতর্ক!)
└── LeakCheck → Breach data search

Paste Sites:
├── Pastebin
├── GitHub Gists
└── Ghostbin

Password Patterns:
├── CompanyName2024!
├── Season+Year (Summer2024)
├── <City><Year>
└── Previous leaked passwords + variations
```

---

## ৪. OSINT Automation

```bash
# Recon-ng Framework
recon-ng
marketplace search
marketplace install all
workspaces create target_recon
modules load recon/domains-hosts/hackertarget
options set SOURCE target.com
run

# SpiderFoot (GUI)
spiderfoot -l 127.0.0.1:5001
# Browser এ ওপেন করুন → New Scan → target.com

# Maltego (Visual OSINT)
# Entity relationship mapping
# People, domains, IPs, emails সব কানেক্ট করে দেখান
```

---

## ✅ চেকলিস্ট

- [ ] OSINT framework ও tools জানি
- [ ] সাবডোমেইন এনিউমারেশন pipeline তৈরি করতে পারি
- [ ] Credential OSINT করতে পারি
- [ ] Recon-ng / SpiderFoot ব্যবহার পারি
- [ ] Google Dorking ও theHarvester পারি

---

[⬅️ আগের ক্লাস](class-36.md) | [➡️ পরবর্তী ক্লাস: ক্লাস ৩৮ — ফিশিং ক্যাম্পেইন](class-38.md)
