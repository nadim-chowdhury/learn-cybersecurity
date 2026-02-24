# ক্লাস ১১: অ্যাডভান্সড নেটওয়ার্কিং 🌐

## 📌 এই ক্লাসে যা শিখবেন

- সাবনেটিং গভীরভাবে
- VLAN ও নেটওয়ার্ক সেগমেন্টেশন
- Routing প্রোটোকল
- NAT ও PAT
- IPv6 নেটওয়ার্কিং

---

## ১. সাবনেটিং (Subnetting)

### CIDR Notation

```
/8  = 255.0.0.0       = 16,777,214 hosts
/16 = 255.255.0.0     = 65,534 hosts
/24 = 255.255.255.0   = 254 hosts
/25 = 255.255.255.128 = 126 hosts
/26 = 255.255.255.192 = 62 hosts
/27 = 255.255.255.224 = 30 hosts
/28 = 255.255.255.240 = 14 hosts
/29 = 255.255.255.248 = 6 hosts
/30 = 255.255.255.252 = 2 hosts
/32 = 255.255.255.255 = 1 host
```

### সাবনেটিং উদাহরণ

```
নেটওয়ার্ক: 192.168.1.0/26

Subnet Mask: 255.255.255.192
Block Size: 256 - 192 = 64

Subnet 1: 192.168.1.0   - 192.168.1.63   (Network: .0, Broadcast: .63)
Subnet 2: 192.168.1.64  - 192.168.1.127  (Network: .64, Broadcast: .127)
Subnet 3: 192.168.1.128 - 192.168.1.191  (Network: .128, Broadcast: .191)
Subnet 4: 192.168.1.192 - 192.168.1.255  (Network: .192, Broadcast: .255)

প্রতি সাবনেটে Usable Hosts: 62
```

---

## ২. VLAN (Virtual LAN)

```
VLAN হলো একটি ফিজিক্যাল নেটওয়ার্ককে লজিক্যালি ভাগ করা।

সুবিধা:
├── সিকিউরিটি — বিভাগ আলাদা রাখা
├── পারফরম্যান্স — ব্রডকাস্ট ডোমেইন ছোট
└── ম্যানেজমেন্ট — সহজে নিয়ন্ত্রণ

হ্যাকিং রিলেভেন্স:
├── VLAN Hopping — এক VLAN থেকে অন্য VLAN এ যাওয়া
├── Double Tagging — 802.1Q ট্যাগ দুবার দিয়ে বাইপাস
└── Switch Spoofing — DTP ব্যবহার করে trunk পোর্ট পাওয়া
```

---

## ৩. NAT ও PAT

```
NAT (Network Address Translation):
├── প্রাইভেট IP → পাবলিক IP রূপান্তর
├── Static NAT: 1:1 ম্যাপিং
├── Dynamic NAT: Pool থেকে IP
└── PAT (Port Address Translation):
    একই পাবলিক IP, ভিন্ন পোর্ট (সবচেয়ে সাধারণ)

হ্যাকিং রিলেভেন্স:
├── NAT বাইপাস — রিভার্স শেল ব্যবহার
├── Port Forwarding — ইন্টারনাল সার্ভিসে অ্যাক্সেস
└── NAT Traversal — UDP hole punching
```

---

## ৪. Routing প্রোটোকল

| প্রোটোকল | ধরন             | ব্যবহার           |
| -------- | --------------- | ----------------- |
| RIP      | Distance Vector | ছোট নেটওয়ার্ক    |
| OSPF     | Link State      | বড় নেটওয়ার্ক    |
| BGP      | Path Vector     | ইন্টারনেট routing |
| EIGRP    | Hybrid          | Cisco নেটওয়ার্ক  |

### BGP Hijacking

```
BGP Hijacking হলো ইন্টারনেট ট্রাফিক রিডাইরেক্ট করা।
→ আক্রমণকারী ভুয়া BGP route announce করে
→ ট্রাফিক আক্রমণকারীর নেটওয়ার্কে যায়
→ Man-in-the-Middle সম্ভব!
```

---

## ৫. প্র্যাকটিক্যাল

```bash
# সাবনেট ক্যালকুলেট
ipcalc 192.168.1.0/26

# রাউটিং টেবিল
ip route show
route -n

# ARP টেবিল
arp -a
ip neigh show

# নেটওয়ার্ক ডিসকভারি
sudo netdiscover -i eth0 -r 192.168.1.0/24

# Traceroute
traceroute google.com
mtr google.com
```

---

## ✅ চেকলিস্ট

- [ ] সাবনেটিং ক্যালকুলেট করতে পারি
- [ ] VLAN কনসেপ্ট বুঝি
- [ ] NAT/PAT কিভাবে কাজ করে জানি
- [ ] Routing বেসিকস বুঝি

---

[⬅️ আগের ক্লাস](class-10.md) | [➡️ পরবর্তী ক্লাস: ক্লাস ১২ — নেটওয়ার্ক সিকিউরিটি](class-12.md)
