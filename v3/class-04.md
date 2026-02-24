# ক্লাস ০৪: Browser Exploitation — V8 Engine ও JavaScript Internals 🌐

> **লেভেল:** Elite | **প্রয়োজনীয় জ্ঞান:** C++, Heap Exploitation, RE Basics

---

## 🎯 এই ক্লাসে যা শিখবেন

- Browser আর্কিটেকচার ও attack surface
- V8 JavaScript Engine internals
- JIT Compilation vulnerability
- Type Confusion ও OOB Read/Write
- Sandbox escape ধারণা
- CTF browser challenge approach

---

## ১. Browser Attack Surface

```
Modern Browser (Chrome) Architecture:
┌────────────────────────────────────────────┐
│  Browser Process (Privilege)               │
│  ├── Network Stack                         │
│  ├── Storage / Cookie Manager              │
│  └── IPC (communication with renderers)    │
├────────────────────────────────────────────┤
│  Renderer Process (Sandboxed)              │
│  ├── Blink (HTML/CSS Engine)               │
│  ├── V8 (JavaScript Engine) ← আমাদের ফোকাস│
│  └── DOM, Events, Layout                   │
├────────────────────────────────────────────┤
│  GPU Process                               │
│  Plugin Process (legacy)                   │
└────────────────────────────────────────────┘

Attack Paths:
1. JavaScript → V8 Bug → Renderer RCE
2. Renderer → IPC → Sandbox Escape → Browser Process
3. Browser Process → OS → Full Compromise
```

---

## ২. V8 Engine — JavaScript Object Internals

```javascript
// V8 তে কিভাবে object store হয়?

// Tagged Pointers: V8 তে সব value 8-byte
// LSB = 0: Smi (Small Integer)
// LSB = 1: Heap Pointer

// উদাহরণ:
let x = 42; // Smi: 42 << 1 | 0 = 0x54
let obj = { a: 1 }; // HeapObject pointer

// JSObject layout in memory:
// ┌──────────────┐
// │ Map pointer  │  ← Object এর "type" (Hidden Class)
// ├──────────────┤
// │ Properties   │  ← named properties pointer
// ├──────────────┤
// │ Elements     │  ← array elements pointer
// └──────────────┘

// Array layout:
// ┌──────────────┐
// │ Map          │
// ├──────────────┤
// │ length (Smi) │
// ├──────────────┤
// │ element[0]   │
// │ element[1]   │
// └──────────────┘
```

### V8 Hidden Classes (Maps)

```javascript
// V8 JavaScript optimization: hidden classes / Maps
// একই "shape" এর objects একই Map share করে

function Point(x, y) {
  this.x = x; // Map C0 → Map C1 (add x)
  this.y = y; // Map C1 → Map C2 (add y)
}

let p1 = new Point(1, 2); // Map C2 আছে
let p2 = new Point(3, 4); // Map C2 share করে (optimize!)
p2.z = 5; // Map C3 (different!) → deoptimize

// Browser exploit এ: Map confusion → type confusion vulnerability
```

---

## ৩. Type Confusion Vulnerability

```javascript
// Type Confusion: V8 ভুলভাবে একটি object কে অন্য type ভাবে

// CTF উদাহরণ — simplified
class Animal {}
class Vehicle {}

// Exploit: Animal object কে Vehicle হিসেবে treat করান
// এতে out-of-bounds access সম্ভব হয়

// Real CVE উদাহরণ: CVE-2021-21224 (V8 type confusion → RCE)
// Array.prototype.sort এ JIT কম্পাইলার bug
```

### অনুশীলন: ArrayBuffer দিয়ে Memory Read/Write

```javascript
// primitive যা প্রায় সব browser exploit এ দরকার:
// 1. addrof(obj)   — object এর address জানুন
// 2. fakeobj(addr) — address থেকে fake object বানান
// 3. এই দুটো দিয়ে arbitrary read/write সম্ভব

// DataView দিয়ে memory manipulation:
let buf = new ArrayBuffer(8);
let view = new DataView(buf);

view.setFloat64(0, 1.1, true); // little-endian
let raw_bits = view.getBigUint64(0, true);
console.log(hex(raw_bits)); // IEEE 754 bits হিসেবে দেখুন

// Float ↔ Int conversion (V8 exploit এ অত্যন্ত গুরুত্বপূর্ণ):
function f2i(f) {
  let buf = new ArrayBuffer(8);
  let view = new DataView(buf);
  view.setFloat64(0, f, true);
  return view.getBigUint64(0, true);
}

function i2f(i) {
  let buf = new ArrayBuffer(8);
  let view = new DataView(buf);
  view.setBigUint64(0, i, true);
  return view.getFloat64(0, true);
}
```

---

## ৪. OOB (Out-of-Bounds) Read/Write

