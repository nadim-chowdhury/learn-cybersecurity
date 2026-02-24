# ক্লাস ২৫: Vulnerability Research Methodology — Patch Diffing, 1-Day Exploit 🔬

> **লেভেল:** God-Mode | **পূর্বশর্ত:** Reverse engineering, debugging, exploit dev

---

## 🎯 এই ক্লাসে যা শিখব

- Vulnerability research lifecycle
- Static ও dynamic analysis
- Patch diffing → 1-day exploits
- Fuzzing-driven bug discovery
- Root cause analysis (RCA)
- PoC development methodology
- CVE submission ও bug bounty strategy

---

## 🗺️ Vuln Research Lifecycle

```
Target Selection → Attack Surface Mapping
      ↓
Static Analysis → Decompilation / Code Review
      ↓
Dynamic Analysis → Fuzzing, Tracing, Debugging
      ↓
Bug Discovery → Crash / Anomaly
      ↓
Root Cause Analysis → Vulnerability Type
      ↓
Exploitability Analysis → Weaponizable?
      ↓
PoC Development → Reliable exploit
      ↓
Reporting → CVE / Bug Bounty / Disclosure
```

---

## 🔬 Static Analysis (Ghidra Script)

```python
# Ghidra Script — Find dangerous function calls
# Ghidra → Script Manager → New Script

DANGEROUS_FUNCS = [
    "strcpy", "strcat", "sprintf", "gets", "scanf",
    "memcpy", "system", "exec", "popen",
    "printf", "fprintf",
]

for func_name in DANGEROUS_FUNCS:
    symbols = getSymbols(func_name, None)
    for sym in symbols:
        refs = getReferencesTo(sym.getAddress())
        for ref in refs:
            func = getFunctionContaining(ref.getFromAddress())
            if func:
                print(f"[!] {func_name}() in {func.getName()} @ {ref.getFromAddress()}")
```

```bash
# Ghidra headless analysis
ghidra_10.x/support/analyzeHeadless \
    /tmp/proj MyProject \
    -import /path/to/binary \
    -postScript FindDangerous.py \
    -scriptlog /tmp/out.log

# IDA Python: find all xrefs to strcpy
import idautils, idc, idaapi

ea = idc.get_name_ea_simple("strcpy")
for xref in idautils.CodeRefsTo(ea, 0):
    func = idaapi.get_func(xref)
    if func:
        print(f"strcpy @ {hex(xref)} in {idc.get_func_name(func.start_ea)}")
```

---

## 🐛 Coverage-Guided Fuzzing (AFL++)

```bash
# Install AFL++
apt-get install -y afl++

# Compile with instrumentation
afl-clang-fast -o target_afl target.c

# Create seed corpus
mkdir corpus/
echo "valid_input" > corpus/seed1

# Single-core fuzzing
afl-fuzz -i corpus/ -o findings/ -- ./target_afl @@

# Multi-core (master + slaves)
afl-fuzz -M master -i corpus/ -o findings/ -- ./target_afl @@
afl-fuzz -S slave1 -i corpus/ -o findings/ -- ./target_afl @@

# LibFuzzer
clang -g -fsanitize=fuzzer,address -o fuzzer harness.c target.c
./fuzzer -max_len=65536 -timeout=30 corpus/

# Analyze crashes
ls findings/default/crashes/
afl-tmin -i findings/default/crashes/id:* -o minimized -- ./target_afl @@
```

---

## 🔍 Patch Diffing → 1-Day Exploit

```bash
# Step 1: Monitor vendor security advisories
# NVD: https://nvd.nist.gov
# GitHub: https://github.com/{vendor}/{repo}/security/advisories

# Step 2: Find the fixing commit
git log --oneline --grep="CVE-2024" --grep="security" --all-match
git log --since="2024-01-01" --oneline -- src/vulnerable_module/

# Step 3: Diff the patch
VULN_SHA="abc123"
PATCH_SHA="def456"
git diff ${VULN_SHA} ${PATCH_SHA} -- src/

# What to look for in diffs:
# + if (index >= length) return;       ← bounds check added
# + if (!ptr) return NULL;             ← null check added
# - int size = user_input;             ← type change (signed→unsigned)
# + size_t size = user_input;

# Step 4: Checkout vulnerable version & build
git checkout ${VULN_SHA}
./configure && make -j$(nproc)

# Step 5: Write PoC targeting removed check
# (reverse-engineer what the patch fixed → trigger that exact condition)
```

