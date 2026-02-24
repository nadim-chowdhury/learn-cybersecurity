# ক্লাস ১৫: Network Reconnaissance — Masscan, Shodan, Censys, Amass, Recon-ng 🔭

> **লেভেল:** Intermediate | **সময়:** ৪ ঘণ্টা | **পূর্বশর্ত:** Networking basics, নক্লাস ০২

---

## 🎯 এই ক্লাসে যা শিখব

- Passive recon vs Active recon
- Masscan — fastest port scanner
- Shodan/Censys/FOFA — internet-wide scanning
- Amass — ASN/subdomain enumeration
- Recon-ng — modular recon framework
- theHarvester — email/domain OSINT
- DNSrecon — DNS enumeration
- bgp.he.net — ASN ও IP block discovery
- Complete recon pipeline

---

## 🕵️ Passive vs Active Recon

```
PASSIVE RECON (no direct contact with target):
- Shodan, Censys, FOFA
- DNS lookups, WHOIS
- Certificate transparency
- Google/GitHub dorking
- Job listings analysis

ACTIVE RECON (direct contact):
- Port scanning (Nmap, Masscan)
- Service fingerprinting
- Web crawling
- DNS brute force
```

---

## 🚀 Masscan — Fastest Port Scanner

```bash
# Masscan: 10 million packets/second!
# Nmap-compatible syntax but WAY faster for large ranges

# Install
sudo apt install masscan -y

# Basic scan
sudo masscan 10.10.10.1 -p 80,443,22

# Scan all ports on single host
sudo masscan 10.10.10.1 -p 0-65535 --rate 10000

# Scan IP range
sudo masscan 192.168.1.0/24 -p 22,80,443,445,3389

# Full internet scan (don't do unless you own it!)
sudo masscan 0.0.0.0/0 -p 22 --rate 100000 \
    --exclude 255.255.255.255

# Rate limiting (be careful — too fast = ban)
--rate 1000     # packets per second (safe)
--rate 10000    # fast
--rate 100000   # very fast

# Output formats
sudo masscan target.com -p 1-65535 \
    -oX masscan_results.xml   # XML
    -oL masscan_results.txt   # simple list
    -oG masscan_results.gnmap # Greppable (Nmap format)
    -oJ masscan_results.json  # JSON

# Banner grabbing (limited)
sudo masscan target.com -p 80,443 --banners

# Resume interrupted scan
sudo masscan --resume paused.conf

# ══════════════════════════════════════
# MASSCAN + NMAP PIPELINE (best practice)
# ══════════════════════════════════════
# Step 1: Fast masscan to find open ports
sudo masscan TARGET_CIDR -p 0-65535 --rate 10000 -oL masscan_output.txt

# Step 2: Parse open ports
grep "open" masscan_output.txt | cut -d' ' -f4 | \
    cut -d'/' -f1 | sort -u | paste -sd, > open_ports.txt

# Step 3: Detail scan with Nmap
PORTS=$(cat open_ports.txt)
nmap -sV -sC -O -p $PORTS -iL targets.txt -oA nmap_detailed

# Automation script
masscan_to_nmap() {
    local targets=$1
    local output=$2
    sudo masscan $targets -p 0-65535 --rate 5000 -oL /tmp/mass.txt 2>/dev/null
    PORTS=$(grep "open" /tmp/mass.txt | awk '{print $3}' | \
            cut -d'/' -f1 | sort -u | paste -sd,)
    if [[ -n "$PORTS" ]]; then
        nmap -sV -sC -p$PORTS -T4 $targets -oA $output
    fi
}
```

---

## 🌐 Shodan — Internet-Wide Scanning

