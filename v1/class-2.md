# ক্লাস ২: কম্পিউটার নেটওয়ার্কিং ফান্ডামেন্টালস 🌐

## 📌 এই ক্লাসে যা শিখবেন

- নেটওয়ার্কিং কী ও কেন শিখতে হবে
- OSI মডেল ও TCP/IP মডেল
- IP Address, MAC Address, Ports
- প্রোটোকল (TCP, UDP, HTTP, DNS, DHCP)
- সাবনেটিং বেসিকস
- প্র্যাকটিক্যাল নেটওয়ার্ক কমান্ড

---

## ১. নেটওয়ার্কিং কেন শিখতে হবে?

হ্যাকিং এর ৯০% কাজ নেটওয়ার্কের উপর নির্ভর করে। আপনি যদি নেটওয়ার্কিং না বোঝেন, তাহলে:

- কিভাবে ডেটা পাঠানো হয় বুঝবেন না
- আক্রমণের ভেক্টর খুঁজে পাবেন না
- টুলগুলো কিভাবে কাজ করে বুঝবেন না
- ফায়ারওয়াল বাইপাস করতে পারবেন না

---

## ২. OSI মডেল (Open Systems Interconnection)

নেটওয়ার্ক কমিউনিকেশনকে ৭টি লেয়ারে ভাগ করা হয়:

| লেয়ার | নাম          | কাজ                       | প্রোটোকল             | হ্যাকিং রিলেভেন্স           |
| ------ | ------------ | ------------------------- | -------------------- | --------------------------- |
| ৭      | Application  | ইউজার ইন্টারফেস           | HTTP, FTP, SMTP, DNS | ওয়েব অ্যাটাক, ফিশিং        |
| ৬      | Presentation | ডেটা ফরম্যাটিং, এনক্রিপশন | SSL/TLS, JPEG        | SSL stripping               |
| ৫      | Session      | সেশন ম্যানেজমেন্ট         | NetBIOS, RPC         | Session hijacking           |
| ৪      | Transport    | ডেটা ডেলিভারি             | TCP, UDP             | Port scanning, DoS          |
| ৩      | Network      | রাউটিং, IP অ্যাড্রেসিং    | IP, ICMP, ARP        | IP spoofing, sniffing       |
| ২      | Data Link    | ফ্রেমিং, MAC অ্যাড্রেস    | Ethernet, WiFi       | MAC spoofing, ARP poisoning |
| ১      | Physical     | ক্যাবল, সিগন্যাল          | Ethernet cable, WiFi | Physical access             |

### মনে রাখার সূত্র: **"All People Seem To Need Data Processing"**

---

## ৩. TCP/IP মডেল

বাস্তবে TCP/IP মডেল ব্যবহৃত হয় (৪ লেয়ার):

| TCP/IP লেয়ার  | OSI সমতুল্য | প্রোটোকল            |
| -------------- | ----------- | ------------------- |
| Application    | ৭, ৬, ৫     | HTTP, FTP, DNS, SSH |
| Transport      | ৪           | TCP, UDP            |
| Internet       | ৩           | IP, ICMP, ARP       |
| Network Access | ২, ১        | Ethernet, WiFi      |

---

## ৪. IP Address

### IPv4

```
ফরম্যাট: X.X.X.X (প্রতিটি X = 0-255)
উদাহরণ: 192.168.1.100
সাইজ: 32 বিট
টোটাল: ~4.3 বিলিয়ন অ্যাড্রেস
```

### IP ক্লাস

| ক্লাস | রেঞ্জ                       | ব্যবহার           |
| ----- | --------------------------- | ----------------- |
| A     | 1.0.0.0 - 126.255.255.255   | বড় নেটওয়ার্ক    |
| B     | 128.0.0.0 - 191.255.255.255 | মাঝারি নেটওয়ার্ক |
| C     | 192.0.0.0 - 223.255.255.255 | ছোট নেটওয়ার্ক    |

### প্রাইভেট IP রেঞ্জ (গুরুত্বপূর্ণ!)

```
10.0.0.0    - 10.255.255.255     (Class A)
172.16.0.0  - 172.31.255.255     (Class B)
192.168.0.0 - 192.168.255.255    (Class C)
```

### IPv6

```
ফরম্যাট: X:X:X:X:X:X:X:X (হেক্সাডেসিমেল)
উদাহরণ: 2001:0db8:85a3:0000:0000:8a2e:0370:7334
সাইজ: 128 বিট
```

---

## ৫. MAC Address

