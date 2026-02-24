# ক্লাস ০৬: IDA Pro ও Ghidra Mastery — Professional Reverse Engineering 🔬

> **লেভেল:** Master | **প্রয়োজনীয় জ্ঞান:** Assembly, C, বাইনারি ফর্ম্যাট

---

## 🎯 এই ক্লাসে যা শিখবেন

- IDA Pro ও Ghidra পেশাদার ব্যবহার
- Assembly → C pseudo-code পড়া
- Anti-analysis technique bypass
- IDAPython / GhidraScript automation
- Malware static analysis workflow
- Real-world CTF RE approach

---

## ১. Tool তুলনা

| বৈশিষ্ট্য      | IDA Pro         | Ghidra          |
| -------------- | --------------- | --------------- |
| **মূল্য**      | $1,000-$3,000   | ফ্রি (NSA)      |
| **Decompiler** | Hex-Rays (সেরা) | Built-in (ভালো) |
| **Script**     | IDAPython       | Java/Python     |
| **Plugin**     | FLIRT, SigMaker | গুচ্ছ community |
| **Debugger**   | Built-in        | কম শক্তিশালী    |
| **কমিউনিটি**   | বিশাল           | দ্রুত বাড়ছে    |

---

## ২. IDA Pro Workflow

```bash
# IDA Pro ফ্রি সংস্করণ (32-bit, সীমিত)
# IDA Pro trial: hex-rays.com/trials

# বিকল্প: Binary Ninja (ছাত্রদের জন্য সাশ্রয়ী)
# Cutter (Radare2 GUI — ফ্রি)

# Ghidra ইনস্টল (ফ্রি, সম্পূর্ণ):
# 1. ghidra-sre.org থেকে ডাউনলোড
# 2. Java 11+ দরকার: sudo apt install default-jdk
# 3. ./ghidraRun
```

### IDA Pro গুরুত্বপূর্ণ Shortcut

```
N    → Rename (variable/function নাম বদলান)
;    → Comment যোগ করুন
Y    → Type বদলান (pointer, struct ইত্যাদি)
X    → Cross-references (কে কাকে call করে)
Ctrl+F  → Search
G    → Go to address
P    → Create function
Alt+T → Find text in assembly
Space  → Graph view ↔ Text view toggle
F5   → Decompile (Hex-Rays)
F7   → Step into (debugger)
F8   → Step over (debugger)
```

---

## ৩. Assembly → C Pseudo-code পড়া

```asm
; এই assembly code কী করছে? IDA দেখায়:

sub_401000 proc near
  push    ebp
  mov     ebp, esp
  sub     esp, 28h          ; local vars

  mov     eax, [ebp+arg_0]  ; 1st argument
  test    eax, eax           ; arg_0 == 0?
  jnz     short loc_40101A  ; if not zero, jump

  ; if (arg_0 == 0):
  mov     eax, 0FFFFFFFFh   ; return -1
  jmp     short loc_401025

loc_40101A:
  ; else:
  imul    eax, eax, 2       ; result = arg_0 * 2

loc_401025:
  leave
  retn
```

```c
// IDA Hex-Rays decompile → এটা দেখাবে:
int __cdecl sub_401000(int arg_0) {
    if (arg_0 == 0)
        return -1;
    return arg_0 * 2;
}

// আপনার কাজ: N দিয়ে rename করুন
int multiply_or_fail(int value) {
    if (value == 0)
        return -1;
    return value * 2;
}
```

---

## ৪. Anti-Analysis Technique Bypass

### Anti-Debugging

```c
// isDebuggerPresent() চেক বাইপাস করুন
// malware সাধারণত এই checks করে:

// 1. IsDebuggerPresent Windows API
if (IsDebuggerPresent()) { exit(0); }
// → IDA/debugger তে: NOP করুন অথবা return value patch করুন

// 2. ptrace anti-debug (Linux)
if (ptrace(PTRACE_TRACEME, 0, 0, 0) < 0) { exit(0); }
// → IDA তে: jl → jmp বদলান (পরের check bypass)

// 3. Timing check
DWORD tick1 = GetTickCount();
// ... কিছু code ...
DWORD tick2 = GetTickCount();
if (tick2 - tick1 > 1000) { /* debugger detected */ }
// → GetTickCount() NOP করুন বা constant return করুন
```

### Obfuscation Bypass

```python
# IDAPython দিয়ে XOR decode করুন
import idc
import idaapi

def decode_xor_string(addr, length, key):
    """XOR encoded string decode করুন"""
    result = []
    for i in range(length):
        byte = idc.get_wide_byte(addr + i)
        result.append(chr(byte ^ key))
    decoded = ''.join(result)
    idc.set_cmt(addr, f"Decoded: {decoded}", 0)
    return decoded

# সব XOR string খুঁজুন এবং decode করুন
for xref in idautils.DataRefsTo(idc.get_name_ea(0, "encrypted_strings")):
    decode_xor_string(xref, 32, 0x42)
```

