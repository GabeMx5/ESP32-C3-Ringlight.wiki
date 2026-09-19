# Serial Console

The firmware exposes an interactive command interface over the USB serial port. The same commands are also available in the **CON tab** of the [[Web Interface]], without needing a USB connection.

## Connecting

Connect the ESP32-C3 via USB and open a serial monitor at **115200 baud** (8N1).

```bash
# PlatformIO
pio device monitor --baud 115200

# macOS / Linux with screen
screen /dev/tty.usbmodem* 115200
```

Press Enter to get a prompt. Type `help` to list all available commands.

---

## Console Format

The console follows Tasmota conventions:

- Characters are **echoed** as you type them
- **Backspace** (DEL or `\b`) deletes the last character
- Each submitted command is prefixed with `CMD:` before being processed
- Each response line is prefixed with `RST:`
- A `>` prompt is printed after every command

```
> status
CMD: status
RST: Version  : 1.0.0
RST: IP       : 192.168.1.42
RST: SSID     : MyNetwork
RST: RSSI     : -58 dBm
RST: Hostname : ringlight.local
RST: Heap     : 187432 bytes
RST: Uptime   : 3724 s
>
```

---

## Command Reference

```
Commands:
  status                  - device overview
  version                 - firmware version
  ip                      - current IP address
  ssid                    - get WiFi SSID
  ssid <value>            - set WiFi SSID (requires reboot)
  password <value>        - set WiFi password (requires reboot)
  hostname                - get mDNS hostname
  hostname <value>        - set mDNS hostname (requires reboot)
  dhcp                    - show DHCP mode
  dhcp on|off             - enable/disable DHCP (requires reboot)
  staticip <value>        - set static IP (requires reboot)
  subnet <value>          - set subnet mask (requires reboot)
  gateway <value>         - set gateway (requires reboot)
  dns <value>             - set DNS server (requires reboot)
  rssi                    - WiFi signal strength
  wifi                    - WiFi status and last failure reason
  wifi scan               - list the networks in range
  heap                    - free heap memory
  uptime                  - device uptime
  reboot                  - restart device
  mqtt                    - show MQTT configuration
  mqtt broker <value>     - set MQTT broker
  mqtt port <value>       - set MQTT port
  mqtt user <value>       - set MQTT username
  mqtt pass <value>       - set MQTT password
  mqtt clientid <value>   - set MQTT client ID
  mqtt topic <value>      - set MQTT topic prefix
  mqtt enable|disable     - enable/disable MQTT
  bambu                   - show BambuLab config and status
  bambu ip <value>        - set printer IP
  bambu serial <value>    - set printer serial number
  bambu code <value>      - set access code
  bambu enable|disable    - enable/disable BambuLab
  ring                    - show ring colour and effect
  ring on|off             - turn the ring on or off
  ring color <RRGGBB>     - set the ring colour
  ring effect <name>      - none|spinner|rainbow|party|progress|clock|chase
  ring progress <0-100>   - set the progress percentage
  weather                 - show weather and air quality
  weather refresh         - force weather and air quality update
```

---

## Ring Commands

### `ring`

Shows the current ring colour, on/off state and the active effect.

```
> ring
CMD: ring
RST: On     : yes
RST: Colour : FF8000
RST: Effect : spinner
>
```

### `ring color <RRGGBB>`

Sets a solid colour using a six-digit hex value, and disables any active effect.

```
> ring color 00FF80
CMD: ring color 00FF80
RST: Colour set.
>
```

### `ring effect <name>`

Switches the active effect. Valid names: `none`, `spinner`, `rainbow`, `party`, `progress`, `clock`, `chase`.

```
> ring effect clock
CMD: ring effect clock
RST: Effect set to clock.
>
```

### `ring progress <0-100>`

Sets the progress percentage. Useful for driving the ring as a gauge from a script.

```
> ring progress 65
CMD: ring progress 65
RST: Progress set to 65%.
>
```

---

## WiFi Diagnostics

### `wifi`

Shows the connection state and, when a join has failed, the numeric reason code reported by the ESP-IDF stack together with a readable description. This is the fastest way to tell a wrong password from an access point the device simply cannot see.

```
> wifi
CMD: wifi
RST: Status   : connected
RST: SSID     : MyNetwork
RST: Channel  : 11
RST: RSSI     : -58 dBm
RST: Last fail: none
>
```

### `wifi scan`

Lists every network in range with channel, signal strength and authentication mode. Useful for spotting a router that has moved to **channel 12 or 13**, which many ESP32 builds cannot join until the regulatory domain is widened - the firmware configures channels 1-13 for exactly this reason.

---

## Weather Commands

### `weather`

Shows the current weather and air quality readings and when they were last fetched.

### `weather refresh`

Forces an immediate refresh instead of waiting for the 30-minute interval.

---

## Notes

- All WiFi configuration changes (`ssid`, `password`, `hostname`, `dhcp`, `staticip`, `subnet`, `gateway`, `dns`) are written to flash immediately but take effect only after a reboot.
- MQTT, BambuLab and ring changes are applied immediately without a reboot.
- During first-boot Improv Wi-Fi setup the serial console runs concurrently. Bytes starting with `0x49` (`I`, the Improv magic header) are routed to the Improv handler; all other input is handled normally by the console.
- The source code for the serial console is in `src/serialConsole.h`.
