# OTA Update

The device supports two OTA methods.

---

## Update from Web UI (recommended)

The **INFO tab** shows the current firmware version and a button to check for updates.

### Automatic check on connection

Every time a browser connects to the device, the web interface queries the GitHub Releases API. If a newer version is available, the update confirmation dialog appears immediately without any user action.

### Manual check

Click the **update** button in the INFO tab to check on demand. If the firmware is already up to date, a toast notification confirms it.

### Flow

1. Update check runs automatically on connection (or manually via the update button)
2. If a newer version is available, a confirmation dialog appears
3. After confirming, the update runs automatically:

| Step | Description |
|---|---|
| **Backup config** | Saves `config.json`, `wifi.json`, `mqtt.json`, `timers.json`, `bambu.json` to NVS |
| **Update filesystem** | Downloads and flashes `filesystem.bin` (new web UI) |
| **Restore config** | Writes the backed-up files back to LittleFS |
| **Update firmware** | Downloads and flashes `firmware.bin`, device reboots |

4. Progress percentage is shown in real time for both steps
5. The page reloads automatically once the device is back online

> Wi-Fi credentials and all configuration are preserved across updates.

---

## Automatic Rollback

The firmware uses the ESP32 OTA rollback mechanism to protect against bad updates.

1. After a successful OTA flash, the bootloader marks the new firmware as **pending verification**
2. The new firmware boots and runs `setup()`
3. At the end of `setup()`, the firmware calls `esp_ota_mark_app_valid_cancel_rollback()` to confirm it is working
4. If the firmware crashes, panics, or is killed by the watchdog **before** reaching that call, the next boot automatically reverts to the previous firmware

The rollback feature requires the bootloader to be compiled with `CONFIG_BOOTLOADER_APP_ROLLBACK_ENABLE=y`, set in `sdkconfig.defaults` and included in all releases.

A **60-second task watchdog** is armed on the Arduino loop at the end of `setup()`. If the loop ever stops feeding it - a deadlock, a network call that never returns - the device panics and reboots rather than sitting there unresponsive.

---

## OTA via PlatformIO (ArduinoOTA)

The `esp32c3_ota` environment is preconfigured:

```bash
pio run -e esp32c3_ota --target upload
```

It uploads to `ringlight.local`. Edit `upload_port` in `platformio.ini` to target an IP address instead.

---

## Firmware Sources

OTA updates download from the latest GitHub Release:

| File | Description |
|---|---|
| `firmware.bin` | Application firmware |
| `filesystem.bin` | LittleFS image (web UI + assets) |

Both are published automatically by the release workflow when a `v*` tag is pushed. Pushes to `main` publish a `dev-latest` prerelease instead, which is **not** picked up by the OTA updater.

### Partition layout

| Partition | Offset | Size |
|---|---|---|
| nvs | 36K | 20K |
| otadata | 56K | 8K |
| app0 (ota_0) | 64K | 1856K |
| app1 (ota_1) | 1920K | 1856K |
| spiffs (LittleFS) | 3776K | 256K |
| coredump | 4032K | 64K |

Two equally sized app slots are what make OTA and automatic rollback possible: the new firmware is written to the inactive slot while the running one stays untouched.
