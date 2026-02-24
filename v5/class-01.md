# ক্লাস ০১: Kali Linux Ultimate Setup + Essential Tools Deep Dive 🐉

> **লেভেল:** Beginner | **সময়:** ৩-৪ ঘণ্টা | **পূর্বশর্ত:** কম্পিউটার মৌলিক জ্ঞান

---

## 🎯 এই ক্লাসে যা শিখব

- Kali Linux installation (VMware/VirtualBox/Bare metal/WSL2)
- পোস্ট-ইনস্টল configuration ও optimization
- Essential hacking tools পরিচিতি ও categorization
- Terminal productivity টিপস
- Custom aliases ও environment setup
- Kali NetHunter (Android)
- Important directories ও file locations

---

## 🖥️ Kali Linux Installation Methods

### Method 1: VMware Workstation (Recommended)

```bash
# 1. Download: https://www.kali.org/get-kali/#kali-virtual-machines
# Pre-built VMware image ডাউনলোড করুন (7zipped OVA)

# 2. VMware settings (optimal):
RAM: 4GB minimum, 8GB recommended
CPU: 2 cores minimum, 4 recommended
Disk: 80GB (dynamic)
Network: NAT (internet access) + Host-Only (lab network)
Display: 3D acceleration enable করুন

# 3. First boot credentials:
Username: kali
Password: kali

# 4. প্রথমেই password change করুন
passwd
```

### Method 2: WSL2 (Windows Users)

```powershell
# Windows PowerShell (Admin) এ চালান
wsl --install -d kali-linux

# Win-Kex GUI mode (optional কিন্তু দারুণ)
sudo apt install -y kali-win-kex
kex --win -s  # Start GUI
```

### Method 3: Bare Metal (Best Performance)

```bash
# Dual boot setup (Ubuntu এর মতো)
# 1. Bootable USB: Use Balena Etcher
# 2. Boot from USB, choose "Graphical Install"
# 3. Partition: / = 50GB, swap = 4GB, /home = rest
# 4. Post-install: GRUB will handle dual boot
```

---

## ⚙️ Post-Install Setup (প্রতিবার নতুন Kali-তে করুন)

```bash
# Step 1: Update everything
sudo apt update && sudo apt full-upgrade -y

# Step 2: Install essential tools
sudo apt install -y \
  git curl wget vim nano \
  tmux screen \
  python3-pip python3-venv \
  golang-go \
  build-essential \
  net-tools dnsutils \
  seclists wordlists \
  kali-tools-top10

# Step 3: Enable additional repos
sudo nano /etc/apt/sources.list
# নিশ্চিত করুন এই line আছে:
# deb http://http.kali.org/kali kali-rolling main contrib non-free non-free-firmware

# Step 4: Configure Git
git config --global user.name "YourName"
git config --global user.email "you@email.com"

# Step 5: Python tools install
pip3 install --upgrade pip
pip3 install \
  requests beautifulsoup4 \
  scapy pwntools \
  impacket \
  shodan censys

# Step 6: Go path setup
echo 'export PATH=$PATH:/usr/local/go/bin:~/go/bin' >> ~/.bashrc
source ~/.bashrc

# Step 7: Install Go security tools
go install github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
go install github.com/projectdiscovery/httpx/cmd/httpx@latest
go install github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
go install github.com/ffuf/ffuf/v2@latest
go install github.com/tomnomnom/waybackurls@latest
go install github.com/tomnomnom/gau/v2/cmd/gau@latest
go install github.com/lc/gau/v2/cmd/gau@latest
```

---

## 🎨 Terminal Productivity Setup

### Tmux Configuration

