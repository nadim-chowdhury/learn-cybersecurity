# ক্লাস ২৮: Zero-Day Research — Patch Diffing, Fuzzing Pipeline, CVE Submission 🔬

> **লেভেল:** Elite/Researcher | **সময়:** ১০ ঘণ্টা | **পূর্বশর্ত:** All previous classes, reverse engineering

---

## 🎯 এই ক্লাসে যা শিখব

- Zero-day research কী এবং কীভাবে পাওয়া যায়
- Patch diffing — vulnerability from patches
- Code auditing methodology
- Fuzzing pipeline setup (AFL++ + ASAN + coverage)
- Variant analysis — finding similar bugs
- Proof of Concept development
- CVE submission process
- Bug bounty vs full disclosure
- Real-world zero-day research examples

---

## 🔭 Zero-Day Research Overview

```
ZERO-DAY = Vulnerability unknown to vendor
           (0 days for vendor to patch!)

WHERE VULNERABILITIES COME FROM:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. PATCH DIFFING (easiest!)
   → Vendor releases security patch
   → Diff old vs new binary/source
   → Find what changed → reverse the fix → exploit!
   → "1-day" research but sometimes leads to variants

2. CODE AUDITING
   → Read source code (open-source)
   → Or decompile binary (closed-source)
   → Manually find logic errors, memory bugs

3. FUZZING
   → Throw random/mutated input at target
   → Monitor for crashes
   → Analyze crash → develop exploit

4. VARIANT ANALYSIS
   → Bug class found in one location?
   → Same bug likely exists elsewhere in codebase!
   → Grep for similar patterns

5. PROTOCOL FUZZING
   → Network protocol implementation
   → Stateful protocol-aware fuzzing

MONETIZATION:
→ Bug Bounty (HackerOne, Bugcrowd, Immunefi)
→ CVE → responsible disclosure
→ Zero-day brokers (Zerodium, Exploit.in) — grey/black market
→ ZDI (Trend Micro) — pays for 0days, submits to vendor
```

---

## 🔍 Patch Diffing

```bash
# ═══════════════════════════════════════════════
# PATCH DIFFING — Find vuln from security patches
# ═══════════════════════════════════════════════

# ─────────────────────────────────────────────
# Method 1: Source code diff (open source)
# ─────────────────────────────────────────────

# Example: OpenSSL security release
git clone https://github.com/openssl/openssl
cd openssl

# Compare vulnerable (3.0.1) vs patched (3.0.2):
git log --oneline | grep -i "CVE\|fix\|secur" | head -20

# Download both versions:
wget https://www.openssl.org/source/openssl-3.0.1.tar.gz
wget https://www.openssl.org/source/openssl-3.0.2.tar.gz
tar xf openssl-3.0.1.tar.gz && tar xf openssl-3.0.2.tar.gz

# Diff:
diff -rq openssl-3.0.1 openssl-3.0.2 \
    --exclude="*.o" --exclude="*.d" > patch.diff

# Find the security fix:
grep -A 20 "CVE-2022" patch.diff | head -50

# Reverse engineer: what pattern was vulnerable?

# ─────────────────────────────────────────────
# Method 2: Binary differ — BinDiff (Ghidra/IDA)
# ─────────────────────────────────────────────
# For closed-source: diff two binary versions

# Install BinDiff plugin for Ghidra:
# https://github.com/google/bindiff

# Workflow:
# 1. Open old binary in Ghidra → export .BinExport
# 2. Open new binary in Ghidra → export .BinExport
# 3. BinDiff: compare → shows changed functions!
# 4. Focus on security-relevant changed functions
# 5. Analyze the old (vulnerable) version

# ─────────────────────────────────────────────
# Method 3: Microsoft Patch Tuesday diffing
# ─────────────────────────────────────────────
# Every month: Microsoft releases patches
# Download patched and unpatched DLLs
# Diff with BinDiff or diaphora

# Tools:
# • Diaphora (free, Ghidra/IDA plugin): github.com/joxeankoret/diaphora
# • BinDiff (Google, free for IDA)
# • Radiff2 (Radare2): radiff2 -A oldbin newbin

radiff2 -A old_ntdll.dll new_ntdll.dll | head -100
# Shows changed functions and addresses
```

---

## 📖 Code Auditing Methodology

