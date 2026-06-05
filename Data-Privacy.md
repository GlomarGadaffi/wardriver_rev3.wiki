# Data Privacy

Wardriving sits at an interesting intersection of radio hobby, data collection, and public infrastructure mapping. This page explains exactly what the device collects, what happens to it when you upload, and what you should think about before scanning in your jurisdiction.

None of this is legal advice. Treat it as an informed starting point for your own research.

## What the Device Collects

The wardriver observes what is already being broadcast into public space:

- **WiFi**: BSSID (the router's MAC address), SSID (the network name), security capabilities as advertised in the beacon, RSSI (signal strength), channel, GPS coordinates, and timestamp.
- **Bluetooth/BLE**: Device MAC address, device name if broadcast, RSSI, GPS coordinates, and timestamp.
- **GSM**: Cell tower identifiers (MCC, MNC, LAC, CID), signal strength, GPS coordinates, and timestamp.

The device does NOT connect to any observed network. It does not capture packets. It does not record client device data — the phones and laptops associated with these networks are invisible to it. It sees the lighthouse, not the ships.

This is a passive observer. It watches what is being announced to anyone listening and writes it down.

## What Gets Uploaded to WiGLE

When you upload a file, the following fields become searchable in WiGLE's public database: BSSID, SSID, security type, GPS location, and signal strength. Your WiGLE username is associated with the upload and visible to other WiGLE users.

This is worth thinking about before you upload scans from your own street. WiGLE supports removal requests via email to `WiGLE-admin [at] WiGLE.net`, but it is easier to use `bl.txt` to prevent your home network from being logged in the first place.

## The bl.txt Strategy

Add your home network, your neighbors' networks (if they have asked), and any other SSIDs you would prefer not to contribute to the public record. The blacklist runs before logging, so excluded networks never touch the CSV file. See the Configuration page for syntax.

Blacklisting by MAC address is more reliable than by SSID for networks with unusual characters in their names.

## Legal Notes

Passive scanning of publicly broadcast beacon frames is generally treated as passive observation in most jurisdictions — receiving a public broadcast, not accessing a private system. However:

- **Some jurisdictions** have broad computer access laws that have been applied to wardriving. Know your local law before you drive.
- **EU/GDPR**: SSIDs can constitute personal data if they contain a person's name (e.g., "John Smith's iPhone Hotspot"). Logging and uploading such SSIDs may trigger GDPR obligations. Consider blacklisting obviously personal SSIDs.
- **Driving**: If the device is in a vehicle, the driver should not be operating it. Mount it, start it, and let it log autonomously.
- **Private property**: Being on private property while scanning may create separate legal exposure regardless of what the device does with radio signals.

The wardriving community has operated openly and legally for decades. It is a mapping exercise, not an intrusion — but the law in your specific location is yours to verify.
