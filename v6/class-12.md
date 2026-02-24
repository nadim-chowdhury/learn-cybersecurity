# ক্লাস ১২: Fuzzing with AFL++ & libFuzzer — Binary Fuzzing, Coverage, Triage 🐛

> **লেভেল:** Expert | **সময়:** ৮ ঘণ্টা | **পূর্বশর্ত:** C/C++ basics, Linux, GDB

---

## 🎯 এই ক্লাসে যা শিখব

- Fuzzing কী ও কী কী bugs খোঁজা যায়
- AFL++ setup ও basic fuzzing
- Instrumentation: compile-time vs binary
- Corpus creation ও minimization
- Coverage-guided fuzzing deep dive
- libFuzzer (LLVM)
- Sanitizers: AddressSanitizer, UBSan, MemorySanitizer
- Crash triage ও analysis
- Fuzzing real targets (image libs, parsers)
- Web fuzzing: wfuzz, ffuf deep dive

---

## 🎯 What is Fuzzing?

```
Fuzzing = Automatic random/mutated input generation to find crashes!

Bug types fuzzing finds:
• Buffer Overflows → read/write OOB → RCE or crash
• Use-After-Free → dangling pointer dereference → RCE
• Null Pointer Dereference → crash
• Integer Overflow/Underflow → logic errors
• Format String bugs → RCE
• Memory Leaks → DoS
• Logic Errors → incorrect behavior

Fuzzing types:
• Dumb fuzzing: completely random input
• Mutation-based: mutate valid input
• Generation-based: generate from grammar/spec
• Coverage-guided: mutate based on code coverage (AFL++)
```

---

## 🔧 AFL++ Setup & Basic Fuzzing

```bash
# ══════════════════════════════════════
# INSTALLATION
# ══════════════════════════════════════
sudo apt install -y git build-essential clang llvm

git clone https://github.com/AFLplusplus/AFLplusplus
cd AFLplusplus
make distrib
sudo make install

# Verify:
afl-fuzz --help

# ══════════════════════════════════════
# COMPILE TARGET WITH AFL INSTRUMENTATION
# ══════════════════════════════════════
# Target: vulnerable program
cat > vuln.c << 'C'
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

void parse_input(char *data, int len) {
    char buf[64];

    if (len > 3 && data[0] == 'F' && data[1] == 'U' && data[2] == 'Z') {
        // Hidden path only AFL will find!
        if (data[3] == 'Z') {
            // Buffer overflow!
            memcpy(buf, data, len);  // BUG: no bounds check!
        }
    }
}

int main(int argc, char *argv[]) {
    FILE *f = fopen(argv[1], "rb");
    if (!f) return 1;

    fseek(f, 0, SEEK_END);
    int len = ftell(f);
    rewind(f);

    char *data = malloc(len + 1);
    fread(data, 1, len, f);
    fclose(f);

    parse_input(data, len);
    free(data);
    return 0;
}
C

# Compile WITH AFL instrumentation:
AFL_USE_ASAN=1 afl-cc -o vuln_fuzz vuln.c
# ASAN = AddressSanitizer: detects OOB reads/writes!

# ══════════════════════════════════════
# CREATE CORPUS (SEED FILES)
# ══════════════════════════════════════
mkdir corpus
echo "test" > corpus/seed1.txt
echo "FUZZ" > corpus/seed2.txt
echo "hello world" > corpus/seed3.txt
# Good seeds = valid inputs similar to what target expects!
# More diverse seeds = better coverage!

# ══════════════════════════════════════
# START FUZZING!
# ══════════════════════════════════════
afl-fuzz \
    -i corpus/ \           # input corpus directory
    -o findings/ \         # output directory (crashes, hangs)
    -- ./vuln_fuzz @@      # @@ = replace with mutated input file

# AFL++ UI shows:
# - Total execs, exec speed
# - Coverage: paths found
# - Crashes: files that crashed!
# - Hangs: files that timed out

# Watch for:
# "saved crashes" → BUG FOUND!
ls findings/default/crashes/
```

---

## 📊 Coverage-Guided Fuzzing Deep Dive

