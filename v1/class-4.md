# ক্লাস ৪: Linux কমান্ড লাইন মাস্টারি 🐧

## 📌 এই ক্লাসে যা শিখবেন

- Bash Shell ও Terminal বেসিকস
- ফাইল ও ডিরেক্টরি অপারেশন
- টেক্সট প্রসেসিং (grep, awk, sed, cut)
- পাইপ, রিডাইরেকশন ও চেইনিং
- ইউজার ম্যানেজমেন্ট ও পারমিশন
- Bash স্ক্রিপ্টিং বেসিকস
- নেটওয়ার্কিং কমান্ড

---

## ১. বেসিক ফাইল অপারেশন

```bash
# ন্যাভিগেশন
pwd                    # বর্তমান ডিরেক্টরি
cd /path/to/dir        # ডিরেক্টরি পরিবর্তন
cd ..                  # এক ধাপ উপরে
cd ~                   # হোম ডিরেক্টরি
ls                     # ফাইল লিস্ট
ls -la                 # সব ফাইল (hidden সহ) বিস্তারিত
ls -lah                # Human-readable সাইজ সহ

# ফাইল তৈরি ও ম্যানেজমেন্ট
touch file.txt         # ফাঁকা ফাইল তৈরি
mkdir dirname          # ডিরেক্টরি তৈরি
mkdir -p a/b/c         # নেস্টেড ডিরেক্টরি
cp file.txt copy.txt   # কপি
cp -r dir1 dir2        # ডিরেক্টরি কপি
mv old.txt new.txt     # রিনেম/মুভ
rm file.txt            # ডিলিট
rm -rf dirname         # ফোর্স ডিলিট (⚠️ সাবধান!)

# ফাইল দেখা
cat file.txt           # পুরো ফাইল
head -n 20 file.txt    # প্রথম ২০ লাইন
tail -n 20 file.txt    # শেষ ২০ লাইন
tail -f /var/log/syslog # রিয়েল-টাইম লগ দেখা
less file.txt          # পেজ বাই পেজ
wc -l file.txt         # লাইন কাউন্ট
```

---

## ২. টেক্সট প্রসেসিং (অত্যন্ত গুরুত্বপূর্ণ!)

### grep — প্যাটার্ন সার্চ

```bash
grep "password" file.txt           # সাধারণ সার্চ
grep -i "password" file.txt        # Case-insensitive
grep -r "password" /etc/           # Recursive সার্চ
grep -n "error" log.txt            # লাইন নাম্বার সহ
grep -v "comment" config.txt       # ম্যাচ না হওয়া লাইন
grep -c "failed" auth.log          # ম্যাচ কাউন্ট
grep -E "error|warning" log.txt    # Multiple patterns
grep -o '[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}' log.txt  # IP বের করুন
```

### awk — টেক্সট প্রসেসিং

```bash
awk '{print $1}' file.txt                    # প্রথম কলাম
awk '{print $1, $3}' file.txt                # ১ম ও ৩য় কলাম
awk -F: '{print $1}' /etc/passwd             # : দিয়ে আলাদা করে ১ম কলাম
awk '$3 > 1000 {print $1}' /etc/passwd       # UID > 1000
awk '/pattern/ {print}' file.txt             # প্যাটার্ন ম্যাচ
```

### sed — Stream Editor

```bash
sed 's/old/new/g' file.txt          # টেক্সট রিপ্লেস
sed -i 's/old/new/g' file.txt       # ফাইলে সরাসরি পরিবর্তন
sed -n '5,10p' file.txt             # ৫-১০ নম্বর লাইন
sed '/pattern/d' file.txt           # প্যাটার্ন ম্যাচ লাইন ডিলিট
```

### cut — কলাম এক্সট্র্যাক্ট

```bash
cut -d: -f1 /etc/passwd             # : দিয়ে আলাদা, ১ম ফিল্ড
cut -d: -f1,3 /etc/passwd           # ১ম ও ৩য় ফিল্ড
cut -c1-10 file.txt                 # প্রথম ১০ ক্যারেক্টার
```

### sort ও uniq

```bash
sort file.txt                       # সর্ট
sort -u file.txt                    # ইউনিক সর্ট
sort -n file.txt                    # নিউমেরিক সর্ট
sort file.txt | uniq -c             # ডুপ্লিকেট কাউন্ট
```

---

## ৩. পাইপ ও রিডাইরেকশন

