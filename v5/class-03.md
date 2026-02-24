# ক্লাস ০৩: Burp Suite Pro Mastery — Proxy, Scanner, Extensions 🕷️

> **লেভেল:** Intermediate | **সময়:** ৪ ঘণ্টা | **পূর্বশর্ত:** HTTP/HTTPS basics, ক্লাস ০২

---

## 🎯 এই ক্লাসে যা শিখব

- Burp Suite Community vs Pro পার্থক্য
- Proxy intercept ও browser setup
- Repeater — manual request manipulation
- Intruder — brute force ও fuzzing
- Scanner — automated vulnerability detection
- Decoder, Comparer, Sequencer
- BApp Store — essential extensions
- Burp Collaborator (SSRF/OOB detection)
- Macro ও session handling rules
- Practical web hacking workflow

---

## 🔧 Initial Setup

### Browser Configuration

```bash
# Method 1: Built-in Chromium (Pro recommended)
# Burp → Proxy → Open Browser

# Method 2: Firefox + FoxyProxy (manual)
# 1. Firefox এ FoxyProxy extension install করুন
# 2. FoxyProxy → Add Proxy:
#    Host: 127.0.0.1 | Port: 8080
# 3. Burp CA certificate install:

# Burp CA Certificate Install (HTTPS intercept এর জন্য)
# Burp চালু → http://burp → CA Certificate → Download
# Firefox → Settings → Privacy & Security → Certificates
# → View Certificates → Authorities → Import → burp_cert.der
# → Check both checkboxes → OK

# Method 3: CLI tools Burp-এর মধ্য দিয়ে route করুন
export HTTP_PROXY=http://127.0.0.1:8080
export HTTPS_PROXY=http://127.0.0.1:8080
# এখন curl, python requests সব Burp দিয়ে যাবে

curl -k https://target.com  # -k = SSL verify skip
```

### Project ও Settings Setup

```
Burp Suite Pro → New Project → Disk (save করুন, memory হারিয়ে যায়)
Project options → Sessions → Cookie Jar → Use Burp's cookie jar

Proxy → Options:
  ✅ Intercept requests based on rules
  ✅ And URL matches: target.com (scope lock)

Target → Scope → Include:
  Host/IP range: target.com
  ✅ Use advanced scope control
```

---

## 🔁 Proxy — Intercept Master Class

```http
# Request intercept করুন → Forward/Drop/Modify

# Intercepted request example:
POST /login HTTP/1.1
Host: target.com
Content-Type: application/x-www-form-urlencoded
Cookie: session=abc123

username=admin&password=password123

# Burp Proxy → Intercept on করুন
# Request modify করুন:
username=admin'--&password=anything  ← SQL injection test

# Keyboard shortcuts:
# Ctrl+F → Forward
# Ctrl+A → Action menu
# Ctrl+R → Send to Repeater
# Ctrl+I → Send to Intruder
```

### Match and Replace (Automatic Modification)

```
Proxy → Options → Match and Replace → Add

Type: Request Header
Match: User-Agent: .*
Replace: User-Agent: Googlebot/2.1 (+http://www.google.com/bot.html)

# Use case: সব request-এ automatically header change করে
# SQL bypass: replace X-Forwarded-For: 127.0.0.1
# Add: X-Custom-IP-Authorization: 127.0.0.1
```

---

## 🔄 Repeater — Manual Testing

```
HTTP History → Request select → Ctrl+R → Repeater

# Repeater সেরা ব্যবহার:
# 1. SQL Injection manual testing
# 2. Parameter tampering
# 3. Cookie manipulation
# 4. Header injection
# 5. Response comparison

# Keyboard shortcuts:
# Ctrl+Space → Send request
# Ctrl+Z → Undo
# Ctrl+Shift+← → Previous request
# Ctrl+Shift+→ → Next request

# Pro tip: Request Groups তৈরি করুন
# Multiple related requests একসাথে রাখুন
```

### Inspector Panel (Pro)

```
Right panel → Inspector:
  - Request attributes (URL, method, version)
  - Query parameters (editable)
  - Body parameters (editable)
  - Request headers (editable)
  - Cookies (editable)

# Inspector দিয়ে parameter সহজে edit করুন
# কোনো encoding আপনাই করে দেবে!
```