```python
#!/usr/bin/env python3
"""Root Cause Analysis: ASAN output parser"""

import re
import subprocess

VULN_PATTERNS = {
    "heap_overflow":    r"heap-buffer-overflow",
    "stack_overflow":   r"stack-buffer-overflow",
    "use_after_free":   r"heap-use-after-free",
    "null_deref":       r"SEGV on unknown address 0x0+\b",
    "integer_overflow": r"(signed|unsigned)-integer-overflow",
    "format_string":    r"format-string",
}

def analyze_crash(binary: str, crash_file: str) -> dict:
    env = {"ASAN_OPTIONS": "detect_leaks=0:abort_on_error=0"}
    result = subprocess.run(
        [binary, crash_file],
        capture_output=True, text=True,
        env=env, timeout=30
    )

    asan = result.stderr
    vuln_type = "unknown"
    for vtype, pattern in VULN_PATTERNS.items():
        if re.search(pattern, asan, re.IGNORECASE):
            vuln_type = vtype
            break

    addr = re.search(r"0x[0-9a-f]+", asan)
    stack = re.findall(r"#\d+\s+0x[0-9a-f]+\s+in\s+\S+", asan)[:8]

    return {
        "crashed": result.returncode != 0,
        "vuln_type": vuln_type,
        "address": addr.group() if addr else None,
        "stack_trace": stack,
    }

# Triage all crashes from AFL
from pathlib import Path
for crash in sorted(Path("findings/default/crashes").glob("id:*")):
    r = analyze_crash("./target_afl", str(crash))
    if r["crashed"]:
        print(f"[{r['vuln_type']:20s}] {crash.name} @ {r['address']}")
        for frame in r["stack_trace"]:
            print(f"    {frame}")
```

---

## 📝 CVE Submission & Bug Bounty

```
## Vulnerability Report Format

**Title**: [Component] [Version] — [Type] leads to [Impact]
**CVE**: Pending / CVE-YYYY-NNNNN
**CVSS**: 9.8 (Critical)
**Affected**: <= 1.2.3   |   Fixed: 1.2.4

### Summary
One paragraph describing the vulnerability.

### Technical Details
Root cause, vulnerable code snippet, triggering conditions.

### Proof of Concept
Step-by-step reproduction + PoC code/script.

### Impact
(e.g.) Unauthenticated remote code execution as root.

### Remediation
Recommended fix or workaround.

### Timeline
2024-01-01: Discovered
2024-01-02: Vendor notified (security@vendor.com)
2024-04-01: 90-day deadline
2024-04-15: Patch released (coordinated)
2024-04-16: Public disclosure
```

---

## 🛠️ Research Toolkit

| Tool                  | ব্যবহার                            |
| --------------------- | ---------------------------------- |
| **Ghidra / IDA Pro**  | Disassembly, decompilation         |
| **Binary Ninja**      | Modern RE platform                 |
| **WinDbg + TTD**      | Windows kernel / time-travel debug |
| **GDB + pwndbg**      | Linux exploit debugging            |
| **Frida**             | Dynamic instrumentation            |
| **AFL++ / LibFuzzer** | Coverage-guided fuzzing            |
| **ASAN/UBSAN**        | Memory error detection             |
| **BinDiff**           | Binary patch diffing               |
| **pwntools**          | CTF/exploit scripting              |
| **ROPgadget**         | ROP chain building                 |

---

## ✅ চেকলিস্ট

- [ ] Ghidra/IDA দিয়ে binary reverse করেছি
- [ ] AFL++ fuzzing campaign চালিয়েছি
- [ ] Crash triage ও ASAN output parse করতে পারি
- [ ] Patch diff করে vulnerable code identify করেছি
- [ ] PoC exploit develop করেছি (lab environment)
- [ ] CVSS score calculate করতে পারি
- [ ] Responsible disclosure timeline জানি
- [ ] Bug bounty platform-এ scope বুঝেছি