```bash
# Shodan: Search engine for internet-connected devices
# Website: shodan.io
# CLI tool:

# Install
pip3 install shodan
shodan init YOUR_API_KEY

# ══════════════════════════════════════
# SHODAN CLI
# ══════════════════════════════════════
# Search
shodan search "apache 2.4 country:BD"
shodan search 'port:22 product:"OpenSSH" version:"7.4"'

# Host info
shodan host 1.2.3.4

# Count results
shodan count 'port:3389 country:US'

# Download results
shodan download results.json.gz 'product:nginx country:BD'
shodan parse results.json.gz --fields ip_str,port,transport

# Alert (monitor your IPs)
shodan alert create "My Network" 192.168.1.0/24 --alerts ip
shodan alert list

# ══════════════════════════════════════
# SHODAN DORKS (powerful queries)
# ══════════════════════════════════════
# Vulnerable services:
port:21 ftp  anonymous login        # Anonymous FTP
port:22 country:BD                  # SSH in Bangladesh
port:23 telnet                      # Telnet (insecure!)
port:3389 country:US "Windows"      # RDP

# Specific products:
product:camera                      # Webcams
product:"Jenkins" http.title:"Dashboard"  # Jenkins CI
product:"Elasticsearch"             # Unprotected Elasticsearch
product:"MongoDB"                   # Unprotected MongoDB
product:"Redis key-value"           # Unprotected Redis

# Authentication status:
http.title:"phpMyAdmin"             # phpMyAdmin panels
http.title:"Kibana"                 # Kibana dashboards
http.title:"Grafana"                # Grafana
http.title:"Jupyter"                # Jupyter Notebooks

# SSL/TLS:
ssl.cert.subject.cn:*.target.com    # Certificates for domain
ssl:target.com                      # All SSL for domain

# ASN-based:
org:"Amazon.com"                    # Amazon AWS
org:"Google" product:nginx          # Google nginx servers

# Vulnerability:
vuln:CVE-2021-44228                # Log4Shell!
vuln:CVE-2021-26855                # ProxyLogon (Exchange)

# ══════════════════════════════════════
# SHODAN PYTHON API
# ══════════════════════════════════════
import shodan

api = shodan.Shodan("YOUR_API_KEY")

# Search
results = api.search('product:nginx country:BD')
for r in results['matches']:
    print(f"{r['ip_str']}:{r['port']} - {r.get('product','')} {r.get('version','')}")

# Host details
host = api.host('8.8.8.8')
print(f"IP: {host['ip_str']}")
print(f"Org: {host['org']}")
print(f"OS: {host.get('os', 'unknown')}")
for item in host['data']:
    print(f"Port: {item['port']} - {item['transport']}")

# Monitor
api.create_alert("My Network", "192.168.1.0/24")
```

---

## 🔍 Censys — Alternative to Shodan

```bash
# Censys: https://censys.io
# More detailed TLS/certificate info

# Install
pip3 install censys

# Configure
export CENSYS_API_ID="your_id"
export CENSYS_API_SECRET="your_secret"

# CLI
censys search 'services.service_name:"HTTP" and location.country="Bangladesh"'
censys search 'parsed.names: "target.com"'   # find by SSL cert!

# Python
from censys.search import CensysHosts

h = CensysHosts()
query = h.search("services.port=3389 and location.country=US", per_page=100)
for host in query:
    print(f"{host['ip']} - {host.get('services', [])}")

# Certificate search (find all subdomains!)
from censys.search import CensysCertificates
c = CensysCertificates()
query = c.search(f'parsed.names: "target.com"')
for cert in query:
    names = cert.get("parsed.names", [])
    for name in names:
        if "target.com" in name:
            print(name)
```

---

## 🌳 Amass — ASN ও Subdomain Enumeration

```bash
# Amass: In-depth attack surface mapping

# Install
go install github.com/owasp-amass/amass/v4/...@master@latest
# or: sudo apt install amass

# ══════════════════════════════════════
# SUBDOMAIN ENUMERATION
# ══════════════════════════════════════

# Passive (no direct target contact):
amass enum -passive -d target.com

# Active + passive:
amass enum -d target.com

# Brute force:
amass enum -brute -d target.com \
    -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt

# Multiple domains:
amass enum -d target.com,target.net,target.org

# Output to file:
amass enum -d target.com -o subdomains.txt

# JSON output:
amass enum -d target.com -json amass.json
cat amass.json | jq -r '.name'

# ══════════════════════════════════════
# ASN DISCOVERY
# ══════════════════════════════════════

# Find ASN from domain:
amass intel -d target.com -whois

# Find all IPs in ASN:
amass intel -asn AS12345

# Reverse WHOIS:
amass intel -org "Target Company"

# ══════════════════════════════════════
# AMASS CONFIG FILE
# ══════════════════════════════════════
# ~/.config/amass/config.ini:
[data_sources]
[data_sources.Shodan]
[data_sources.Shodan.Credentials]
apikey = YOUR_SHODAN_KEY

[data_sources.Censys]
[data_sources.Censys.Credentials]
id = YOUR_CENSYS_ID
secret = YOUR_CENSYS_SECRET
# More APIs → more results!

# ══════════════════════════════════════
# VISUALIZE AMASS RESULTS
# ══════════════════════════════════════
amass viz -d3 -o target_viz.html

# amass db (stored results):
amass db -names -d target.com  # list all discovered names
amass db -summary -d target.com
```

---

## 🔧 theHarvester — Email ও People OSINT

```bash
# theHarvester: Emails, names, subdomains, IPs, URLs

# Install
sudo apt install theharvester -y

# Basic usage
theHarvester -d target.com -b google    # Google
theHarvester -d target.com -b bing      # Bing
theHarvester -d target.com -b linkedin  # LinkedIn (people)
theHarvester -d target.com -b hunter    # Hunter.io (emails)

# Multiple sources:
theHarvester -d target.com -b "google,bing,yahoo,certspotter,shodan"

# All sources:
theHarvester -d target.com -b all -f output

# DNS brute force:
theHarvester -d target.com -b google -c

# Output:
theHarvester -d target.com -b all -f report
# Creates: report.xml, report.html
```

