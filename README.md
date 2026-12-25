# 🎮 External AI Aim-Assist Setup — Final Connection Guide (Soldering Edition)

> [!WARNING]
> **ToS & Ban Risk:** Using hardware input bridges, scripts, or automation in online games like Fortnite violates Epic Games' Terms of Service and risks permanent account and hardware bans via server-side behavioral detection.
>
> **Electrical Safety:** RP2040 GPIO pins are **3.3V logic only**. Never feed 5V TTL into GPIO pins. Set the USB-to-TTL adapter to **3.3V** before connecting.

---

## 🛒 1. Final Hardware Checklist

| Component | Qty | Soldering Required? | Pre-Start Check |
| :--- | :--- | :--- | :--- |
| **Raspberry Pi Pico (RP2040)** | 1 | ❌ No (pre-soldered) | Micro-USB to USB-A data cable included |
| **7SEMI USB-A Female Breakout Board** | 1 | ✅ **YES (4-pin header)** | Bare pads + loose male header strip |
| **CP2102 / CH9102 USB-to-TTL Adapter** | 1 | ✅ **YES (6-pin header)** | Bare pads + loose male header strip |
| **Female-to-Female Jumper Wires** | 7+ | ❌ No | 20cm Dupont wires; keep D+/D− short |
| **3-in-1 USB-C Multiport Hub** | 1 | ❌ No | HDMI 1080p@60Hz + USB 3.0 + 100W PD |
| **USB 3.0 HDMI Capture Card** | 1 | ❌ No | 1080p@60fps UVC output |
| **HDMI 2.0 Cable** | 1 | ❌ No | Hub HDMI → Capture Card HDMI IN |
| **Wired USB Type-A Controller** | 1 | ❌ No | Standard HID controller (avoid high-power RGB) |
| **iPad + Mac + PD Charger** | 1 each | ❌ No | 20W+ USB-C charger for hub PD port |
| **USB-A to USB-C Adapter** | Optional | ❌ No | Only if Mac has no USB-A port for capture card |

> [!IMPORTANT]
> **Why soldering is required:** The 7SEMI breakout board and USB-to-TTL adapter ship with loose header pins. **Female-to-Female jumper wires cannot grip bare PCB holes reliably.** You must solder the male header pins so the long pin ends point **UP**, allowing the F-F jumper sockets to slide over them.

---

## 🔥 2. Soldering Tools & Setup

| Tool | Recommended Setting / Spec |
| :--- | :--- |
| **Soldering Iron** | 320°C – 350°C (60/40 or Sn63Pb37 leaded solder flows easiest) |
| **Solder Wire** | 0.6mm – 0.8mm rosin-core |
| **Flux** | Rosin flux paste or flux pen (strongly recommended) |
| **Side Cutters** | For trimming excess header pins after soldering |
| **Multimeter** | Continuity/beep mode for verifying pins and shorts |
| **Third-Hand / PCB Holder** | Keeps boards steady while soldering |

---

## 🛠️ 3. Step-by-Step Soldering Instructions

### A. 7SEMI USB-A Female Breakout Board (4-Pin Header)
1. Insert the loose **4-pin male header strip** into the PCB through-hole pads from the top side. Place the **plastic spacer against the top of the PCB** so the **long metal pins point UP** (toward you).
2. Flip the board over or hold it in a PCB holder. Solder **one corner pin first** (e.g., `GND` or `VCC`).
3. Check alignment: the header should sit flat and straight. Reheat the corner pin if it tilted.
4. Solder the remaining 3 pins:
   - Heat pad + pin for **1–2 seconds**.
   - Feed solder into the joint (not directly onto the iron tip).
   - Remove solder wire, then remove iron.
   - Joint should look like a small shiny volcano.
5. Inspect with a magnifying glass or phone camera for bridges between `D+` and `D−`.
6. Trim any excess pin length below the PCB using side cutters (do not cut the top exposed pins that jumpers will grip).

### B. CP2102 / CH9102 USB-to-TTL Adapter (6-Pin Header + Voltage Jumper)
1. Check the PCB silkscreen for pin labels (commonly: `DTR, RXD, TXD, VCC, CTS, GND` or similar order).
2. Insert the **6-pin male header strip** so the plastic spacer rests on top of the PCB and **long pins point UP** for jumper wires.
3. Solder one corner pin first to lock alignment, verify straightness, then solder the remaining 5 pins one by one.
4. **Voltage selection jumper:**
   - Many CP2102/CH9102 boards have a 2- or 3-pin jumper header or a solder bridge pad for **3.3V / 5V**.
   - If a loose jumper header strip is included for the voltage selector, solder it and place the jumper cap on **3.3V**.
   - If it is a solder bridge, bridge the **3.3V side only**.
   - Verify with a multimeter that VCC output (if connected) is 3.3V before touching the Pico.
5. Inspect adjacent pins (`TXD` next to `RXD`, `GND` next to `CTS`) to ensure no solder bridges.