```bash
# ~/.tmux.conf — Professional hacker setup
cat > ~/.tmux.conf << 'EOF'
# Prefix key: Ctrl+a (easier than Ctrl+b)
set -g prefix C-a
unbind C-b
bind C-a send-prefix

# Mouse support
set -g mouse on

# Split panes intuitively
bind | split-window -h -c "#{pane_current_path}"
bind - split-window -v -c "#{pane_current_path}"

# Navigate panes: Alt+Arrow
bind -n M-Left select-pane -L
bind -n M-Right select-pane -R
bind -n M-Up select-pane -U
bind -n M-Down select-pane -D

# Status bar
set -g status-bg colour234
set -g status-fg colour137
set -g status-right '#[fg=colour233,bg=colour241] %d/%m #[fg=colour233,bg=colour245] %H:%M '

# Window numbering from 1
set -g base-index 1
setw -g pane-base-index 1

# Reload config
bind r source-file ~/.tmux.conf \; display "Reloaded!"
EOF

# Tmux essential commands:
# tmux new -s hack       → নতুন session
# tmux attach -t hack    → session-এ যোগ দিন
# Ctrl+a, c             → নতুন window
# Ctrl+a, |             → vertical split
# Ctrl+a, -             → horizontal split
# Ctrl+a, d             → detach (background চলবে)
```

### Power Aliases (.bashrc/.zshrc)

```bash
cat >> ~/.bashrc << 'EOF'

# === Hacker Aliases ===

# Navigation
alias ll='ls -lah --color=auto'
alias ..='cd ..'
alias ...='cd ../..'

# Network
alias myip='curl -s ifconfig.me'
alias localip="ip a | grep 'inet ' | awk '{print \$2}'"
alias ports='ss -tlnp'
alias listening='netstat -tlnp 2>/dev/null || ss -tlnp'

# Hacking shortcuts
alias msfdb='sudo msfdb init && sudo msfconsole'
alias bh='sudo neo4j start && bloodhound &'

# Web
alias server='python3 -m http.server 80'
alias servers='python3 -m http.server'

# Tools
alias nse='ls /usr/share/nmap/scripts/ | grep'
alias payloads='ls /usr/share/metasploit-framework/modules/payloads'
alias wordlists='ls /usr/share/wordlists/'

# Target shortcuts (set per engagement)
alias setip='export TARGET='
alias ip='echo $TARGET'

# Quick scan
qscan() { nmap -sV -sC -oA scan_$1 $1; }
fuzz() { ffuf -u "$1/FUZZ" -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt -mc 200,301,302,403; }

echo "[+] Hacker aliases loaded!"
EOF
source ~/.bashrc
```

---

## 🗂️ Kali Tools Categories (জানা দরকার)

```
/usr/share/                          ← Tools resources ও wordlists
├── nmap/scripts/                    ← NSE scripts (750+)
├── metasploit-framework/
│   ├── modules/exploits/            ← 2000+ exploits
│   ├── modules/payloads/            ← Payloads
│   └── modules/post/                ← Post-exploitation
├── wordlists/
│   ├── rockyou.txt.gz               ← Classic password list
│   ├── dirb/                        ← Directory brute force
│   └── metasploit/                  ← Various lists
├── seclists/                        ← SecLists (best collection)
│   ├── Discovery/                   ← Web content discovery
│   ├── Passwords/                   ← Password lists
│   ├── Usernames/                   ← Username lists
│   └── Fuzzing/                     ← Fuzzing payloads
└── exploitdb/                       ← Local copy of Exploit-DB
```

```bash
# SecLists install (যদি না থাকে)
sudo apt install seclists -y
# অথবা:
git clone https://github.com/danielmiessler/SecLists /usr/share/seclists

# Wordlists extract করুন
sudo gunzip /usr/share/wordlists/rockyou.txt.gz
ls -lh /usr/share/wordlists/rockyou.txt  # ~133MB, 14M passwords
```

---

## 📦 Tool Categories ও Best Tool চেনা

