# ক্লাস ০৫: Wireshark + tcpdump — Traffic Analysis ও Protocol Decoding 🦈

> **লেভেল:** Intermediate | **সময়:** ৩ ঘণ্টা | **পূর্বশর্ত:** Networking basics, ক্লাস ০১

---

## 🎯 এই ক্লাসে যা শিখব

- Wireshark interface ও capture filters
- Display filters — advanced filtering
- Protocol dissectors ও stream following
- Credential extraction from captures
- Malware traffic analysis
- HTTPS decrypt করা (with session keys)
- tcpdump — command line traffic capture
- tshark — scripted analysis
- Practical attack scenarios (MITM, credential sniffing)

---

## 🖥️ Wireshark Setup

```bash
# Install
sudo apt install wireshark -y

# Normal user দিয়ে capture করার permission
sudo usermod -aG wireshark $USER
newgrp wireshark

# Remote capture (SSH দিয়ে)
ssh user@remote "sudo tcpdump -i eth0 -U -w - 'not port 22'" | wireshark -k -i -
```

---

## 🔍 Capture Filters (Capture শুরুর আগে)

```bash
# BPF syntax (Berkeley Packet Filter)

host 192.168.1.1              # specific host
not host 192.168.1.1          # except host
net 192.168.1.0/24            # network range
port 80                       # specific port
portrange 80-100              # port range
tcp                           # TCP only
udp                           # UDP only
icmp                          # ICMP only
not arp                       # ARP বাদে
src host 192.168.1.1          # source
dst port 443                  # destination port

# Combine:
host 192.168.1.1 and port 80
(tcp or udp) and port 53
not broadcast and not multicast

# Common useful:
tcp port 80 or tcp port 443    # Web traffic
port 21 or port 22 or port 23  # Remote access
not port 22 and tcp            # All TCP except SSH
```

---

## 🔎 Display Filters (Capture পরে Analysis)

```bash
# ══════════════════════════════════════
# BASIC FILTERS
# ══════════════════════════════════════
ip.addr == 192.168.1.1          # any direction
ip.src == 192.168.1.1           # source
ip.dst == 192.168.1.1           # destination
ip.src == 192.168.1.0/24        # source network

tcp.port == 80                  # TCP port 80
udp.port == 53                  # UDP DNS
tcp.dstport == 443              # HTTPS destination

# ══════════════════════════════════════
# HTTP FILTERS
# ══════════════════════════════════════
http                            # all HTTP
http.request                    # HTTP requests only
http.response                   # HTTP responses only
http.request.method == "POST"   # POST requests
http.request.uri contains "login"  # login URLs
http.response.code == 200       # 200 OK
http.response.code >= 400       # errors
http.cookie contains "session"   # session cookies
http.authorization              # Basic auth headers

# ══════════════════════════════════════
# DNS FILTERS
# ══════════════════════════════════════
dns                             # all DNS
dns.qry.name == "example.com"   # specific domain
dns.qry.type == 1               # A records
dns.flags.response == 0         # queries only

# ══════════════════════════════════════
# TCP ANALYSIS
# ══════════════════════════════════════
tcp.flags.syn == 1 and tcp.flags.ack == 0   # SYN (connections)
tcp.flags.rst == 1              # RST (connection reset)
tcp.analysis.retransmission     # retransmissions
tcp.len > 0                     # TCP with data

# ══════════════════════════════════════
# CREDENTIAL HUNTING
# ══════════════════════════════════════
ftp.request.command == "PASS"   # FTP passwords
telnet                          # Telnet (plaintext!)
http.authbasic                  # Basic auth
smtp.auth.password              # SMTP passwords
pop.request.parameter           # POP3

# ══════════════════════════════════════
# MALWARE/ATTACK INDICATORS
# ══════════════════════════════════════
# Large data exfiltration
tcp.len > 10000

# Port scanning signatures
tcp.flags == 0x002 and tcp.window_size == 1024  # Nmap SYN

# DNS tunneling
dns.qry.name matches ".*\\..*\\..*\\..*"  # many subdomains

# Beaconing (regular interval connections)
# Filter by specific C2 IP, then Statistics → IO Graph
```

---

## 🔗 Stream Following

```bash
# HTTP stream follow
# Packet select → Right click → Follow → TCP Stream
# অথবা: Analyze → Follow → HTTP Stream

# Stream এ দেখা যাবে:
# Red: Client → Server
# Blue: Server → Client

# Useful scenarios:
# 1. Login credentials (HTTP POST)
# 2. File download content
# 3. Command injection output
# 4. Reverse shell traffic

# UDP stream (DNS)
# DNS packet → Follow → UDP Stream
```