```
ফরম্যাট: XX:XX:XX:XX:XX:XX (হেক্সাডেসিমেল)
উদাহরণ: AA:BB:CC:DD:EE:FF
সাইজ: 48 বিট

প্রথম ৩ অক্টেট: OUI (Organizationally Unique Identifier) → ম্যানুফ্যাকচারার
শেষ ৩ অক্টেট: NIC Specific → ডিভাইস ইউনিক ID
```

### হ্যাকিংয়ে MAC Address এর গুরুত্ব:

- **MAC Spoofing** — নিজের MAC অ্যাড্রেস পরিবর্তন করা
- **MAC Filtering Bypass** — নেটওয়ার্ক ফিল্টার বাইপাস
- **ARP Spoofing** — Man-in-the-Middle আক্রমণ

---

## ৬. Ports (পোর্ট)

পোর্ট হলো সার্ভিসের দরজা। মোট: 0-65535

### গুরুত্বপূর্ণ পোর্ট (মুখস্ত করুন!)

| পোর্ট | প্রোটোকল | সার্ভিস    | হ্যাকিং নোট                        |
| ----- | -------- | ---------- | ---------------------------------- |
| 21    | TCP      | FTP        | Anonymous login, brute force       |
| 22    | TCP      | SSH        | Brute force, key-based auth bypass |
| 23    | TCP      | Telnet     | Cleartext credentials              |
| 25    | TCP      | SMTP       | Email spoofing                     |
| 53    | TCP/UDP  | DNS        | DNS poisoning, zone transfer       |
| 80    | TCP      | HTTP       | Web attacks                        |
| 110   | TCP      | POP3       | Email credential theft             |
| 135   | TCP      | MSRPC      | Windows RPC attacks                |
| 139   | TCP      | NetBIOS    | SMB enumeration                    |
| 143   | TCP      | IMAP       | Email attacks                      |
| 443   | TCP      | HTTPS      | SSL/TLS attacks                    |
| 445   | TCP      | SMB        | EternalBlue, relay attacks         |
| 3306  | TCP      | MySQL      | SQL attacks                        |
| 3389  | TCP      | RDP        | Brute force, BlueKeep              |
| 5432  | TCP      | PostgreSQL | Database attacks                   |
| 8080  | TCP      | HTTP Alt   | Web proxy/admin panels             |

---

## ৭. TCP vs UDP

### TCP (Transmission Control Protocol)

```
বৈশিষ্ট্য:
├── Connection-oriented (3-way handshake)
├── Reliable (গ্যারান্টিড ডেলিভারি)
├── Ordered (সঠিক ক্রমে)
└── Slower কিন্তু নির্ভরযোগ্য

3-Way Handshake:
Client → SYN      → Server
Client ← SYN/ACK  ← Server
Client → ACK      → Server

ব্যবহার: HTTP, FTP, SSH, SMTP
```

### UDP (User Datagram Protocol)

```
বৈশিষ্ট্য:
├── Connectionless (হ্যান্ডশেক নেই)
├── Unreliable (ডেলিভারি গ্যারান্টি নেই)
├── Unordered
└── Faster কিন্তু অনির্ভরযোগ্য

ব্যবহার: DNS, DHCP, VoIP, Video Streaming
```

---

## ৮. গুরুত্বপূর্ণ প্রোটোকল

### HTTP/HTTPS

```
HTTP: HyperText Transfer Protocol (Port 80)
HTTPS: HTTP + SSL/TLS encryption (Port 443)

HTTP Methods:
├── GET    — ডেটা রিকোয়েস্ট
├── POST   — ডেটা সাবমিট
├── PUT    — ডেটা আপডেট
├── DELETE — ডেটা ডিলিট
├── HEAD   — শুধু হেডার
└── OPTIONS — সাপোর্টেড মেথড

Status Codes:
├── 200 OK
├── 301 Moved Permanently
├── 403 Forbidden
├── 404 Not Found
└── 500 Internal Server Error
```

### DNS (Domain Name System)

```
কাজ: ডোমেইন নেম → IP অ্যাড্রেস
উদাহরণ: google.com → 142.250.190.14

DNS Query প্রসেস:
Browser → Local DNS Cache → Router → ISP DNS → Root → TLD → Authoritative

Record Types:
├── A    — Domain → IPv4
├── AAAA — Domain → IPv6
├── MX   — Mail Server
├── NS   — Name Server
├── CNAME — Alias
├── TXT  — Text Record (SPF, DKIM)
└── PTR  — Reverse DNS
```

### ARP (Address Resolution Protocol)

