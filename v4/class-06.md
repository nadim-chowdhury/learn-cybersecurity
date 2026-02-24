# ক্লাস ০৬: Hardware Hacking — JTAG, UART, SPI/I2C, Chip-off 🔌

> **লেভেল:** Elite | **পূর্বশর্ত:** Electronics basics, Linux, soldering কিছুটা

---

## 🎯 এই ক্লাসে যা শিখব

- Hardware reconnaissance ও PCB analysis
- UART serial console access
- JTAG debugging interface exploitation
- SPI/I2C flash chip dumping
- Chip-off memory forensics
- Fault injection attacks

---

## 🔍 Hardware Reconnaissance

### PCB Analysis

```bash
# PCB পেয়ে প্রথম কাজ:
# 1. Chips identify করুন → datasheet খুঁজুন
# 2. Debug headers খুঁজুন (JTAG, UART)
# 3. Test points খুঁজুন
# 4. Unpopulated headers

# Chip identification keywords:
# - MCU: STM32, ESP32, ATmega, Cortex-M
# - CPU: ARM (Cortex-A), MIPS, x86
# - Memory: Winbond, Macronix (SPI NOR Flash)
# - EEPROM: AT24Cxx (I2C)

# IC Marking থেকে datasheet
# https://octopart.com
# https://datasheetspdf.com
```

---

## 📡 UART — Serial Console Access

UART (Universal Asynchronous Receiver Transmitter) — সবচেয়ে common debug interface।

### UART পিন খুঁজুন

```
UART pins: TX, RX, GND (VCC প্রয়োজন নেই সাধারণত)

চেনার উপায়:
1. 3-4 পাশাপাশি পিন (header বা test points)
2. Multimeter দিয়ে: VCC = 3.3V বা 5V
3. TX পিন: power-on এ oscilloscope-এ activity দেখা যাবে
4. Logic analyzer দিয়ে baud rate detect করুন

Common baud rates: 115200, 9600, 38400, 57600
```

### Connection

```bash
# USB-to-UART adapter (CP2102, CH340) ব্যবহার করুন
# Connection:
# Device TX → Adapter RX
# Device RX → Adapter TX
# Device GND → Adapter GND

# Linux মিনিকম দিয়ে connect করুন
ls /dev/ttyUSB*
sudo minicom -s
# Set: Port = /dev/ttyUSB0, Baud = 115200, 8N1

# বা screen
screen /dev/ttyUSB0 115200

# বা picocom
picocom -b 115200 /dev/ttyUSB0
```

### UART থেকে Root Shell

```bash
# Power on করুন, console output দেখুন:
[    0.000000] Booting Linux on physical CPU 0x0
[    0.000000] Linux version 4.14.71 ...
...
BusyBox v1.26.2 built-in shell (ash)
/ #   ← Root shell!

# যদি password protected হয়:
# 1. Boot loader interrupt করুন (U-Boot)
# 2. single user mode: append "single" to bootargs
# 3. init=/bin/sh

# U-Boot interrupt:
Hit any key to stop autoboot: 3  ← Press any key!
(u-boot)# printenv        # Environment দেখুন
(u-boot)# setenv bootargs "console=ttyS0,115200 root=/dev/mtdblock2 init=/bin/sh"
(u-boot)# boot
```

---

## 🔬 JTAG Debugging

JTAG (Joint Test Action Group) — chip-level debug access।

### JTAG Pin Detection

```
Standard JTAG:
TCK - Test Clock
TMS - Test Mode Select
TDI - Test Data In
TDO - Test Data Out
TRST - Test Reset (optional)

Tools:
- JTAGulator: Automatic JTAG pin finder
- OpenOCD + FTDI adapter
- Raspberry Pi (cheap alternative)
```

### OpenOCD দিয়ে JTAG

```bash
# OpenOCD install
sudo apt install openocd

# Config file তৈরি করুন
cat > target.cfg << 'EOF'
# Interface
interface ftdi
ftdi_device_desc "Dual RS232-HS"
ftdi_vid_pid 0x0403 0x6010

# Target (example: STM32)
source [find target/stm32f1x.cfg]

# Speed
adapter_khz 1000
EOF

# Connect
openocd -f target.cfg

# অন্য terminal এ:
telnet localhost 4444

# Commands:
halt                    # CPU halt করুন
targets                 # Target info
reg                     # সব registers
mem2array data 32 0x20000000 100  # Memory read
dump_image flash.bin 0x08000000 0x40000  # Flash dump করুন
```

---

## 💾 SPI Flash Dumping

Router/IoT firmware extract করুন।

```bash
# Tools: CH341A programmer + clip আটাচ করুন

# Chip identify করুন
flashrom -V  # verbose
flashrom --programmer ch341a_spi -c "W25Q128BV" --read firmware.bin
# অথবা
flashrom --programmer ch341a_spi --read firmware.bin  # auto-detect

# Firmware analyze করুন
binwalk firmware.bin
binwalk -e firmware.bin  # extract

# Filesystem মাউন্ট করুন
unsquashfs squashfs-root.img
ls squashfs-root/
# etc/passwd, etc/shadow, etc/config/
```

---

## ⚡ Fault Injection

Power glitch বা EM pulse দিয়ে security check bypass করুন।

```python
#!/usr/bin/env python3
# ChipWhisperer দিয়ে Voltage Glitching
# https://github.com/newaetech/chipwhisperer

import chipwhisperer as cw
import time

# Target connect করুন
scope = cw.scope()
target = cw.target(scope)

scope.default_setup()

# Glitch parameters
scope.glitch.clk_src = 'clkgen'
scope.glitch.output = 'glitch_only'
scope.glitch.trigger_src = 'ext_single'

# Glitch করুন
for offset in range(-50, 50):
    scope.glitch.ext_offset = offset

    for width in range(1, 40):
        scope.glitch.width = width

        # Target reset ও trigger
        scope.arm()
        target.simpleserial_write('g', bytearray([0]))  # send command
        time.sleep(0.01)

        result = target.simpleserial_read('r', 4)

        if result[0] != 0xDE:  # expected error
            print(f"[!] GLITCH SUCCESS! offset={offset}, width={width}")
            print(f"[!] Response: {result.hex()}")
```

---

## 🛠️ Hardware Hacking Toolkit

| Tool               | কাজ                          | দাম     |
| ------------------ | ---------------------------- | ------- |
| **Bus Pirate**     | UART/SPI/I2C universal       | ~$30    |
| **JTAGulator**     | JTAG/UART finder             | ~$200   |
| **CH341A**         | SPI flash programmer         | ~$5     |
| **Logic Analyzer** | Protocol decode              | ~$10-15 |
| **ChipWhisperer**  | Side-channel/fault injection | ~$500   |
| **Flipper Zero**   | RF/RFID/IR/UART              | ~$170   |
| **HackRF One**     | SDR (Software Defined Radio) | ~$300   |

---

## ✅ চেকলিস্ট

- [ ] PCB থেকে UART pins identify করেছি
- [ ] Serial console-এ access নিয়েছি
- [ ] U-Boot interrupted করে bootargs modify করেছি
- [ ] CH341A দিয়ে SPI flash dump করেছি
- [ ] binwalk দিয়ে firmware analyze করেছি
- [ ] JTAG concept ও OpenOCD setup বুঝেছি
- [ ] Fault injection technique বুঝেছি