---

## 🔎 Complete Recon Pipeline

```bash
#!/bin/bash
# full_passive_recon.sh — Complete passive recon

DOMAIN="${1:?Usage: $0 domain.com}"
OUTDIR="recon_${DOMAIN}_$(date +%Y%m%d)"
mkdir -p "$OUTDIR"/{subs,ips,emails,screenshots}

echo "[*] Starting full passive recon for: $DOMAIN"

# Step 1: Google dorking
echo "[*] Google dork findings:"
echo "site:$DOMAIN" >> "$OUTDIR/dorks.txt"
echo "filetype:pdf site:$DOMAIN" >> "$OUTDIR/dorks.txt"
echo "intitle:index.of site:$DOMAIN" >> "$OUTDIR/dorks.txt"

# Step 2: Certificate transparency (crt.sh)
echo "[*] Certificate Transparency..."
curl -s "https://crt.sh/?q=%25.$DOMAIN&output=json" | \
    jq -r '.[].name_value' | \
    sed 's/\*\.//g' | sort -u | tee "$OUTDIR/subs/crt_sh.txt"

# Step 3: DNS brute force
echo "[*] DNS brute force..."
if command -v subfinder &>/dev/null; then
    subfinder -d $DOMAIN -o "$OUTDIR/subs/subfinder.txt" -silent
fi

if command -v amass &>/dev/null; then
    timeout 300 amass enum -passive -d $DOMAIN \
        -o "$OUTDIR/subs/amass.txt" 2>/dev/null
fi

# Step 4: Combine ও de-duplicate
cat "$OUTDIR/subs/"*.txt | sort -u > "$OUTDIR/subs/all_subs.txt"
echo "[+] Found $(wc -l < "$OUTDIR/subs/all_subs.txt") unique subdomains"

# Step 5: Alive check
if command -v httpx &>/dev/null; then
    cat "$OUTDIR/subs/all_subs.txt" | \
        httpx -silent -status-code -title -tech-detect -follow-redirects \
        -o "$OUTDIR/alive.txt"
    echo "[+] $(wc -l < "$OUTDIR/alive.txt") alive hosts"
fi

# Step 6: Shodan lookup
if command -v shodan &>/dev/null; then
    echo "[*] Shodan lookup..."
    shodan domain $DOMAIN 2>/dev/null | tee "$OUTDIR/shodan.txt"
fi

# Step 7: Email harvesting
if command -v theHarvester &>/dev/null; then
    theHarvester -d $DOMAIN -b all -f "$OUTDIR/theharvester" 2>/dev/null
fi

echo ""
echo "═══ RECON COMPLETE ═══"
echo "Subdomains: $(wc -l < "$OUTDIR/subs/all_subs.txt" 2>/dev/null || echo 0)"
echo "Results: $OUTDIR/"
```

---

## 🎩 Pro Tips

```bash
# Tip 1: ASN to IP range
whois -h whois.radb.net -- '-i origin AS12345' | grep "route:" | awk '{print $2}'

# Tip 2: Certificate transparency (manual)
curl -s "https://crt.sh/?q=%.target.com&output=json" | \
    jq -r '.[].name_value' | sort -u | grep -v '\*'

# Tip 3: Google dorking automation
# github.com/opsdisk/pagodo (automated Google dork)
git clone https://github.com/opsdisk/pagodo
python3 pagodo.py -d target.com -g dorks/google_dorks.txt

# Tip 4: FOFA (Chinese Shodan, massive database)
# fofa.info — search: domain="target.com"
# Very useful for Asian infrastructure

# Tip 5: DNS history (find old IPs that bypass CDN)
# securitytrails.com (DNS history)
curl -s "https://api.securitytrails.com/v1/history/target.com/dns/a" \
    -H "apikey: YOUR_KEY" | jq -r '.records[].values[].ip'

# Tip 6: reverse IP lookup (find other sites on same server)
curl -s "https://api.viewdns.info/reverseip/?host=1.2.3.4&output=json" \
    -H "X-API-Key: KEY" | jq -r '.response.domains[].name'
```

---

## ✅ চেকলিস্ট

- [ ] Masscan দিয়ে /24 network scan করেছি
- [ ] Shodan দিয়ে target domain search করেছি
- [ ] crt.sh থেকে subdomains পেয়েছি
- [ ] Amass passive recon করেছি
- [ ] theHarvester দিয়ে emails collect করেছি
- [ ] httpx দিয়ে alive subdomains check করেছি
- [ ] Full recon pipeline script রান করেছি
