# 🎄 ESPHome 2-Wire Dual-Color Holiday Light Controller (`xmastree`)

Replace proprietary cloud/Wi-Fi/RF controller boxes on pre-lit Christmas trees and 2-wire dual-color string lights (tested on a **Polygroup `PDC-028-29V` / `SDI157 V1.3` / `FCC ID: 2APJZ-ALX190301`** 7.5 ft Kirkwood Pine) with **100% local Home Assistant control** using an **ESP32** and an **Adafruit DRV8871 H-Bridge**.

> [!CAUTION]
> **DO NOT USE ON DIRECT `120V AC` WALL-PLUG LIGHT STRINGS!**
> If your light strand has a standard 2-prong (or 3-prong) plug that goes **straight into a wall outlet with no low-voltage power brick**, it runs on **120V AC household mains** — connecting it to a `45V DC` DRV8871 will **instantly destroy the hardware and create a severe shock/fire hazard**. Use a standard smart plug for 120V AC strings.
>
> **Only hack strings that plug into the wall via a power brick / wall-wart whose label explicitly says `OUTPUT: DC` between `6.5V` and `45V`** (most pre-lit trees are `24V DC`, `29V DC`, `30V DC`, or `31V DC` — never `OUTPUT: AC`).

---

## Does This Work With Other String Lights? (Universal Compatibility Criteria)

**Yes!** While built and tested for a Polygroup `PDC-028-29V` tree, this design works on **any** pre-lit tree or decorative LED string (e.g., Polygroup, Evergreen Classics, Home Accents Holiday, Balsam Hill, or generic dual-color fairy lights) that meets **all four criteria**:

1. **2-wire polarity-reversing (anti-parallel) LEDs:**
   - Only **2 wires** run out to the light string (no 3rd data wire).
   - Positive polarity lights one bank (e.g., **Warm White**), and reversed polarity lights the second bank (e.g., **Multicolor** or **Cool White**).
2. **DC power supply between `6.5V` and `45V DC`:**
   - Check the wall adapter / controller label for **`DC`** output (commonly **`29V DC`** or **`24V DC`**, sometimes `12V` or `30V–31V`).
   - **Never wire AC transformers (`24VAC` / `12VAC`) into the DRV8871!** If your wall brick outputs AC, replace it with a matching DC supply or stay on a smart plug.
3. **String current within DRV8871 limits:**
   - Most Adafruit DRV8871 breakouts ship with a **`30kΩ` (`3002`) `Rlim` resistor**, capping current at **`~2.1A`** (the IC supports up to `3.6A` peak with `Rlim` adjusted). Standard `0.5A–1.5A` tree adapters sit comfortably inside that limit.
4. **No inline smart/IC pixels:**
   - If your string has 3 wires (`+V`, `Data`, `GND`), use **WLED** directly instead of an H-bridge.

### What 2-Wire Anti-Parallel LEDs Can & Cannot Do
- ✅ **Can do:** Smooth `0–100%` dimming, crossfading anywhere between Bank A (Warm White) and Bank B (Multicolor) via `180°` phase-shifted `2441 Hz` hardware PWM, pastel blending, slow fades, alternating modes, breathing, and out-of-sync dual-bank twinkling.
- ❌ **Cannot do:** Assign the whole tree a single solid RGB color (like all-blue or all-red) or shift pure white from cool to warm. Each bulb only holds two fixed LED chips wired back-to-back (Warm White in one direction, its factory color in the other).

---

## Features

- **Zero-Flicker Hardware PWM:** Uses ESP32 `ledc` channels `0` & `1` at `2441 Hz` with `phase_angle: 180.0°` (`cwww` light platform with `constant_brightness: true`) so both banks blend smoothly without visible flicker or coil whine.
- **Live `Twinkle Speed` Slider (`1`–`10`):** Exposed as a native Home Assistant `number` entity to adjust twinkle cadence on the fly.
- **Built-in Effects:**
  - `Twinkle (Warm + Multi)` — randomly shifts Warm/Multi balance and brightness (`45%–100%`) so the tree sparkles without blacking out
  - `Warm White Sparkle` — smooth random shimmer on Warm White (`35%–100%`)
  - `Multicolor Sparkle` — smooth random shimmer on Multicolor (`35%–100%`)
  - `Slow Fade (Warm <-> Multi)` — continuous sine-wave crossfade
  - `Alternate (Warm <-> Multi)` — 1s alternating flip
  - `Pastel Blend` — locked 50/50 blend
  - `Breathe` — smooth 15%–100% pulse
- **Physical Button (`GPIO0` `BOOT`):** Short press (`50–400ms`) toggles on/off; long press (`0.5–2.5s`) cycles through modes.
- **OTA Updates:** Flash once over USB, then push future YAML updates wirelessly from Home Assistant or the CLI.

---

## Parts List (BOM)

