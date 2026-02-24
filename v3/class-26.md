# ক্লাস ২৬: Fuzzing ও Vulnerability Discovery — Zero-Day Research 🎯

> **লেভেল:** Elite | **প্রয়োজনীয় জ্ঞান:** C/C++, Assembly, Debugging

---

## 🎯 এই ক্লাসে যা শিখবেন

- Fuzzing fundamentals (mutation, generation-based)
- AFL++ দিয়ে binary fuzzing
- LibFuzzer (in-process fuzzing)
- Coverage-guided fuzzing
- Crash triage ও root cause analysis
- Protocol fuzzing

---

## ১. Fuzzing কী?

```
Fuzzing = random/semi-random input দিয়ে program crash করান
Crash = potential vulnerability!

Types:
├── Dumb fuzzing: random bytes → inefficient
├── Mutation-based: valid input এ mutate করুন
├── Generation-based: template থেকে valid input তৈরি
└── Coverage-guided: code coverage maximize করুন (সেরা!)

Coverage-guided fuzzing:
- Program কে instrument করুন (compile time)
- কোন code path cover হচ্ছে track করুন
- নতুন path cover করে এমন input → corpus এ রাখুন
- এই input এ mutate করুন → আরো নতুন path!
```

---

## ২. AFL++ Setup ও Usage

```bash
# AFL++ (American Fuzzy Lop plus plus) — সেরা fuzzer
# github.com/AFLplusplus/AFLplusplus

# ─── Installation ────────────────────────────────────────
git clone https://github.com/AFLplusplus/AFLplusplus
cd AFLplusplus
make distrib
sudo make install

# ─── Target Compile (AFL instrumentation সহ) ─────────────
# C target:
afl-cc -o target_fuzz target.c -ggdb3 -O0

# অথবা existing Makefile প্রজেক্ট:
CC=afl-cc CXX=afl-c++ ./configure
make -j$(nproc)

# ─── Input Corpus ─────────────────────────────────────────
mkdir -p fuzz_in fuzz_out
echo "valid_input" > fuzz_in/seed1
echo "another_valid" > fuzz_in/seed2

# ─── Fuzzing শুরু করুন ───────────────────────────────────
afl-fuzz -i fuzz_in -o fuzz_out -- ./target_fuzz @@
# @@  = AFL যেখানে input file path রাখবে

# Multiple cores (parallel fuzzing):
# Master:
afl-fuzz -i fuzz_in -o fuzz_out -M master -- ./target_fuzz @@
# Slave 1-3:
afl-fuzz -i fuzz_in -o fuzz_out -S slave1 -- ./target_fuzz @@
afl-fuzz -i fuzz_in -o fuzz_out -S slave2 -- ./target_fuzz @@

# ─── Advanced Mode: stdin fuzzing ────────────────────────
afl-fuzz -i fuzz_in -o fuzz_out -- ./target_fuzz
# (target reads from stdin)
```

---

## ৩. Crash Analysis

```bash
# ─── Crash খুঁজুন ────────────────────────────────────────
ls fuzz_out/master/crashes/
ls fuzz_out/master/hangs/

# Crash reproduce করুন:
./target_fuzz < fuzz_out/master/crashes/id:000000

# ─── GDB দিয়ে crash analyze ──────────────────────────────
gdb ./target_fuzz
(gdb) run < fuzz_out/master/crashes/id:000000
(gdb) bt   # backtrace
(gdb) info registers
(gdb) x/20x $rsp   # stack দেখুন

# ─── AddressSanitizer (ASAN) — detailed crash info ────────
# ASAN দিয়ে compile করুন:
afl-cc -fsanitize=address -o target_asan target.c
./target_asan < crash_input

# Output:
# =================================================================
# ERROR: AddressSanitizer: stack-buffer-overflow on address 0x...
# WRITE of size 1 at 0x... thread T0
# #0 vulnerable_func /path/target.c:42
# ...

# ─── Triage: unique crashes ───────────────────────────────
# afl-collect:
afl-collect fuzz_out/master triage -- ./target_asan @@

# Crash uniqueness (exploitability):
# exploitable (GDB plugin):
# github.com/jfoote/exploitable
gdb ./target_fuzz -ex "run < crash" -ex "exploitable"
```

---

## ৪. LibFuzzer — In-Process Fuzzing

```c
// libfuzzer_target.c — LibFuzzer target তৈরি করুন
#include <stdint.h>
#include <stddef.h>
#include <string.h>

// vulnerable function (এটি fuzz করব):
void process_input(const uint8_t *data, size_t size) {
    char buf[32];
    if (size > 0 && size <= 32) {
        memcpy(buf, data, size);  // safe
    } else if (size > 32) {
        memcpy(buf, data, size);  // ❌ buffer overflow!
    }
}

// LibFuzzer entry point (এই function কে fuzz'ই করে):
extern "C" int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size) {
    process_input(data, size);
    return 0;  // crash না করলে 0
}
```

```bash
# Compile LibFuzzer target:
clang -fsanitize=fuzzer,address -o fuzz_target libfuzzer_target.c

# Run:
mkdir corpus
./fuzz_target corpus/  # corpus dir তে inputs store হবে

# Options:
./fuzz_target corpus/ -max_len=1000 -timeout=5 -jobs=4 -workers=4

# Interesting corpus দিয়ে শুরু করুন:
./fuzz_target corpus/ seed_input/
```

