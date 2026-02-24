# ক্লাস ১১: Custom Recon Tools in Python — Async Scanners, OSINT Bots 🤖

> **লেভেল:** Advanced | **সময়:** ৬ ঘণ্টা | **পূর্বশর্ত:** Python (v5 ক্লাস ০৬), HTTP basics

---

## 🎯 এই ক্লাসে যা শিখব

- Async Python (asyncio + aiohttp) for fast scanning
- Custom subdomain brute-forcer
- Port scanner in Python
- GitHub OSINT bot
- Shodan automation
- Wayback Machine API automation
- Custom web fuzzer
- Screenshot automation (Playwright)
- Pipeline all tools together

---

## ⚡ Async Python for Security Tools

```python
# ══════════════════════════════════════
# WHY ASYNC?
# ══════════════════════════════════════
# Sync: 1000 requests → wait each → 50 mins
# Async: 1000 requests → all at once → 10 seconds!

import asyncio
import aiohttp
import time

# Basic async HTTP request:
async def check_url(session, url):
    try:
        async with session.get(url, timeout=aiohttp.ClientTimeout(total=5)) as r:
            return url, r.status, len(await r.text())
    except Exception as e:
        return url, None, 0

async def mass_check(urls, max_concurrent=100):
    connector = aiohttp.TCPConnector(limit=max_concurrent, ssl=False)
    async with aiohttp.ClientSession(connector=connector) as session:
        tasks = [check_url(session, url) for url in urls]
        results = await asyncio.gather(*tasks, return_exceptions=True)
    return results

# Run:
urls = [f"https://sub{i}.target.com" for i in range(1000)]
start = time.time()
results = asyncio.run(mass_check(urls))
print(f"Done in {time.time()-start:.1f}s")
for url, status, length in results:
    if status == 200:
        print(f"[+] {url} → {status} ({length} bytes)")
```

---

## 🌐 Custom Subdomain Brute-Forcer

```python
#!/usr/bin/env python3
"""
FastSub - Async Subdomain Brute-Forcer
Usage: python3 fastsub.py -d target.com -w wordlist.txt -c 500
"""

import asyncio
import aiodns
import argparse
import sys
from datetime import datetime

class SubdomainBruter:
    def __init__(self, domain, wordlist, concurrency=500):
        self.domain = domain
        self.wordlist = wordlist
        self.concurrency = concurrency
        self.found = []
        self.semaphore = asyncio.Semaphore(concurrency)

    async def resolve(self, resolver, subdomain):
        async with self.semaphore:
            fqdn = f"{subdomain}.{self.domain}"
            try:
                result = await resolver.query(fqdn, 'A')
                ips = [r.host for r in result]
                return fqdn, ips
            except aiodns.error.DNSError:
                return None, None

    async def run(self):
        resolver = aiodns.DNSResolver()

        with open(self.wordlist) as f:
            words = [line.strip() for line in f if line.strip()]

        print(f"[*] Bruting {self.domain} with {len(words)} words, {self.concurrency} concurrent...")

        tasks = [self.resolve(resolver, w) for w in words]
        total = 0

        for coro in asyncio.as_completed(tasks):
            fqdn, ips = await coro
            total += 1
            if fqdn:
                print(f"[+] {fqdn} → {', '.join(ips)}")
                self.found.append({"subdomain": fqdn, "ips": ips})

            if total % 1000 == 0:
                print(f"[*] Progress: {total}/{len(words)}", file=sys.stderr)

        return self.found

def main():
    parser = argparse.ArgumentParser(description="Async Subdomain Bruter")
    parser.add_argument("-d", "--domain", required=True)
    parser.add_argument("-w", "--wordlist", default="/usr/share/wordlists/dirb/common.txt")
    parser.add_argument("-c", "--concurrency", type=int, default=500)
    parser.add_argument("-o", "--output")
    args = parser.parse_args()

    bruter = SubdomainBruter(args.domain, args.wordlist, args.concurrency)
    found = asyncio.run(bruter.run())

    print(f"\n[*] Found {len(found)} subdomains!")

    if args.output:
        with open(args.output, "w") as f:
            for r in found:
                f.write(r["subdomain"] + "\n")
        print(f"[*] Saved to {args.output}")

if __name__ == "__main__":
    main()
```

---

## 🔍 GitHub OSINT Bot

