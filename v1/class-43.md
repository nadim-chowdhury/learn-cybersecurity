# ক্লাস ৪৩: মোবাইল অ্যাপ সিকিউরিটি 📱

## 📌 এই ক্লাসে যা শিখবেন

- Android ও iOS সিকিউরিটি আর্কিটেকচার
- মোবাইল অ্যাপ Pentesting মেথডলজি
- APK Analysis ও Reverse Engineering
- সাধারণ মোবাইল দুর্বলতা

---

## ১. Android সিকিউরিটি টেস্টিং

### Environment Setup

```
├── Emulator: Android Studio / Genymotion
├── Physical device: Rooted Android
├── ADB (Android Debug Bridge)
├── Frida → Runtime manipulation
├── Objection → Frida-based automation
├── Jadx → APK decompiler
├── Burp Suite → Traffic intercept
└── MobSF → Automated analysis
```

### APK Analysis

```bash
# APK ডাউনলোড
adb pull /data/app/com.target.app/base.apk

# Decompile
jadx -d output/ base.apk
# বা apktool
apktool d base.apk

# কী খুঁজবেন:
├── AndroidManifest.xml → permissions, exported components
├── Hardcoded credentials/API keys
├── Insecure data storage (SharedPreferences, SQLite)
├── Insecure network communication (HTTP)
├── Certificate pinning implementation
└── Root detection bypass needed?
```

### Frida দিয়ে Runtime Manipulation

```bash
# SSL Pinning bypass
frida -U -l ssl_bypass.js com.target.app

# Root detection bypass
objection --gadget com.target.app explore
# → android sslpinning disable
# → android root disable
```

---

## ২. iOS সিকিউরিটি টেস্টিং

```
Environment:
├── Jailbroken iPhone
├── Objection / Frida
├── Burp Suite → Proxy
├── Hopper / Ghidra → Binary analysis
└── Checkra1n → Jailbreak tool

Common Issues:
├── Insecure data storage (Keychain, plist)
├── Missing SSL pinning
├── Jailbreak detection bypass
├── URL scheme abuse
└── Binary protections missing
```

---

## ৩. OWASP Mobile Top 10

| #   | দুর্বলতা                              |
| --- | ------------------------------------- |
| M1  | Improper Credential Usage             |
| M2  | Inadequate Supply Chain Security      |
| M3  | Insecure Authentication/Authorization |
| M4  | Insufficient Input/Output Validation  |
| M5  | Insecure Communication                |
| M6  | Inadequate Privacy Controls           |
| M7  | Insufficient Binary Protections       |
| M8  | Security Misconfiguration             |
| M9  | Insecure Data Storage                 |
| M10 | Insufficient Cryptography             |

---

## ✅ চেকলিস্ট

- [ ] Android/iOS security architecture বুঝি
- [ ] APK decompile ও analysis করতে পারি
- [ ] Frida/Objection ব্যবহার জানি
- [ ] OWASP Mobile Top 10 জানি

---

[⬅️ আগের ক্লাস](class-42.md) | [➡️ পরবর্তী ক্লাস: ক্লাস ৪৪ — IoT সিকিউরিটি](class-44.md)
