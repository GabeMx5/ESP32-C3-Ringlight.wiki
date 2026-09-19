# Wiring

## Components

- Seeed XIAO ESP32-C3
- 12x WS2812B LED ring (NeoPixel compatible)

---

## Diagram

```
                +---------------------+
                |     ESP32-C3        |
                |    (XIAO form)      |
                |                     |
           5V  -| 5V              GND |- GND
                |                     |
                |          D2 (GPIO 4)|----------+
                +---------------------+          |
                                                 |
      +------------------------------------------+
      |  data
      v
   +-----------------------------+
   |    WS2812B ring, 12 px      |
   |                             |
   |   DIN ---> px0 ... px11     |
   |                             |
   |   VCC = 5V    GND = GND     |
   +-----------------------------+
```

---

## Pin Summary

| Signal | Pin |
|---|---|
| LED data | **GPIO 4** — labelled **D2** on the XIAO silkscreen |
| LED power | 5V |
| LED ground | GND |

> The firmware refers to the pin by its GPIO number (`LED_DATA_PIN 4` in `src/ringController.h`). On the XIAO ESP32-C3 silkscreen that pad is printed **D2**, not D4.

---

## Notes

- Use a **data-capable** USB cable for flashing
- Power the ring from the 5V pin — do not use 3.3V
- A 300-500 ohm resistor on the data line is recommended to protect against signal reflections
- Add a 100-1000 uF capacitor between 5V and GND near the ring to prevent power spikes
- 12 WS2812B at full white draw roughly 700 mA. USB power is fine for normal use, but for sustained full brightness prefer an external 5V supply with a common ground

---

## Mounting orientation

The firmware does not care which way the ring is mounted. After assembly, open the **FX tab** and adjust **Origin** and **Reverse** until the Progress and Clock effects point the way you expect. See [[Home]] for how the mapping works.