### Phase 1 — Bench / USB-Powered Build (Minimal)
| Part | Spec / Notes | Qty |
| :--- | :--- | :---: |
| **ESP32 DevKit** | Classic `ESP32-WROOM` (`esp32dev`) | `1` |
| **Adafruit DRV8871 Breakout** | `6.5V–45V DC`, `3.6A` max, `3002` (`30kΩ`) `Rlim` (~2.1A limit) | `1` |
| **Stock Tree DC Power Supply** | e.g., `29V DC @ 0.9A` class-2 adapter | `1` |
| **5V USB Cable + Charger** | Powers the ESP32 in Phase 1 | `1` |
| **Jumper Wires** | `3` logic/ground jumpers (`IN1`, `IN2`, `GND`) | `3` |

> ⚠️ **Voltage Warnings (Read Before Substituting Parts!):**
> - **Do NOT use `10V–15V` motor drivers** (`TB6612FNG`, `DRV8833`, `L9110S`, `MX1508`) on a `24V–29V` tree—they will fail immediately.
> - **Do NOT connect `VM` on the DRV8871 to the ESP32**—`VM` carries the full **`+29V`** rail!

### Phase 2 — Optional Single-Plug Enclosure Upgrade
| Part | Spec / Notes | Qty |
| :--- | :--- | :---: |
| **High-Voltage Buck Converter** | Must be rated **`≥35V` input**: **`Pololu D36V6F5`** (`50V` max, fixed `5V @ 600mA`, tiny — best fit for the enclosure), **`Pololu D24V10F5`** (`36V` max, fixed `5V @ 1A`), or **`LM2596HV` / `LM2596`** (`60V` / `35–40V` max — **must** dial to `5.0V` with a multimeter *before* wiring to ESP32 `VIN`). *(Avoid common `23V–28V` Mini360/MP1584 boards on 29V trees!)* | `1` |
| **Momentary Tactile Switch** | `6×6mm` push-button wired to `GPIO27` + `GND` (replaces carbon pad inside stock box) | `1` |
| **Ambient Light Sensor (Optional)** | `VL6180X` / `BH1750` for automatic winter-dusk brightness ramping | `1` |

---

## Wiring Diagram

```text
  29V DC Wall Adapter                   Adafruit DRV8871                    ESP32 DevKit
  ===================                   ================                    ============
   (+) DC29V  -----------------------> [ POWER + ]
   (-) GND    -----------------------> [ POWER - ]
                                       [ MOTOR 1 ] ----------> Tree LED Wire A
                                       [ MOTOR 2 ] ----------> Tree LED Wire B

                                       [  IN1    ] <---------- GPIO25
                                       [  IN2    ] <---------- GPIO26
                                       [  VM     ]   (LEAVE UNCONNECTED! +29V!)
                                       [  GND    ] <---------- GND  <--------- 5V USB Power
```

See [WIRING_GUIDE.md](WIRING_GUIDE.md) for step-by-step teardown, multimeter polarity checks, thermal testing, and Phase 2 buck converter instructions.

---

## Quick Start

### Option A: Home Assistant (ESPHome Device Builder Add-on)
1. Install and open **ESPHome Device Builder** in Home Assistant (**Settings → Add-ons**).
2. Click **+ NEW DEVICE**, name it `christmas-tree`, and select **ESP32**.
3. Keep your generated `api: encryption: key:` (or generate one and put it in `secrets.yaml`), and paste the configuration from [christmas-tree.yaml](christmas-tree.yaml).
4. Click **Install → Manual download → Modern format** and flash over USB via [web.esphome.io](https://web.esphome.io) (future updates work wirelessly via OTA).

### Option B: Local CLI Flash (Windows / macOS / Linux)
1. *(Windows CP2102 boards only)* If no COM port appears in Device Manager, install the [Silicon Labs CP210x Universal Windows Driver](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads) (extract zip → right-click `silabser.inf` → **Install**).
2. Copy `secrets.yaml.example` to `secrets.yaml` and fill in your 2.4 GHz Wi-Fi credentials + a random 32-byte base64 API key:
   ```bash
   python -c "import secrets, base64; print(base64.b64encode(secrets.token_bytes(32)).decode())"
   ```
3. Compile and flash over USB:
   ```bash
   pip install esphome
   esphome run christmas-tree.yaml
   ```
4. Once online, Home Assistant auto-discovers **Christmas Tree** under **Settings → Devices & Services → ESPHome**. Paste the `api_encryption_key` from `secrets.yaml` when prompted.

---

## Troubleshooting

- **Warm White and Multicolor are reversed on the slider:** Swap the two tree wires in the DRV8871 `MOTOR` screw terminal, or swap `drv_in1` / `drv_in2` in `christmas-tree.yaml`.
- **ESP32 fails to boot when USB is plugged in:** Make sure nothing is holding the `BOOT` button (`GPIO0`) low during power-on.
- **No COM port on Windows:** Install the Silicon Labs CP210x (or CH340, depending on your ESP32 board) USB-to-UART driver and use a data-capable USB cable.
- **OTA upload times out by hostname:** Pass the IP directly: `esphome run christmas-tree.yaml --device <ESP32_IP>`.

---

## License

MIT — see [LICENSE](LICENSE).