---

## 🔑 Credential Extraction

```bash
# ══════════════════════════════════════
# METHOD 1: Wireshark filter + stream
# ══════════════════════════════════════
# HTTP Basic Auth
http.authorization
# Value: "Basic YWRtaW46cGFzc3dvcmQ="
# Decode: echo YWRtaW46cGFzc3dvcmQ= | base64 -d
# → admin:password

# FTP credentials
ftp.request.command == "USER" or ftp.request.command == "PASS"

# Telnet (everything plaintext)
telnet → Follow → TCP Stream

# ══════════════════════════════════════
# METHOD 2: Network Miner (GUI tool)
# ══════════════════════════════════════
# টার্গেট: .pcap file analysis
# Automatically extracts:
# - Credentials
# - Files transferred
# - Images
# - Sessions

# Install Network Miner on Windows
# অথবা Kali: sudo apt install networkminer

# ══════════════════════════════════════
# METHOD 3: tshark command line
# ══════════════════════════════════════
# HTTP credentials
tshark -r capture.pcap -Y 'http.request.method == "POST"' \
  -T fields -e ip.src -e http.request.uri -e http.file_data

# FTP credentials
tshark -r cap.pcap -Y "ftp.request.command == 'USER' or ftp.request.command == 'PASS'" \
  -T fields -e ftp.request.arg

# DNS queries
tshark -r cap.pcap -Y dns -T fields -e dns.qry.name | sort -u

# HTTP hosts visited
tshark -r cap.pcap -Y http.request -T fields -e http.host -e http.request.uri | sort -u
```

---

## 🔐 HTTPS Decrypt করুন

```bash
# Method 1: Browser SSL key log (best!)
# Firefox/Chrome এ:
export SSLKEYLOGFILE=~/ssl_keys.log
firefox &

# Wireshark → Edit → Preferences → Protocols → TLS
# Pre-Master-Secret log filename: ~/ssl_keys.log
# এখন HTTPS traffic decrypt হবে!

# Method 2: If you have server private key
# Wireshark → Edit → Preferences → Protocols → TLS
# RSA keys list: Add → IP, port 443, protocol http, key file

# Method 3: MITM attack (own traffic only)
# mitmproxy তৈরি certificate দিয়ে intercept

# Browser log থেকে decrypt:
tshark -r https_capture.pcap \
  -o "tls.keylog_file:ssl_keys.log" \
  -Y http \
  -T fields -e http.request.uri
```

---

## 💻 tcpdump Mastery

```bash
# Basic capture
sudo tcpdump -i eth0                     # all traffic on eth0
sudo tcpdump -i any                      # all interfaces
sudo tcpdump -i eth0 -w capture.pcap     # save to file

# Filters (same BPF as Wireshark capture filters)
sudo tcpdump -i eth0 port 80
sudo tcpdump -i eth0 host 192.168.1.1
sudo tcpdump -i eth0 'tcp port 80 or tcp port 443'
sudo tcpdump -i eth0 'src 192.168.1.5 and dst port 22'
sudo tcpdump -i eth0 'not port 22'        # exclude SSH

# Output options
sudo tcpdump -i eth0 -n     # no DNS resolution (fast)
sudo tcpdump -i eth0 -nn    # no port name resolution
sudo tcpdump -i eth0 -v     # verbose
sudo tcpdump -i eth0 -vvv   # very verbose (full headers)
sudo tcpdump -i eth0 -A     # ASCII output (credentials!)
sudo tcpdump -i eth0 -X     # hex + ASCII

# Count packets
sudo tcpdump -i eth0 -c 100  # capture 100 packets then stop

# Read pcap file
tcpdump -r capture.pcap
tcpdump -r capture.pcap 'port 80' | grep -i password

# Remote capture → local Wireshark
ssh root@remote 'tcpdump -i eth0 -U -s0 -w - not port 22' | \
  wireshark -k -i -

# ══════════════════════════════════════
# CREDENTIAL SNIFFING (authorized only!)
# ══════════════════════════════════════
sudo tcpdump -i eth0 port 21 -A | grep -E "(USER|PASS)"
sudo tcpdump -i eth0 port 23 -A   # Telnet
sudo tcpdump -i eth0 port 110 -A  # POP3
sudo tcpdump -i eth0 port 25 -A   # SMTP
```

