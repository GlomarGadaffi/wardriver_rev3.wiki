# Hardware

Two boards, a handful of sensors, and a surprising amount of wire for something this small. Here is everything you need to know about what the Rev3 is made of, how it is wired, and why the SIM800L has trust issues with shared power rails.

## Supported Boards

**ESP32-DevKitC V4 (ESP32-WROOM-32U).** You need two identical boards — one for each side. The WROOM-32U variant matters: it has a U.FL connector for an external antenna, which meaningfully improves scan range over the internal antenna when you are driving through an area with your device buried under a laptop bag.

Do not substitute WROOM-32D (no external antenna connector) unless you have tested it and accepted the range trade-off. The firmware will run on it, but the antenna will not.

## Side A GPIO Pinout

Side A is the navigator and archivist. GPS comes in, data goes out to SD, and the OLED shows you that everything is working so you do not have to guess.

| GPIO | Function |
|---|---|
| 5 | SD card CS |
| 14 | UART RX (Serial1) — listening to Side B |
| 16 | GPS RX (Serial2) |
| 17 | GPS TX (Serial2) |
| 21 | I2C SDA (OLED) |
| 22 | I2C SCL (OLED) |
| 27 | UART TX (Serial1) — talking to Side B |

## Side B GPIO Pinout

Side B is the one that never stops looking. It is scanning WiFi channels, watching for Bluetooth advertisements, and optionally interrogating a GSM module for cell tower data, all simultaneously.

| GPIO | Function |
|---|---|
| 14 | UART RX (from Side A GPIO 27) |
| 16 | Serial2 RX (SIM800L or BW16) |
| 17 | Serial2 TX |
| 22 | DS18B20 OneWire data |
| 27 | UART TX (to Side A GPIO 14) |

## Inter-Board UART Wiring

This is the private communication channel between the two halves of the device. Get the TX/RX crossover right or the boards will stare at each other in silence, which is frustrating for everyone.

```
Side A GPIO 27 (TX)  ──►  Side B GPIO 14 (RX)
Side A GPIO 14 (RX)  ◄──  Side B GPIO 27 (TX)
Side A GND           ──   Side B GND
```

Default baud: 115,200. After a successful handshake, the boards negotiate up to a higher rate (configurable via `pcb_baud_rate_high`). Both boards must share a common GND — if they do not, the UART signal has no return path and communication will be unreliable in the special way where it sometimes almost works, which is worse than not working at all.

## SIM800L Power

The SIM800L is the drama queen of the build. It demands a dedicated 4.0–4.2V supply, can draw up to 2A in burst during network registration, and will express its displeasure at an underpowered supply through random resets, phantom AT command failures, and general instability that will make you question every other component before you remember this note.

**Power it correctly:**
- Dedicated supply, not the ESP32's 5V rail
- At least 470 µF decoupling capacitor at VCC, physically close to the module
- Wires short and low-resistance

The ESP32's 5V rail is not rated for 2A bursts. This is not a suggestion — it is the answer to "why does my device randomly reboot" for a majority of SIM800L builders worldwide.

## Optional: BW16 Module for 5 GHz

Enable 5 GHz WiFi scanning by adding a BW16 module on Side B and setting `sb_bw16=yes` in cfg.txt. The 2.4 GHz scan continues alongside it. This is the module that makes other wardrivers slightly envious at meetups.
