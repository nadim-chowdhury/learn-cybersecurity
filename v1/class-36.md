# ক্লাস ৩৬: Red Team মেথডলজি 🔴

## 📌 এই ক্লাসে যা শিখবেন

- Red Team vs Pentest পার্থক্য
- Red Team Engagement Lifecycle
- MITRE ATT&CK Framework
- Threat Modeling ও Adversary Simulation

---

## ১. Red Team vs Pentest

| বৈশিষ্ট্য     | Penetration Testing     | Red Teaming                    |
| ------------- | ----------------------- | ------------------------------ |
| **উদ্দেশ্য**  | দুর্বলতা খোঁজা          | সামগ্রিক সিকিউরিটি টেস্ট       |
| **স্কোপ**     | নির্দিষ্ট সিস্টেম/অ্যাপ | সম্পূর্ণ সংস্থা                |
| **সময়কাল**   | ১-৪ সপ্তাহ              | ২-৬ মাস                        |
| **পদ্ধতি**    | সব দুর্বলতা রিপোর্ট     | Objective-based (flag capture) |
| **Stealth**   | কম গুরুত্বপূর্ণ         | অত্যন্ত গুরুত্বপূর্ণ           |
| **Blue Team** | জানে                    | জানে না (সাধারণত)              |
| **আউটপুট**    | Vulnerability report    | Attack narrative               |

---

## ২. Red Team Engagement Lifecycle

```
Phase 1: Planning & Scoping
├── Rules of Engagement (ROE) তৈরি
├── Objectives নির্ধারণ
├── Scope ও সীমাবদ্ধতা
└── Emergency contacts

Phase 2: Reconnaissance
├── OSINT (passive)
├── Active scanning
├── Target profiling
└── Attack surface mapping

Phase 3: Weaponization
├── Custom payload তৈরি
├── Phishing campaign design
├── C2 infrastructure setup
└── AV/EDR bypass

Phase 4: Delivery
├── Phishing emails
├── Watering hole
├── Physical access
└── Supply chain

Phase 5: Exploitation
├── Initial access
├── Code execution
└── Foothold establish

Phase 6: Post-Exploitation
├── Persistence
├── Privilege escalation
├── Lateral movement
├── Data exfiltration

Phase 7: Reporting
├── Executive summary
├── Attack chain narrative
├── Findings ও recommendations
└── Blue Team debrief
```

---

## ৩. MITRE ATT&CK Framework

```
MITRE ATT&CK = adversary tactics ও techniques এর knowledge base

Tactics (কী করতে চায়):
├── TA0001: Initial Access
├── TA0002: Execution
├── TA0003: Persistence
├── TA0004: Privilege Escalation
├── TA0005: Defense Evasion
├── TA0006: Credential Access
├── TA0007: Discovery
├── TA0008: Lateral Movement
├── TA0009: Collection
├── TA0010: Exfiltration
├── TA0011: Command and Control
└── TA0040: Impact

ব্যবহার:
├── আক্রমণ পরিকল্পনা → কোন techniques ব্যবহার করবেন
├── Detection gap → কোন techniques detect হয় না
├── Reporting → findings ATT&CK mapping
└── Threat Intelligence → known adversary TTPs match
```

---

## ৪. Assumed Breach vs Full Engagement

```
Assumed Breach:
├── ক্লায়েন্ট আপনাকে ইন্টারনাল অ্যাক্সেস দেয়
├── Initial access phase skip
├── Focus: post-exploitation ও detection
└── কম সময়, কম খরচ

Full Engagement:
├── শুরু থেকে শেষ — external থেকে objective achieve
├── OSINT → Social Engineering → Initial Access → Full Chain
├── বেশি সময়, বেশি realistic
└── সবচেয়ে মূল্যবান assessment
```

---

## ✅ চেকলিস্ট

- [ ] Red Team vs Pentest পার্থক্য বুঝি
- [ ] Engagement lifecycle জানি
- [ ] MITRE ATT&CK Framework বুঝি
- [ ] ROE ও scoping কনসেপ্ট জানি

---

[⬅️ আগের ক্লাস](class-35.md) | [➡️ পরবর্তী ক্লাস: ক্লাস ৩৭ — OSINT ও রিকনেসান্স](class-37.md)
