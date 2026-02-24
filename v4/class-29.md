# ক্লাস ২৯: Interview Mastery — Google/Microsoft Security Engineer Questions 🎯

> **লেভেল:** Master | **পূর্বশর্ত:** v1-v4 সম্পন্ন

---

## 🎯 এই ক্লাসে যা শিখব

- Top Tech company security hiring process
- Technical interview question types
- Live coding ও system design
- Behavioral interview (STAR method)
- Salary negotiation
- Resume ও portfolio building
- Take-home challenge tips
- Career roadmap

---

## 🏢 Company Hiring Processes

```
Google Security Engineer:
  1. Resume + GitHub/CVE screen
  2. Phone screen: 45min technical
  3. Onsite: 4×45min rounds
     - Coding (LeetCode medium/hard)
     - System Design (secure architecture)
     - Security topics (2 rounds)
     - Googleyness (behavioral)
  4. Team match + HC review

Microsoft Security:
  1. Resume screen
  2. Technical phone screen (1hr)
  3. Virtual onsite: 4-5 rounds
     - Threat modeling
     - Coding
     - Security analysis
     - Cross-group collaboration

CrowdStrike / Palo Alto (Security Specialist):
  1. Resume + portfolio/CVE
  2. Technical screen: exploits, malware analysis
  3. Panel: Red/Blue team deep-dive
  4. Practical lab challenge

Bug Bounty → Full-time path:
  Hall of Fame → LinkedIn → recruiter DM → fast track
```

---

## 💻 Technical Questions & Answers

### Networking & Protocols

```
Q: TLS handshake কীভাবে কাজ করে? Man-in-the-middle কীভাবে prevent করে?

A: TLS 1.3 Handshake:
   1. Client → Server: ClientHello (supported cipher suites, random)
   2. Server → Client: ServerHello (chosen cipher), Certificate, ServerKeyShare
   3. Client: Certificate verify করে (CA chain check)
   4. Client → Server: ClientKeyShare, Finished (encrypted)
   5. Both: Session keys derive করে (ECDHE)
   6. Encrypted application data শুরু

   MITM Prevention:
   - Certificate pinning: expected cert hash hardcode করা
   - Certificate Transparency logs: unauthorized certs detect করা
   - HSTS: browser always HTTPS force করে
   - HPKP (deprecated): public key pinning

---

Q: DNS যদি poisoned হয়, কীভাবে detect ও prevent করবেন?

A: Detection:
   - DNSSEC: cryptographic signatures validate করুন
   - DNS responses monitor করুন: unexpected TTL changes
   - Multiple DNS resolvers compare করুন

   Prevention:
   - DNSSEC enable করুন (zone signing)
   - DoH/DoT (DNS over HTTPS/TLS): encrypted DNS
   - Source port randomization: prediction কঠিন করুন
   - DNS CAA records: unauthorized certificate issuance block
```

### Cryptography

```
Q: RSA এবং ECC-র পার্থক্য কী? কোনটি কখন ব্যবহার করবেন?

A: RSA:
   - Math basis: Integer factorization
   - Key size: 2048-4096 bits for security
   - Slower, larger keys
   - Widely supported
   - Use: Legacy systems, TLS certificates, code signing

   ECC (Elliptic Curve):
   - Math basis: Elliptic curve discrete log
   - Key size: 256 bits ≈ RSA 3072 bits (much smaller!)
   - Faster, smaller signatures
   - Less computational overhead (IoT, mobile)
   - Use: TLS 1.3 (ECDHE), modern systems, constrained devices

---

Q: Symmetric vs Asymmetric encryption — কখন কোনটি?

A: Symmetric (AES-256):
   - Same key encrypt+decrypt
   - Fast: large data encryption
   - Problem: key distribution
   - Use: data at rest, bulk transfer (after key exchange)

   Asymmetric (RSA, ECC):
   - Public key encrypt, private key decrypt
   - Slow: small data
   - Solves key distribution
   - Use: key exchange, signatures, certificates

   In practice: Hybrid!
   Asymmetric → exchange symmetric key → symmetric encrypts data
   (How TLS works: ECDHE key exchange → AES-GCM data encryption)
```

### Web Security

