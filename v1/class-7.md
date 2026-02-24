# ক্লাস ৭: ক্রিপ্টোগ্রাফি বেসিকস 🔐

## 📌 এই ক্লাসে যা শিখবেন

- ক্রিপ্টোগ্রাফি কী ও প্রকারভেদ
- Symmetric ও Asymmetric Encryption
- Hashing Algorithms
- PKI ও Digital Certificates
- SSL/TLS প্রোটোকল
- ক্রিপ্টোগ্রাফিক আক্রমণ

---

## ১. ক্রিপ্টোগ্রাফি কী?

ক্রিপ্টোগ্রাফি হলো তথ্যকে এমনভাবে রূপান্তর করা যাতে শুধুমাত্র অনুমোদিত ব্যক্তিই পড়তে পারে।

### মূল ধারণা

- **Plaintext** → মূল তথ্য
- **Ciphertext** → এনক্রিপ্টেড তথ্য
- **Key** → এনক্রিপ্ট/ডিক্রিপ্ট এর চাবি
- **Encryption** → Plaintext → Ciphertext
- **Decryption** → Ciphertext → Plaintext

---

## ২. Symmetric Encryption (সিমেট্রিক)

এক key দিয়ে এনক্রিপ্ট ও ডিক্রিপ্ট করা হয়।

| Algorithm | Key Size        | ব্যবহার                  |
| --------- | --------------- | ------------------------ |
| AES       | 128/192/256 bit | সবচেয়ে জনপ্রিয়, সিকিউর |
| DES       | 56 bit          | পুরনো, দুর্বল ⚠️         |
| 3DES      | 168 bit         | DES এর উন্নত ভার্সন      |
| RC4       | Variable        | Stream cipher, দুর্বল ⚠️ |
| ChaCha20  | 256 bit         | আধুনিক, দ্রুত            |

### AES Encryption (Python)

```python
from Crypto.Cipher import AES
from Crypto.Util.Padding import pad, unpad
import os

key = os.urandom(32)  # 256-bit key
iv = os.urandom(16)   # Initialization Vector

# Encrypt
cipher = AES.new(key, AES.MODE_CBC, iv)
plaintext = b"এটি গোপন তথ্য!"
ciphertext = cipher.encrypt(pad(plaintext, AES.block_size))

# Decrypt
decipher = AES.new(key, AES.MODE_CBC, iv)
decrypted = unpad(decipher.decrypt(ciphertext), AES.block_size)
print(decrypted.decode())
```

---

## ৩. Asymmetric Encryption (অ্যাসিমেট্রিক)

দুটি key ব্যবহার: **Public Key** (এনক্রিপ্ট) ও **Private Key** (ডিক্রিপ্ট)

| Algorithm      | ব্যবহার                            |
| -------------- | ---------------------------------- |
| RSA            | সবচেয়ে জনপ্রিয়, ডিজিটাল সিগনেচার |
| ECC            | মোবাইল/IoT, ছোট key তে বেশি সিকিউর |
| Diffie-Hellman | Key exchange                       |
| DSA            | Digital signatures                 |

### RSA (Python)

```python
from Crypto.PublicKey import RSA
from Crypto.Cipher import PKCS1_OAEP

# Key generate
key = RSA.generate(2048)
public_key = key.publickey()

# Encrypt (Public Key দিয়ে)
cipher = PKCS1_OAEP.new(public_key)
ciphertext = cipher.encrypt(b"Secret message")

# Decrypt (Private Key দিয়ে)
decipher = PKCS1_OAEP.new(key)
plaintext = decipher.decrypt(ciphertext)
print(plaintext.decode())
```

---

## ৪. Hashing

Hashing হলো **one-way function** — ডেটা থেকে fixed-size hash তৈরি করে, কিন্তু hash থেকে ডেটা ফেরত পাওয়া যায় না।

