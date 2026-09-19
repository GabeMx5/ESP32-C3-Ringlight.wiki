# HTTP API

The device exposes a set of HTTP endpoints accessible at `http://<ip>` or `http://ringlight.local`, all on port **80**.

---

## GET `/ping`

Health check.

**Response:** `200 OK` - `pong`

```bash
curl http://ringlight.local/ping
```

---

## POST `/cmd`

Send any command to the device. Accepts the same JSON protocol as WebSocket and MQTT.

**Request body:** `application/json`
**Response:** `200 OK` - `ok` - `400 Bad Request` - `invalid json`

```bash
curl -X POST http://ringlight.local/cmd \
  -H "Content-Type: application/json" \
  -d '{"type":"setRing","on":true,"r":255,"g":0,"b":0}'
```

---

## Commands

### `setRing` - Solid colour

```json
{ "type": "setRing", "on": true, "r": 255, "g": 0, "b": 0, "blink": false }
```

| Field | Type | Description |
|---|---|---|
| `on` | bool | Turn the ring on or off |
| `r`, `g`, `b` | int (0-255) | RGB colour. Any field left out keeps its current value |
| `blink` | bool | Blink mode (500 ms interval) |
| `brightness` | int (0-255) | Scale the current colour, keeping its hue. Ignored if `r` is also given |

Disables any active effect. Ignored while BambuLab printer mode is active.

---

### `getRing` - Request current state

```json
{ "type": "getRing" }
```

Triggers a `ringStatus` and `effectStatus` broadcast.

---

### `allOff` - Turn the ring off

```json
{ "type": "allOff" }
```

Also cancels BambuLab printer mode.

---

### `setSpinner`

```json
{ "type": "setSpinner", "on": true, "r": 0, "g": 120, "b": 255, "tail": 5, "speed": 60, "cw": true }
```

| Field | Type | Description |
|---|---|---|
| `on` | bool | Enable / disable |
| `r`, `g`, `b` | int | Head colour |
| `tail` | int (0-11) | Trailing pixels |
| `speed` | int (ms) | Milliseconds per step |
| `cw` | bool | Clockwise direction |

---

### `setRainbow`

```json
{ "type": "setRainbow", "on": true, "rainbowCycleTime": 5 }
```

| Field | Type | Description |
|---|---|---|
| `rainbowCycleTime` | int (seconds) | Duration of a full colour revolution |

---

### `setParty`

```json
{ "type": "setParty", "on": true, "partyMadness": 7 }
```

| Field | Type | Description |
|---|---|---|
| `partyMadness` | int (1-10) | Flash speed and randomness |

---

### `setChase`

```json
{ "type": "setChase", "on": true, "r": 255, "g": 255, "b": 255, "speed": 120 }
```

---

### `setClock`

```json
{ "type": "setClock", "on": true,
  "hr": 200, "hg": 40, "hb": 0,
  "mr": 0,   "mg": 180, "mb": 0,
  "sr": 0,   "sg": 0,   "sb": 60 }
```

| Field | Description |
|---|---|
| `hr`, `hg`, `hb` | Hours hand colour |
| `mr`, `mg`, `mb` | Minutes hand colour |
| `sr`, `sg`, `sb` | Seconds hand colour |

Any colour field left out keeps its stored value. Colours persist across reboots.

---

### `setProgress`

```json
{ "type": "setProgress", "on": true, "pct": 42,
  "fr": 0, "fg": 200, "fb": 0,
  "br": 0, "bg": 0,   "bb": 20 }
```

| Field | Description |
|---|---|
| `pct` | Percentage 0-100 |
| `fr`, `fg`, `fb` | Foreground (filled arc) colour |
| `br`, `bg`, `bb` | Background (remaining pixels) colour |

---

### `setGeometry` - Ring mounting

```json
{ "type": "setGeometry", "origin": 0, "reverse": false }
```

| Field | Type | Description |
|---|---|---|
| `origin` | int (0-11) | Which physical pixel is logical pixel 0 |
| `reverse` | bool | Flip the direction |

---

### `wipe` - One-shot wipe

```json
{ "type": "wipe", "r": 255, "g": 255, "b": 255, "speed": 60 }
```

---

### `morse` - Morse code

```json
{ "type": "morse", "text": "SOS" }
```

---

### `randomYesNo` - Yes/No animation

```json
{ "type": "randomYesNo", "pick": 1 }
```

| Field | Type | Description |
|---|---|---|
| `pick` | int | `1` bets on green (yes), `0` bets on red (no). Omit for no bet |

When a bet is placed, the resulting `randomResult` broadcast carries a `win` field so every client sees the same WINNER / LOOSER verdict.

---

### `weatherColor` / `airQualityColor`

```json
{ "type": "weatherColor" }
{ "type": "airQualityColor" }
```

Requires a location to be configured and data to be available. Shown as a 15-second overlay.

---

### `setLocation`

```json
{ "type": "setLocation", "latitude": 45.464664, "longitude": 9.188540 }
```

---

### `setConfig` - Persistence toggle

```json
{ "type": "setConfig", "makeChangesPersistent": true }
```

---

### `setBambuMode` / `setBambu` / `setBambuStateColor`

See [[BambuLab]].

---

### `startOTA`

```json
{ "type": "startOTA" }
```

Triggers a full OTA update (filesystem + firmware) from the latest GitHub release. See [[OTA Update]].

---

## GET `/backup`

Download a full configuration backup as a JSON file.

**Response:** `200 OK` - `application/json` with `Content-Disposition: attachment; filename="ringlight-backup.json"`

```bash
curl http://ringlight.local/backup -o ringlight-backup.json
```

---

## POST `/restore`

Restore configuration from a backup file. The device does **not** reboot automatically - use `/restart` afterwards.

```bash
curl -X POST http://ringlight.local/restore \
  -H "Content-Type: application/json" \
  -d @ringlight-backup.json
```

---

## POST `/restart`

Reboot the device.

**Response:** `200 OK` - `restarting`

---

## WebSocket `/ws`

Real-time bidirectional communication. The web interface uses this for all live updates.

- Connects at `ws://<ip>/ws`
- Same JSON command format as `POST /cmd`
- Device broadcasts state changes to all connected clients

### Messages pushed by the device

| Type | Description |
|---|---|
| `ringStatus` | Ring colour, on/off, blink |
| `effectStatus` | Active effect and all effect parameters |
| `configStatus` | Persistence flag and general config |
| `sysInfo` | Dynamic diagnostics (RSSI, heap, uptime) - every second while INFO is open |
| `sysInfoStatic` | Version, IP, MAC, weather, air quality |
| `wifiConfig` / `mqttConfig` / `bambuConfig` | Configuration snapshots |
| `bambuStatus` | Printer connection and state |
| `randomResult` | Yes/No outcome, with `pick` and `win` when a bet was placed |
| `otaStatus` / `otaProgress` | Update state and percentage |

Clients tell the firmware which tab they are viewing (`infoOpen`, `consoleOpen`, `bambuOpen` and their `*Close` counterparts) so the device only pushes the data that is actually being displayed.