```python
# ═══════════════════════════════════════════════
# CODE AUDITING FOR VULNERABILITIES
# ═══════════════════════════════════════════════

# High-value bug classes to look for:

audit_patterns = {
    "Buffer Overflow": [
        "strcpy(", "strcat(", "sprintf(", "gets(",
        "scanf(", "memcpy(", "strncpy( without bounds check"
    ],
    "Format String": [
        "printf(variable)", "fprintf(fd, variable)",
        "syslog(priority, variable)", "sprintf(buf, variable)"
    ],
    "Integer Overflow": [
        "malloc(n * sizeof(x))",   # n * size can overflow → small alloc
        "int + int → used as index",
        "unsigned - unsigned (can go negative!)"
    ],
    "Use-After-Free": [
        "free(ptr) then ptr->member",
        "return ptr then caller uses",
        "callback called after object destroyed"
    ],
    "SQL Injection": [
        'query + "' + str + '"',
        "f'SELECT ... {user_input}'",
        "String.format(sql, param)"
    ],
    "Path Traversal": [
        "open(base + userInput)",
        "os.path.join(root, filename) without sanitization",
        "send_file(path + filename)"
    ],
    "Command Injection": [
        "os.system(variable)", "subprocess.call(shell=True, args=variable)",
        "exec(variable)", "eval(variable)"
    ]
}

# Grep shortcuts for auditing:
import subprocess

def audit_grep(directory, language="c"):
    patterns = {
        "c": [
            (r'strcpy\s*\(', "Buffer overflow risk"),
            (r'sprintf\s*\([^,]+,\s*[^"]\w', "Format string risk"),
            (r'malloc\s*\([^)]*\*[^)]*\)', "Integer overflow in malloc"),
            (r'system\s*\(', "Command injection risk"),
        ],
        "python": [
            (r'os\.system\s*\(', "Command injection"),
            (r'eval\s*\(', "Code injection"),
            (r'exec\s*\(', "Code injection"),
            (r'subprocess.*shell\s*=\s*True', "Shell injection risk"),
            (r'cursor\.execute\s*\([^,]+%', "SQL injection risk"),
        ]
    }

    for pattern, description in patterns.get(language, []):
        result = subprocess.run(
            ["grep", "-rn", "--include=f"*.{language}"", "-E", pattern, directory],
            capture_output=True, text=True
        )
        if result.stdout:
            print(f"\n[{description}]")
            for line in result.stdout.split('\n')[:5]:
                print(f"  {line}")

audit_grep("/path/to/target/src", "c")
```

---

## 🎯 Fuzzing Pipeline

```bash
# ═══════════════════════════════════════════════
# AUTOMATED FUZZING PIPELINE
# Goal: Max coverage + crash collection + triage
# ═══════════════════════════════════════════════

# 1. BUILD TARGET WITH SANITIZERS + INSTRUMENTATION:
export CC="afl-clang-fast"
export CXX="afl-clang-fast++"
export CFLAGS="-fsanitize=address,undefined -g -O1"
export CXXFLAGS="-fsanitize=address,undefined -g -O1"

cd target-source
./configure --prefix=/tmp/fuzz-target
make -j$(nproc)
make install

# 2. PREPARE INITIAL CORPUS:
mkdir corpus
# Collect real inputs:
find /usr/share -name "*.png" | head -20 | \
    xargs -I{} cp {} corpus/

# Minimize corpus:
mkdir corpus_min
afl-cmin -i corpus/ -o corpus_min/ -- /tmp/fuzz-target/bin/target @@

# 3. START FUZZING (all cores):
# Master:
screen -S master -dm \
    afl-fuzz -i corpus_min/ -o findings/ \
    -M master0 -- /tmp/fuzz-target/bin/target @@

# Workers (one per core):
for i in $(seq 1 $(nproc)); do
    screen -S "worker$i" -dm \
        afl-fuzz -i corpus_min/ -o findings/ \
        -S "worker$i" -- /tmp/fuzz-target/bin/target @@
done

# Monitor:
afl-whatsup findings/

# 4. CRASH TRIAGE SCRIPT:
cat > triage.sh << 'BASH'
#!/bin/bash
CRASH_DIR="findings/master0/crashes"
TARGET="/tmp/fuzz-target/bin/target"

for crash in "$CRASH_DIR"/id:*; do
    echo "=== Triaging: $crash ==="
    # Run under ASAN:
    ASAN_OPTIONS="symbolize=1" "$TARGET" "$crash" 2>&1 | head -20
    echo ""
done
BASH
chmod +x triage.sh
./triage.sh | tee crash_triage.txt

# 5. Deduplicate crashes:
# Many crashes are the same bug — deduplicate by signal + call stack:
afl-collect -j 4 -e findings/ -- /tmp/fuzz-target/bin/target @@
# → Outputs unique crashes only

# 6. LIBFUZZER ALTERNATIVE:
# Write libFuzzer harness:
cat > LLVMFuzzerTestOneInput.cpp << 'CPP'
#include <cstdint>
#include <cstddef>
#include "target_api.h"

extern "C" int LLVMFuzzerTestOneInput(const uint8_t *Data, size_t Size) {
    if (Size < 4) return 0;
    TargetAPI api;
    api.parse(Data, Size);
    return 0;
}
CPP

clang++ -fsanitize=address,fuzzer LLVMFuzzerTestOneInput.cpp \
    target_api.cpp -o fuzz_target

# Run:
./fuzz_target corpus_min/ -max_total_time=3600 -jobs=4
```

