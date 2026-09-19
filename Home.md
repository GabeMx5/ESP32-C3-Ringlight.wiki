# ESP32-C3 Ringlight

A smart WS2812B ring light based on the **Seeed XIAO ESP32-C3**, controllable via browser with a PWA web interface, MQTT/Home Assistant integration, Alexa voice control and scheduled timers.

## Pages

- [[Installation]] — Flash via web installer or USB
- [[Web Interface]] — Browser-based control panel
- [[Effects]] — Ring effects and games
- [[MQTT and Home Assistant]] — Integration and auto-discovery
- [[Alexa]] — Local-network voice control via Hue Bridge emulation
- [[OTA Update]] — Wireless firmware updates
- [[Wiring]] — Hardware connections
- [[HTTP API]] — HTTP endpoints and WebSocket protocol
- [[Serial Console]] — Interactive serial command interface
- [[BambuLab]] — BambuLab printer integration and printer mode

## Quick Start

1. Open the [Web Installer](https://gabemx5.github.io/ESP32-C3-Ringlight/) in Chrome or Edge
2. Connect the device via USB and click **Install**
3. Follow the Wi-Fi setup wizard (Improv Serial)
4. Open `http://ringlight.local` in your browser

## Hardware

| Component | Detail |
|---|---|
| MCU | Seeed XIAO ESP32-C3 |
| LEDs | 12x WS2812B ring on GPIO 4 |
| Storage | LittleFS on internal flash |

## Ring Geometry

Pixel 0 is whatever pixel the data line reaches first, which depends on how the ring is mounted. Effects that care about position — Progress, Clock, Wipe, Spinner — address a **logical** index that the firmware maps onto the physical ring using two settings in the FX tab:

| Setting | Description |
|---|---|
| **Origin** | Which physical pixel is logical pixel 0 (0-11). Rotates the whole pattern. |
| **Reverse** | Flips the direction, for rings wired counter-clockwise. |

Set these once after mounting and every positional effect lines up. They are persisted in `config.json`.

## Rendering

Frames are drawn by a dedicated FreeRTOS task at ~100 fps, running at a higher priority than the Arduino loop. Network work — WebSocket traffic, MQTT, TLS reads from a BambuLab printer — therefore cannot make the animations stutter.
