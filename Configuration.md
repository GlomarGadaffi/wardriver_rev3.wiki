# Configuration

The wardriver is configured through plain text files on the SD card. No special tools, no app, no proprietary format — just a file you can edit in any text editor, including Notepad if you are feeling retro. The device reads configuration at boot, so changes take effect on the next power cycle.

## cfg.txt

Place `cfg.txt` in the SD card root. One `key=value` pair per line. Lines starting with `#` are comments. Lines with mistakes are ignored, which is either forgiving or silent — watch the OLED on boot to verify your settings were picked up.

A minimal working cfg.txt might look like this:

```
# wardriver_rev3 configuration
con_ssid=MyHomeNetwork
con_psk=MyPassword
scanble=yes
tempunits_c=yes
```

And a maximalist one might span 30 lines, configure fallback networks, lock out factory resets, and auto-reboot every 8 hours. The device accommodates both dispositions without complaint.

### Key Reference

| Key | Default | Description |
|---|---|---|
| `rotate_display` | `no` | Rotate OLED 180° — useful if your enclosure mounts the display upside-down |
| `tempunits_c` | `yes` | Temperature in Celsius. Set to `no` for Fahrenheit if you prefer your thermal readings spicy |
| `gps_baud_rate` | `9600` | GPS module serial baud rate — check your module's datasheet if you are getting garbage |
| `gps_allow_stale_time` | `60000` | ms to log using cached GPS after signal loss — useful in tunnels and car parks |
| `force_lat` / `force_lon` | `0` | Override GPS with fixed coordinates — for stationary scanning, or if your GPS module has called in sick |
| `scanble` | `yes` | Enable BLE scanning. Disabling it allows access to all 14 WiFi channels simultaneously, trading Bluetooth coverage for WiFi density |
| `sb_bw16` | `no` | Use BW16 module on Side B for 5 GHz scanning |
| `con_ssid` / `con_psk` | _(none)_ | Primary WiFi network for web interface access and WiGLE upload |
| `fb_ssid` / `fb_psk` | _(none)_ | Fallback network if the primary is unavailable |
| `con_ssid_update` | `no` | Update saved WiFi credentials from cfg.txt on next boot, then sets itself back to `no` |
| `web_timeout` | `60000` | ms the web interface stays active after boot — increase if 60 seconds is not enough time to connect |
| `pcb_baud_rate_high` | `921600` | Inter-board baud rate after initial handshake — leave this alone unless you are debugging issues #239/#240 |
| `auto_reset_ms` | `0` | Auto-reboot interval in milliseconds. Minimum 7,200,000 ms (2 hours). Good for multi-day deployments where you would rather not babysit the hardware |
| `nets_over_uart` | `no` | Stream all network observations over USB serial in real time — useful for integration with a laptop, Raspberry Pi, or general curiosity |
| `block_resets` | `no` | Prevent factory resets — handy for deployed units where a well-meaning power-cycle should not undo your configuration |
| `block_reconfigure` | `no` | Skip first-time network configuration screen — for units that already know where they are going |

## bl.txt

The blacklist. Your home network does not need to be in WiGLE. Your neighbor's network probably does not need to be there either, and excluding it is a considerate gesture. One entry per line, maximum 20 entries.

```
MyHomeNetwork
AA:BB:CC:DD:EE:FF
```

SSIDs are matched case-sensitively. If an SSID contains commas, carriage returns, or other characters that corrupt CSV rows (see issue #156), blacklist by MAC address instead of by name — the MAC is always safe to match on.

The blacklist silently drops matching entries before they reach the log file. They are seen, recognized, and released. Like a very polite bouncer who does not make a scene.