---

## 🎯 Intruder — Fuzzing ও Brute Force

```
Request → Ctrl+I → Intruder

# Attack types:
# Sniper:   একটি payload set, একটি position
#           Best for: parameter fuzzing, SQLi, XSS
# Battering Ram: একটি payload, সব position-এ same value
#           Best for: username=§§, password=§§ same value
# Pitchfork: multiple payload sets, parallel
#           Best for: username list + password list (pair)
# Cluster Bomb: multiple sets, cartesian product
#           Best for: login brute force (all combinations)

# ══════════════════════════════════════
# EXAMPLE 1: Directory brute force
# ══════════════════════════════════════
GET /§FUZZ§ HTTP/1.1
Host: target.com

# Payload: Simple list
# Load: /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt

# Options:
# Grep - Match: 200, 301, 302 (show interesting responses)
# Grep - Extract: title tag content

# ══════════════════════════════════════
# EXAMPLE 2: Login brute force (Cluster Bomb)
# ══════════════════════════════════════
POST /login HTTP/1.1
...
username=§admin§&password=§password§

# Payload 1 (usernames): admin, root, administrator, user
# Payload 2 (passwords): password, 123456, admin, qwerty

# ══════════════════════════════════════
# EXAMPLE 3: SQL injection fuzzing (Sniper)
# ══════════════════════════════════════
GET /products?id=§1§ HTTP/1.1

# Payload: /usr/share/seclists/Fuzzing/SQLi/

# Pro tip: Community free এ rate limit আছে!
# Pro তে unlimited threading
# Alternative: ffuf দিয়ে Burp Proxy চালু রেখে
```

---

## 🔍 Scanner (Pro Only)

```
# Active Scan: নিজে request পাঠিয়ে test করে
Target → Right click → Scan / Active-scan this host

# Passive Scan: Traffic analyze করে (সবসময় চলে)
Dashboard → Issues panel দেখুন

# Custom scan configuration:
Scan → New Scan → Scan configuration:
  Audit optimization: Minimize false positives
  ✅ SQL injection
  ✅ XSS
  ✅ Path traversal
  ✅ OS command injection
  □ Header injection (too many FP)

# Scan results interpretation:
# Certainty: Certain / Firm / Tentative
# Severity: High / Medium / Low / Info

# Issue Evidence দেখুন:
Issue → Advisory → Evidence → Request/Response
```

---

## 🔩 Essential BApp Extensions

```
Extender → BApp Store → Install করুন:

# === MUST HAVE ===
✅ Autorize           → IDOR/authorization bypass auto-detect
✅ Active Scan++      → More vulnerabilities scan
✅ Logger++           → Better request logging
✅ Param Miner        → Hidden parameter discovery
✅ JS Beautifier      → JavaScript deobfuscation
✅ Retire.js          → Vulnerable JS library detect
✅ Hackvertor         → Multi-format encoding/decoding
✅ Turbo Intruder     → Super-fast intruder (Python)
✅ Upload Scanner     → File upload testing
✅ JWT Editor         → JWT manipulation
✅ HTTP Request Smuggler → Smuggling detection
✅ Burp Bounty        → Templates-based testing
✅ Software Version Reporter → Version detection

# Install via BApp Store OR:
# Extender → Extensions → Add → Select JAR file
```

### Turbo Intruder (Advanced)

```python
# Turbo Intruder: 5000+ req/sec!
# Extension install করার পর:
# Request → Extensions → Turbo Intruder

# Default script (customize করুন):
def queueRequests(target, wordlists):
    engine = RequestEngine(endpoint=target.endpoint,
                           concurrentConnections=30,
                           requestsPerConnection=100,
                           resumeSSL=False,
                           timeout=10,
                           pipeline=True,
                           maxRetriesPerRequest=2,
                           engine=Engine.THREADED)

    for word in open('/usr/share/seclists/Discovery/Web-Content/raft-medium-words.txt'):
        engine.queue(target.req, word.rstrip(), learn=1)

    engine.openGate('1')
    engine.complete(timeout=60)

def handleResponse(req, interesting):
    if req.status != 404 and req.status != 429:
        table.add(req)
```

---

## 🌐 Burp Collaborator (OOB Detection)

