# Web Interface

Accessible at `http://<ip>` or `http://ringlight.local`. Works as a Progressive Web App (PWA) installable on iOS and Android.

Tab buttons are icon-only (no text labels); each button has a tooltip accessible via hover.

---

## HOME Tab

Direct control of the ring:

- **Colour picker** - set any RGB colour
- **ON / OFF** toggle
- **BLINK** toggle - 500 ms blink interval
- Real-time SVG representation of the 12-pixel ring, showing exactly what the hardware is displaying

Changes are saved automatically to flash after a short delay (configurable via the *Make changes persistent* toggle in the INFO tab).

---

## FX Tab

Enable effects with configurable parameters. Continuous effects are mutually exclusive - enabling one disables all others.

The tab also holds the **ring geometry** settings:

| Setting | Description |
|---|---|
| **Origin** | Which physical pixel is logical pixel 0 (0-11) |
| **Reverse** | Flip the direction for counter-clockwise wiring |

Set these once after mounting the ring so positional effects line up. See [[Effects]] for a full description of each effect.

---

## TIMER Tab

Schedule automatic actions with a weekly repeating schedule:

- Up to **50 timers**
- Day selection (Monday-Sunday, multiple days)
- Time (HH:MM:SS)
- **Duration** in seconds - when elapsed the effect stops automatically (0 = no limit)

Available actions:

| Action | Description |
|---|---|
| `all_off` | Turn the ring off |
| `ring` | Set a solid colour |
| `spinner` | Start the spinner |
| `rainbow` | Start the rainbow |
| `party` | Start party mode |
| `chase` | Start the chase |
| `clock` | Start the clock face |
| `progress` | Start the progress arc |
| `wipe` | Run a wipe |
| `morse` | Flash a text in Morse code |
| `random_yes_no` | Run the yes/no animation |
| `weather_color` | Show the weather arcs |
| `air_quality_color` | Show the air quality arcs |
| `bambu_mode_on` | Enable BambuLab printer mode |

Timers are executed based on NTP time. Configure timezone in the SETTINGS tab.

---

## BAMBU Tab

Dedicated tab for BambuLab printer integration, split into three sections: **Bambulab Mode**, **State Colors** and **Connection**. See [[BambuLab]] for full details.

---

## SETTINGS Tab

Combines WiFi and MQTT configuration in a single tab, separated by a divider.

### WiFi section

- Device name (mDNS hostname, default `ringlight`)
- NTP server and timezone
- Wi-Fi SSID and password
- Static IP / subnet / gateway / DNS (leave empty for DHCP)

Saving restarts the device to apply changes.

### MQTT section

- Broker address and port
- Username and password
- Client ID (default `ringlight`)
- Topic prefix (default `ringlight`)
- Enable / disable toggle

Real-time connection status indicator. See [[MQTT and Home Assistant]] for details.

---

## INFO Tab

System diagnostics: IP, SSID, RSSI, free heap, uptime, MQTT status, MAC address, CPU frequency, chip model, Wi-Fi channel, and **Loop max** - the longest single iteration of the Arduino loop since boot, useful for spotting network stalls.

Data is split into two categories:
- **Static** (version, IP, MAC, weather/AQ) - sent once when the WebSocket connects and again whenever weather or air quality data refreshes
- **Dynamic** (RSSI, heap, uptime, MQTT and BambuLab connection states) - server-pushed every second, but only while the INFO or SETTINGS tab is open; no client-side polling

When a Wi-Fi connection has failed, an extra row shows the **failure reason** reported by the ESP-IDF stack (wrong password, AP not found, timeout, and so on) so a join problem can be diagnosed without a serial cable.

When BambuLab is configured, two additional rows appear:

- **BambuLab** - `Connected` (green) or `Disconnected` (red)
- **Bambu idle** - time spent in Idle or Finished state

### Location, Weather and Air Quality

Tap the map icon next to **Location** to open an interactive OpenStreetMap overlay and set the device position by clicking the map. The overlay is hidden until you open it.

Once a location is set, weather (condition, temperature, humidity) and air quality (PM2.5, PM10, NO2) are displayed with colour-coded indicators. Both are fetched every 30 minutes.

### Backup & Restore

- **Backup** - downloads `ringlight-backup.json` containing `config.json`, `wifi.json`, `mqtt.json`, `timers.json` and `bambu.json`
- **Restore** - uploads a backup file and reboots the device

### Firmware Update

The **Update** button checks GitHub for a newer release. If available, it flashes firmware and filesystem OTA with automatic config backup/restore. See [[OTA Update]].

### Make changes persistent

When disabled, ring and effect changes are not written to flash - useful for temporary configurations that should not survive a reboot.

---

## CON Tab

A browser-based serial console, similar to Tasmota's web console.

- **Output area** - mirrors the full USB serial output in real time (WiFi events, WebSocket connections, OTA progress, MQTT, command responses), streamed via WebSocket
- **Input field** - type any command supported by the [[Serial Console]] and press **Send** or **Enter**
- **Command history** - Up/Down arrow keys navigate previously sent commands; history is persisted in IndexedDB and survives page reloads
- Commands you send are shown in blue; device output is shown in green

Console output is streamed only while this tab is open - the firmware tracks which clients are viewing the console and stops buffering output for clients that have navigated away, saving bandwidth and heap. The buffer is bounded and drops the oldest lines when full, reporting how many were dropped.