---

## 🛠️ tshark — Scriptable Wireshark

```bash
# tshark = command-line Wireshark

# List interfaces
tshark -D

# Capture
tshark -i eth0 -w output.pcap
tshark -i eth0 -c 1000 -w output.pcap  # 1000 packets

# Read file with filter
tshark -r capture.pcap -Y "http.request"

# Statistics
tshark -r capture.pcap -qz "io,phs"           # Protocol hierarchy
tshark -r capture.pcap -qz "conv,tcp"          # TCP conversations
tshark -r capture.pcap -qz "endpoints,ip"      # IP endpoints
tshark -r capture.pcap -qz "http,tree"         # HTTP statistics

# Field extraction (powerful!)
tshark -r capture.pcap \
  -Y "http.request.method == POST" \
  -T fields \
  -e frame.time \
  -e ip.src \
  -e ip.dst \
  -e http.host \
  -e http.request.uri \
  -e http.file_data \
  -E separator=,

# Top talkers
tshark -r cap.pcap -qz "conv,ip" | sort -k3 -n | tail -20

# Find large transfers
tshark -r cap.pcap -T fields -e ip.src -e ip.dst -e tcp.len | \
  awk '{sum[$1" → "$2] += $3} END {for (k in sum) print sum[k], k}' | \
  sort -rn | head -10
```

---

## 🦠 Malware Traffic Analysis

```bash
# Common malware indicators in traffic:
# 1. Regular beaconing (C2 heartbeat)
# 2. Large outbound data transfer
# 3. Unusual DNS queries (DGA domains, long subdomains)
# 4. Connection to known malicious IPs
# 5. Encoded/encrypted payloads in HTTP

# ══════════════════════════════════════
# ANALYZE SUSPICIOUS PCAP
# ══════════════════════════════════════

# Step 1: Protocol overview
tshark -r malware.pcap -qz "io,phs"

# Step 2: External connections
tshark -r malware.pcap -T fields -e ip.dst | \
  sort | uniq -c | sort -rn | head  # top destination IPs

# Step 3: DNS queries (C2 domain discovery)
tshark -r malware.pcap -Y dns -T fields -e dns.qry.name | \
  sort -u | grep -v "microsoft\|windows\|google\|apple"

# Step 4: HTTP requests
tshark -r malware.pcap -Y http.request -T fields \
  -e ip.dst -e http.host -e http.request.uri

# Step 5: Check IPs against threat intel
# virustotal.com, abuseipdb.com, threatintelligenceplatform.com

# Step 6: Extract transferred files
foremost -i malware.pcap -o extracted/
# অথবা:
tshark -r malware.pcap --export-objects "http,./http_files"

# Practical resources:
# malware-traffic-analysis.net (real malware pcaps)
# PacketTotal.com (online analysis)
```

---

## 🎩 Pro Tips

```bash
# Tip 1: Capture ring buffer (continuous)
tcpdump -i eth0 -G 3600 -w capture_%Y%m%d_%H%M%S.pcap
# -G 3600: নতুন file প্রতি ঘণ্টায়

# Tip 2: Multiple interface capture
tshark -i eth0 -i eth1 -i lo

# Tip 3: Wireshark coloring rules
# View → Coloring Rules:
# HTTP errors: http.response.code >= 400 → Red
# Password: frame contains "password" → Orange

# Tip 4: I/O Graph (beaconing detect)
Statistics → I/O Graph
# Regular spikes = beaconing!

# Tip 5: Conversations sort by bytes
Statistics → Conversations → TCP → Sort by bytes
# Large transfers উপরে থাকবে

# Tip 6: Export specific objects
File → Export Objects → HTTP   # HTTP দিয়ে downloaded files
File → Export Objects → SMB    # SMB transferred files
```

---

## ✅ চেকলিস্ট

- [ ] Wireshark-এ capture filter লিখতে পারি
- [ ] Display filter দিয়ে HTTP credentials খুঁজতে পারি
- [ ] TCP/HTTP stream follow করতে পারি
- [ ] tshark দিয়ে field extract করতে পারি
- [ ] tcpdump দিয়ে live capture করে pcap save করতে পারি
- [ ] HTTPS decrypt করেছি (SSLKEYLOGFILE ব্যবহার করে)
- [ ] malware-traffic-analysis.net থেকে একটি pcap analyze করেছি