### C. Post-Solder Inspection (Mandatory)
Use a multimeter in **continuity / beep mode**:
- [ ] Probe the tip of each soldered pin against its corresponding PCB trace/pad → must beep (continuity).
- [ ] Probe between **D+ and D−** on breakout → **must NOT beep** (no short).
- [ ] Probe between **VCC and GND** on breakout → **must NOT beep**.
- [ ] Probe between **TXD and RXD** on CP2102 → **must NOT beep**.
- [ ] Probe between **VCC and GND** on CP2102 → **must NOT beep**.
- [ ] Clean any flux residue with isopropyl alcohol (IPA) and a cotton swab.

---

## 🎨 4. Recommended Jumper Wire Color Code (F-F)

| Color | Signal | Path |
| :--- | :--- | :--- |
| 🔴 **Red** | **5V / VBUS (Power)** | Breakout `VCC` → Pico **Pin 40 (`VBUS`)** |
| ⚫ **Black** | **GND (Controller)** | Breakout `GND` → Pico **Pin 38 (`GND`)** |
| 🟢 **Green** | **USB Host `D+`** | Breakout `D+` → Pico **Pin 4 (`GP2`)** |
| ⚪ **White** | **USB Host `D−`** | Breakout `D−` → Pico **Pin 5 (`GP3`)** |
| 🟡 **Yellow** | **UART TX → RX** | Pico **Pin 1 (`GP0` TX)** → CP2102 `RXD` |
| 🔵 **Blue** | **UART RX ← TX** | Pico **Pin 2 (`GP1` RX)** ← CP2102 `TXD` |
| 🟤 **Brown** | **Serial GND** | Pico **Pin 3 (`GND`)** → CP2102 `GND` |

> [!IMPORTANT]
> **Do NOT connect CP2102 `VCC` to the Pico.** The Pico is powered by its own Micro-USB cable. Only connect `TXD`, `RXD`, and `GND`.

---

## 📍 5. RP2040 Pin Map (Standard Pico, Micro-USB at Top)

Hold the Pico with the **Micro-USB port facing UP**:

| Pico Pin | Label | Direction | Connects To |
| :--- | :--- | :--- | :--- |
| **Pin 1** | `GP0` (UART0 TX) | Output | CP2102 **RXD** (Yellow) |
| **Pin 2** | `GP1` (UART0 RX) | Input | CP2102 **TXD** (Blue) |
| **Pin 3** | `GND` | Ground | CP2102 **GND** (Brown) |
| **Pin 4** | `GP2` (PIO-USB D+) | Bidirectional | USB-A Breakout **D+** (Green) |
| **Pin 5** | `GP3` (PIO-USB D−) | Bidirectional | USB-A Breakout **D−** (White) |
| **Pin 38** | `GND` | Ground | USB-A Breakout **GND** (Black) |
| **Pin 40** | `VBUS` (5V) | Power Out | USB-A Breakout **VCC** (Red) |
| **Top Port** | `Micro-USB` | Device HID | Hub **USB 3.0 Type-A** (via Micro-USB cable) |

---

## 🔌 6. Step-by-Step Connection Guide (After Soldering)

### Step A — Wire the Controller Host Port (USB-A Breakout → Pico)
1. Plug the wired USB Type-A controller into the **7SEMI USB-A Female Breakout Board**.
2. Connect **Red** wire: Breakout `VCC` → Pico **Pin 40 (`VBUS`)**.
3. Connect **Black** wire: Breakout `GND` → Pico **Pin 38 (`GND`)**.
4. Connect **Green** wire: Breakout `D+` → Pico **Pin 4 (`GP2`)**.
5. Connect **White** wire: Breakout `D−` → Pico **Pin 5 (`GP3`)**.
6. Keep Green/White wires as short as possible; tape or hot-glue the connectors to prevent strain.

### Step B — Wire the Mac Serial Link (CP2102 → Pico)
1. Verify CP2102 voltage jumper is set to **3.3V**.
2. Connect **Yellow** wire: Pico **Pin 1 (`GP0` TX)** → CP2102 `RXD`.
3. Connect **Blue** wire: Pico **Pin 2 (`GP1` RX)** ← CP2102 `TXD`.
4. Connect **Brown** wire: Pico **Pin 3 (`GND`)** → CP2102 `GND`.
5. Leave CP2102 `VCC` disconnected.
6. Plug CP2102 USB end into the **Mac**.

### Step C — Connect Video Path (iPad → Hub → Capture Card → Mac)
1. Plug the **3-in-1 USB-C Hub** into the **iPad**.
2. Plug **HDMI cable** from Hub `HDMI` → Capture Card `HDMI IN`.
3. Plug Capture Card USB into the **Mac** (use USB-A→USB-C adapter if needed).

### Step D — Connect Power Path
1. Plug **20W+ USB-C PD charger** into Hub `USB-C PD` port.
2. Confirm iPad shows charging and hub remains stable.

### Step E — Connect RP2040 HID Device Path
1. Plug the **Micro-USB to USB-A data cable** into the **Pico Micro-USB port**.
2. Plug the USB-A end into the **Hub USB 3.0 Type-A port**.
3. Ensure the cable supports data transfer (not charge-only).