---

## ৫. Protocol Fuzzing — Boofuzz

```python
#!/usr/bin/env python3
# boofuzz_http.py — HTTP protocol fuzzer
from boofuzz import *

def main():
    target = Target(connection=TCPSocketConnection("target.com", 80))
    session = Session(target=target)

    # HTTP request template:
    s_initialize(name="HTTP_GET")

    with s_block("Request"):
        s_group("Method", ["GET", "POST", "PUT", "DELETE"])
        s_delim(" ")
        s_string("/api/endpoint", name="URI")
        s_delim(" ")
        s_static("HTTP/1.1\r\n")

        with s_block("Headers"):
            s_static("Host: target.com\r\n")
            s_static("Content-Length: ")
            s_size("Body", output_format="ascii")
            s_static("\r\n\r\n")

        with s_block("Body"):
            s_string('{"user": "', name="user_param")
            s_string("admin", name="user_value", fuzzable=True)
            s_string('"}\r\n')

    session.connect(s_get("HTTP_GET"))
    session.fuzz()

main()

# Custom network fuzzer:
import socket, random

def fuzz_server(host, port, iterations=10000):
    for i in range(iterations):
        try:
            s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
            s.connect((host, port))

            # Random payload:
            payload = bytes(random.randint(0, 255) for _ in range(random.randint(1, 1000)))
            s.send(payload)
            response = s.recv(1024)
            s.close()
        except Exception as e:
            print(f"[!] Iteration {i}: {e}")  # potential crash!

fuzz_server("target.com", 8080)
```

---

## ৬. Symbolic Execution — KLEE

```bash
# Symbolic Execution = সব possible path explore করুন
# KLEE — LLVM-based symbolic executor

# ─── KLEE Installation ────────────────────────────────────
# Docker দিয়ে:
docker run --rm -ti --ulimit='stack=-1:-1' klee/klee

# ─── Target Prepare ───────────────────────────────────────
# target.c:
cat > target.c << 'EOF'
#include "klee/klee.h"
#include <stdio.h>

int vuln(int x, int y) {
    if (x > 100) {
        if (y < x * 2) {
            // path: x>100 and y < 2x → crash!
            int arr[10];
            return arr[x];  // out of bounds!
        }
    }
    return 0;
}

int main() {
    int x, y;
    klee_make_symbolic(&x, sizeof(x), "x");  // symbolic input!
    klee_make_symbolic(&y, sizeof(y), "y");
    return vuln(x, y);
}
EOF

# LLVM bitcode compile:
clang -I /usr/include/klee -emit-llvm -c -g target.c -o target.bc

# KLEE run:
klee target.bc

# Results:
ls klee-last/
# test000001.ktest  → input that exercises path
# test000002.ktest.err  → crash input!
ktest-tool klee-last/test000001.ktest.err  # crash input দেখুন

# Replay:
KTEST_FILE=klee-last/test000001.ktest.err ./target
```

---

## ৭. Zero-Day Discovery Methodology

```
Structured Approach to Finding 0days:

1. Target Selection:
   ├── High value: browsers, OS, server software
   ├── Attack surface: file parsers, network daemons
   ├── Unpopular but deployed: NAS firmware, VPN
   └── New software (less audited)

2. Attack Surface Mapping:
   ├── Input points: files, network, env vars, UI
   ├── Trust boundaries: kernel→user, guest→host
   └── Security-sensitive code: auth, crypto, memory

3. Code Audit:
   ├── Dangerous functions: strcpy, gets, sprintf
   ├── Integer overflow: size calculations
   ├── Use-after-free: free() followed by use
   └── Type confusion: casts between types

4. Fuzzing:
   ├── Coverage-guided (AFL++, libfuzzer)
   ├── Structured input (Boofuzz, Protocol-specific)
   └── Differential fuzzing (compare behaviors)

5. Manual Analysis:
   ├── IDA Pro / Ghidra → code review
   ├── Follow data flow → taint analysis
   └── Variant analysis → similar bugs

6. POC Development:
   ├── Crash → stable reproducer
   ├── Determine exploitability
   └── CVSS score estimation

7. Responsible Disclosure:
   ├── Vendor contact
   ├── CVE request
   └── Bug Bounty claim (if applicable)

Resources:
├── http://fuzzing.info/
├── github.com/secfigo/Awesome-Fuzzing
└── https://academy.fuzzinglabs.com/
```

---

## ✅ চেকলিস্ট

- [ ] AFL++ দিয়ে একটি program fuzz করেছি
- [ ] Crash reproduce করে GDB তে analyze করেছি
- [ ] ASAN দিয়ে crash details পেয়েছি
- [ ] LibFuzzer target লিখেছি
- [ ] Boofuzz দিয়ে protocol fuzz করেছি
- [ ] KLEE symbolic execution চালিয়েছি
- [ ] CVE report format বুঝি
- [ ] FuzzingLabs challenge করেছি

---

[⬅️ Class 25: Cryptography](class-25.md) | [🏠 হোম](README.md) | [➡️ Class 27: CVE Writing ও Exploit Dev](class-27.md)
