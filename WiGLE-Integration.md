# WiGLE Integration

WiGLE.net is the world's largest public wireless network database, built scan by scan, drive by drive, by people exactly like you who looked at a street and thought "I wonder what networks are in there." The wardriver logs natively in WiGLE CSV 1.6 format and supports both manual file upload and direct on-device upload — no conversion, no intermediate tools, no friction between your hardware and the map.

Every CSV you upload adds your coverage to the global picture. Over enough contributors and enough drives, the map becomes genuinely remarkable: a crowd-sourced atlas of invisible infrastructure, built by hobbyists with soldering irons and curiosity.

## CSV Column Reference

The first two lines of every log file are the WiGLE CSV header. Do not edit them. Do not move them. The upload validator is not flexible about this.

```
MAC,SSID,AuthMode,FirstSeen,Channel,Frequency,RSSI,CurrentLatitude,CurrentLongitude,AltitudeMeters,AccuracyMeters,RCOIs,MfgrId,Type
```

A few columns worth understanding:

- **Frequency**: In MHz. Channel 6 appears as 2437. Channel 36 (5 GHz) appears as 5180. This is not the channel number — it is the actual radio frequency.
- **RSSI**: In dBm, always negative. A value of -50 is a strong signal. A value of -90 means the access point exists somewhere in that direction, probably.
- **Type**: One of `WIFI`, `BT`, `BLE`, `GSM`, or `LTE`. WiGLE uses this to color-code entries on the map and to route records to the right database table.
- **AuthMode**: The security capabilities advertised in the beacon — `[WPA2-PSK-CCMP][ESS]`, `[OPEN]`, and so on. This is what the access point announces publicly. The wardriver does not probe further.

## Direct Upload Setup

The device can upload directly to WiGLE from its web interface, which means you can go from parked car to uploaded contribution without ever touching a laptop.

1. Get a WiGLE API token: wigle.net → Account → API Token
2. Connect to the device AP or your home network
3. Navigate to `http://192.168.4.1/`
4. Enter your API Name and API Token in the WiGLE section
5. Select a CSV file from the SD card
6. Upload

The token is stored on the device. You only need to enter it once per device, not once per upload session.

## File Naming

The device names log files automatically using the format:

```
YYYY-MM-DD_ID_wd3__NUM.csv
```

The `ID` segment is derived from the device's MAC address — which means if you run multiple Rev3 units, their files will not collide on the SD card or in WiGLE's upload history. A small but thoughtful detail.

## Verifying Your Upload

After uploading, visit wigle.net/uploads and click the transaction ID for your file. Download the KML and open it in Google Earth or any KML viewer. You should see a GPS track matching your actual route. If the track looks like abstract art, check your GPS fix quality — the `gps_allow_stale_time` setting controls how long the device will log using a cached position after signal loss, and a generous value in a GPS-hostile environment (parking garages, dense urban canyons) can produce optimistic-looking coverage.

Verify the track before your next outing. Catching a GPS misconfiguration early is much less discouraging than discovering it after three weeks of drives.

## Understanding Your Statistics

WiGLE's statistics page will show your lifetime network count climbing after each upload. The number is a count of unique observations attributed to your account across all time. Some wardrivers find this mildly motivating. Others find it extremely motivating. This is considered normal.
