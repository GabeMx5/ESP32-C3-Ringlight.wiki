# BambuLab Integration

The device can connect to a **BambuLab printer** on the local network via MQTT TLS and display the print status on the ring in real time, including a live progress arc.

---

## How It Works

The device connects to the printer's built-in MQTT broker on port **8883** using TLS (certificate not verified). After connecting it subscribes to the printer's status topic and waits for the printer to publish its state - the printer sends periodic updates autonomously within seconds of a new subscriber connecting, so no explicit state request is needed.

The firmware reads two fields from those reports: `gcode_state` for the printer state and `mc_percent` for the print progress.

> The firmware deliberately never requests `pushall`. That response is around 17 KB and overflows the 16 KB TLS receive buffer in the pre-built Arduino SDK, which causes heap corruption and a crash. The small periodic reports carry everything needed.

---

## Configuration

Open the **BAMBU tab** in the web interface. In the **Connection** section:

| Field | Description |
|---|---|
| **Enable BambuLab** | Master toggle - must be checked to connect |
| **Printer IP** | Local IP address of the printer (e.g. `192.168.1.156`) |
| **Serial Number** | Visible on the printer display or in BambuStudio |
| **Access Code** | 8-character LAN access code (Settings -> Network -> LAN access code on the printer) |

Press **Save** to apply. The connection is established immediately without a reboot.

Credentials are stored in `/bambu.json` on the device (excluded from version control). They are included in the **Backup / Restore** function.

---

## Printer States

| State | Display label |
|---|---|
| `IDLE` | Idle |
| `PREPARE` | Preparing |
| `RUNNING` | Printing |
| `PAUSE` | Paused |
| `FINISH` | Finished |
| `FAILED` | Failed |
| `INIT` | Init |
| `SLICING` | Slicing |
| `OFFLINE` | Offline |
| `UNKNOWN` | Unknown |

---

## State Colors

In the **State Colors** section of the BAMBU tab, select a printer state from the drop-down and click the colour swatch to choose the colour the ring should show for that state. Changes are applied and saved immediately.

Each state has one colour, matching the colour scheme used by the INFO tab for connection states. States that map to "all off" (Unknown, Offline) release the overlay instead of holding a colour.

---

## Printer Mode

When BambuLab is connected, the **Bambulab Mode** section at the top of the BAMBU tab becomes available.

### Printer mode toggle

Enabled only while the printer is connected. When turned ON it stops any active effect and maps the printer state to the ring in real time:

| Printer state | Ring display |
|---|---|
| **Printing** | Progress arc in the Printing colour, filled proportionally to `mc_percent` |
| Any other state with a colour | The whole ring in that state's colour |
| Unknown / Offline | Ring off |

The progress arc uses the same rendering as the [[Effects]] Progress effect: the boundary pixel is dimmed proportionally so the arc advances smoothly rather than in 8.3% steps.

The overlay does **not** modify the saved ring colour - disabling printer mode restores the ring to its previous state exactly.

### Overlay lifetime

The overlay is held for **2 minutes** and re-armed every **30 seconds** from the main loop. If the refresh ever stops - a crashed task, a lost connection - the ring returns to normal on its own rather than freezing on a stale print state.

### Idle off (min)

Number of minutes after which the ring is turned off when the printer has been **Idle** or **Finished** for that duration. Set to `0` to disable the timeout. As soon as the printer enters a new state the ring comes back on automatically.

The mode toggle and idle timeout are persisted in `config.json`.

> The idle timer runs independently of printer mode - the INFO tab always shows how long the printer has been idle, even when the mode is OFF.

---

## Timers

BambuLab mode can be scheduled via the **TIMER tab**:

| Action | Description |
|---|---|
| `bambu_mode_on` | Enables BambuLab mode at the scheduled time |

Combined with a **duration**, the mode turns itself off when the duration expires - useful for enabling printer mode only during working hours.

---

## Serial Console

BambuLab can also be configured from the [[Serial Console]] or the CON tab:

```
bambu                   - show config and status
bambu ip 192.168.1.x    - set printer IP
bambu serial XXXXXXXX   - set serial number
bambu code xxxxxxxx     - set access code
bambu enable            - enable BambuLab
bambu disable           - disable BambuLab
```

The `bambu` command also reports **Max report**, the largest MQTT payload received since boot. It is there to size the receive buffer: if the value stays well under 32 KB, the buffer can safely be reduced to free heap.

---

## Serial Log

The firmware logs only state changes, to keep the console readable over long prints:

```
[BambuLab] connected, state: idle
[BambuLab] state: running
[BambuLab] state: finished
```

---

## Performance

MQTT over TLS reads arrive through mbedTLS a few bytes at a time and can occupy the Arduino loop for a noticeable stretch. The ring is therefore drawn by a **dedicated FreeRTOS task** running above the loop task, guarded by a recursive mutex, with callbacks deferred back to the loop. Animations stay smooth while a print is running.

The 32 KB MQTT receive buffer is allocated on the first connection attempt rather than at boot, so a device with BambuLab disabled never pays for it.
