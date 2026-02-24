# ক্লাস ২০: Hacker OPSEC — Tor, I2P, VPN Chaining, Burner Infrastructure, Attribution Resistance 🕵️

> **লেভেল:** Advanced | **সময়:** ৭ ঘণ্টা | **পূর্বশর্ত:** Linux networking, basic security concepts

---

## 🎯 এই ক্লাসে যা শিখব

- OPSEC (Operational Security) কী এবং কেন গুরুত্বপূর্ণ
- Tor network কীভাবে কাজ করে ও সঠিক ব্যবহার
- I2P (Invisible Internet Project)
- VPN chaining — multi-hop anonymity
- Burner accounts ও infrastructure
- Digital fingerprinting ও browser privacy
- Cryptocurrency for anonymous payment
- Attribution resistance techniques
- OPSEC failures — কীভাবে hackers ধরা পড়ে

---

## 🧠 OPSEC Framework

```
OPSEC = Operational Security
5-Step Process:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. IDENTIFY CRITICAL INFORMATION
   → What must NOT be revealed?
   → Real IP, identity, targets, methods

2. ANALYZE THREATS
   → Who wants to find you?
   → LEA (Law Enforcement), corporate security, state actors

3. ANALYZE VULNERABILITIES
   → Where can information leak?
   → Browser, metadata, payment, social media

4. ASSESS RISK
   → How likely is each threat to exploit each vulnerability?

5. APPLY COUNTERMEASURES
   → Tor, VPN, burner accounts, air-gapped machines

OPSEC Failure Examples:
• Ross Ulbricht (Silk Road): used real email for early posts
• Sabu (LulzSec): forgot Tor once, FBI found real IP
• AlphaBay admin: same username across platforms
• APT28: used Russian language settings in malware
```

---

## 🧅 Tor Network

```bash
# ═══════════════════════════════════════════════
# TOR — The Onion Router
# Traffic encrypted through 3 relays:
# You → Guard → Middle → Exit → Internet
# ═══════════════════════════════════════════════

# 1. Install Tor:
sudo apt install tor torsocks

# 2. Start Tor service:
sudo systemctl start tor
sudo systemctl status tor  # Check it's running

# 3. Configure in torrc:
cat /etc/tor/torrc
# Default SOCKS port: 9050

# 4. Route CLI tools through Tor:
# torsocks (transparent proxy):
torsocks curl https://ifconfig.me    # Shows Tor exit IP
torsocks wget https://target.onion/  # Access .onion sites
torsocks nmap -sT target.com         # TCP scan through Tor (slow!)
torsocks python3 exploit.py

# 5. ProxyChains configuration:
cat > /etc/proxychains4.conf << 'EOF'
[ProxyList]
socks5  127.0.0.1 9050    # Tor
EOF

proxychains4 -q curl https://ifconfig.me
proxychains4 -q nmap -sT -Pn -p 80,443 target.com

# ═══════════════════════════════════════════════
# MULTI-HOP VPN + TOR
# ═══════════════════════════════════════════════
# Tor over VPN: You → VPN → Tor → Internet
# → VPN provider sees only Tor traffic
# → Tor sees only VPN exit IP (not your real IP)

# Connect VPN first, then use Tor normally
openvpn --config vpn.ovpn &
sleep 10  # Wait for connection
torsocks curl https://ifconfig.me  # Now Tor goes through VPN

# Better: VPN1 → Tor → VPN at exit (VPN over Tor):
# Set up VPN server on Tor hidden service (.onion)
# Connect: You → VPN1 → Tor → VPN2 (exit) → Internet
# Even exit node can't see your real traffic!

# ═══════════════════════════════════════════════
# TOR BROWSER — Safest for browsing
# ═══════════════════════════════════════════════
# Download: https://www.torproject.org/
# NEVER: maximize window (screen fingerprint!)
# NEVER: install extensions (fingerprint!)
# NEVER: enable JavaScript on untrusted sites
# NEVER: download and open files while connected
# NEVER: login to personal accounts through Tor
```

