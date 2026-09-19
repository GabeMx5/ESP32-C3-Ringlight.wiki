# MQTT and Home Assistant

## Configuration

Configure the broker in the **SETTINGS tab** of the web interface (MQTT section):

| Field | Default | Description |
|---|---|---|
| Broker | - | IP or hostname of the MQTT broker |
| Port | 1883 | TCP port |
| Username / Password | - | Optional credentials |
| Client ID | `ringlight` | MQTT client identifier |
| Topic prefix | `ringlight` | Prefix for all topics |

---

## Auto-Discovery (Home Assistant)

On connection, the device publishes Home Assistant MQTT discovery topics automatically. No manual configuration needed. All entities are grouped under a single device named **Ringlight**.

### Light

| Entity | Description |
|---|---|
| Ring | RGB colour and brightness control for the whole ring |

Commands use the HA JSON light schema (`state`, `color`, `brightness`).

### Switches

| Entity | Effect toggled |
|---|---|
| Spinner | Spinner on/off |
| Rainbow | Rainbow on/off |
| Party | Party on/off |
| Chase | Chase on/off |
| Clock | Clock face on/off |
| Progress | Progress arc on/off |

### Buttons

| Entity | Description |
|---|---|
| Random Yes/No | Trigger the yes/no animation |
| Weather Color | Show the weather arcs |
| Air Quality Color | Show the air quality arcs |

### Sensors

| Entity | Unit | Device class | Update interval |
|---|---|---|---|
| Temperature | C | `temperature` | Every 30 minutes |
| Humidity | % | `humidity` | Every 30 minutes |
| Condition | text | - | Every 30 minutes |
| PM2.5 | ug/m3 | - | Every 30 minutes |
| PM10 | ug/m3 | - | Every 30 minutes |
| NO2 | ug/m3 | - | Every 30 minutes |
| Progress | % | - | On change |
| RSSI | dBm | `signal_strength` | Every 60 seconds |

---

## Topics

| Topic | Direction | Description |
|---|---|---|
| `{prefix}/cmd` | Subscribe | JSON command (same format as WebSocket) |
| `{prefix}/status` | Publish | Full device status broadcast |
| `{prefix}/status/ring` | Publish | Ring state and colour (retained) |
| `{prefix}/status/switch/{name}` | Publish | Switch state ON/OFF (retained) |
| `{prefix}/status/progress` | Publish | Progress percentage (retained) |
| `{prefix}/status/weather/temperature` | Publish | Temperature in C (retained) |
| `{prefix}/status/weather/humidity` | Publish | Humidity in % (retained) |
| `{prefix}/status/weather/condition` | Publish | Condition string (retained) |
| `{prefix}/status/airquality/pm2_5` | Publish | PM2.5 in ug/m3 (retained) |
| `{prefix}/status/airquality/pm10` | Publish | PM10 in ug/m3 (retained) |
| `{prefix}/status/airquality/no2` | Publish | NO2 in ug/m3 (retained) |
| `{prefix}/status/rssi` | Publish | WiFi signal strength in dBm (retained) |

Switch ids used in the topic: `spinner`, `rainbow`, `party`, `chase`, `clock`, `progress`.

---

## Command Format

The command topic accepts the same JSON protocol as WebSocket. Examples:

```json
{ "type": "setRing", "on": true, "r": 255, "g": 0, "b": 0 }
{ "type": "setSpinner", "on": true, "r": 0, "g": 120, "b": 255, "tail": 5, "speed": 60, "cw": true }
{ "type": "setRainbow", "on": true, "rainbowCycleTime": 5 }
{ "type": "setParty", "on": true, "partyMadness": 7 }
{ "type": "setChase", "on": true, "speed": 120 }
{ "type": "setClock", "on": true }
{ "type": "setProgress", "on": true, "pct": 42 }
{ "type": "randomYesNo" }
{ "type": "weatherColor" }
{ "type": "airQualityColor" }
{ "type": "allOff" }
```

Also accessible via HTTP POST to `/cmd`. See [[HTTP API]] for the full command reference.
