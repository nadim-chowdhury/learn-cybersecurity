# ক্লাস ২৫: Reverse Engineering — Ghidra, GDB, x86/x64, Cracking, Anti-RE 🔬

> **লেভেল:** Advanced | **সময়:** ৬ ঘণ্টা | **পূর্বশর্ত:** C programming, Assembly basics

---

## 🎯 এই ক্লাসে যা শিখব

- Assembly language basics (x86/x64)
- Static analysis: Ghidra, IDA Free, Radare2
- Dynamic analysis: GDB, pwndbg, x64dbg
- Binary format (ELF, PE)
- License cracking methodology
- Anti-reverse engineering techniques
- Packed executables (UPX)
- Practical RE challenges

---

## 📖 Assembly Language Essentials

```asm
; ══════════════════════════════════════
; x86-64 REGISTERS
; ══════════════════════════════════════
; 64-bit  32-bit  16-bit  8-bit
; rax     eax     ax      al/ah   (accumulator, return value)
; rbx     ebx     bx      bl/bh   (base)
; rcx     ecx     cx      cl/ch   (counter, 4th arg)
; rdx     edx     dx      dl/dh   (data, 3rd arg)
; rsi     esi     si      sil     (source index, 2nd arg)
; rdi     edi     di      dil     (destination index, 1st arg)
; rsp     esp     sp      spl     (stack pointer)
; rbp     ebp     bp      bpl     (base pointer)
; r8-r15                          (additional: 5th-8th args)

; Calling convention (Linux x64 - System V AMD64 ABI):
; Args: rdi, rsi, rdx, rcx, r8, r9 → then stack
; Return: rax
; Caller-saved: rax, rcx, rdx, rsi, rdi, r8-r11
; Callee-saved: rbx, rbp, r12-r15

; Windows x64 calling convention:
; Args: rcx, rdx, r8, r9 → then stack
; Shadow space: 32 bytes on stack for first 4 args

; ══════════════════════════════════════
; COMMON INSTRUCTIONS
; ══════════════════════════════════════
mov rax, rbx       ; rax = rbx
mov rax, [rbx]     ; rax = *rbx (memory dereference)
mov [rax], rbx     ; *rax = rbx (memory write)

add rax, 5         ; rax += 5
sub rbx, 3         ; rbx -= 3
mul rcx            ; rax = rax * rcx
div rdx            ; quotient=rax, remainder=rdx

push rax           ; push to stack (rsp-=8)
pop rbx            ; pop from stack (rsp+=8)

call func          ; push rip, jmp func
ret                ; pop rip (return)
leave              ; mov rsp,rbp; pop rbp

cmp rax, 5         ; set flags (like sub but no store)
test rax, rax      ; set flags (like and but no store)
jz  label          ; jump if zero flag set
jnz label          ; jump if not zero
je  label          ; jump if equal (same as jz)
jne label          ; jump if not equal
jg  label          ; jump if greater (signed)
jl  label          ; jump if less (signed)
ja  label          ; jump if above (unsigned)
jb  label          ; jump if below (unsigned)

lea rax, [rbp-8]   ; load effective address (NOT dereference)
nop                ; no operation
xor rax, rax       ; zero out rax (faster than mov rax, 0)
int3               ; software breakpoint

; ══════════════════════════════════════
; FUNCTION PROLOGUE/EPILOGUE
; ══════════════════════════════════════
; Prologue (start of function):
push rbp           ; save old base pointer
mov  rbp, rsp      ; frame pointer = stack pointer
sub  rsp, 0x20     ; allocate 32 bytes locals

; Epilogue (end of function):
leave              ; or: mov rsp,rbp; pop rbp
ret

; ══════════════════════════════════════
; IF-ELSE IN ASSEMBLY
; ══════════════════════════════════════
; C code: if (x == 5) { do_something(); } else { do_other(); }
; Assembly equivalent:
cmp  eax, 5
jne  .else_branch      ; if NOT equal, jump to else
call do_something
jmp  .end
.else_branch:
call do_other
.end:
```

---

## 🔍 Static Analysis with Ghidra