```
কাজ: IP Address → MAC Address
ARP Request: "কার IP 192.168.1.1?"
ARP Reply: "আমার! MAC = AA:BB:CC:DD:EE:FF"

⚠️ ARP Spoofing: ভুয়া ARP Reply পাঠিয়ে MITM আক্রমণ!
```

### DHCP (Dynamic Host Configuration Protocol)

```
কাজ: স্বয়ংক্রিয়ভাবে IP কনফিগারেশন দেওয়া

DORA প্রসেস:
1. Discover → ক্লায়েন্ট DHCP সার্ভার খোঁজে
2. Offer    → সার্ভার IP অফার করে
3. Request  → ক্লায়েন্ট IP রিকোয়েস্ট করে
4. Ack      → সার্ভার কনফার্ম করে

⚠️ DHCP Starvation: সব IP নিয়ে নিয়ে সার্ভিস ডাউন!
```

---

## ৯. প্র্যাকটিক্যাল — নেটওয়ার্ক কমান্ড

### Windows কমান্ড

```cmd
:: নিজের IP দেখুন
ipconfig
ipconfig /all

:: DNS ক্যাশ ক্লিয়ার
ipconfig /flushdns

:: পিং টেস্ট
ping google.com
ping -t 192.168.1.1    (continuous ping)

:: রুট ট্রেস
tracert google.com

:: DNS Lookup
nslookup google.com
nslookup -type=MX gmail.com

:: নেটওয়ার্ক কানেকশন দেখুন
netstat -an
netstat -b    (কোন প্রোগ্রাম কোন পোর্ট ব্যবহার করছে)

:: ARP টেবিল
arp -a

:: রাউটিং টেবিল
route print
```

### Linux কমান্ড

```bash
# নিজের IP দেখুন
ip addr show
ifconfig

# পিং টেস্ট
ping -c 4 google.com

# রুট ট্রেস
traceroute google.com

# DNS Lookup
dig google.com
dig google.com MX
host google.com

# নেটওয়ার্ক কানেকশন
ss -tulnp
netstat -tulnp

# ARP টেবিল
arp -a
ip neigh show

# নেটওয়ার্ক ইন্টারফেস
ip link show

# Packet Capture (tcpdump)
sudo tcpdump -i eth0
sudo tcpdump -i eth0 port 80
sudo tcpdump -i eth0 -w capture.pcap
```

---

## ১০. ল্যাব অনুশীলন

### ল্যাব ১: নিজের নেটওয়ার্ক ইনফো বের করুন

```bash
# Step 1: IP Address বের করুন
ip addr show    # Linux
ipconfig /all   # Windows

# Step 2: Gateway বের করুন
ip route show   # Linux
ipconfig        # Windows (Default Gateway)

# Step 3: DNS Server বের করুন
cat /etc/resolv.conf    # Linux
ipconfig /all           # Windows (DNS Servers)
```

### ল্যাব ২: DNS Reconnaissance

```bash
# একটি ওয়েবসাইটের তথ্য বের করুন
nslookup example.com
dig example.com ANY
dig example.com MX
dig example.com NS
dig example.com TXT

# Reverse DNS
dig -x 8.8.8.8
nslookup 8.8.8.8
```

### ল্যাব ৩: Wireshark দিয়ে প্যাকেট ক্যাপচার

```
1. Wireshark ইনস্টল করুন (https://www.wireshark.org)
2. নেটওয়ার্ক ইন্টারফেস সিলেক্ট করুন
3. ক্যাপচার শুরু করুন
4. ব্রাউজারে একটি HTTP ওয়েবসাইট ভিজিট করুন
5. ফিল্টার ব্যবহার করুন: http, dns, tcp, arp
6. প্যাকেটের ভেতরে কী কী তথ্য আছে দেখুন
```

---

## ✅ চেকলিস্ট

- [ ] OSI মডেলের ৭টি লেয়ার বলতে পারি
- [ ] TCP/IP মডেল বুঝি
- [ ] IP Address (v4/v6) বুঝি
- [ ] MAC Address কী জানি
- [ ] গুরুত্বপূর্ণ পোর্ট মুখস্ত করেছি
- [ ] TCP vs UDP পার্থক্য বলতে পারি
- [ ] DNS, ARP, DHCP কিভাবে কাজ করে বুঝি
- [ ] নেটওয়ার্ক কমান্ড প্র্যাকটিস করেছি

---

[⬅️ আগের ক্লাস](class-1.md) | [➡️ পরবর্তী ক্লাস: ক্লাস ৩ — অপারেটিং সিস্টেম](class-3.md)