```python
#!/usr/bin/env python3
"""
GitHub Dork Scanner - Find exposed secrets in GitHub
"""

import requests
import json
import time
import sys

class GitHubDorker:
    def __init__(self, token):
        self.token = token
        self.headers = {
            "Authorization": f"token {token}",
            "Accept": "application/vnd.github.v3+json"
        }
        self.base_url = "https://api.github.com"

    def search_code(self, query, max_results=100):
        """Search GitHub code with query"""
        results = []
        per_page = 30

        for page in range(1, (max_results // per_page) + 2):
            url = f"{self.base_url}/search/code"
            params = {"q": query, "per_page": per_page, "page": page}

            r = requests.get(url, headers=self.headers, params=params)

            if r.status_code == 403:
                print("[!] Rate limited! Waiting 60s...")
                time.sleep(60)
                continue

            if r.status_code != 200:
                break

            data = r.json()
            items = data.get("items", [])

            if not items:
                break

            for item in items:
                results.append({
                    "url": item["html_url"],
                    "repo": item["repository"]["full_name"],
                    "file": item["path"],
                    "raw_url": f"https://raw.githubusercontent.com/"
                               f"{item['repository']['full_name']}/HEAD/{item['path']}"
                })

            time.sleep(1)  # respect rate limits

        return results

    def find_secrets_for_org(self, org_name):
        """Find exposed secrets in an organization"""
        dorks = [
            f"org:{org_name} AWS_SECRET_ACCESS_KEY",
            f"org:{org_name} api_key password",
            f"org:{org_name} private_key BEGIN RSA",
            f"org:{org_name} connectionString password",
            f"org:{org_name} .env DB_PASSWORD",
            f"org:{org_name} secret_key FLASK_SECRET",
            f"org:{org_name} token authorization Bearer",
        ]

        all_findings = []
        for dork in dorks:
            print(f"[*] Searching: {dork}")
            results = self.search_code(dork, max_results=30)
            for r in results:
                print(f"  [!] Found: {r['url']}")
                all_findings.append({"dork": dork, **r})
            time.sleep(2)

        return all_findings

    def find_secrets_in_file(self, raw_url):
        """Download file and look for actual secrets"""
        import re

        patterns = {
            "AWS Key": r"AKIA[0-9A-Z]{16}",
            "AWS Secret": r"[0-9a-zA-Z/+]{40}",
            "Private Key": r"-----BEGIN (RSA |EC )?PRIVATE KEY-----",
            "API Key": r"[\"']?api[_-]?key[\"']?\s*[:=]\s*[\"']([a-zA-Z0-9_\-]{20,})[\"']",
            "DB URI": r"(postgres|mysql|mongodb)://[^\"'@]+:[^\"'@]+@[a-zA-Z0-9._-]+",
            "Slack Token": r"xox[baprs]-[0-9]{10,12}-[a-zA-Z0-9]{10,12}",
        }

        try:
            r = requests.get(raw_url, timeout=10)
            if r.status_code != 200:
                return []

            content = r.text
            secrets = []

            for name, pattern in patterns.items():
                matches = re.findall(pattern, content)
                for match in matches:
                    secrets.append({"type": name, "value": match[:50] + "..." if len(match) > 50 else match})

            return secrets
        except:
            return []

# Usage:
if __name__ == "__main__":
    # GitHub token required (free):
    TOKEN = "ghp_your_personal_access_token"
    ORG = "targetcompany"

    dorker = GitHubDorker(TOKEN)
    findings = dorker.find_secrets_for_org(ORG)

    print(f"\n[*] Total findings: {len(findings)}")

    # Deep scan each finding:
    for f in findings[:10]:  # limit to avoid rate limits
        secrets = dorker.find_secrets_in_file(f["raw_url"])
        if secrets:
            print(f"\n[!!!] SECRETS in {f['url']}:")
            for s in secrets:
                print(f"  → {s['type']}: {s['value']}")
```

---

## 🌊 Shodan Automation