```javascript
// CVE-2021-30551 ধরনের OOB উদাহরণ (simplified)
// Array length কে ভুল বানিয়ে bounds এর বাইরে যাওয়া

function exploit() {
  // TypedArray OOB:
  let arr = new Float64Array(10);

  // Vulnerability: length টি increment হয়নি কিন্তু
  // V8 JIT ভাবছে আরো elements আছে

  // OOB read:
  for (let i = 0; i < 100; i++) {
    // arr[i] → heap এর পরের data পড়া হচ্ছে!
    console.log(arr[i]);
  }

  // OOB write:
  arr[50] = i2f(0xdeadbeefn); // heap corruption!
}

// Typical exploit structure:
// 1. OOB দিয়ে adjacent TypedArray এর length overwrite করুন
// 2. এখন huge TypedArray থেকে arbitrary memory read/write সম্ভব
// 3. addrof / fakeobj primitive তৈরি করুন
// 4. shellcode লিখুন → RIP hijack করুন
```

---

## ৫. Full Exploit Chain Structure

```javascript
// Typical V8 exploit structure:

// ── Stage 1: Vulnerability Trigger ──────────────────
function trigger() {
    // Bug trigger করুন যা OOB দেয়
    // উদাহরণ: incorrect bounds check in Array.prototype.join
}

// ── Stage 2: Memory Corruption Primitives ──────────
let corrupted_view;  // arbitrary r/w এর জন্য

function oob_read64(addr) {
    // corrupted TypedArray থেকে address এ read
}
function oob_write64(addr, val) {
    // corrupted TypedArray এ address write
}

// ── Stage 3: addrof / fakeobj ───────────────────────
function addrof(obj) {
    // obj এর V8 heap address লিক করুন
    // OOB read → tagged pointer → heap address
}

function fakeobj(addr) {
    // addr কে একটি fake object হিসেবে V8 কে বিশ্বাস করান
    // OOB write → fake Map pointer
}

// ── Stage 4: Wasm RWX Page → Shellcode ─────────────
// WebAssembly instance তৈরি → RWX page পাওয়া যায়
let wasm_code = new Uint8Array([0x00,0x61,0x73,0x6d,...]);
let wasm_module = new WebAssembly.Module(wasm_code);
let wasm_instance = new WebAssembly.Instance(wasm_module);

// wasm_instance এর JIT compiled code এর address বের করুন
// সেখানে shellcode লিখুন → call wasm function → shell!
let wasm_func_addr = addrof(wasm_instance) + OFFSET_TO_RWX;
oob_write64(wasm_func_addr, shellcode_as_float64);
```

---

## ৬. Sandbox Escape ধারণা

```
Renderer Process → Browser Process Escape

পদ্ধতি:
├── Mojo IPC Bugs: Browser process এর IPC handler এ bug খুঁজুন
├── GPU Process Attack: GPU driver vulnerability
├── Site Isolation Bypass: Cross-origin information leaks
└── Browser UI Spoofing: User deceive করা

বিখ্যাত Sandbox Escape:
├── CVE-2021-38003: Chrome Mojo IPC bug
├── CVE-2022-4135: Chrome GPU Heap OOB
└── Pwn2Own 2023: Multiple Chrome full chain exploits
```

---

## ৭. CTF Browser Challenges এর Approach

```bash
# 1. Patch দেখুন — কোন bug fix হয়েছে সেটা reverse করুন
git log --oneline
git diff HEAD~1 HEAD -- src/  # V8 source tree

# 2. Build করুন debuggable version
tools/dev/v8gen.py x64.debug
ninja -C out/x64.debug d8

# 3. d8 shell এ test করুন
./d8 --allow-natives-syntax

# 4. Useful JS debug functions:
%DebugPrint(obj);       # object এর memory layout দেখুন
%SystemBreak();         # GDB breakpoint trigger
%GetHeapUsage();        # heap stats

# 5. GDB দিয়ে crash বিশ্লেষণ
gdb ./d8
run --allow-natives-syntax exploit.js
```

---

## ৮. রিসোর্স ও শেখার পথ

```
Browser Exploitation শেখার ক্রম:

1. লিখুন/পড়ুন:
   - "Browser Hacking Guide" — github.com/nicowillis
   - LiveOverflow এর Browser Exploitation playlist (YouTube)
   - Google Project Zero Blog — projectzero.blogspot.com

2. CTF Practice:
   - GoogleCTF Sandbox/Browser categories
   - PlaidCTF browser challenges
   - picoCTF browser challenges

3. Real Bugs পড়ুন:
   - bugs.chromium.org → Security → Fixed bugs
   - V8 issue tracker: crbug.com/v8
   - CVE details: cvedetails.com → Chrome

4. Pwn2Own দেখুন:
   - YouTube: Trend Micro Zero Day Initiative
   - Twitter: #Pwn2Own
```

---

## ✅ চেকলিস্ট

- [ ] Browser architecture (multi-process) বুঝি
- [ ] V8 engine এ object কিভাবে store হয় জানি
- [ ] Float ↔ Int conversion করতে পারি
- [ ] OOB read/write primitive কী বুঝি
- [ ] addrof/fakeobj primitive কনসেপ্ট বুঝি
- [ ] Wasm RWX page exploitation ধারণা আছে
- [ ] Sandbox escape কী এবং কেন দরকার জানি
- [ ] V8 debug build তৈরি করে d8 চালাতে পারি

---

[⬅️ Class 03: Heap Exploitation](class-03.md) | [🏠 হোম](README.md) | [➡️ Class 05: Kernel Exploitation](class-05.md)