---

## 🔗 VPN Chaining

```bash
# ═══════════════════════════════════════════════
# VPN CHAINING — Multiple VPN hops
# ═══════════════════════════════════════════════

# Setup: VPN1 (different country) → VPN2 (different provider)

# Step 1: Connect VPN1 in host machine:
sudo openvpn --config vpn1-usa.ovpn --daemon

# Step 2: Connect VPN2 in VirtualBox/KVM VM:
# (VM gets different external IP)
sudo openvpn --config vpn2-germany.ovpn --daemon

# Step 3: Run attacks from VM
# → Traffic path: You → VPN1(USA) → VPN2(Germany) → Target
# → Log at target shows VPN2's German IP

# SSH tunneling for additional hop:
# You → VPN1 → VPS1 SSH → VPS2 SSH → Target
ssh -D 1080 user@vps1.com  # SOCKS proxy at 1080
ssh -J user@vps1.com user@vps2.com -D 1081  # Jump through VPS1

# ProxyChains with multiple hops:
cat > /etc/proxychains4.conf << 'EOF'
dynamic_chain
proxy_dns
[ProxyList]
socks5  127.0.0.1 1080    # SSH tunnel via VPS1
socks5  127.0.0.1 9050    # Tor
EOF
proxychains4 curl https://ifconfig.me

# ═══════════════════════════════════════════════
# VPN SELECTION CRITERIA
# ═══════════════════════════════════════════════
# Good NO-LOG VPN providers (for pen testers):
# • Mullvad (anonymous, accepts crypto, no account needed)
# • ProtonVPN (Swiss law, open source apps)
# • IVPN (privacy-focused, accepts cash/Monero)

# Bad: Free VPNs (they sell your data!)
# Avoid: VPNs in 5-eyes countries (for high-risk ops)

# Verify no-log claims:
# • Check if they've been subpoenaed and produced NO data
# • Open-source client apps (auditable)
# • Accepts Monero/cash (truly anonymous)
```

---

## 🔥 Burner Infrastructure

```bash
# ═══════════════════════════════════════════════
# BURNER ACCOUNTS & INFRASTRUCTURE
# ═══════════════════════════════════════════════

# 1. Burner email (no real identity linked):
# → ProtonMail via Tor (no phone number!)
# → Guerrilla Mail (temp) for non-sensitive signups
# → cock.li via Tor

# 2. Burner phone number:
# → MySudo, Hushed, Google Voice
# → SIM card purchased with cash (prepaid)
# → Twilio virtual number (anonymous with Monero payment)

# 3. Burner VPS setup:
# → Pay with Monero (anonymous crypto): getmonero.org
# → Providers accepting crypto: 1984.is, epik.com, Njalla.com
# → Create via Tor (no real IP linked)

# Setup fresh burner VPS:
ssh root@burner-vps.ip
# Immediately:
passwd root  # Change default password
adduser attacker
usermod -aG sudo attacker
# Disable root SSH:
sed -i 's/PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config
systemctl restart sshd

# 4. Disposable VPS via Tor + Monero:
# 1984hosting.com, Flokinet, Privex
# Payment: Monero → Tor purchase → burner email

# 5. Domain privacy:
# → Njalla.com: they own domain for you (privacy shield)
# → Use Tor to register & manage

# ═══════════════════════════════════════════════
# MONERO (XMR) — Anonymous Cryptocurrency
# ═══════════════════════════════════════════════
# Bitcoin: pseudonymous (blockchain traceable!)
# Monero: private by default (ring signatures, stealth addresses)

# Get Monero anonymously:
# 1. Cash → Bitcoin ATM → exchange BTC → XMR
# 2. Peer-to-peer: localmonero.co (via Tor!)
# 3. Mining Monero (CPU — privacy coin)

# Monero wallet on Kali:
sudo apt install monero
# Or use Feather Wallet (GUI) via Tor
```

