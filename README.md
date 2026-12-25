# 🎮 External AI Aim-Assist Setup — Final Connection Guide (Solder-Free)

> [!WARNING]
> **ToS & Ban Risk:** Using hardware input bridges, scripts, or automation in online games like Fortnite violates Epic Games' Terms of Service and risks permanent account and hardware bans via server-side behavioral detection.
> **Electrical Safety:** RP2040 GPIOs are **3.3V logic only**. Never feed 5V TTL into GPIO pins. Set the USB-to-TTL adapter jumper to **3.3V** before connecting.

---

## 🛒 1. Final Hardware Checklist

| Component | Qty | Must Verify Before Starting |
| :--- | :--- | :--- |
| **Raspberry Pi Pico (RP2040)** | 1 | Pre-soldered headers; Micro-USB to USB-A data cable included |
| **USB-A Female Breakout Board** | 1 | 4 pins soldered (VCC, D+, D−, GND) |
| **CP2102 / CH9102 USB-to-TTL** | 1 | Pins soldered; voltage jumper set to **3.3V** |
| **Female-to-Female Jumper Wires** | 7+ | Good continuity; short wires preferred (<10 cm for D+/D−) |
| **3-in-1 USB-C Multiport Hub** | 1 | HDMI supports 1080p@60Hz + USB 3.0 + 100W PD |
| **USB 3.0 HDMI Capture Card** | 1 | 1080p@60fps UVC output |
| **HDMI 2.0 Cable** | 1 | Hub HDMI → Capture Card HDMI IN |
| **Wired USB Type-A Controller** | 1 | Standard HID controller (avoid high-power RGB if possible) |
| **iPad + Mac + PD Charger** | 1 each | 20W+ USB-C charger for hub PD port |
| **USB-A to USB-C Adapter** | Optional | Only needed if your Mac has no USB-A port for capture card |

> [!NOTE]
> **No soldering is required** if the USB-A breakout board and CP2102 adapter already have their male pins soldered. If either has bare holes, F-F jumper wires will not hold reliably—those 4 pins must be soldered.

---

## 🎨 2. Recommended Jumper Wire Color Code (F-F Pack)

Wires are electrically identical, but assigning colors prevents 5V/GPIO mistakes.

| Color | Signal | Path |
| :--- | :--- | :--- |
| 🔴 **Red** | **5V / VBUS (Power)** | Breakout `VCC` → Pico **Pin 40 (`VBUS`)** |
| ⚫ **Black** | **GND (Controller)** | Breakout `GND` → Pico **Pin 38 (`GND`)** |
| 🟢 **Green** | **USB Host `D+`** | Breakout `D+` → Pico **Pin 4 (`GP2`)** |
| ⚪ **White** | **USB Host `D−`** | Breakout `D−` → Pico **Pin 5 (`GP3`)** |
| 🟡 **Yellow** | **UART TX → RX** | Pico **Pin 1 (`GP0` TX)** → Adapter `RXD` |
| 🔵 **Blue** | **UART RX ← TX** | Pico **Pin 2 (`GP1` RX)** ← Adapter `TXD` |
| 🟤 **Brown** | **Serial GND** | Pico **Pin 3 (`GND`)** → Adapter `GND` |

> [!IMPORTANT]
> **Do NOT connect adapter `VCC` to the Pico.** The Pico is powered by its own Micro-USB cable. Only connect TX, RX, and GND.

---

## 📍 3. RP2040 Pin Map (Standard Pico, USB at Top)

Hold the Pico with the **Micro-USB port facing UP**:

| Pico Pin | Label | Direction | Connects To |
| :--- | :--- | :--- | :--- |
| **Pin 1** | `GP0` (UART0 TX) | Output | USB-to-TTL **RXD** (Yellow) |
| **Pin 2** | `GP1` (UART0 RX) | Input | USB-to-TTL **TXD** (Blue) |
| **Pin 3** | `GND` | Ground | USB-to-TTL **GND** (Brown) |
| **Pin 4** | `GP2` (PIO-USB D+) | Bidirectional | USB-A Breakout **D+** (Green) |
| **Pin 5** | `GP3` (PIO-USB D−) | Bidirectional | USB-A Breakout **D−** (White) |
| **Pin 38** | `GND` | Ground | USB-A Breakout **GND** (Black) |
| **Pin 40** | `VBUS` (5V) | Power Out | USB-A Breakout **VCC** (Red) |
| **Top Port** | `Micro-USB` | Device HID | Hub **USB 3.0 Type-A** (via included Micro-USB cable) |

---

## 🔌 4. Step-by-Step Connection Guide

### Step A — Wire the Controller Host Port (USB-A Breakout → Pico)
1. Plug the wired controller into the **USB-A Female Breakout Board**.
2. Connect **Red** wire: Breakout `VCC` → Pico **Pin 40 (`VBUS`)**.
3. Connect **Black** wire: Breakout `GND` → Pico **Pin 38 (`GND`)**.
4. Connect **Green** wire: Breakout `D+` → Pico **Pin 4 (`GP2`)**.
5. Connect **White** wire: Breakout `D−` → Pico **Pin 5 (`GP3`)**.
6. Keep Green/White wires as short as possible and tape connectors down.

### Step B — Wire the Mac Serial Link (CP2102 → Pico)
1. Verify CP2102 jumper is on **3.3V**.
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

## 🗺️ 5. Complete Topology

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
        BRK[USB-A Female Breakout]
        PICO[Raspberry Pi Pico<br/>GP0/1 UART · GP2/3 Host · Micro-USB HID]
    end

    subgraph Mac["Mac"]
        MAC[Mac<br/>YOLOv11 + Kalman + PyQt Dashboard]
        TTL[CP2102 USB-to-TTL<br/>3.3V]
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

## ⚙️ 6. Firmware & Software Quick Config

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

## ✅ 7. Final Verification Checklist

- [ ] CP2102 voltage jumper is **3.3V**
- [ ] Red = VBUS, Black = GND, Green = GP2 D+, White = GP3 D−
- [ ] Yellow = GP0 TX → RXD, Blue = GP1 RX ← TXD, Brown = GND
- [ ] CP2102 VCC is **not connected**
- [ ] All three GNDs tied common (Breakout, CP2102, Pico)
- [ ] Hub powered via 20W+ USB-C PD charger
- [ ] Capture card shows live 60fps preview on Mac
- [ ] Pico enumerates as HID gamepad on iPad
- [ ] Wired controller buttons register on iPad
- [ ] Serial heartbeat and latency calibration succeed
- [ ] Own-player bottom-left exclusion mask calibrated in dashboard

---

## 🛠️ 8. Direct-Wire Troubleshooting

| Issue | Fix |
| :--- | :--- |
| **Controller not detected** | Shorten GP2/GP3 wires; verify 5V on VBUS; check D+/D− not swapped |
| **Controller drops under load** | Use non-RGB controller or external 5V supply with common GND |
| **Pico not seen by iPad** | Confirm firmware HID descriptor; verify Micro-USB cable is data-capable |
| **No serial port on Mac** | Check TX/RX crossed (TXD→GP1, RXD→GP0); set 3.3V; common GND |
| **Aim jitter** | Keep D+/D− jumpers away from HDMI/power cables; add ferrite/tape; lower gain |
| **Capture 30fps only** | Force 720p60 or switch to true USB 3.0 UVC mode; avoid MJPEG if high latency |