| Algorithm | Output Size | নিরাপত্তা                 |
| --------- | ----------- | ------------------------- |
| MD5       | 128 bit     | ❌ ভাঙা হয়েছে            |
| SHA-1     | 160 bit     | ❌ ভাঙা হয়েছে            |
| SHA-256   | 256 bit     | ✅ সিকিউর                 |
| SHA-512   | 512 bit     | ✅ সিকিউর                 |
| bcrypt    | Variable    | ✅ পাসওয়ার্ডের জন্য সেরা |

### হ্যাশিং (Python)

```python
import hashlib

text = "password123"

# বিভিন্ন হ্যাশ
print(f"MD5:    {hashlib.md5(text.encode()).hexdigest()}")
print(f"SHA1:   {hashlib.sha1(text.encode()).hexdigest()}")
print(f"SHA256: {hashlib.sha256(text.encode()).hexdigest()}")
```

### পাসওয়ার্ড হ্যাশ ফরম্যাট (Linux)

```
/etc/shadow ফরম্যাট:
$id$salt$hash

$1$  → MD5
$2a$ → Blowfish (bcrypt)
$5$  → SHA-256
$6$  → SHA-512 (সবচেয়ে সাধারণ)

উদাহরণ:
user:$6$salt123$hash_value_here:18000:0:99999:7:::
```

---

## ৫. SSL/TLS

### TLS Handshake

```
Client                              Server
  │                                    │
  │── Client Hello ──────────────────→│ (Supported ciphers)
  │                                    │
  │←───────────── Server Hello ────────│ (Chosen cipher)
  │←───────────── Certificate ─────────│ (Public key)
  │                                    │
  │── Key Exchange ──────────────────→│
  │── Change Cipher Spec ────────────→│
  │── Finished ──────────────────────→│
  │                                    │
  │←──────── Change Cipher Spec ───────│
  │←──────── Finished ─────────────────│
  │                                    │
  │←══════ Encrypted Data ══════════→│
```

### SSL/TLS আক্রমণ

- **SSL Stripping** — HTTPS → HTTP ডাউনগ্রেড
- **POODLE** — SSLv3 vulnerability
- **BEAST** — CBC mode attack
- **Heartbleed** — OpenSSL memory leak (CVE-2014-0160)

---

## ৬. ক্রিপ্টোগ্রাফিক আক্রমণ

| আক্রমণ            | বর্ণনা                               |
| ----------------- | ------------------------------------ |
| Brute Force       | সব সম্ভব key চেষ্টা করা              |
| Dictionary Attack | সাধারণ পাসওয়ার্ড লিস্ট দিয়ে চেষ্টা |
| Rainbow Table     | Pre-computed hash lookup             |
| Birthday Attack   | Hash collision খোঁজা                 |
| Padding Oracle    | CBC padding vulnerability            |
| Man-in-the-Middle | Key exchange এ মাঝখানে বসা           |

---

## ৭. প্র্যাকটিক্যাল টুলস

```bash
# OpenSSL
openssl enc -aes-256-cbc -in plain.txt -out encrypted.bin
openssl enc -aes-256-cbc -d -in encrypted.bin -out plain.txt

# SSL Certificate চেক
openssl s_client -connect google.com:443
openssl x509 -in cert.pem -text -noout

# হ্যাশ তৈরি
echo -n "password" | md5sum
echo -n "password" | sha256sum

# SSL/TLS স্ক্যান
nmap --script ssl-enum-ciphers -p 443 target.com
sslscan target.com
testssl.sh target.com
```

---

## ✅ চেকলিস্ট

- [ ] Symmetric vs Asymmetric encryption পার্থক্য বুঝি
- [ ] AES, RSA কিভাবে কাজ করে জানি
- [ ] Hashing কী ও কোন algorithm ব্যবহার করব জানি
- [ ] SSL/TLS handshake বুঝি
- [ ] ক্রিপ্টোগ্রাফিক আক্রমণ সম্পর্কে জানি
- [ ] OpenSSL ব্যবহার করতে পারি

---

[⬅️ আগের ক্লাস](class-6.md) | [➡️ পরবর্তী ক্লাস: ক্লাস ৮ — সিকিউরিটি কনসেপ্টস](class-8.md)