```
Q: CSRF attack explain করুন এবং কীভাবে prevent করবেন?

A: CSRF (Cross-Site Request Forgery):
   - Victim logged-in থাকলে attacker তার browser দিয়ে unintended action করায়
   - Example: evil.com পেজে hidden form → bank transfer execute

   Attack:
   <form action="https://bank.com/transfer" method="POST">
     <input type="hidden" name="amount" value="10000">
     <input type="hidden" name="to" value="attacker">
   </form>
   <script>document.forms[0].submit();</script>

   Prevention:
   1. CSRF Token: random token in form, server validate করে
   2. SameSite Cookie: Strict/Lax → cross-site requests-এ cookie sent হয় না
   3. Double Submit Cookie: cookie + request param match check
   4. Origin/Referer header validation
   5. Custom request header (X-Requested-With): CORS preflight triggers

---

Q: XSS এর ৩ ধরন explain করুন। CSP কীভাবে protect করে?

A: Types:
   1. Reflected XSS: payload URL-এ, server reflect করে response-এ
   2. Stored XSS: payload database-এ saved → সব users-এ execute
   3. DOM XSS: client-side JS unsafe DOM manipulation

   CSP (Content Security Policy):
   Content-Security-Policy:
     default-src 'self';
     script-src 'self' 'nonce-abc123';
     object-src 'none';

   - Inline scripts block করে (nonce ছাড়া)
   - External domain scripts block করে
   - eval() block করে
   → XSS payload execute হতে পারে না (script injection কাজ করে না)
```

---

## 🏗️ System Design: Secure Architecture

```
Q: একটি secure, scalable authentication system design করুন।
   (যা 10M users handle করতে পারে)

A: Components:

┌─────────────────────────────────────────────────────────┐
│                  Authentication System                   │
│                                                         │
│  Client → CDN/WAF → Load Balancer → Auth Service        │
│                              ↓             ↓            │
│                      Rate Limiter    Token Service       │
│                              ↓             ↓            │
│                      User DB (PG)   Redis (sessions)    │
│                                          ↓              │
│                              Audit Log (immutable)       │
└─────────────────────────────────────────────────────────┘

Key Security Decisions:
1. Password storage: Argon2id (winner of PHC)
   - NOT MD5/SHA1/bcrypt (bcrypt is OK but Argon2 better)
   - Parameters: time=3, mem=64MB, threads=4

2. JWT vs Session tokens:
   - Sessions: stateful, easier revoke, Redis store
   - JWT: stateless, harder to revoke, check JWK endpoint
   - Recommendation: opaque session tokens + refresh tokens

3. MFA: TOTP (RFC 6238) > SMS (SIM swap risk)

4. Rate limiting: 5 attempts / 15 min / IP
   - Distributed: Redis sliding window
   - Account lockout: 10 failures → 30 min lock

5. Audit logging: append-only, tamper-evident
   - WORM storage (S3 Object Lock)
   - Alert on: brute force, impossible travel, unusual hours

Scale:
- Auth service: stateless → horizontal scale easily
- DB: read replicas for user lookups
- Redis cluster for sessions (< 1ms latency)
- CDN caches static resources, WAF blocks bad IPs
```

---

## 🔐 Security-Specific Technical Questions

```python
# Live coding: "Write a function to safely compare passwords"

import hmac
import hashlib

# ❌ Wrong: timing attack vulnerable
def WRONG_compare(stored_hash: str, attempt: str) -> bool:
    return stored_hash == hash(attempt)  # Short-circuit comparison!

# ✅ Correct: constant-time comparison
def safe_compare(stored_hash: bytes, attempt: str) -> bool:
    """Timing-safe password hash comparison"""
    attempt_hash = hashlib.sha256(attempt.encode()).digest()
    # hmac.compare_digest: constant time regardless of where diff is
    return hmac.compare_digest(stored_hash, attempt_hash)

# Explanation:
# Regular == stops comparing at first difference (timing leak!)
# hmac.compare_digest always takes same time → no timing oracle

---

# "Write a function to generate a CSRF token"
import secrets
import hashlib

def generate_csrf_token(session_id: str, secret: str) -> str:
    """HMAC-based CSRF token tied to session"""
    nonce = secrets.token_hex(16)
    mac = hmac.new(
        secret.encode(),
        f"{session_id}:{nonce}".encode(),
        hashlib.sha256
    ).hexdigest()
    return f"{nonce}:{mac}"

def verify_csrf_token(token: str, session_id: str, secret: str) -> bool:
    """Verify CSRF token in constant time"""
    try:
        nonce, provided_mac = token.split(":", 1)
        expected_mac = hmac.new(
            secret.encode(),
            f"{session_id}:{nonce}".encode(),
            hashlib.sha256
        ).hexdigest()
        return hmac.compare_digest(provided_mac, expected_mac)
    except ValueError:
        return False
```

