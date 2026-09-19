# Effects

Continuous effects are mutually exclusive - enabling one automatically disables all others and turns off the solid base colour.

> **BambuLab mode** is also an effect and overrides all others when active. See [[BambuLab]] for details.

Effects that care about position use the logical pixel mapping described in [[Home]] (Origin / Reverse).

---

## Continuous effects

### Spinner

A comet chasing around the ring: a bright head with a fading tail.

| Parameter | Description |
|---|---|
| **Colour** | RGB colour of the head |
| **Tail** | Number of trailing pixels (0-11), each dimmer than the last |
| **Speed** | Milliseconds per pixel step |
| **Clockwise** | Direction of travel |

---

### Rainbow

Continuous HSV spectrum rotating around the ring - each pixel sits 30 degrees of hue apart, so the full spectrum is visible at once.

| Parameter | Description |
|---|---|
| **Cycle time** | Seconds for a full colour revolution |

---

### Party

Random flashing across all 12 pixels simultaneously.

| Parameter | Description |
|---|---|
| **Madness** | 1-10, controls flash speed and randomness |

---

### Chase

Alternating pixels lit and dark, rotating around the ring - a theatre-marquee chase.

| Parameter | Description |
|---|---|
| **Colour** | RGB colour of the lit pixels |
| **Speed** | Milliseconds per step |

---

### Progress

A progress arc drawn from logical pixel 0 clockwise.

| Parameter | Description |
|---|---|
| **Percent** | 0-100 |
| **Foreground** | Colour of the filled arc |
| **Background** | Colour of the remaining pixels |

The boundary pixel is dimmed proportionally to the fractional part, so the arc moves smoothly rather than in 8.3% jumps.

---

### Clock

An analogue clock face on the ring: each pixel is one hour position.

| Hand | Position | Default colour |
|---|---|---|
| **Hours** | Hour of the day mapped to 12 positions | Orange |
| **Minutes** | Minute mapped to 12 positions | Green |
| **Seconds** | Second mapped to 12 positions | Dim blue |

All three hand colours are configurable from the FX tab and persisted in `config.json`. When two hands land on the same pixel the colours are blended.

> Requires NTP time. Configure the NTP server and timezone in the SETTINGS tab.

---

## One-shot effects

These run once and then return the ring to whatever it was showing before.

### Wipe

Lights the ring one pixel at a time from logical pixel 0, then clears it the same way.

| Parameter | Description |
|---|---|
| **Colour** | RGB colour |
| **Speed** | Milliseconds per pixel |

---

### Morse Code

Flashes the whole ring in Morse code for any text entered by the user.

- Supported characters: A-Z, 0-9 and spaces
- Each character is separated by a short pause

---

### Random Yes/No

The ring spins with increasing speed, then reveals the answer:

- **Green** = Yes
- **Red** = No

#### Betting

Before the animation starts, the web interface asks the user to pick a colour - **red** or **green**. Once picked, the animation runs and the firmware compares the pick with the outcome:

- Pick matches the result -> **WINNER**
- Pick does not match -> **LOOSER**

The firmware owns the outcome, so every connected client sees the same verdict. Triggering the effect from MQTT or HTTP without a `pick` field runs it without a bet and simply shows yes or no.

---

### Weather Color

Splits the ring into three arcs of four pixels, each coloured from real-time weather data fetched from [Open-Meteo](https://open-meteo.com/):

| Pixels | Data | Colour mapping |
|---|---|---|
| 0-3 | Weather condition | Yellow = clear day - Dark blue = clear night - Steel blue = cloudy - Gray = fog - Light blue = drizzle - Blue = rain - Ice white = snow - Purple = storm |
| 4-7 | Temperature | Blue = 5 C -> Red = 30 C (linear HSV) |
| 8-11 | Humidity | Yellow = 0% -> Green = 50% -> Blue = 100% |

The overlay is shown for 15 seconds, then the ring returns to its previous state.

> Requires a location to be configured in the INFO tab. The button is disabled until weather data is available.

---

### Air Quality Color

Same three-arc layout, coloured from the [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api):

| Pixels | Data | Colour scale |
|---|---|---|
| 0-3 | PM2.5 (ug/m3) | Green &lt;12 - Yellow &lt;35 - Orange &lt;55 - Red above |
| 4-7 | PM10 (ug/m3) | Green &lt;20 - Yellow &lt;40 - Orange &lt;140 - Red above |
| 8-11 | NO2 (ug/m3) | Green &lt;40 - Yellow &lt;100 - Orange &lt;200 - Red above |

The colour scale follows standard AQI thresholds: green = good, yellow = moderate, orange = unhealthy for sensitive groups, red = unhealthy.

> Requires a location to be configured in the INFO tab. Data is updated every 30 minutes.
