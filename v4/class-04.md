# ক্লাস ০৪: Android Deep Hacking — Binder IPC, Kernel Exploits, TEE 📱

> **লেভেল:** Elite | **পূর্বশর্ত:** Java/Kotlin, Linux internals, ARM assembly

---

## 🎯 এই ক্লাসে যা শিখব

- Android architecture deep dive (Binder, Zygote, ART)
- APK reverse engineering ও dynamic analysis
- Binder IPC exploitation
- Android kernel exploitation
- Trusted Execution Environment (TEE) attacks
- Frida advanced hooking

---

## 🏗️ Android Architecture

```
┌─────────────────────────────────┐
│     Android Applications        │
├─────────────────────────────────┤
│  Android Framework (Java APIs)  │
│  Activity Manager, PackageManager│
├──────────┬──────────────────────┤
│  ART/JVM │ Native Libraries (C) │
├──────────┴──────────────────────┤
│     Hardware Abstraction Layer  │
├─────────────────────────────────┤
│     Linux Kernel                │
│    + Android Drivers (Binder)   │
└─────────────────────────────────┘
```

---

## 🔬 APK Deep Analysis

### Static Analysis

```bash
# 1. APK unpack করুন
apktool d target.apk -o target_dir/
ls target_dir/
# AndroidManifest.xml, smali/, res/, assets/

# 2. Java decompile করুন
jadx -d output/ target.apk
# অথবা
dex2jar target.apk -o target.jar
jd-gui target.jar

# 3. Hardcoded secrets খুঁজুন
cd target_dir
grep -r "password\|api_key\|secret\|token" --include="*.xml" --include="*.smali"
grep -r "http://" --include="*.xml"

# 4. Dangerous permissions চেক
cat AndroidManifest.xml | grep "uses-permission"

# 5. Certificate info
keytool -printcert -jarfile target.apk
```

### Vulnerable Code Patterns

```java
// ১. Hardcoded credentials
String API_KEY = "sk-abc123dangerous";  // Bad!

// ২. Insecure data storage
SharedPreferences prefs = getSharedPreferences("creds", MODE_WORLD_READABLE);
prefs.edit().putString("password", userPassword).commit();  // Anyone can read!

// ৩. Exported Activity (no permission)
// AndroidManifest.xml:
// <activity android:name=".AdminActivity" android:exported="true"/>
// → Intent দিয়ে directly access করা যাবে

// ৪. SQL Injection in SQLiteDatabase
db.rawQuery("SELECT * FROM users WHERE name='" + userInput + "'", null);
```

---

## ⚡ Dynamic Analysis with Frida

```python
#!/usr/bin/env python3
# Frida - Runtime manipulation

import frida
import sys

# Hook করার জন্য JavaScript code
hook_script = """
// Method hooking
Java.perform(function() {

    // 1. Crypto operations intercept করুন
    var Cipher = Java.use('javax.crypto.Cipher');
    Cipher.doFinal.overload('[B').implementation = function(data) {
        console.log('[*] Cipher.doFinal called');
        console.log('[*] Input data: ' + JSON.stringify(Array.from(data)));

        var result = this.doFinal(data);
        console.log('[*] Output data: ' + JSON.stringify(Array.from(result)));
        return result;
    };

    // 2. Root detection bypass
    var RootBeer = Java.use('com.scottyab.rootbeer.RootBeer');
    if (RootBeer) {
        RootBeer.isRooted.implementation = function() {
            console.log('[*] Root check bypassed!');
            return false;
        };
    }

    // 3. SSL Pinning bypass
    var TrustManager = Java.use('javax.net.ssl.X509TrustManager');
    var SSLContext = Java.use('javax.net.ssl.SSLContext');

    var TrustAllManager = Java.registerClass({
        name: 'com.frida.TrustAll',
        implements: [TrustManager],
        methods: {
            checkClientTrusted: function(chain, authType) {},
            checkServerTrusted: function(chain, authType) {},
            getAcceptedIssuers: function() { return []; }
        }
    });

    SSLContext.init.overload(
        '[Ljavax.net.ssl.KeyManager;',
        '[Ljavax.net.ssl.TrustManager;',
        'java.security.SecureRandom'
    ).implementation = function(km, tm, sr) {
        console.log('[*] SSL Pinning bypassed!');
        this.init(km, [TrustAllManager.$new()], sr);
    };

    // 4. BiometricPrompt bypass
    var BiometricPrompt = Java.use('androidx.biometric.BiometricPrompt');
    BiometricPrompt.authenticate.overload(
        'androidx.biometric.BiometricPrompt$PromptInfo'
    ).implementation = function(info) {
        console.log('[*] Biometric auth bypassed!');
        // Trigger success callback directly
        var executor = Java.use('java.util.concurrent.Executors')
                          .newSingleThreadExecutor();
        // ... callback trigger logic
    };
});
"""

def on_message(message, data):
    print(f"[MSG] {message}")

# Process-এ attach করুন
device = frida.get_usb_device()
pid = device.spawn(["com.target.app"])
session = device.attach(pid)
script = session.create_script(hook_script)
script.on('message', on_message)
script.load()
device.resume(pid)

print("[*] Frida hooked! Press Ctrl+C to stop.")
sys.stdin.read()
```

