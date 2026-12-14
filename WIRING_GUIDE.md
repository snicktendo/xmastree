# 2-Wire Dual-Color Holiday Light ESPHome Wiring Guide

**Verified Hardware:**
- **Tested Stock Controller:** Polygroup `PDC-028-29V` (`FCC ID: 2APJZ-ALX190301`, PCB `SDI157 V1.3`, proprietary `ITM1100-B` module), **29V DC @ 0.9A**, 2-wire polarity-reversing bi-color LED string
- **Universal Compatibility:** Any **6.5V–45V DC** (not AC!) 2-wire polarity-reversing LED string drawing `≤ 2.1A` (default DRV8871 limit)
- **H-Bridge Driver:** Adafruit DRV8871 breakout (`3002` / `30kΩ` `Rlim` ≈ `2.1A` current limit, `63V` input cap)
- **Microcontroller:** ESP32 DevKit / ESP32-WROOM
- **Power (Phase 1):** Stock DC wall wart powers the DRV8871/tree; 5V USB powers the ESP32 (with shared `GND`)

---

## Step 1: Open the Stock Box & Verify Polarity

1. **Unplug the stock DC wall adapter from AC power.**
2. Remove the **4 Phillips screws** on the back of the green controller enclosure.
3. Locate the two pairs of wires on the internal PCB (on Polygroup `SDI157 V1.3`, these are clearly silkscreened):
   - **Input pair (side with FCC/MAC label):** Marked **`GND`** and **`DC29V`**
   - **Output pair (going to the tree):** Marked **`LED+`** and **`LED-`**
4. **Mark and verify polarity before desoldering:**
   - Wrap a small piece of tape around the **`DC29V`** (`+`) input wire *before* desoldering or clipping so it cannot be confused with `GND` once loose.
   - Keep the two **input** wire ends separated, plug the wall adapter in briefly, and verify DC voltage and polarity with a multimeter (red probe on `+29V`, black probe on `GND` should read `+29V`, not `-29V` and not AC).
   - **Unplug the wall adapter again** before wiring anything.

---

## Step 2: Pin-by-Pin Wiring (Adafruit DRV8871 ↔ ESP32)

> **Critical Safety Rules:**
> 1. **Never connect `VM` on the DRV8871 to the ESP32** — `VM` is tied directly to **`+29V`** and will destroy the ESP32.
> 2. **Always share a common `GND`** between the ESP32 and DRV8871 using the bottom **`GND` header hole** on the DRV8871 (which is tied internally to `POWER -`), rather than cramming a jumper into the screw terminal alongside the thick power cord.

| From | To (DRV8871 Breakout) | Notes |
| :--- | :--- | :--- |
| **Wall Adapter `+29V`** | Top-right **`POWER +`** screw terminal | **Verify polarity first!** Reverse voltage will destroy the DRV8871. |
| **Wall Adapter `GND` (`-`)** | Top-right **`POWER -`** screw terminal | Internally connected to the bottom `GND` pin. |
| **Tree Wire (`LED+`)** | Top-left **`MOTOR`** terminal 1 | Polarity doesn't matter for safety—if Warm White & Multicolor are |
| **Tree Wire (`LED-`)** | Top-left **`MOTOR`** terminal 2 | swapped in Home Assistant, just flip these two wires or swap in YAML. |
| **ESP32 `GND`** | Bottom **`GND`** header hole | Required shared ground return for PWM signals. |
| **ESP32 `GPIO25`** | Bottom **`IN1`** header hole | Hardware PWM channel 0 (`2441 Hz`, `0°` phase). |
| **ESP32 `GPIO26`** | Bottom **`IN2`** header hole | Hardware PWM channel 1 (`2441 Hz`, `180°` phase). |
| *(Leave unconnected)* | Bottom **`VM`** header hole | **DO NOT CONNECT TO ESP32 (+29V rail).** |
| **5V USB Cable** | ESP32 `USB` port | Powers the ESP32 in Phase 1. |

*Note: `GPIO25` and `GPIO26` are clean ESP32 pins that avoid boot-strapping issues and UART0 (`GPIO1`/`GPIO3`).*

---

## Step 3: Flash ESPHome Firmware

1. Copy `secrets.yaml.example` to `secrets.yaml` and fill in your 2.4 GHz Wi-Fi credentials and a 32-byte base64 API key:
   ```bash
   python -c "import secrets, base64; print(base64.b64encode(secrets.token_bytes(32)).decode())"
   ```
2. Flash over USB (using local ESPHome CLI or Home Assistant's **ESPHome Device Builder** add-on):
   ```bash
   esphome run christmas-tree.yaml
   ```
   *(If Windows doesn't assign a COM port to a CP2102 ESP32 board, install the [Silicon Labs CP210x Universal Windows Driver](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads) by extracting the zip and right-clicking `silabser.inf` → **Install**.)*
3. Once online, Home Assistant auto-discovers **Christmas Tree** under **Settings → Devices & Services → ESPHome**. Paste your `api_encryption_key` when prompted.

---

## Step 4: Safe First Power-On Checklist

1. **Before plugging in 29V:**
   - Confirm **`+29V`** goes to `POWER +` and **`GND`** goes to `POWER -`.
   - Confirm **`VM`** has nothing connected to it.
   - Verify no stray wire strands are bridging adjacent screw terminals.
   - Check that the ESP32 and DRV8871 share a `GND` wire.
2. **Power sequence:**
   - Plug in **5V USB** to the ESP32 (don't hold the `BOOT` button while plugging in) and wait ~10 seconds for it to join Wi-Fi.
   - Plug in the **29V wall adapter**.
3. **Test & thermal check:**
   - Toggle **Christmas Tree** on in Home Assistant.
   - Slide the color temperature slider from Warm to Cool: one end should be **Warm White**, the other **Multicolor**, and the middle a **50/50 Pastel Blend** without visible flicker.
   - Test the **`Twinkle Speed`** slider (`1`–`10`) with **`Twinkle (Warm + Multi)`**, **`Warm White Sparkle`**, and **`Multicolor Sparkle`**.
   - Short-press the ESP32's onboard **`BOOT`** button (`GPIO0`) to toggle on/off; long-press (`0.5–2.5s`) to cycle modes.
   - Run the tree at 100% brightness for ~5 minutes and touch the DRV8871 chip—it should feel only mildly warm.

---

## Phase 2 Upgrade: Single-Plug Buck Converter & Enclosure Button

When you're ready to eliminate the extra USB cable and mount everything inside the stock green box:

1. **Use a buck converter rated for `≥ 35V` input** (e.g., `LM2596` or `XL4015`).
   - *Do not* use common Mini360 / MP1584 boards—many max out at `23V–28V` and will fail on a 29V supply.
2. **Adjust voltage BEFORE connecting the ESP32:**
   - Wire the buck converter `IN+`/`IN-` to the `29V` input (in parallel with DRV8871 `POWER +`/`POWER -`).
   - Measure `OUT+`/`OUT-` with a multimeter and turn the trim pot until it reads **`5.0V DC`** cleanly.
   - Unplug 29V, then wire buck `OUT+` → ESP32 **`VIN` (5V)** and `OUT-` → ESP32 **`GND`**.
3. **Add a physical button inside the stock box:**
   - On `SDI157 V1.3`, the stock button is a carbon-pad trace on the PCB rather than a discrete tactile switch. Hot-glue a standard `6×6mm` momentary tactile switch under the rubber plunger, wire it between **`GPIO27`** and **`GND`**, and change `number: GPIO0` to `number: GPIO27` in `christmas-tree.yaml`.