```bash
# ══════════════════════════════════════
# GHIDRA SETUP
# ══════════════════════════════════════
# Download: ghidra-sre.org (NSA open-source!)
# Requires Java 17+
# sudo apt install default-jdk
# ./ghidraRun

# ══════════════════════════════════════
# GHIDRA WORKFLOW
# ══════════════════════════════════════
# 1. File → New Project → Non-Shared Project
# 2. File → Import File → select binary
# 3. Double-click → CodeBrowser
# 4. Analyze → Yes (auto-analysis)
# 5. Wait for analysis to complete

# KEY WINDOWS:
# - Program Trees: binary sections (.text, .data, .bss)
# - Symbol Tree: functions, imports, exports
# - Listing: assembly view
# - Decompiler: C-like pseudocode (AMAZING!)
# - References: cross-references to/from address

# SHORTCUTS:
# G → Go to address
# F → Follow (jump to reference)
# L → Rename label/variable
# ; → Add comment
# F5 → Refresh decompiler
# P → Create function at address
# U → Undefine code
# Ctrl+F → Search memory/strings

# ══════════════════════════════════════
# ANALYSIS WORKFLOW
# ══════════════════════════════════════
# Step 1: Find interesting strings
# Window → Defined Strings
# Look for: error messages, URLs, passwords, "incorrect", "success"
# Double-click → shows where string is used → navigate to code!

# Step 2: Find imports
# Symbol Tree → Imports
# Interesting: strcmp, strcpy, fopen, CreateProcess, WinExec
# Right-click → Show References → find all callers!

# Step 3: Find main()
# Search for "_start" or "main" in Symbol Tree
# Or: entry point → follow call chain

# Step 4: Rename variables
# Decompiler variable names = "uVar1, param_1..."
# Right-click → Rename → meaningful name
# Makes code much more readable!

# Step 5: Retype variables
# If decompiler shows wrong type:
# Right-click → Retype Variable → set correct type

# ══════════════════════════════════════
# FINDING THE PASSWORD CHECK
# ══════════════════════════════════════
# Common pattern in license crackers:
# 1. Search for "incorrect" or "wrong" string
# 2. Navigate to function that uses it
# 3. Find the comparison before the error
# 4. Understand what comparison is checking

# Decompiled example:
# if (strcmp(user_input, expected_password) != 0) {
#     puts("License invalid!");
# } else {
#     puts("License valid!");
# }
# → Check what expected_password is!
```

---

## 🐛 Dynamic Analysis with GDB/pwndbg

```bash
# ══════════════════════════════════════
# GDB SETUP
# ══════════════════════════════════════
# Install pwndbg (enhanced GDB):
git clone https://github.com/pwndbg/pwndbg
cd pwndbg && ./setup.sh

# Start debugging:
gdb ./binary
gdb --args ./binary arg1 arg2  # with arguments

# ══════════════════════════════════════
# BASIC GDB COMMANDS
# ══════════════════════════════════════
(gdb) run                       # run program
(gdb) run arg1 arg2             # run with arguments
(gdb) r                         # short for run

# Breakpoints:
(gdb) break main                # break at function
(gdb) break *0x401234           # break at address
(gdb) b strcmp                  # break at libc strcmp
(gdb) info breakpoints          # list breakpoints
(gdb) delete 1                  # delete breakpoint 1
(gdb) disable 2                 # disable breakpoint 2

# Execution control:
(gdb) continue                  # continue to next breakpoint
(gdb) c                         # short
(gdb) next                      # next line (step over)
(gdb) n                         # short
(gdb) step                      # step into functions
(gdb) s                         # short
(gdb) finish                    # run until current function returns

# Examine:
(gdb) info registers            # show all registers
(gdb) i r rax rbx rcx          # specific registers
(gdb) x/10x $rsp               # 10 hex words from stack
(gdb) x/s 0x402000             # string at address
(gdb) x/20i $rip               # 20 instructions from rip

# pwndbg enhanced:
(pwndbg) context               # show registers + stack + code
(pwndbg) stack                 # show stack
(pwndbg) vmmap                 # memory map
(pwndbg) got                   # GOT table
(pwndbg) plt                   # PLT table
(pwndbg) checksec              # security features

# ══════════════════════════════════════
# PRACTICAL: Trace strcmp call
# ══════════════════════════════════════
(gdb) break strcmp             # break at strcmp
(gdb) run                      # start program
# At strcmp:
(gdb) x/s $rdi                 # first argument (user input)
(gdb) x/s $rsi                 # second argument (expected!)
# → You see the expected password/serial!

# Or catch all:
(gdb) catch syscall read       # catch all read syscalls
# At read: look at what's being read
```

---

## 🪟 Windows RE: x64dbg

```bash
# x64dbg: Windows debugger (32-bit + 64-bit)
# Download: x64dbg.com

# Key tabs:
# CPU: Disassembly view + registers + stack
# Log: Debug output
# Breakpoints: Manage breakpoints
# Memory Map: segments
# Strings: All strings in binary

# Common workflow:
# 1. Run → binary loads, paused at entry point
# 2. Analysis → Analyze All Modules → Ctrl+A
# 3. Right-click disasm → Search For → String References
# 4. Find "Wrong" or "Invalid" → right-click → Follow in Disassembler
# 5. Set breakpoint on the comparison → Run
# 6. Triggers → check registers for comparison values!

# Breakpoints:
# F2 = toggle breakpoint at selected instruction
# F7 = Step into
# F8 = Step over
# F9 = Run
# Ctrl+G = Go to address

# String search:
# Right-click → Search All Modules → All Inter-Module Calls
```

---

## 📦 Binary Formats

