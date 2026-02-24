# ক্লাস ১৮: Advanced Social Engineering — Vishing, Pretexting, Deepfake 🎭

> **লেভেল:** Elite | **পূর্বশর্ত:** OSINT basics, communication skills, psychology

---

## 🎯 এই ক্লাসে যা শিখব

- Social engineering psychology (Cialdini's principles)
- Advanced phishing (spear phishing, whaling)
- Vishing (voice phishing) scripts ও techniques
- Pretexting scenarios
- Deepfake-assisted attacks
- Smishing (SMS phishing)
- BEC (Business Email Compromise)
- Defense awareness training

---

## 🧠 Psychology of Social Engineering

```
Cialdini's 6 Principles (Influence):

1. Reciprocity    → "আমি আপনাকে help করেছি, এখন আপনিও..."
2. Commitment     → একবার agree করলে চালিয়ে যেতে চায়
3. Social Proof   → "সবাই এটাই করছে"
4. Authority      → "আমি IT Manager বলছি..."
5. Liking         → পরিচিত মনে হলে বেশি trust করে
6. Scarcity       → "এখনই করতে হবে, নইলে..."

Attack এ combine করুন:
Authority + Urgency = "CEO বলেছেন এখনই wire transfer করুন!"
```

---

## 📧 Advanced Spear Phishing

```python
#!/usr/bin/env python3
# Spear Phishing Campaign - Gophish + Custom Templates

# Target research (OSINT phase)
# LinkedIn: Name, Role, Company, Recent activities
# Facebook: Personal info, hobbies, friends
# Twitter/X: Recent tweets, tech stack
# GitHub: Coding language, projects

# Highly personalized email example:
phishing_email = """
Subject: Re: {project_name} Code Review - Urgent Feedback Needed

Hi {firstname},

I noticed your excellent work on {github_project} last week —
particularly the {specific_code_detail} implementation.

As per {manager_name}'s request at the {recent_meeting} meeting yesterday,
could you please review the attached security report for {company_name}?

Best regards,
{colleague_name}
{colleague_title}
{company_name}

[Malicious attachment or link embedded here]
"""

# GoPhish setup
import requests

GOPHISH_URL = "http://localhost:3333"
API_KEY = "your-api-key"

headers = {
    "Authorization": f"Bearer {API_KEY}",
    "Content-Type": "application/json"
}

# Create campaign
campaign = {
    "name": "Q1 Security Awareness - Spear",
    "template": {"id": 1},
    "landing_page": {"id": 1},
    "url": "https://phish.company-portal.net",
    "launch_date": "2024-01-15T08:00:00+06:00",
    "send_by_date": "2024-01-15T18:00:00+06:00",
    "smtp": {"id": 1},
    "groups": [{"id": 1}]
}

resp = requests.post(f"{GOPHISH_URL}/api/campaigns/",
                     json=campaign, headers=headers)
print(f"Campaign created: {resp.json()['id']}")
```

---

## 📞 Vishing (Voice Phishing)

```
Vishing Script — IT Support Impersonation:

[Ring...]
Target: Hello?

Attacker: "হ্যালো, আমি [Company] IT Helpdesk থেকে বলছি।
আমার নাম Sabbir। আপনার employee ID কি XXXX?"

Target: "হ্যাঁ।"

Attacker: "আমরা detect করেছি আপনার account থেকে suspicious
activity হচ্ছে — Bangladesh IP এর বাইরে থেকে login attempt।
Security team এটা investigate করছে। আপনার account secure করতে
আপনাকে এখনই MFA reset করতে হবে।"

Target: "ঠিক আছে।"

Attacker: "আমি আপনার phone-এ একটা code পাঠাচ্ছি। সেটা
আমাকে বলুন যাতে আমি verify করতে পারি।"

[MFA code চুরি → account takeover!]

Key techniques:
- Caller ID spoofing (কোম্পানির নম্বর দেখায়)
- Background noise (office ambiance)
- Urgency + Authority combination
- Pre-call research (know their manager's name)
```

### Caller ID Spoofing

```bash
# VoIP সেবা ব্যবহার করুন যেটা caller ID allow করে
# Twilio Programmable Voice দিয়ে:

pip install twilio

from twilio.rest import Client

client = Client("ACCOUNT_SID", "AUTH_TOKEN")

call = client.calls.create(
    to="+880XXXXXXXXXX",      # Target number
    from_="+1-800-MICROSOFT",  # Spoofed number
    url="http://demo.twilio.com/docs/voice.xml"
)

print(f"Call initiated: {call.sid}")
```

---

## 🤖 Deepfake-Assisted Attacks

```python
#!/usr/bin/env python3
# Deepfake voice + video concept
# Real attacks: 2020 UAE bank $35M deepfake CEO fraud

# Voice cloning for vishing (ElevenLabs API example)
import requests

# Target CEO-র 30 second audio sample দিয়ে clone করুন
ELEVENLABS_API = "https://api.elevenlabs.io/v1"
API_KEY = "your-api-key"

# Voice clone তৈরি করুন
def clone_voice(audio_file: str, name: str):
    with open(audio_file, 'rb') as f:
        resp = requests.post(
            f"{ELEVENLABS_API}/voices/add",
            headers={"xi-api-key": API_KEY},
            files={"files": f},
            data={"name": name}
        )
    return resp.json()["voice_id"]

# Cloned voice দিয়ে TTS
def speak_as_ceo(voice_id: str, text: str):
    resp = requests.post(
        f"{ELEVENLABS_API}/text-to-speech/{voice_id}",
        headers={"xi-api-key": API_KEY, "Content-Type": "application/json"},
        json={"text": text, "model_id": "eleven_multilingual_v2"}
    )

    with open("ceo_voice.mp3", "wb") as f:
        f.write(resp.content)

    print("[+] CEO voice generated!")

# Defense:
# - Out-of-band verification (call back on known number)
# - Pre-shared codewords for sensitive requests
# - Process: financial transfers always require in-person approval
```

---

## 💼 BEC (Business Email Compromise)

```
BEC Attack Flow:

1. Reconnaissance phase:
   → CEO name, CFO name, vendors, payment processes

2. Email account compromise:
   → Phishing CFO's email → full mailbox access

3. Monitoring phase (silent):
   → Read 2-4 weeks of emails
   → Learn: payment processes, vendor relationships, terminology

4. Attack:
   → Impersonate CEO → email CFO
   → "Confidential acquisition deal — wire $2M to account XXXX"
   → Urgency + confidentiality

5. Money mule:
   → Funds sent to attacker-controlled account
   → Quickly moved internationally
```

---

## 📱 Smishing Attack Framework

```python
#!/usr/bin/env python3
# SMS phishing campaign

# Twilio SMS + fake page
from twilio.rest import Client

# URL shortener দিয়ে hide করুন
import requests
short_url = requests.get(
    f"https://tinyurl.com/api-create.php?url=https://phish.bank-secure.net/login"
).text

smishing_templates = [
    f"[আপনার ব্যাংক] আপনার account সাময়িক সীমাবদ্ধ করা হয়েছে। যাচাই করুন: {short_url}",
    f"bKash: ৳৫,০০০ পেতে এখনই verify করুন: {short_url}",
    f"[DHL] আপনার parcel আটকে আছে। মুক্ত করুন: {short_url}",
]

client = Client("SID", "TOKEN")
targets = ["+8801XXXXXXXXX"]

for target in targets:
    msg = client.messages.create(
        body=smishing_templates[0],
        from_="+1234567890",  # spoofed
        to=target
    )
    print(f"[+] SMS sent to {target}: {msg.sid}")
```

---

## ✅ চেকলিস্ট

- [ ] Cialdini principles বুঝেছি ও attack-এ apply করতে পারি
- [ ] GoPhish দিয়ে phishing campaign সেট করেছি
- [ ] Vishing script তৈরি করেছি
- [ ] BEC attack flow বুঝেছি
- [ ] Deepfake voice technique বুঝেছি
- [ ] Security awareness training material তৈরি করেছি
- [ ] Red Team engagement এ SE ব্যবহার করেছি