```
┌─────────────────┬─────────────────────────────────────────────┐
│ Category         │ Best Tools                                   │
├─────────────────┼─────────────────────────────────────────────┤
│ Port Scanning    │ nmap, masscan, rustscan                      │
│ Web Fuzzing      │ ffuf, gobuster, feroxbuster                  │
│ Web Proxy        │ burpsuite, zaproxy, mitmproxy                │
│ Exploitation     │ metasploit, sqlmap, commix                   │
│ Password Attack  │ hashcat, john, hydra, medusa                 │
│ Wireless         │ aircrack-ng, airgeddon, wifite               │
│ AD Attacks       │ impacket, bloodhound, crackmapexec, rubeus   │
│ Recon/OSINT      │ amass, subfinder, theHarvester, maltego      │
│ Sniffing         │ wireshark, tcpdump, responder                │
│ Reverse Eng.     │ ghidra, radare2, gdb, x64dbg                 │
│ Exploitation Dev │ pwntools, ROPgadget, ropper                  │
│ C2 Frameworks    │ metasploit, cobalt strike, sliver, havoc     │
│ Post-Exploit     │ meterpreter, evil-winrm, pspy, linpeas       │
└─────────────────┴─────────────────────────────────────────────┘
```

---

## 🔥 Essential First Commands (যেকোনো Engagement শুরুতে)

```bash
# 1. নিজের IP জানুন
ip a                      # সব interfaces
ip a show eth0            # specific interface
hostname -I               # quick IPs

# 2. Network range জানুন
ip route                  # routing table
arp -a                    # ARP table (neighbors)

# 3. Target note করুন (ভালো habit!)
mkdir ~/engagements/$(date +%Y%m%d)_target
cd ~/engagements/$(date +%Y%m%d)_target
mkdir {recon,scans,exploits,loot,screenshots}

# Engagement শুরু করুন!
export TARGET="10.10.10.1"
export LHOST="10.10.14.1"     # আপনার IP
export LPORT="4444"

# 4. Listener ready রাখুন (background এ)
tmux new -s listener
nc -lvnp $LPORT
# অথবা
rlwrap nc -lvnp $LPORT   # arrow keys support (readline)
```

---

## 🌐 Online Lab Platforms

```
Platform          URL                      Cost    Focus
─────────────────────────────────────────────────────────
TryHackMe         tryhackme.com            Freemium Beginner-friendly, guided
HackTheBox        hackthebox.com           Freemium Real-world machines
PentesterLab      pentesterlab.com         $20/mo  Web security focused
PwnCollege        pwn.college              Free    Binary exploitation
VulnHub           vulnhub.com              Free    Offline VMs
PortSwigger Web   portswigger.net/web      Free    Burp Suite web labs
IppSec (YouTube)  youtube.com/c/ippsec     Free    HTB walkthroughs
```

---

## 🎩 Pro Tips

```bash
# Tip 1: Background process ও output save করুন
nmap -sV 10.10.10.1 | tee nmap_output.txt

# Tip 2: Command history search (Ctrl+R)
# Ctrl+R দিন, তারপর 'nmap' টাইপ করুন → last nmap command

# Tip 3: Screen রেকর্ড করুন (evidence জন্য)
script -a session_$(date +%Y%m%d_%H%M%S).log
# যা করলেন সব log হবে
exit  # stop recording

# Tip 4: Netcat listener with timestamp
while true; do nc -lvnp 4444; done  # auto-restart on disconnect

# Tip 5: Quick Python web server with CORS
python3 -c "
import http.server
import socketserver

class Handler(http.server.SimpleHTTPRequestHandler):
    def end_headers(self):
        self.send_header('Access-Control-Allow-Origin', '*')
        super().end_headers()

with socketserver.TCPServer(('', 8080), Handler) as httpd:
    print('Serving at port 8080')
    httpd.serve_forever()
"

# Tip 6: Watch a file in real-time
tail -f /var/log/apache2/access.log
watch -n 1 'cat output.txt | tail -20'

# Tip 7: Port forward with socat (quick pivot)
socat TCP-LISTEN:8080,fork TCP:10.10.10.1:80
```

---

## ✅ চেকলিস্ট

- [ ] Kali Linux successfully install করেছি (VM বা Bare metal)
- [ ] post-install script চালিয়ে সব tools install করেছি
- [ ] tmux configure করেছি ও basic commands জানি
- [ ] Custom aliases .bashrc-এ add করেছি
- [ ] SecLists wordlists available আছে
- [ ] Tool categories মুখস্থ আছে
- [ ] TryHackMe বা HackTheBox account তৈরি করেছি
- [ ] একটি easy HTB/THM machine solve করার চেষ্টা করেছি