```bash
# পাইপ (|) — একটি কমান্ডের আউটপুট আরেকটিতে পাঠান
cat /etc/passwd | grep "bash" | wc -l
ps aux | grep apache | awk '{print $2}'

# রিডাইরেকশন
echo "text" > file.txt              # ওভাররাইট
echo "text" >> file.txt             # অ্যাপেন্ড
command 2> error.log                # Error রিডাইরেক্ট
command > output.txt 2>&1           # সব আউটপুট একসাথে
command > /dev/null 2>&1            # সব আউটপুট বাতিল

# কমান্ড চেইনিং
command1 && command2     # ১ সফল হলে ২ চলবে
command1 || command2     # ১ ব্যর্থ হলে ২ চলবে
command1 ; command2      # দুটোই চলবে
```

---

## ৪. ফাইল সার্চ

```bash
# find — ফাইল খুঁজুন
find / -name "passwd"               # নাম দিয়ে
find / -name "*.conf"               # ওয়াইল্ডকার্ড
find / -type f -size +100M          # ১০০MB+ ফাইল
find / -perm -4000 2>/dev/null      # SUID files ⭐
find / -user root -writable 2>/dev/null  # Root-owned writable
find / -mtime -1                    # গত ২৪ ঘণ্টায় পরিবর্তিত
find /tmp -type f -exec ls -la {} \;

# locate — দ্রুত সার্চ
sudo updatedb                       # ডেটাবেস আপডেট
locate passwd
```

---

## ৫. নেটওয়ার্কিং কমান্ড

```bash
# কানেকশন
curl http://example.com              # HTTP রিকোয়েস্ট
wget http://example.com/file.zip     # ফাইল ডাউনলোড
nc -lvnp 4444                        # Netcat listener ⭐
nc target.com 80                     # কানেক্ট
ssh user@target.com                  # SSH কানেকশন

# ফাইল ট্রান্সফার
scp file.txt user@target:/tmp/       # SSH দিয়ে কপি
python3 -m http.server 8000          # HTTP সার্ভার ⭐

# DNS
dig example.com                      # DNS query
host example.com                     # Simple DNS lookup
```

---

## ৬. Bash স্ক্রিপ্টিং বেসিকস

```bash
#!/bin/bash
# Simple Port Scanner

echo "=== সিম্পল পোর্ট স্ক্যানার ==="
read -p "টার্গেট IP লিখুন: " target

for port in 21 22 23 25 53 80 443 445 3389 8080; do
    (echo > /dev/tcp/$target/$port) 2>/dev/null && \
    echo "[+] পোর্ট $port খোলা আছে!"
done

echo "=== স্ক্যান সম্পন্ন ==="
```

```bash
#!/bin/bash
# Ping Sweeper — নেটওয়ার্কে কোন কোন IP অ্যাক্টিভ

read -p "নেটওয়ার্ক (e.g. 192.168.1): " network

for ip in $(seq 1 254); do
    ping -c 1 -W 1 $network.$ip > /dev/null 2>&1 && \
    echo "[+] $network.$ip অ্যাক্টিভ" &
done
wait
echo "=== স্ক্যান সম্পন্ন ==="
```

---

## ৭. ল্যাব অনুশীলন

### ল্যাব ১: তথ্য সংগ্রহ স্ক্রিপ্ট

```bash
#!/bin/bash
echo "=== সিস্টেম ইনফো ==="
echo "Hostname: $(hostname)"
echo "OS: $(cat /etc/os-release | grep PRETTY | cut -d'"' -f2)"
echo "Kernel: $(uname -r)"
echo "Users: $(cat /etc/passwd | wc -l)"
echo "SUID Files: $(find / -perm -4000 2>/dev/null | wc -l)"
echo "Open Ports: $(ss -tulnp | grep LISTEN | wc -l)"
echo "=== সম্পন্ন ==="
```

### ল্যাব ২: লগ অ্যানালাইসিস

```bash
# Auth log থেকে ব্যর্থ লগইন খুঁজুন
grep "Failed password" /var/log/auth.log | tail -20

# কোন IP থেকে বেশি ব্যর্থ চেষ্টা?
grep "Failed password" /var/log/auth.log | \
awk '{print $(NF-3)}' | sort | uniq -c | sort -rn | head
```

---

## ✅ চেকলিস্ট

- [ ] ফাইল ও ডিরেক্টরি অপারেশন পারি
- [ ] grep, awk, sed, cut ব্যবহার করতে পারি
- [ ] পাইপ ও রিডাইরেকশন বুঝি
- [ ] find দিয়ে ফাইল খুঁজতে পারি
- [ ] বেসিক Bash স্ক্রিপ্ট লিখতে পারি
- [ ] নেটওয়ার্ক কমান্ড (curl, nc, ssh) চালাতে পারি

---

[⬅️ আগের ক্লাস](class-3.md) | [➡️ পরবর্তী ক্লাস: ক্লাস ৫ — হ্যাকারদের জন্য Python](class-5.md)
