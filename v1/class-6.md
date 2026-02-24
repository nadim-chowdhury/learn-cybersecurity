# ক্লাস ৬: ওয়েব টেকনোলজি ফান্ডামেন্টালস 🌐

## 📌 এই ক্লাসে যা শিখবেন

- HTTP/HTTPS প্রোটোকল গভীরভাবে
- HTML, CSS, JavaScript বেসিকস
- ওয়েব অ্যাপ্লিকেশন আর্কিটেকচার
- Cookies, Sessions, Tokens
- Same-Origin Policy ও CORS
- ওয়েব সিকিউরিটির ভিত্তি

---

## ১. HTTP প্রোটোকল গভীরভাবে

### HTTP Request Structure

```
GET /login HTTP/1.1                    ← Request Line
Host: example.com                      ← Headers
User-Agent: Mozilla/5.0
Accept: text/html
Cookie: session=abc123
Authorization: Bearer eyJhbGci...
                                       ← Empty Line
username=admin&password=pass123        ← Body (POST এ)
```

### HTTP Response Structure

```
HTTP/1.1 200 OK                        ← Status Line
Content-Type: text/html                ← Headers
Set-Cookie: session=xyz789
X-Frame-Options: DENY
Content-Security-Policy: default-src 'self'
                                       ← Empty Line
<html>...</html>                       ← Body
```

### HTTP Methods ও হ্যাকিং রিলেভেন্স

| Method  | ব্যবহার         | হ্যাকিং নোট               |
| ------- | --------------- | ------------------------- |
| GET     | ডেটা রিকোয়েস্ট | Parameter tampering, IDOR |
| POST    | ডেটা সাবমিট     | SQL Injection, XSS        |
| PUT     | আপডেট/আপলোড     | Arbitrary file upload     |
| DELETE  | ডিলিট           | Unauthorized deletion     |
| PATCH   | আংশিক আপডেট     | Mass assignment           |
| OPTIONS | মেথড চেক        | CORS misconfiguration     |
| TRACE   | ডিবাগ           | XST (Cross-Site Tracing)  |

### গুরুত্বপূর্ণ HTTP Headers

```
🔒 Security Headers:
├── Content-Security-Policy → XSS প্রতিরোধ
├── X-Frame-Options → Clickjacking প্রতিরোধ
├── X-Content-Type-Options → MIME sniffing প্রতিরোধ
├── Strict-Transport-Security → HTTPS enforce
├── X-XSS-Protection → Browser XSS filter
└── Referrer-Policy → Referrer info control

🔍 Interesting Headers:
├── Server → সার্ভার সফটওয়্যার (Apache/Nginx/IIS)
├── X-Powered-By → ব্যাকএন্ড টেকনোলজি (PHP, Express)
├── Set-Cookie → সেশন কুকি (flags চেক!)
└── Authorization → Auth token
```

---

## ২. Cookies, Sessions, Tokens

### Cookies

```
Set-Cookie: session=abc123; Path=/; HttpOnly; Secure; SameSite=Strict

গুরুত্বপূর্ণ Flags:
├── HttpOnly → JavaScript দিয়ে অ্যাক্সেস করা যাবে না (XSS protection)
├── Secure   → শুধু HTTPS এ পাঠানো হবে
├── SameSite → CSRF protection (Strict/Lax/None)
├── Path     → কোন পাথে কুকি পাঠানো হবে
└── Expires  → মেয়াদ

⚠️ যদি HttpOnly না থাকে → XSS দিয়ে কুকি চুরি সম্ভব!
⚠️ যদি Secure না থাকে → HTTP দিয়ে কুকি ক্যাপচার সম্ভব!
```

### JWT (JSON Web Token)

```
ফরম্যাট: header.payload.signature

উদাহরণ:
eyJhbGciOiJIUzI1NiJ9.eyJ1c2VyIjoiYWRtaW4ifQ.signature

Header: {"alg": "HS256"}
Payload: {"user": "admin", "role": "user"}
Signature: HMAC-SHA256(header + payload, secret)

⚠️ আক্রমণ:
├── alg: none → Signature ছাড়াই token তৈরি
├── Weak secret → Brute force
├── Key confusion → RS256 → HS256
└── Payload tampering → role: admin
```

---

## ৩. ওয়েব অ্যাপ আর্কিটেকচার

