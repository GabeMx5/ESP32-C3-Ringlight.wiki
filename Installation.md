# Installation

## Web Installer (recommended)

Flash the firmware directly from the browser - no tools required.

**Requirements:**
- Chrome or Edge on desktop (Web Serial API)
- USB cable (data, not charge-only)

1. Open **[https://gabemx5.github.io/ESP32-C3-Ringlight/](https://gabemx5.github.io/ESP32-C3-Ringlight/)**
2. Connect the device via USB
3. Click **Install** and select the serial port
4. Wait for the flash to complete

### Wi-Fi Setup (Improv Serial)

After flashing, the device enters the **Improv Wi-Fi wizard** automatically:

1. The installer shows a Wi-Fi configuration dialog
2. Enter your SSID and password within **1 minute**
3. The device connects, saves the credentials and reboots
4. Open `http://ringlight.local` in your browser

> The Improv wizard only runs on first boot when no Wi-Fi credentials are saved. On subsequent reboots the device connects automatically.

#### Improv timeout - Access Point fallback

If no credentials are entered within **60 seconds**, the wizard times out and the device automatically reboots into **Access Point mode**:

| Parameter | Value |
|---|---|
| SSID | `Ringlight` |
| IP | `192.168.4.1` |
| Timeout | 10 minutes, then auto-restart |

Connect to the `Ringlight` network and open `http://192.168.4.1` to configure Wi-Fi from the **SETTINGS tab** of the web interface. Once credentials are saved the device reboots and connects normally.

> The AP timeout is suspended while a client is connected to the access point, so the device will not reboot out from under you in the middle of configuring it.

---

## USB Flash via PlatformIO

For development builds (no Improv wizard):

```bash
# Install dependencies and build
pio run -e esp32c3

# Flash firmware
pio run -e esp32c3 --target upload

# Upload filesystem (web UI)
pio run -e esp32c3 --target uploadfs

# Monitor serial output
pio device monitor
```

The `uploadfs` target first runs `compress_web.py`, which gzips everything in `src_data/` into `data/` before building the LittleFS image.

### OTA (after first flash)

The `esp32c3_ota` environment is already configured for wireless upload:

```bash
pio run -e esp32c3_ota --target upload
```

It uploads to `ringlight.local`. Change `upload_port` in `platformio.ini` to use an IP address instead.

---

## Local development Wi-Fi defaults

`data/wifi.json` is **git-ignored**. Copy `data/wifi.example.json` to `data/wifi.json` and fill in your credentials to have a working default every time you re-flash the filesystem during development.

> Never build a release filesystem image on a machine that has a real `data/wifi.json` - the credentials would be baked into `filesystem.bin`. The CI release workflow builds from a clean checkout and fails the build if any credential file is present.

---

## Resetting Wi-Fi credentials

Delete `/wifi.json` from the device filesystem, or use the **Restore** function in the INFO tab with a backup that has no Wi-Fi config.
