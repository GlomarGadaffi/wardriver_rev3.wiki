# wardriver_rev3

The wardriver.uk Rev3 is an open-source, portable dual-ESP32 device that turns your car, bike, backpack, or suspiciously slow neighborhood stroll into a rolling wireless observatory. It passively scans for 2.4 GHz WiFi networks, Bluetooth and BLE devices, and GSM cell towers, then logs every observation to a timestamped CSV file on a micro SD card — because if invisible radio waves are going to fill the air around you, you might as well know exactly how many of them belong to someone's router named "FBI Surveillance Van."

Files are formatted to the WiGLE CSV 1.6 specification so you can upload them directly to WiGLE.net and contribute to the world's largest public wireless network database. Your humble drive to the grocery store becomes scientific infrastructure.

Created by Joseph Hewitt (wardriver.uk), licensed GPL-3.0.

## What It Does

| Capability | Details |
|---|---|
| WiFi scanning | Passive scan, 2.4 GHz, channels 1–14; optional 5 GHz via BW16 module |
| Bluetooth scanning | Classic BT and BLE via NimBLE stack |
| GSM cell tower logging | Via SIM800L AT commands |
| GPS positioning | NMEA sentences, configurable baud rate |
| Temperature logging | DS18B20 sensor on Side B (for knowing exactly how hot your obsession runs) |
| Web interface | Download CSV files, trigger OTA update, configure networks |
| WiGLE direct upload | Upload scans to WiGLE.net from the device's web UI |
| UART PC tethering | Stream network observations over serial even without an SD card |

Not a single packet is stolen. Not a single handshake is intercepted. This device is a cartographer, not a burglar — it sees network beacons the same way you see a lighthouse: from a respectful distance, noting that it exists, and moving on.

## Hardware Summary

The Rev3 is a two-board system, which sounds fancier than it is. Think of it as a tiny radio telescope that got split in half so each half can focus on what it does best.

**Side A** handles GPS, SD card storage, the OLED display, and the web/WiFi management interface. It is the organized one. It keeps notes.

**Side B** handles active WiFi channel scanning, Bluetooth scanning, the DS18B20 temperature sensor, and optionally the SIM800L GSM module. It is the one that never sits still, hopping channels, sniffing the ether, and occasionally trying to draw 2A from a power rail that was not consulted about this arrangement.

The two boards communicate over a dedicated UART link (default 115,200 baud) — a private, high-speed gossip channel between the two halves of one very curious device.

## Quick Navigation

| Page | Contents |
|---|---|
| Quick-Start | Flash firmware, prepare SD card, run first scan |
| Hardware | Supported boards, GPIO pinout, BOM, wiring |
| Configuration | cfg.txt reference, bl.txt blacklist, scan settings |
| WiGLE-Integration | CSV format, upload workflow, API key setup |
| Data-Privacy | What is collected, legal considerations |
| Troubleshooting | Common errors and fixes |
