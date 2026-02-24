# ক্লাস ৪৪: IoT সিকিউরিটি 🔌

## 📌 এই ক্লাসে যা শিখবেন

- IoT Architecture ও Attack Surface
- Firmware Analysis
- IoT Protocols ও দুর্বলতা
- Hardware Hacking বেসিকস

---

## ১. IoT Attack Surface

```
IoT Device Layers:
├── Hardware → Physical tampering, JTAG, UART
├── Firmware → Reverse engineering, backdoors
├── Network → WiFi, Bluetooth, Zigbee, LoRa
├── Web/API → Web interface vulnerabilities
├── Mobile App → Companion app flaws
└── Cloud → Backend infrastructure

সাধারণ দুর্বলতা:
├── Default credentials (admin/admin)
├── Unencrypted communication
├── No firmware update mechanism
├── Exposed debug interfaces (UART, JTAG)
├── Hardcoded credentials in firmware
├── Insecure web interface
└── No authentication on API
```

---

## ২. Firmware Analysis

```bash
# Firmware extract
binwalk -e firmware.bin

# Filesystem explore
ls _firmware.bin.extracted/
# squashfs-root/ → Linux filesystem!

# Strings search
strings firmware.bin | grep -i "password\|secret\|key\|admin"

# Hardcoded credentials
grep -r "password" squashfs-root/etc/
cat squashfs-root/etc/shadow

# Emulate firmware
# FAT (Firmware Analysis Toolkit)
# QEMU based firmware emulation

# Tools:
├── Binwalk → Firmware extraction
├── Firmware-mod-kit → Modification
├── EMBA → Firmware security scanner
├── FirmWalker → Firmware analysis
└── Ghidra → Binary reverse engineering
```

---

## ৩. IoT Protocols

| প্রোটোকল | ব্যবহার             | সিকিউরিটি         |
| -------- | ------------------- | ----------------- |
| MQTT     | Message queue       | Auth optional ⚠️  |
| CoAP     | Constrained devices | DTLS optional     |
| Zigbee   | Smart home          | Encryption দুর্বল |
| BLE      | Short range         | Sniffable         |
| LoRa     | Long range          | Limited security  |

```bash
# MQTT Testing
# Anonymous access check
mosquitto_sub -h target_ip -t '#' -v
# '#' = সব topic subscribe

# Shodan دیয়ে exposed MQTT
# search: port:1883
```

---

## ৪. Hardware Hacking

```
Physical Attacks:
├── UART → Serial console access (credentials, shell)
├── JTAG → Debug interface (firmware dump, debug)
├── SPI/I2C → Flash memory read/write
├── Side-channel → Power analysis, timing attacks
└── Fault injection → Voltage glitching

Tools:
├── Bus Pirate → Multi-protocol interface
├── Logic Analyzer → Signal analysis
├── Multimeter → Voltage measurement
├── Soldering station → Hardware modification
└── Ubertooth → Bluetooth sniffing
```

---

## ✅ চেকলিস্ট

- [ ] IoT attack surface জানি
- [ ] Firmware extraction ও analysis পারি
- [ ] MQTT testing বুঝি
- [ ] Hardware hacking বেসিকস জানি

---

[⬅️ আগের ক্লাস](class-43.md) | [➡️ পরবর্তী ক্লাস: ক্লাস ৪৫ — DevSecOps](class-45.md)
