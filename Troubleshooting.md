# Troubleshooting

Something is wrong. The OLED is blank, the CSV is empty, or the SIM800L is staging its hourly protest. Most problems have a known cause and a straightforward fix. Work through this list from top to bottom before rewiring everything.

## Device won't boot / OLED shows nothing

The SD card is missing, not inserted fully, or not formatted as FAT32. The device requires an SD card to boot — this is not optional, and it will not tell you much without one. Remove the card, format it FAT32 on a computer, reinsert it firmly, and try again.

If the SD card is correctly formatted and present, check the SPI wiring to the SD module. GPIO 5 is CS on Side A — a floating or shorted CS line will prevent SD initialization.

## OLED shows "WRONG SIDE"

Side A firmware was flashed to the Side B board, or vice versa. The firmware checks which side it is and refuses to pretend otherwise. Re-flash the correct `.ino` file to the correct board. Label your boards. Future you will appreciate this.

## Upload hangs / times out

The most common cause is a USB cable that only carries power and not data. This is more common than it should be, and the cable will look identical to a data cable. Try a different cable first — ideally one you have verified works for data transfer with another device.

If a confirmed data cable does not help: hold the BOOT button on the ESP32 during the start of the upload process. Also try reducing the upload speed from 921600 to 115200 in the Arduino IDE board settings. Slower is more reliable over longer or lower-quality cables.

## Web interface not accessible at 192.168.4.1

Two things to check, in order:

1. Are you connected to the `wardriver` AP, not your home WiFi? The 192.168.4.1 address only exists on the AP network.
2. Has the web interface timed out? By default it shuts down after 60,000 ms (60 seconds) to free resources for scanning. Increase `web_timeout` in cfg.txt if you need more time to connect. Power-cycle the device after changing the value — it takes effect at boot.

## No GPS fix

Move outdoors with a clear view of the sky. A cold start on a GPS module can take 1–5 minutes even with good sky visibility — this is the GPS hardware negotiating with satellites, and it cannot be rushed. Inside a building, next to a metal roof, or in an urban canyon with poor sky view, it can take much longer or fail entirely.

Check that `gps_baud_rate` in cfg.txt matches your GPS module's configured baud rate. A mismatch produces a stream of garbage data that looks like serial activity but contains no valid NMEA sentences.

## Corrupted CSV rows

SSIDs containing commas, newlines, carriage returns, or quotes can break CSV row boundaries (issue #156). The wardriver writes the SSID as-seen, which means a network named `Free,WiFi` will corrupt the column structure of its row.

The fix: add the network to bl.txt by MAC address. A MAC is always safe to match on, regardless of what the SSID contains.

## Random reboots

Almost always the SIM800L. It draws up to 2A in bursts during GSM network registration, which exceeds what most shared power rails can supply cleanly.

The fix:
- Add a 470 µF capacitor at the SIM800L VCC pin, physically close to the module
- Power it from a dedicated 4.0–4.2V supply, not the ESP32's 5V rail
- Keep supply wires short and low-resistance

If you are not using the SIM800L, ensure `sb_bw16=no` and the module is not powered. A partially initialized GSM module is worse than a fully absent one.

## OTA update fails

OTA requires the Minimal SPIFFS partition scheme. If you flashed with a different partition scheme, OTA will not have the allocated space it needs and will refuse to proceed. Re-flash both boards with the correct partition setting and try again.

OTA also requires internet access from the device's perspective — it will not work if the device is only in AP mode. Ensure your home network credentials are configured and the device has connected to them.

## Inter-board communication errors

The two boards are not talking. Work through this checklist:

1. Verify UART wiring: Side A GPIO 27 (TX) connects to Side B GPIO 14 (RX), and Side A GPIO 14 (RX) connects to Side B GPIO 27 (TX). TX and RX must be cross-connected — they do not talk to themselves.
2. Verify shared GND between the two boards.
3. Verify both boards are running the same firmware version. A version mismatch can cause the handshake to fail silently.
4. If the baud rate negotiation is failing (issues #239, #240), remove the `pcb_baud_rate_high` line from cfg.txt to force the boards to communicate at the default 115,200 baud for the entire session. Slower, but stable.

If the boards were communicating and stopped after a cfg.txt change, that line is the first suspect.
