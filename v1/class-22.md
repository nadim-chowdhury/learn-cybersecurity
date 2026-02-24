# ক্লাস ২২: API সিকিউরিটি টেস্টিং 🔌

## 📌 এই ক্লাসে যা শিখবেন

- REST API ও GraphQL বেসিকস
- API দুর্বলতা (OWASP API Top 10)
- API টেস্টিং মেথডলজি
- Postman ও Burp Suite দিয়ে API টেস্টিং

---

## ১. API সিকিউরিটি কেন গুরুত্বপূর্ণ?

আধুনিক অ্যাপ্লিকেশনের ৮০%+ ব্যাকএন্ড কমিউনিকেশন API দিয়ে হয়। মোবাইল অ্যাপ, SPA, মাইক্রোসার্ভিস সব API নির্ভর।

---

## ২. OWASP API Security Top 10 (2023)

| #   | দুর্বলতা                                            | বর্ণনা                               |
| --- | --------------------------------------------------- | ------------------------------------ |
| 1   | **Broken Object Level Auth**                        | অন্যের ডেটা অ্যাক্সেস (IDOR)         |
| 2   | **Broken Authentication**                           | দুর্বল auth mechanism                |
| 3   | **Broken Object Property Level Auth**               | sensitive field expose               |
| 4   | **Unrestricted Resource Consumption**               | Rate limit নেই                       |
| 5   | **Broken Function Level Auth**                      | Admin function সাধারণ user অ্যাক্সেস |
| 6   | **Unrestricted Access to Sensitive Business Flows** | Business logic abuse                 |
| 7   | **Server Side Request Forgery**                     | SSRF via API                         |
| 8   | **Security Misconfiguration**                       | CORS, headers ভুল                    |
| 9   | **Improper Inventory Management**                   | পুরনো/undocumented endpoints         |
| 10  | **Unsafe Consumption of APIs**                      | Third-party API trust                |

---

## ৩. API টেস্টিং টেকনিক

### IDOR (Insecure Direct Object Reference)

```
GET /api/users/123 → নিজের প্রোফাইল
GET /api/users/124 → অন্যের প্রোফাইল! (IDOR)
GET /api/users/1   → অ্যাডমিন প্রোফাইল!

Parameter tampering:
├── Sequential IDs → 1, 2, 3, 4...
├── UUID → অনুমান করা কঠিন, কিন্তু leaked হতে পারে
└── Encoded IDs → Base64 decode করুন
```

### Mass Assignment

```
# Normal request:
POST /api/users
{"name": "Hacker", "email": "h@ck.com"}

# Attack — extra field যোগ:
POST /api/users
{"name": "Hacker", "email": "h@ck.com", "role": "admin", "isVerified": true}
```

### Rate Limiting Bypass

```
Headers manipulation:
├── X-Forwarded-For: 127.0.0.1
├── X-Real-IP: different_ip
├── X-Originating-IP: different_ip
└── IP rotation (proxy)
```

### API Endpoint Discovery

```bash
# Common API paths
/api/v1/
/api/v2/
/api/docs
/api/swagger
/api/swagger.json
/api/openapi.json
/graphql
/graphiql

# Wordlist brute force
gobuster dir -u http://target.com/api -w /usr/share/seclists/Discovery/Web-Content/api/api-endpoints.txt

# JavaScript files থেকে endpoint খোঁজা
# Browser DevTools → Sources → .js files এ API endpoint সার্চ
```

---

## ৪. GraphQL হ্যাকিং

```
# Introspection Query — সম্পূর্ণ schema জানুন
{__schema{types{name,fields{name,type{name}}}}}

# Data extraction
{users{id,username,email,password}}

# Mutation (data modify)
mutation{updateUser(id:1,role:"admin"){id,role}}

# Batch Query (DoS)
[{query:"{user(id:1){name}}"},{query:"{user(id:2){name}}"},...]
```

---

## ৫. প্র্যাকটিক্যাল টুলস

```bash
# Postman — API Testing GUI
# Insomnia — Alternative to Postman

# Burp Suite — Proxy দিয়ে API request intercept

# ffuf — API fuzzing
ffuf -u http://target.com/api/FUZZ -w wordlist.txt

# Arjun — Hidden parameter discovery
arjun -u http://target.com/api/endpoint

# GraphQL tools
# InQL (Burp extension)
# GraphQL Voyager — Schema visualization
```

---

## ৬. ল্যাব

```
১. OWASP crAPI (Completely Ridiculous API) — API hacking practice
   docker-compose -f docker-compose.yml up -d
২. DVGA (Damn Vulnerable GraphQL Application)
³. PortSwigger → API testing labs
```

---

## ✅ চেকলিস্ট

- [ ] REST API ও GraphQL বুঝি
- [ ] OWASP API Top 10 জানি
- [ ] IDOR টেস্ট করতে পারি
- [ ] API endpoint discovery পারি
- [ ] GraphQL introspection বুঝি

---

**🎉 ফেজ ৩ সম্পন্ন! এখন সিস্টেম হ্যাকিং শিখবেন!**

---

[⬅️ আগের ক্লাস](class-21.md) | [➡️ পরবর্তী ক্লাস: ক্লাস ২৩ — সিস্টেম হ্যাকিং মেথডলজি](class-23.md)
