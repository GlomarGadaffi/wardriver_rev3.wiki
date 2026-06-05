# Quick Start

After completing this guide you will have both ESP32 boards flashed and running, a properly formatted SD card inserted, and your first scan CSV file sitting on the card ready to upload. Time required: approximately 30–45 minutes for a first-time setup, plus however long it takes you to find a USB cable that is not secretly just a charging cable.

## Prerequisites

- Arduino IDE 2.x installed
- A micro SD card (any capacity), formatted FAT32
- A USB cable for each ESP32 board (or one cable used twice, no judgment)
- Both ESP32-DevKitC V4 boards assembled with their peripheral components
- A healthy appreciation for the invisible radio landscape you are about to start mapping

## Step 1 — Add the ESP32 Board Package

The Arduino IDE needs to learn that ESP32 boards exist. This is a brief but necessary ritual.

1. Open Arduino IDE → File → Preferences
2. Add to Additional boards manager URLs:
   ```
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   ```
3. Install `esp32` by Espressif Systems, version `esp32:esp32@2.0.8`

Version pinning is not pedantry. Later versions have changed WiFi stack behavior in ways that affect scanning. Ask anyone who skipped this step and spent an afternoon wondering why their channel counts were wrong.

## Step 2 — Install Required Libraries

Six libraries, each doing something the firmware cannot live without. Install them all through Arduino IDE's Library Manager unless otherwise noted.

| Library | Author | Version |
|---|---|---|
| MicroNMEA | Steven Marple | 2.0.6 |
| Adafruit GFX Library | Adafruit | 1.11.10 |
| Adafruit SSD1306 | Adafruit | 2.5.11 |
| OneWire | Paul Stoffregen | 2.3.8 |
| GParser | AlexGyver | 1.5.2 |
| NimBLE-Arduino | h2zero | 2.3.9 |

NimBLE-Arduino is the reason this device can scan Bluetooth without the WiFi stack having a quiet crisis. It is doing a lot of heavy lifting and deserves your appreciation.

## Step 3 — Arduino IDE Board Settings

These settings matter. The partition scheme in particular determines whether OTA updates will work at all. Do not let the IDE talk you into its defaults.

| Setting | Value |
|---|---|
| Board | ESP32 Dev Module |
| Upload Speed | 921600 |
| CPU Frequency | 240MHz (WiFi/BT) |
| Flash Frequency | 80MHz |
| Flash Mode | DIO |
| Flash Size | 4MB (32Mb) |
| Partition Scheme | Minimal SPIFFS (1.9MB APP with OTA/190KB SPIFFS) |

## Step 4 — Flash Side A

Open `A/A.ino` in Arduino IDE. Select your board and port. Click Upload. Side A is the one responsible for GPS and storage — flash it first so it has somewhere to put things when Side B starts handing it network observations.

## Step 5 — Flash Side B

Open `B/B.ino`. Same board settings. Flash it. Side B is the scanner — it will start finding networks almost immediately after boot, which is either exciting or mildly alarming depending on how dense your neighborhood's WiFi situation is.

## Step 6 — Prepare the SD Card

Format the SD card as FAT32. Drop in a `cfg.txt` if you have one ready (see the Configuration page). The device will create its log files automatically on first boot. No subdirectory setup required. The wardriver is not precious about folder structure.

## Step 7 — First Boot and Network Configuration

On first boot, the device creates a WiFi access point:

- SSID: `wardriver`
- Password: `wardriver.uk`

Connect to it from your phone or laptop and navigate to `http://192.168.4.1/`. Enter your home network credentials so the device can connect for WiGLE uploads. The web interface is only available for 60 seconds after boot by default, so do not get distracted.

## Step 8 — Go Wardriving

Take it outside. Ideally attach an external antenna to the WROOM-32U's U.FL connector. Put it in your car or bag. Drive, walk, or cycle through your neighborhood. When you return, reconnect to the `wardriver` AP (or your home network if configured), download the CSV from the web interface at `http://192.168.4.1/`, and upload it to WiGLE.

That unremarkable Tuesday errand run is now a contribution to the global wireless map. You are welcome, science.