```
# Out-of-band vulnerability detection:
# SSRF, Blind SQLi, XXE, Blind XSS, DNS rebinding

# Collaborator এর কাজ:
# আপনার payload → victim server → Burp Collaborator domain → আপনি দেখেন

# Setup:
# Burp → Project Options → Misc → Burp Collaborator server
# Use the default collaborator server (public.requestbin.net এর alternative)

# Payload generate করুন:
# Active Scan → any request → right click → "Insert Collaborator Payload"
# অথবা manually: ${collaborator_payload}

# Example SSRF test:
# URL parameter: url=https://YOUR_COLLAB_ID.burpcollaborator.net
# XXE: <!ENTITY xxe SYSTEM "http://YOUR_COLLAB_ID.burpcollaborator.net/xxe">

# Check hits:
# Burp → Dashboard → Collaborator → Poll now
# DNS, HTTP, SMTP interactions দেখতে পাবেন
```

---

## 🔐 Session Handling Rules (Macro)

```
# সমস্যা: Anti-CSRF token প্রতি request-এ বদলায়
# Solution: Macro দিয়ে auto-fetch করুন

# Project Options → Sessions → Session Handling Rules → Add

Rule 1: Run a macro
  Define macro:
    1. GET /form (token page)
    2. Extract: csrftoken = regex: name="csrf" value="(.+?)"

  Update parameter: csrf = extracted_value

# Example: Login session maintain করুন
# Tools scope: Intruder (সব request-এ auto-login থাকবে)
```

---

## 🎩 Pro Tips & Tricks

```
# Tip 1: Request history filter করুন
HTTP History → Filter:
  ✅ Show only in-scope items
  ✅ Show only parameterized requests
  Status code: 200
  MIME type: HTML, Script

# Tip 2: Search সব history-তে
Ctrl+F (কোনো panel-এ) → Search

# Tip 3: Compare দুটি response
Response 1 → Send to Comparer
Response 2 → Send to Comparer
Comparer → Words (highlight difference)

# Tip 4: Decode করুন instantly
Decoder:
  Input paste → Decode as: URL / Base64 / HTML / Hex
  Smart decode: auto detect করে

# Tip 5: Sequencer — session token entropy
Response → Cookie → Send to Sequencer → Live capture → Start live capture
# Token কতটা random তা measure করে (weak token = predictable)

# Tip 6: Target site map
Target → Site map → Filter:
  ✅ Only show requested items
  Right click → Spider this host (Community: manual crawl)

# Tip 7: Proxy log সব request স্বয়ংক্রিয়ভাবে
Proxy → Options → [bottom] → Logging:
  All requests → File path দিন
```

---

## 🧪 Practical Workflow (Web App Hacking)

```
Phase 1: Reconnaissance (Proxy)
  1. Browser দিয়ে পুরো site browse করুন
  2. HTTP History → সব endpoint note করুন
  3. Interesting parameters চিহ্নিত করুন

Phase 2: Mapping (Target)
  Target → Site map → দেখুন সব URL
  Right click → Add to scope

Phase 3: Automated Testing (Scanner/Active Scan++)
  Target → Right click → Actively scan this host
  Dashboard → Issues watch করুন

Phase 4: Manual Testing (Repeater)
  প্রতিটি parameter modify করুন:
  - SQLi: ' " ; --
  - XSS: <script>alert(1)</script>
  - Path traversal: ../../../etc/passwd

Phase 5: Brute Force (Intruder/Turbo Intruder)
  Login forms, directory discovery

Phase 6: Report
  Dashboard → Issues → Export HTML
```

---

## ✅ চেকলিস্ট

- [ ] Firefox/Chrome + Burp proxy setup করেছি
- [ ] CA certificate install করেছি (HTTPS intercept করতে পারি)
- [ ] Repeater দিয়ে manual request modify করেছি
- [ ] Intruder দিয়ে directory brute force করেছি
- [ ] Autorize, Param Miner, JWT Editor install করেছি
- [ ] Turbo Intruder script চালিয়েছি
- [ ] Collaborator দিয়ে OOB payload তৈরি করেছি
- [ ] PortSwigger Web Security Academy lab complete করেছি (অন্তত ৩টি)