---

## 🎭 Behavioral Questions (STAR Method)

```
STAR = Situation → Task → Action → Result

Q: একটি critical security incident handle করার অভিজ্ঞতা বলুন।

S: "আমাদের production database-এ unusual queries detect করা হয়েছিল।
   রাত ২টায় alert আসে — সন্দেহজনক bulk data export।"

T: "Incident commander হিসেবে আমাকে: breach scope determine করতে,
   attack vector isolate করতে, এবং data exfil stop করতে হবে।"

A: "আমি তিনটি parallel track শুরু করি:
   1. Affected server isolate করলাম (network ACL)
   2. Database query logs analyze করলাম → service account compromised
   3. All sessions revoke করলাম, credentials rotate করলাম
   4. CloudTrail logs সংরক্ষণ করলাম (evidence preservation)
   5. Legal ও management-কে notify করলাম"

R: "Breach 47 minutes-এ contain হলো। 12,000 records exposed হয়েছিল
   কিন্তু attacker exfil complete করার আগেই stop হয়েছে।
   Post-incident: secrets manager implement করলাম,
   DB activity monitoring deploy করলাম।"

---
Common behavioral questions:
- Disagree with security decision করেছিলেন?
- Complex technical concept non-technical stakeholders-কে explain করা
- Deadline pressure-এ security vs speed trade-off
- Team member mistake → কীভাবে handle করলেন?
- Most challenging vulnerability আপনি found করেছিলেন
```

---

## 💰 Salary Negotiation

```
Entry Level (0-2 years):
- Google L3: $150K-$200K TC (base + bonus + RSU)
- Microsoft SDE1: $130K-$180K TC
- CrowdStrike: $120K-$160K TC

Mid Level (3-6 years):
- Google L4: $200K-$280K TC
- Microsoft L62: $180K-$250K TC
- Startup: $140K-$200K + equity

Senior (6+ years):
- Google L5: $280K-$400K TC
- Microsoft Principal: $250K-$400K TC
- CVE/research credibility: +20-30% premium

Negotiation Tips:
1. Never give first number: "What's your comp range?"
2. Use competing offers (real or expected)
3. Consider TC (Total Compensation), not just base
4. RSUs vest over 4 years → negotiate cliff/schedule
5. Sign-on bonus: negotiable if RSU gap exists
6. "I'm very excited about this role.
    Based on my [CVE/research/experience],
    I'm targeting X range. Is that aligned?"
```

---

## 📁 Portfolio Building

```bash
# GitHub portfolio checklist
□ Security tools (original, not forked)
□ CTF writeups (HackTheBox, OSCP, HTB Pro Labs)
□ CVE contributions (even n-day analysis)
□ Blog posts on security research
□ Original Sigma/Snort rules
□ Bug bounty Hall of Fame mentions

# Certifications (value order)
1. OSCP / OSED / OSWE / OSEP (OffSec) ← Most respected
2. CRTO (Certified Red Team Operator)
3. CRTE (Red Team Expert, AD focus)
4. GREM / GXPN / GPEN (GIAC)
5. CEH / Security+ (entry, less valued by top firms)

# Online presence
- Blog: Medium, personal site, or Substack
- Twitter/X: Follow security researchers, share findings
- GitHub: Active contributions
- LinkedIn: List CVEs, tools, certs prominently
```

---

## ✅ চেকলিস্ট

- [ ] Google/Microsoft hiring process বুঝেছি
- [ ] TLS handshake, DNS, crypto প্রশ্নের উত্তর দিতে পারি
- [ ] Authentication system design করতে পারি
- [ ] Live coding: timing-safe comparison লিখতে পারি
- [ ] STAR method দিয়ে behavioral answers prepare করেছি
- [ ] Salary range research করেছি (levels.fyi)
- [ ] GitHub portfolio তৈরি করেছি
- [ ] অন্তত ১টি certification-এর path clear করেছি