---

## 🗺️ 7. Complete Topology

```mermaid
flowchart LR
    subgraph Game["iPad"]
        IPAD[iPad<br/>Fortnite]
    end

    subgraph Hub["3-in-1 USB-C Hub"]
        HUB[HDMI + USB 3.0 + PD]
    end

    subgraph Video["Video"]
        HDMI[HDMI 2.0 Cable]
        CAP[USB 3.0 Capture Card]
    end

    subgraph Bridge["Hardware Bridge"]
        CTRL[Wired Type-A Controller]
        BRK[USB-A Female Breakout<br/>4-pin soldered]
        PICO[Raspberry Pi Pico<br/>GP0/1 UART · GP2/3 Host · Micro-USB HID]
    end

    subgraph Mac["Mac"]
        MAC[Mac<br/>YOLOv11 + Kalman + PyQt Dashboard]
        TTL[CP2102 USB-to-TTL<br/>6-pin soldered · 3.3V]
    end

    IPAD --> HUB
    HUB --> HDMI --> CAP --> MAC
    CHARGER[USB-C PD Charger] -.-> HUB
    PICO -- "Micro-USB HID Gamepad" --> HUB

    CTRL --> BRK
    BRK -- "Red 5V · Black GND · Green D+ · White D-" --> PICO

    MAC --> TTL
    TTL -- "Yellow RXD <- GP0 TX · Blue TXD -> GP1 RX · Brown GND" --> PICO
```

---

## ⚙️ 8. Firmware & Software Quick Config

### RP2040 Firmware Settings
- **Native Micro-USB:** TinyUSB HID gamepad (use standard iPadOS-compatible DS4/HID descriptor).
- **PIO-USB Host:** `pin_dp = 2` (GP2 D+), `pin_dm = 3` (GP3 D−).
- **UART0:** GP0 TX / GP1 RX at **115200 baud**.
- **Core split:** Core 0 = USB HID + UART; Core 1 = PIO-USB host polling + input merge.
- **Failsafe:** If UART stops >100 ms, output neutral AI offsets so physical controller works normally.
- **Flashing:** Hold `BOOTSEL` while plugging Pico into Mac → drag `.uf2` to `RPI-RP2` → unplug → plug into Hub USB 3.0.

### Mac Setup
```bash
pip install ultralytics opencv-python pyserial PyQt6 numpy scipy pynput
```
- Serial port: `/dev/cu.SLAB_USBtoUART` or `/dev/cu.wchusbserial*`
- Camera: select UVC Capture Card device
- Capture format: prefer **1280×720@60** or **1920×1080@60** (YUY2/NV12 if available)

---

## ✅ 9. Final Verification Checklist

### Soldering Checks
- [ ] 7SEMI 4-pin header soldered straight, long pins facing **UP**
- [ ] CP2102 6-pin header soldered straight, long pins facing **UP**
- [ ] CP2102 voltage jumper set to **3.3V**
- [ ] Multimeter continuity passes on all soldered pins
- [ ] No short between D+ / D−, VCC / GND, TXD / RXD

### Wiring & System Checks
- [ ] Red = VBUS, Black = GND, Green = GP2 D+, White = GP3 D−
- [ ] Yellow = GP0 TX → CP2102 RXD, Blue = GP1 RX ← CP2102 TXD, Brown = GND
- [ ] CP2102 VCC is **not connected**
- [ ] All GNDs tied common (Breakout, CP2102, Pico)
- [ ] Hub powered via 20W+ USB-C PD charger
- [ ] Capture card shows live 60fps preview on Mac
- [ ] Pico enumerates as HID gamepad on iPad
- [ ] Wired controller buttons register on iPad
- [ ] Serial heartbeat and latency calibration succeed
- [ ] Own-player bottom-left exclusion mask calibrated in dashboard

---

## 🛠️ 10. Troubleshooting (Soldering & Direct Wiring)

| Issue | Likely Cause | Fix |
| :--- | :--- | :--- |
| **Controller not detected** | Cold joint or swapped D+/D− | Reflow header pins; verify Green=GP2 D+, White=GP3 D− |
| **Controller disconnects randomly** | Loose jumper / long D+/D− wires | Shorten wires, tape connectors, check 5V at VBUS |
| **Pico not seen by iPad** | Micro-USB is charge-only or wrong HID descriptor | Swap to data USB cable; use DS4 HID descriptor |
| **No serial port on Mac** | TX/RX not crossed or 5V jumper | Set CP2102 to 3.3V; TXD→GP1, RXD→GP0; common GND |
| **CP2102 gets hot** | VCC shorted or 5V connected to Pico GPIO | Disconnect immediately; check VCC/GND bridge |
| **Aim jitter / noise** | Unshielded long D+/D− wires near HDMI/power | Keep short, twist/route away from power, lower gain |
| **Capture 30fps only** | USB 2.0 mode or MJPEG bottleneck | Force 720p60 or use true USB 3.0 UVC mode |