---

## 📋 CVE Submission Process

```bash
# ═══════════════════════════════════════════════
# CVE SUBMISSION PROCESS
# ═══════════════════════════════════════════════

# ─────────────────────────────────────────────
# STEP 1: Verify the vulnerability
# ─────────────────────────────────────────────
# • Reproduce consistently
# • Write minimal PoC
# • Determine impact (RCE? DoS? Info disclosure?)
# • Find affected versions

# ─────────────────────────────────────────────
# STEP 2: Draft report
# ─────────────────────────────────────────────
# Bug report template:
cat << 'EOF'
VULNERABILITY REPORT

Product:     [Target application/library]
Version:     [Vulnerable version]
Issue Type:  [Buffer overflow / SQL injection / etc.]
Severity:    [Critical / High / Medium]
CVSS Score:  [9.8 / 7.5 / etc.]

Summary:
[One paragraph description]

Technical Details:
[Detailed explanation of the bug]

Reproduction Steps:
1. [Step 1]
2. [Step 2]
3. [Observe crash/behavior]

Impact:
[What an attacker can do with this]

Proof of Concept:
[Minimal code to reproduce]

Suggested Fix:
[Your recommendation]
EOF

# ─────────────────────────────────────────────
# STEP 3: Responsible disclosure
# ─────────────────────────────────────────────
# 1. Find security contact:
#    → security@vendor.com
#    → HackerOne/Bugcrowd program
#    → security.txt: https://vendor.com/.well-known/security.txt
#    → PSIRT (Product Security Incident Response Team)

# 2. Send encrypted report (PGP preferred):
gpg --import vendor_pgp_key.asc
gpg --encrypt --recipient security@vendor.com report.txt
mutt -a encrypted_report.txt.asc -- security@vendor.com

# 3. Set timeline (90-day standard):
# Day 0:   Report sent to vendor
# Day 7:   Follow up if no response
# Day 30:  Vendor acknowledges + working on fix
# Day 90:  Publish regardless (responsible disclosure)
# OR: Coordinate with vendor on publish date

# ─────────────────────────────────────────────
# STEP 4: CVE Request
# ─────────────────────────────────────────────
# Option A: Via CERT/CC:
# https://www.kb.cert.org/vuls/report/

# Option B: Via Mitre directly:
# https://cveform.mitre.org/

# Option C: Via CNA (CVE Numbering Authority):
# Many major vendors (Google, Microsoft, Apple) are CNAs
# → They assign CVEs for vulnerabilities in their products

# Option D: Bug bounty (HackerOne, Bugcrowd):
# → They handle CVE coordination for many programs!

# ─────────────────────────────────────────────
# STEP 5: Public disclosure blog post
# ─────────────────────────────────────────────
# After patch released:
# • Technical blog post
# • CVE reference
# • PoC/exploit code (after patch)
# • Timeline of disclosure
# → Builds your reputation as researcher!

# INCENTIVES:
# Bug Bounty ranges:
# • Google: $100 - $31,337
# • Microsoft: $500 - $100,000
# • Apple: up to $1,000,000 (for full iOS chain!)
# • Pwn2Own contest: $250K - $1M per chain
# • Zerodium (broker): up to $2.5M (iPhone 0-click)

echo "CVE submission resources:"
echo "→ https://cveform.mitre.org/"
echo "→ https://www.kb.cert.org/"
echo "→ https://hackerone.com/directory"
echo "→ https://bugcrowd.com/programs"
echo "→ https://www.immunefi.com/ (Web3)"
```

---

## ✅ চেকলিস্ট

- [ ] একটি open-source প্রোজেক্টের security commit diff করেছি
- [ ] Code audit grep pattern দিয়ে একটি project scan করেছি
- [ ] AFL++ দিয়ে targeted fuzzing campaign run করেছি
- [ ] Crash triage script দিয়ে crashes analyze করেছি
- [ ] libFuzzer harness লিখেছি
- [ ] CVE submission process বুঝেছি
- [ ] Responsible disclosure timeline বুঝেছি
- [ ] Bug bounty program research করেছি (HackerOne/Bugcrowd)