---

## 🔗 Binder IPC Exploitation

Binder হলো Android-এর IPC mechanism — সব app communication এর মধ্য দিয়ে যায়।

```bash
# Binder transactions monitor করুন
adb shell binder_trace  # root প্রয়োজন

# Service list দেখুন
adb shell service list

# Directly service call করুন (exported services)
adb shell service call activity 1
```

```java
// Custom Binder exploit
// Exported service এ unauthorized call করুন
IBinder binder = ServiceManager.getService("vulnerable_service");
Parcel data = Parcel.obtain();
Parcel reply = Parcel.obtain();

data.writeInterfaceToken("com.target.IVulnerableService");
data.writeString("admin_command");

// TRANSACTION code 1 = first method
binder.transact(1, data, reply, 0);  // Unauthorized!

int result = reply.readInt();
System.out.println("Result: " + result);
```

---

## 🛡️ TEE (TrustZone) Attack Surface

```
Normal World (Android)          Secure World (TrustZone)
┌──────────────────┐            ┌──────────────────────┐
│  Android Apps    │            │  Trusted Apps (TAs)  │
│  Android OS      │ ←SMC call→ │  TEE OS (OP-TEE)     │
│  Linux Kernel    │            │  Secure Monitor      │
└──────────────────┘            └──────────────────────┘

Attack vectors:
1. Shared memory interface (TZMP1)
2. TA vulnerabilities (heap overflow in TA)
3. SMC handler bugs
4. OP-TEE vulnerabilities (CVE-2022-47549)
```

```bash
# OP-TEE TA ফাজ করুন
git clone https://github.com/tee-mochi/optee-fuzzer

# IOCTL interface fuzz করুন
# /dev/tee0 → TEE interaction point
ls -la /dev/tee*

# TEE supplicant মনিটর করুন
strace -p $(pidof tee-supplicant) -e trace=ioctl
```

---

## 🔧 Essential Android Hacking Tools

| Tool           | ব্যবহার                      |
| -------------- | ---------------------------- |
| **Frida**      | Runtime hooking              |
| **Objection**  | Frida-based swiss army knife |
| **jadx**       | Java decompiler              |
| **apktool**    | APK disassembler             |
| **MobSF**      | Automated analysis           |
| **Drozer**     | Attack framework             |
| **ADB**        | Android Debug Bridge         |
| **Burp Suite** | Traffic interception         |
| **Genymotion** | Android emulator             |

---

## 💻 Lab Exercise

```bash
# DVWA for Android + InsecureBankv2 practice
git clone https://github.com/dineshshetty/Android-InsecureBankv2

# InsecureBankv2 analysis
adb install InsecureBankv2.apk
objection -g com.android.insecurebankv2 explore

# Common tasks:
# 1. Root detection bypass
android root disable

# 2. SSL pinning bypass
android sslpinning disable

# 3. Activity list করুন
android hooking list activities

# 4. Secret extract করুন
android filesystem get /data/data/com.android.insecurebankv2/shared_prefs/
```

---

## ✅ চেকলিস্ট

- [ ] APK decompile ও secret খুঁজেছি
- [ ] Frida দিয়ে root check bypass করেছি
- [ ] SSL Pinning bypass করে traffic ধরেছি
- [ ] Exported Activity-তে unauthorized access করেছি
- [ ] Binder transaction monitor করেছি
- [ ] InsecureBankv2 সম্পূর্ণ pwn করেছি
- [ ] TEE attack surface বুঝেছি