```python
#!/usr/bin/env python3
"""Shodan automation for recon"""

import shodan
import json
import sys

class ShodanRecon:
    def __init__(self, api_key):
        self.api = shodan.Shodan(api_key)

    def search_org(self, org_name, max_results=200):
        """Find all IPs for an organization"""
        query = f'org:"{org_name}"'
        results = self.api.search(query, limit=max_results)

        ips = []
        for match in results["matches"]:
            ips.append({
                "ip": match["ip_str"],
                "ports": match.get("ports", [match.get("port")]),
                "org": match.get("org"),
                "country": match.get("location", {}).get("country_name"),
                "hostnames": match.get("hostnames", []),
                "os": match.get("os", "Unknown"),
                "product": match.get("product", ""),
                "vulns": list(match.get("vulns", {}).keys())
            })

        return ips

    def find_vulnerabilities(self, query):
        """Find vulnerable systems"""
        vuln_query = query + ' has_vuln:true vuln:CVE-2021-44228'  # Log4Shell

        try:
            results = self.api.search(vuln_query)
            print(f"[!] Found {results['total']} potentially vulnerable hosts!")

            for match in results["matches"][:10]:
                print(f"  IP: {match['ip_str']}:{match['port']}")
                print(f"  Vulns: {list(match.get('vulns', {}).keys())}")
        except Exception as e:
            print(f"Error: {e}")

    def search_default_credentials(self, product):
        """Find devices with default credentials"""
        queries = {
            "Jenkins": 'product:"Jenkins" http.title:"Dashboard [Jenkins]"',
            "Grafana": 'product:"Grafana" http.title:"Grafana"',
            "Kibana": 'product:"Kibana" http.title:"Kibana"',
            "MongoDB": 'product:"MongoDB" port:27017',
            "Redis": 'product:"Redis" port:6379',
            "Elasticsearch": 'product:"Elastic" port:9200',
        }

        q = queries.get(product, f'product:"{product}"')
        results = self.api.search(q, limit=50)

        print(f"[*] Found {results['total']} {product} instances")
        for m in results["matches"][:10]:
            print(f"  {m['ip_str']}:{m.get('port', '')} ({m.get('org', 'Unknown')})")

# Usage:
SHODAN_KEY = "your-shodan-api-key"
recon = ShodanRecon(SHODAN_KEY)

# Find all IPs for target org:
ips = recon.search_org("Target Company Inc")
for ip in ips:
    print(f"{ip['ip']}: {ip['ports']} | Vulns: {ip['vulns']}")
```

---

## 📸 Screenshot Automation

```python
#!/usr/bin/env python3
"""
Auto-screenshot all alive web servers
pip3 install playwright
playwright install chromium
"""

import asyncio
import aiofiles
from playwright.async_api import async_playwright
import os

async def screenshot_url(browser, url, output_dir="screenshots"):
    """Take screenshot of a URL"""
    os.makedirs(output_dir, exist_ok=True)

    filename = url.replace("https://", "").replace("http://", "").replace("/", "_")[:100]
    filepath = f"{output_dir}/{filename}.png"

    try:
        page = await browser.new_page(
            viewport={"width": 1280, "height": 720},
            ignore_https_errors=True
        )
        await page.set_extra_http_headers({
            "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36"
        })

        await page.goto(url, timeout=10000, wait_until="networkidle")
        title = await page.title()

        await page.screenshot(path=filepath, full_page=False)
        await page.close()

        print(f"[+] {url} → '{title}' → {filepath}")
        return {"url": url, "title": title, "screenshot": filepath}
    except Exception as e:
        return {"url": url, "error": str(e)}

async def mass_screenshot(urls_file, concurrency=20):
    with open(urls_file) as f:
        urls = [line.strip() for line in f if line.strip()]

    async with async_playwright() as p:
        browser = await p.chromium.launch(headless=True, args=["--no-sandbox"])

        semaphore = asyncio.Semaphore(concurrency)

        async def bounded_screenshot(url):
            async with semaphore:
                return await screenshot_url(browser, url)

        tasks = [bounded_screenshot(url) for url in urls]
        results = await asyncio.gather(*tasks)

        await browser.close()

    print(f"\n[*] Screenshotted {len([r for r in results if 'error' not in r])} URLs")
    return results

asyncio.run(mass_screenshot("alive.txt"))
```

---

## 🎩 Pro Tips

```bash
# Tip 1: aiohttp + asyncio = 100x faster than requests
# For mass scanning: always use async!
# Perfect for: subdomain check, endpoint discovery, validation

# Tip 2: Wayback Machine for historical URLs
import requests
def get_wayback_urls(domain):
    url = f"http://web.archive.org/cdx/search/cdx?url=*.{domain}/*&output=text&fl=original&collapse=urlkey"
    r = requests.get(url, timeout=30)
    return list(set(r.text.splitlines()))

# Tip 3: Python + requests = GitHub dork + validate
# Search GitHub → find hardcoded key → validate it with AWS/Stripe API

# Tip 4: Use concurrent.futures for CPU-bound tasks
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor
with ThreadPoolExecutor(max_workers=50) as executor:
    results = list(executor.map(scan_function, targets))

# Tip 5: httpx library (not the tool, the Python lib!)
pip3 install httpx
# Supports async + HTTP/2 + better timeout handling
```

---

## ✅ চেকলিস্ট

- [ ] Async subdomain bruter লিখেছি ও aiodns install করেছি
- [ ] GitHub OSINT bot দিয়ে target org scan করেছি
- [ ] Shodan API দিয়ে org IPs enumerate করেছি
- [ ] Screenshot automation দিয়ে 100+ URLs screenshot করেছি
- [ ] Wayback Machine API দিয়ে historical URLs collect করেছি
- [ ] নিজের custom tool pipeline তৈরি করেছি (subdomain → httpx → screenshot)