```bash
# ══════════════════════════════════════
# HOW AFL++ FINDS BUGS
# ══════════════════════════════════════
# 1. Compile program with instrumentation (add coverage bitmap tracking)
# 2. Run seed input → record which code paths executed (bitmap)
# 3. Mutate input → if NEW code path found → save input to corpus
# 4. Repeat → gradually explore ALL code paths!
# 5. If crash → save to crashes/ directory!

# Mutations AFL++ performs:
# - Bit flips (1, 2, 4 bits)
# - Byte flips (1, 2, 4, 8 bytes)
# - Known integers (0, 1, -1, INT_MAX, etc.)
# - Block operations (delete, clone, overwrite)
# - Splice (combine two corpus inputs)

# ══════════════════════════════════════
# AFL++ OPTIMIZATION
# ══════════════════════════════════════
# 1. Use RAM disk for speed:
sudo mount -t tmpfs -o size=4G tmpfs /tmp/afl_ram
afl-fuzz -i corpus/ -o /tmp/afl_ram/findings/ -- ./target @@

# 2. Parallel fuzzing (use all CPU cores!):
# Master instance:
afl-fuzz -i corpus/ -o findings/ -M master -- ./target @@
# Slave instances (one per core):
afl-fuzz -i corpus/ -o findings/ -S slave1 -- ./target @@
afl-fuzz -i corpus/ -o findings/ -S slave2 -- ./target @@
afl-fuzz -i corpus/ -o findings/ -S slave3 -- ./target @@

# 3. Corpus minimization (remove redundant seeds):
afl-cmin -i corpus/ -o corpus_min/ -- ./target @@
afl-tmin -i crash.bin -o crash_min.bin -m none -- ./target @@

# 4. Enable custom mutators:
# Python mutator for protocol-aware fuzzing:
cat > custom_mutator.py << 'PY'
def fuzz(buf, add_buf, max_size):
    """Custom mutation for structured input"""
    import struct, random

    out = bytearray(buf)

    # Always start with "FUZZ" magic:
    if len(out) >= 4:
        out[0:4] = b"FUZZ"

    # Random mutation of rest:
    if len(out) > 4:
        idx = random.randint(4, len(out) - 1)
        out[idx] = random.randint(0, 255)

    return bytes(out)
PY
AFL_CUSTOM_MUTATOR_LIBRARY=/path/to/custom_mutator.py \
    afl-fuzz -i corpus/ -o findings/ -- ./target @@

# ══════════════════════════════════════
# BINARY-ONLY FUZZING (no source code)
# ══════════════════════════════════════
# When you can't recompile (closed source binary):

# Method 1: QEMU mode (slower but works on any binary):
afl-fuzz -Q -i corpus/ -o findings/ -- ./closed_source_binary @@

# Method 2: Frida mode (hook functions):
afl-fuzz -O -i corpus/ -o findings/ -- ./target @@

# Method 3: Unicorn mode (emulation):
# For embedded firmware fuzzing!

# ══════════════════════════════════════
# REAL TARGET: LIBPNG FUZZING
# ══════════════════════════════════════
# Let's fuzz image parsing (real bug class!):
sudo apt install libpng-dev

cat > fuzz_png.c << 'C'
#include <stdio.h>
#include <stdlib.h>
#include <png.h>

void fuzz_input(const uint8_t *data, size_t size) {
    png_image image = {0};
    image.version = PNG_IMAGE_VERSION;

    // Try to parse PNG:
    if (png_image_begin_read_from_memory(&image, data, size)) {
        size_t buf_size = PNG_IMAGE_SIZE(image);
        uint8_t *buffer = malloc(buf_size);
        if (buffer) {
            png_image_finish_read(&image, NULL, buffer, 0, NULL);
            free(buffer);
        }
    }
    png_image_free(&image);
}

int main(int argc, char **argv) {
    FILE *f = fopen(argv[1], "rb");
    if (!f) return 1;

    fseek(f, 0, SEEK_END);
    size_t size = ftell(f);
    rewind(f);
    uint8_t *data = malloc(size);
    fread(data, 1, size, f);
    fclose(f);

    fuzz_input(data, size);
    free(data);
    return 0;
}
C

AFL_USE_ASAN=1 afl-cc -o fuzz_png fuzz_png.c -lpng

# Seed corpus: collect real PNG files:
mkdir png_corpus
# Download small PNG files
wget -q "https://www.gstatic.com/webp/gallery/1.png" -O png_corpus/test.png

afl-fuzz -i png_corpus/ -o png_findings/ -- ./fuzz_png @@
```

---

## 🔬 Crash Triage & Analysis

```bash
# ══════════════════════════════════════
# REPRODUCUCE CRASH
# ══════════════════════════════════════
# AFL found a crash in: findings/default/crashes/id:000000,sig:11,...

# Reproduce with ASAN:
./target_with_asan ./findings/default/crashes/id:000000
# ASAN output:
# =================================================================
# ==12345==ERROR: AddressSanitizer: heap-buffer-overflow on address...
# READ of size 4 at 0x... thread T0
# #0 parse_input vuln.c:12
# #1 main vuln.c:28

# ══════════════════════════════════════
# GDB ANALYSIS
# ══════════════════════════════════════
# Compile with debug symbols:
gcc -g -o target_debug target.c

# Run in GDB:
gdb ./target_debug
(gdb) run ./crash_input.bin
# → Segmentation fault

(gdb) bt        # backtrace (call stack at crash)
(gdb) info registers
(gdb) x/32xw $rsp  # examine stack
(gdb) x/32xw $rdi  # examine registers

# With PEDA (auto-context display):
gdb -ex "source /path/to/peda.py" ./target
(gdb) checksec    # security features
(gdb) pattern create 200  # create De Bruijn pattern
(gdb) run
(gdb) pattern offset $eip  # find offset

# ══════════════════════════════════════
# SANITIZERS
# ══════════════════════════════════════
# AddressSanitizer (ASAN): heap/stack OOB, UAF, double-free:
gcc -fsanitize=address -o target_asan target.c
./target_asan crashinput

# UBSanitizer: undefined behavior (integer overflow, null deref):
gcc -fsanitize=undefined -o target_ubsan target.c

# MemorySanitizer: uninitialized memory reads:
clang -fsanitize=memory -o target_msan target.c

# Combine in AFL++:
AFL_USE_ASAN=1 AFL_USE_UBSAN=1 afl-cc -o target_all target.c
```