```
Client (Browser)
    │
    │ HTTP/HTTPS Request
    ▼
Web Server (Nginx/Apache)
    │
    │ Reverse Proxy
    ▼
Application Server (Node.js/PHP/Python)
    │
    │ SQL Query / API Call
    ▼
Database (MySQL/PostgreSQL/MongoDB)
    │
    │ Data
    ▼
Response → Client

অতিরিক্ত কম্পোনেন্ট:
├── CDN (Cloudflare) → কন্টেন্ট ডেলিভারি
├── WAF → ওয়েব অ্যাপ ফায়ারওয়াল
├── Load Balancer → ট্রাফিক ডিস্ট্রিবিউশন
├── Cache (Redis) → পারফরম্যান্স
└── API Gateway → API ম্যানেজমেন্ট
```

---

## ৪. Same-Origin Policy ও CORS

### Same-Origin Policy (SOP)

```
Same Origin = Same Protocol + Same Domain + Same Port

http://example.com:80/page1 ↔ http://example.com:80/page2  → ✅ Same Origin
http://example.com ↔ https://example.com                    → ❌ Different Protocol
http://example.com ↔ http://api.example.com                 → ❌ Different Subdomain
http://example.com ↔ http://example.com:8080                → ❌ Different Port
```

### CORS (Cross-Origin Resource Sharing)

```
CORS Headers:
Access-Control-Allow-Origin: https://trusted.com
Access-Control-Allow-Methods: GET, POST
Access-Control-Allow-Credentials: true

⚠️ Misconfiguration:
Access-Control-Allow-Origin: *           → যেকোনো সাইট!
Access-Control-Allow-Credentials: true   → কুকি সহ!
→ এটি CORS exploitation এর সুযোগ!
```

---

## ৫. প্র্যাকটিক্যাল — Browser DevTools

### DevTools ব্যবহার (F12)

```
Network Tab:
├── সব HTTP রিকোয়েস্ট/রেসপন্স দেখুন
├── Headers, Cookies, Body চেক করুন
└── Request replay/modify করুন

Console Tab:
├── JavaScript চালান
├── document.cookie → কুকি দেখুন
└── DOM manipulation

Application Tab:
├── Cookies দেখুন ও এডিট করুন
├── Local Storage / Session Storage
└── JWT decode করুন

Sources Tab:
├── JavaScript সোর্স কোড দেখুন
├── API keys, secrets খুঁজুন
└── Breakpoints সেট করুন
```

### cURL দিয়ে HTTP রিকোয়েস্ট

```bash
# GET রিকোয়েস্ট
curl -v http://example.com

# POST রিকোয়েস্ট
curl -X POST http://example.com/login \
  -d "username=admin&password=pass" \
  -H "Content-Type: application/x-www-form-urlencoded"

# কুকি সহ
curl -b "session=abc123" http://example.com/dashboard

# হেডার দেখুন
curl -I http://example.com

# Redirect follow
curl -L http://example.com
```

---

## ৬. ল্যাব অনুশীলন

### ল্যাব ১: HTTP Headers বিশ্লেষণ

```bash
# বিভিন্ন ওয়েবসাইটের সিকিউরিটি হেডার চেক করুন
curl -I https://google.com
curl -I https://facebook.com
curl -I https://github.com

# কোন সিকিউরিটি হেডার আছে? কোনটা নেই?
```

### ল্যাব ২: JWT ডিকোড

```
# https://jwt.io এ গিয়ে JWT ডিকোড করুন
# Browser console এ:
atob("eyJ1c2VyIjoiYWRtaW4ifQ")
# Output: {"user":"admin"}
```

---

## ✅ চেকলিস্ট

- [ ] HTTP Request/Response স্ট্রাকচার বুঝি
- [ ] HTTP Methods ও Status Codes জানি
- [ ] Cookies, Sessions, JWT বুঝি
- [ ] Same-Origin Policy ও CORS বুঝি
- [ ] DevTools ব্যবহার করতে পারি
- [ ] cURL দিয়ে রিকোয়েস্ট পাঠাতে পারি

---

[⬅️ আগের ক্লাস](class-5.md) | [➡️ পরবর্তী ক্লাস: ক্লাস ৭ — ক্রিপ্টোগ্রাফি](class-7.md)