```python
# GhidraScript: Auto-rename functions by behavior
# File → Script Manager → New Script

from ghidra.app.script import GhidraScript
from ghidra.program.model.listing import Function

class AutoRename(GhidraScript):
    def run(self):
        fm = currentProgram.getFunctionManager()
        for func in fm.getFunctions(True):
            # Function body analyze করুন
            name = func.getName()
            if name.startswith("FUN_"):
                # Heuristic: যদি socket call থাকে → network_func
                body = func.getBody()
                if self.has_call(func, "socket"):
                    func.setName(f"net_{name}", SourceType.USER_DEFINED)
```

---

## ৫. Struct Definition (Complex Binary Analysis)

```c
// IDA তে custom struct define করুন
// View → Open subviews → Local Types → Insert

// উদাহরণ: Malware config structure
struct MalwareConfig {
    char    c2_server[64];     // +0x00: C2 address
    int     c2_port;           // +0x40
    char    campaign_id[16];   // +0x44
    DWORD   sleep_interval;    // +0x54
    BYTE    encryption_key[32]; // +0x58
    BOOL    use_https;         // +0x78
};  // Total: 0x7C bytes

// IDA তে: Y চেপে pointer type change করুন
// MalwareConfig* config কে ঠিকমতো দেখাবে
```

---

## ৬. FLIRT (Fast Library Identification)

```bash
# Stripped binary এ library function চিনতে FLIRT signatures

# IDA তে:
# File → Load file → FLIRT signature file
# Shift+F5 → Apply signatures

# নিজের signature তৈরি করুন (pelf/sigmake):
pelf libcrypto.a libcrypto.pat   # pattern file
sigmake libcrypto.pat libcrypto.sig  # signature file
# IDA তে load করুন → function নাম চেনা যাবে!

# Online resource: github.com/Maktm/FLIRTDB
```

---

## ৭. Binary Patch করা

```python
# IDA দিয়ে binary patch (anti-analysis bypass):
# Edit → Patch program → Assemble

# উদাহরণ: jz (jump if zero) → jmp (always jump)
# Original: 74 0A (JZ +0x0A)
# Patched:  EB 0A (JMP +0x0A)

# IDAPython দিয়ে:
def patch_bytes(addr, bytes_list):
    for i, b in enumerate(bytes_list):
        idc.patch_byte(addr + i, b)

# Anti-debug bypass:
# IsDebuggerPresent → always return 0
patch_bytes(0x401234, [0x31, 0xC0, 0xC3])  # xor eax,eax; ret

# File → Produce file → Create EXE (patched binary export)
```

---

## ৮. CTF Reverse Engineering Approach

```bash
# RE Challenge approach (step-by-step):

# 1. File type চেক করুন
file challenge
strings challenge | head -50
hexdump -C challenge | head -20

# 2. Dynamic analysis (run করে দেখুন)
strace ./challenge  # syscall trace
ltrace ./challenge  # library call trace

# 3. IDA/Ghidra তে load করুন
# Main function খুঁজুন
# String reference খুঁজুন ("Wrong", "Correct", "flag")

# 4. Crackme approach:
# Input validation function খুঁজুন
# Key comparison আছে কি দেখুন
# Anti-debug bypass করুন
# Keygen লিখুন

# 5. Automation:
# angr দিয়ে symbolic execution:
pip3 install angr

import angr, claripy

proj = angr.Project("./challenge", auto_load_libs=False)
input_len = 16
flag = claripy.BVS("flag", 8 * input_len)

state = proj.factory.entry_state(stdin=flag)
simgr = proj.factory.simulation_manager(state)

# "Correct!" → find, "Wrong" → avoid
simgr.explore(find=0x4012a0, avoid=0x4012b0)
print(simgr.found[0].posix.dumps(0))  # Flag!
```

---

## ৯. Ghidra Advanced Features

```java
// GhidraScript: Function call graph তৈরি করুন
// দেখুন কোন function কোথায় call হয়

import ghidra.app.script.GhidraScript;
import ghidra.program.model.listing.*;
import ghidra.program.model.symbol.*;

public class CallGraphAnalyzer extends GhidraScript {
    public void run() throws Exception {
        Function mainFunc = getGlobalFunctions("main").get(0);
        printCallTree(mainFunc, 0);
    }

    private void printCallTree(Function func, int depth) {
        String indent = "  ".repeat(depth);
        println(indent + func.getName() + " @ " + func.getEntryPoint());

        for (Reference ref : func.getBody().getMinAddress()....) {
            // called functions iterate করুন
        }
    }
}
```

---

## ✅ চেকলিস্ট

- [ ] Ghidra দিয়ে binary analyze করতে পারি
- [ ] Assembly → C pseudo-code পড়তে পারি
- [ ] IDA shortcut ব্যবহার করতে পারি
- [ ] Anti-debugging bypass করতে পারি
- [ ] Custom struct define করেছি IDA তে
- [ ] XOR decoded string খুঁজে পেয়েছি
- [ ] Patched binary তৈরি করেছি
- [ ] angr দিয়ে CTF solve করেছি

---

[⬅️ Class 05: Kernel LPE](class-05.md) | [🏠 হোম](README.md) | [➡️ Class 07: Windows Internals](class-07.md)
