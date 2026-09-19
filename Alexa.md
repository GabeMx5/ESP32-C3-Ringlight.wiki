# Alexa

The device emulates a **Philips Hue Bridge** on the local network, allowing Alexa to discover and control the ring with voice commands - no cloud account, no external service, no skill required.

---

## How It Works

The firmware implements a custom Hue Bridge emulation (no external library). It responds to UPnP/SSDP discovery requests on the local network, presenting itself as a Hue bridge with five devices: one colour light for the ring itself and four on/off switches for effects.

Alexa communicates directly with the device over HTTP on the local network. No internet connection is involved after initial discovery.

---

## Setup

1. Make sure the device and the Alexa speaker are on the same Wi-Fi network.
2. Say **"Alexa, discover devices"** (or open the Alexa app -> Add Device -> Other -> Discover).
3. Alexa finds five devices:

| Alexa device name | Function |
|---|---|
| Ringlight | The ring - full RGB colour and brightness control |
| Ringlight spinner | Spinner effect on/off |
| Ringlight rainbow | Rainbow effect on/off |
| Ringlight party | Party effect on/off |
| Ringlight chase | Chase effect on/off |

> **Note:** If you previously discovered the device with an older firmware version, delete the existing Ringlight devices from the Alexa app before running a new discovery.

---

## Voice Commands

### The ring

| Command | Effect |
|---|---|
| "Alexa, turn on Ringlight" | Turns the ring on (restores last colour) |
| "Alexa, turn off Ringlight" | Turns the ring off |
| "Alexa, set Ringlight to red" | Sets the ring to red |
| "Alexa, dim Ringlight to 50%" | Scales the current colour to 50% brightness |

Brightness commands keep the current hue - the firmware scales the existing RGB values rather than replacing them.

Colour and brightness changes are applied immediately and broadcast to the web interface via WebSocket. If the **Make changes persistent** toggle is enabled (INFO tab), the new state is saved to flash.

### Effects

| Command | Effect |
|---|---|
| "Alexa, turn on Ringlight spinner" | Starts the spinner |
| "Alexa, turn off Ringlight spinner" | Stops the spinner |
| "Alexa, turn on Ringlight rainbow" | Starts the rainbow |
| "Alexa, turn on Ringlight party" | Starts party mode |
| "Alexa, turn on Ringlight chase" | Starts the chase |

Turning on any effect switch disables the others, matching the exclusivity rule in [[Effects]].

---

## Notes

- Discovery must be re-run if the device IP address changes (e.g. after a DHCP lease renewal). Assigning a static IP or DHCP reservation avoids this.
- The Alexa integration runs entirely on the local network - no internet connection is required.
- While BambuLab printer mode is active, colour commands to the ring are ignored until the mode is switched off. Effect switches cancel printer mode.
