# ক্লাস ৪০: Red Team Infrastructure 🏗️

## 📌 এই ক্লাসে যা শিখবেন

- Red Team Infrastructure Design
- C2 Redirectors
- Operational Security (OPSEC)
- Infrastructure Automation

---

## ১. Infrastructure Architecture

```
                    ┌─────────────┐
                    │  Attacker   │
                    │  Workstation│
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │  C2 Server  │
                    │  (hidden)   │
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
        ┌─────▼─────┐ ┌───▼───┐ ┌─────▼─────┐
        │ HTTPS     │ │ DNS   │ │ Phishing  │
        │ Redirector│ │ Redir │ │ Server    │
        └─────┬─────┘ └───┬───┘ └─────┬─────┘
              │            │            │
        ─────────────── Internet ────────────────
              │            │            │
        ┌─────▼────────────▼────────────▼─────┐
        │         Target Network               │
        └──────────────────────────────────────┘
```

---

## ২. Redirectors

```bash
# Apache mod_rewrite Redirector
# শুধু সঠিক C2 ট্রাফিক ফরওয়ার্ড, বাকি সব ব্লক

# /etc/apache2/sites-available/redirect.conf
<VirtualHost *:443>
    SSLEngine On
    SSLCertificateFile /etc/letsencrypt/live/domain/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/domain/privkey.pem

    RewriteEngine On
    # C2 traffic forward
    RewriteCond %{HTTP_USER_AGENT} "Mozilla/5.0.*" [NC]
    RewriteRule ^(.*)$ https://c2-server.com$1 [P]

    # বাকি সব legitimate site এ redirect
    RewriteRule ^(.*)$ https://legitimate-site.com$1 [L,R=302]
</VirtualHost>

# Nginx Reverse Proxy
location / {
    if ($http_user_agent ~* "specific_c2_ua") {
        proxy_pass https://c2-server:443;
    }
    return 302 https://legitimate-site.com;
}
```

---

## ৩. OPSEC (Operational Security)

```
OPSEC Rules:
├── VPN/Tor always → নিজের IP কখনো expose করবেন না
├── Separate infrastructure → প্রতিটি engagement এ নতুন
├── Aged domains → নতুন ডোমেইন সন্দেহজনক
├── Clean metadata → ফাইল metadata সরান
├── Unique indicators → প্রতিটি target এ ভিন্ন IOC
├── Minimal logging → প্রয়োজনের বেশি log রাখবেন না
├── Secure comms → encrypted communication
├── Time awareness → target timezone এ কাজ করুন
└── No personal accounts → কাজের জন্য আলাদা accounts
```

---

## ৪. Infrastructure Automation

```bash
# Terraform দিয়ে quickly deploy/destroy
# AWS, DigitalOcean, Azure তে VPS

# Red Team Infra Tools:
├── Red Team Infrastructure Wiki (GitHub)
├── Ansible playbooks → automated setup
├── Terraform modules → cloud resources
└── Docker containers → quick deployment

# প্রতিটি Engagement এ:
# ১. নতুন infrastructure deploy
# ২. ডোমেইন setup ও categorization
# ৩. C2 ও redirectors configure
# ৪. Testing
# ৫. Engagement শেষে সব destroy
```

---

## ✅ চেকলিস্ট

- [ ] Red Team infrastructure design বুঝি
- [ ] Redirector কনফিগার করতে পারি
- [ ] OPSEC নিয়ম জানি
- [ ] Infrastructure automation কনসেপ্ট বুঝি

---

**🎉 ফেজ ৬ সম্পন্ন! এখন Cloud ও Modern Security!**

---

[⬅️ আগের ক্লাস](class-39.md) | [➡️ পরবর্তী ক্লাস: ক্লাস ৪১ — ক্লাউড সিকিউরিটি](class-41.md)