---

## 🔏 Browser Fingerprinting & Privacy

```bash
# ═══════════════════════════════════════════════
# BROWSER FINGERPRINTING
# Check your fingerprint:
# → https://amiunique.org
# → https://coveryourtracks.eff.org
# → https://browserleaks.com

# Fingerprint components:
# • Screen resolution + color depth
# • Timezone + language
# • Installed fonts
# • Canvas fingerprint (drawing algorithm)
# • WebGL fingerprint (GPU-based)
# • Audio fingerprint
# • Navigator.userAgent
# • Plugins list

# ═══════════════════════════════════════════════
# MITIGATIONS
# ═══════════════════════════════════════════════

# 1. Tor Browser: carefully designed to look identical to ALL Tor users
#    → Don't maximize window (leaks screen resolution)
#    → Don't add extensions (leaks unique plugin list)

# 2. Firefox with hardening:
# about:config settings:
privacy.resistFingerprinting = true
media.peerconnection.enabled = false  # Disable WebRTC (IP leak!)
geo.enabled = false
dom.battery.enabled = false
network.http.sendRefererHeader = 0

# 3. VM isolation:
# Run sensitive browsing in a separate VM:
# • Fresh Whonix VM (routes everything through Tor)
# • Tails OS (amnesic, live USB)
# → Even if malware runs, it can't find your real IP/identity

# 4. DNS leak prevention:
cat > /etc/resolv.conf << 'EOF'
nameserver 127.0.0.1   # Use local DNS resolver through Tor
EOF

# Check for DNS leaks:
torsocks curl https://dnsleaktest.com/results.html
```

---

## ❌ OPSEC Failures to Avoid

```
COMMON OPSEC MISTAKES:
━━━━━━━━━━━━━━━━━━━━━

1. METADATA IN FILES
   → Photos contain GPS coordinates (EXIF data!)
   → Remove EXIF: exiftool -all= photo.jpg
   → Documents contain author, timestamps

2. REUSING USERNAMES / HANDLES
   → Same username on Twitter, GitHub, forums → correlation!
   → Even if different platforms, language pattern analysis

3. LOGGING INTO PERSONAL ACCOUNTS WHILE "ANONYMOUS"
   → "I'll just check my Gmail for 1 second on Tor"
   → PROBLEM: Google links your Tor session to your real account

4. TIMEZONE / LANGUAGE CLUES
   → System language set to Russian → APT28 indicator
   → Activity hours matching specific timezone
   → Use UTC timezone for ops

5. REUSING MALWARE / TOOLS
   → Unique C2 profile, infrastructure → fingerprint!
   → Rotate: new domain, new IP, new SSL cert per engagement

6. VPN / TOR EXIT NODE IP REUSE
   → Always switching between Tor and no-Tor on same session

7. PAYMENT TRACEABILITY
   → Using Bitcoin (traceable) instead of Monero
   → Credit card for VPS → linked to real identity!

8. PHYSICAL SECURITY
   → Working at a coffee shop with visible screen
   → Leaving laptop unattended

FAMOUS OPSEC FAILURES:
→ LulzSec/Sabu: forgot Tor for 1 IRC session → FBI
→ Jeremy Hammond: Sabu entrapment (FBI informant)
→ Hector Monsegur: log of real IP in IRC chat
→ DarkSide: Bitcoin payments tracked by FBI
```

---

## ✅ চেকলিস্ট

- [ ] Tor install করে torsocks দিয়ে traffic route করেছি
- [ ] IP leak check করেছি (DNS leak test)
- [ ] Firefox fingerprinting hardening করেছি
- [ ] VPN + Tor combination test করেছি
- [ ] ProxyChains multi-hop setup করেছি
- [ ] EXIF metadata photo থেকে remove করেছি
- [ ] Burner email ও infrastructure concept বুঝেছি
- [ ] Monero ব্যবহারের কারণ বুঝেছি (Bitcoin vs XMR)