```bash
# ══════════════════════════════════════
# ELF (Linux)
# ══════════════════════════════════════
file binary               # identify file type
readelf -h binary         # ELF header
readelf -S binary         # sections
readelf -l binary         # segments (program headers)
readelf -s binary         # symbol table
readelf -d binary         # dynamic section
objdump -d binary         # disassemble .text section
objdump -T binary         # dynamic symbol table

# nm (symbol names):
nm binary | grep -v " U "  # defined symbols
nm binary | grep " T "     # text (code) symbols

# strings:
strings binary | head -50  # printable strings
strings -a -l 4 binary     # all strings, min length 4

# ltrace (library call trace):
ltrace ./binary "INPUT"    # shows libc calls!
# ltrace shows: strcmp("INPUT", "SECRET123") → you see expected!

# strace (syscall trace):
strace ./binary            # shows all system calls

# ══════════════════════════════════════
# PE (Windows)
# ══════════════════════════════════════
# PE format: DOS header + PE header + sections
# pescan (python): pip3 install pefile
python3 -c "
import pefile
pe = pefile.PE('binary.exe')
print(pe.dump_info())
for entry in pe.DIRECTORY_ENTRY_IMPORT:
    print(entry.dll.decode())
    for imp in entry.imports:
        print('\t', imp.name)
"

# pesign, PE-bear (GUI), CFF Explorer (GUI)
```

---

## 📦 Unpacking (UPX + Custom Packers)

```bash
# Many malware packed → compressed/encrypted → smaller + AV bypass

# UPX (Universal Packer for eXecutables):
upx -d packed.exe          # decompress!
upx -d packed.elf

# Check if UPX:
file binary | grep "UPX"
strings binary | grep "UPX"

# If custom packer:
# Step 1: Run in debugger
# Step 2: Set breakpoint at OEP (Original Entry Point)
# → Look for: "stolen bytes" restored, jump to low address, PUSHAD/POPAD pair

# GDB -> find OEP:
# 1. Run packer → it decompresses original binary in memory
# 2. Eventually: jmp to original code (OEP)
# 3. Dump memory at that point → unpack!

# Memory dump tools:
# linux: /proc/PID/mem dump
# windows: process hacker → dump region

# Automated: unipacker
pip3 install unipacker
unipacker packed.exe       # tries to unpack automatically
```

---

## 🔓 License Cracking Walkthrough

```c
// Target binary does:
// 1. Reads serial from user
// 2. Applies transformation
// 3. Compares to expected
// Our goal: find what expected value is, OR patch the comparison!

// ══════════════════════════════════════
// METHOD 1: ltrace (fastest for simple checks)
// ══════════════════════════════════════
// $ ltrace ./crackme <<< "TRIAL123"
// strcmp("TRIAL123", "SECRET456") = -1  ← found the password!

// ══════════════════════════════════════
// METHOD 2: GDB comparison trace
// ══════════════════════════════════════
// $ gdb ./crackme
// (gdb) break strcmp
// (gdb) run
// Enter serial: TRIAL123
// # Stopped at strcmp:
// (gdb) x/s $rdi   // input
// (gdb) x/s $rsi   // expected → "SECRET456"!

// ══════════════════════════════════════
// METHOD 3: Patch the binary (NOP the check)
// ══════════════════════════════════════
// In Ghidra: find the jne/je that leads to failure
// In hex editor: change jump instruction to NOP (0x90 × n)
// Or: change jne (0x75) to je (0x74) → inverts condition!

// Example binary patch:
python3 - << 'EOF'
with open('crackme', 'rb') as f:
    data = bytearray(f.read())

# Find and patch: 0x75 0x0A (jne +10) → 0x74 0x0A (je +10)
# Find offset first from Ghidra:
offset = 0x1234  # from Ghidra analysis
data[offset] = 0x74  # change jne to je

with open('crackme_patched', 'wb') as f:
    f.write(bytes(data))
print("Patched!")
EOF
chmod +x crackme_patched && ./crackme_patched
```

---

## 🛡️ Anti-RE Techniques

```bash
# Anti-debug:
# - IsDebuggerPresent() → check and return
# - ptrace detection (Linux)
# - Timing checks (debugger slows execution)
# - CheckRemoteDebuggerPresent()

# Defeat anti-debug:
# GDB: Set InDebug flag to 0
# x64dbg: ScyllaHide plugin (hides debugger)
# Patch: NOP the detector function

# Anti-disassembly:
# - Overlapping instructions (jump into middle of instruction)
# - Junk code insertion
# - Opaque predicates (always-true jumps)

# Obfuscation:
# - XOR string decryption
# - OLLVM: obfuscated LLVM compilation
# - VMProtect: convert code to VM bytecode

# Packing → already covered above

# Useful tools to defeat:
# de4dot: .NET deobfuscator
# de-dotfuscator
# RetDec: LLVM-based decompiler
# Binary Ninja: commercial (much better than Ghidra for some)
```

---

## ✅ চেকলিস্ট

- [ ] x86-64 calling convention মুখস্থ করেছি
- [ ] Ghidra দিয়ে crackme binary analyze করেছি
- [ ] Decompiler দিয়ে C pseudocode পেয়েছি
- [ ] GDB দিয়ে strcmp args check করেছি
- [ ] ltrace দিয়ে password leak করেছি
- [ ] Binary patching করে check bypass করেছি
- [ ] UPX packed binary unpack করেছি
- [ ] crackmes.one থেকে 5+ challenge solve করেছি