---

## 🌐 Web Fuzzing: ffuf & wfuzz

```bash
# ══════════════════════════════════════
# FFUF (FAST WEB FUZZER)
# ══════════════════════════════════════
# Directory/file discovery:
ffuf -u https://target.com/FUZZ \
    -w /usr/share/wordlists/dirb/common.txt \
    -t 100 \           # threads
    -timeout 10 \
    -fc 404,301,302 \  # filter status codes
    -fs 0              # filter by response size

# Parameter fuzzing:
ffuf -u "https://target.com/search?FUZZ=test" \
    -w params.txt -fc 404

# Value fuzzing:
ffuf -u "https://target.com/search?id=FUZZ" \
    -w /usr/share/wordlists/SecLists/Fuzzing/LFI/LFI-Jhaddix.txt \
    -fw 42  # filter by word count

# POST body fuzzing:
ffuf -u https://target.com/login \
    -X POST \
    -d "username=admin&password=FUZZ" \
    -H "Content-Type: application/x-www-form-urlencoded" \
    -w rockyou.txt \
    -fc 200          # 200 = wrong password, filter it

# Header fuzzing:
ffuf -u https://target.com/ \
    -H "X-Forwarded-For: FUZZ" \
    -w /usr/share/wordlists/SecLists/Fuzzing/SSRF-Bypasses.txt

# Multi-position fuzzing (username + password):
ffuf -u https://target.com/login \
    -X POST \
    -d "user=USER_W&pass=PASS_W" \
    -w users.txt:USER_W \
    -w passwords.txt:PASS_W \
    -mode clusterbomb \
    -fc 200

# ══════════════════════════════════════
# WFUZZ
# ══════════════════════════════════════
# Web application fuzzer with more complex filters:
wfuzz -c -z file,/usr/share/wordlists/dirb/common.txt \
    --hc 404 \
    https://target.com/FUZZ

# Recursive fuzzing:
wfuzz -c -R 2 -z file,common.txt --hc 404 \
    https://target.com/FUZZ

# Multiple injection points:
wfuzz -c -z file,users.txt -z file,pass.txt \
    --hc 200 \
    -d "user=FUZZ&pass=FUZ2Z" \
    https://target.com/login
```

---

## 🎩 Pro Tips

```bash
# Tip 1: AFL++ with dictionaries = much better coverage
# Use token dictionary for structured formats:
afl-fuzz -i corpus/ -o findings/ -x /usr/share/afl/dictionaries/http.dict -- ./target @@

# Tip 2: Persistent mode = 10-100x faster
# Instead of exec per input, loop inside one process!
# Requires minor code changes: AFL_LOOP(1000)

# Tip 3: Trophies! Real bugs found via fuzzing:
# - OpenSSL Heartbleed (hand-written but fuzzing would catch it)
# - ImageMagick bugs
# - PHP/Python interpreter bugs
# - Firefox renderer bugs, libxml2, zlib, ...

# Tip 4: OSS-Fuzz (Google's continuous fuzzing)
# Google fuzzes open-source projects continuously!
# Submit your project → free fuzzing!
# https://github.com/google/oss-fuzz

# Tip 5: Honggfuzz for coverage feedback
go install github.com/google/honggfuzz/...
# Alternative to AFL++, often finds different bugs!

# Tip 6: Corpus from real traffic
# mitmproxy → intercept real app traffic → extract inputs → use as corpus!
mitmdump -w corpus.mitm
# Convert to files for AFL++
```

---

## ✅ চেকলিস্ট

- [ ] AFL++ install ও compile করেছি
- [ ] Simple vulnerable C program fuzz করে crash পেয়েছি
- [ ] ASAN দিয়ে crash-এর root cause analyze করেছি
- [ ] Parallel fuzzing (master + slave) সেটআপ করেছি
- [ ] Corpus minimization করেছি afl-cmin দিয়ে
- [ ] GDB দিয়ে crash reproducuce ও backtrace করেছি
- [ ] ffuf দিয়ে web directory + parameter fuzz করেছি
- [ ] libFuzzer mode AFL++ দিয়ে library fuzz করেছি
