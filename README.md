```markdown
# 🔌 External AI Aim-Assist — Complete Connection Guide

> **Build Type:** Direct-wire setup (no resistors or breadboard).  
> **Soldering Required:** USB-A Female Breakout Board only (4 pins).  
> **Pre-Soldered / Plug-and-Play:** Raspberry Pi Pico (RP2040) and USB-to-TTL Adapter.

> [!WARNING]
> **Terms of Service:** Using hardware input bridges, macros, or scripts in Fortnite violates Epic Games' Terms of Service and risks permanent account and hardware bans via server-side behavioral detection. Intended for offline/private prototyping and computer-vision research only.
>
> **Electrical Safety:** RP2040 GPIO pins are **3.3V logic only**. Never connect 5V TTL to GPIO. Always set the USB-to-TTL voltage jumper to **3.3V**.

---

## 1. Hardware Checklist

| Component | Qty | Soldering Required | Notes |
| :--- | :--- | :--- | :--- |
| **Raspberry Pi Pico (RP2040)** | 1 | ❌ No | Micro-USB port, pre-soldered headers |
| **USB Type-A Female Breakout Board** | 1 | ✅ **Yes (4 pins)** | Must solder male header pins so jumpers attach |
| **CP2102 / CH9102 USB-to-TTL Adapter** | 1 | ❌ No | Set jumper to **3.3V** |
| **Female-to-Female Jumper Wires** | 7+ | ❌ No | Keep D+/D− wires short (<10 cm) |
| **3-in-1 USB-C Hub** | 1 | ❌ No | HDMI + USB 3.0 Type-A + USB-C PD (1080p@60Hz capable) |
| **USB 3.0 HDMI Capture Card** | 1 | ❌ No | Must enumerate as USB 3.0 (5 Gbps+) for 1080p60/720p60 |
| **HDMI 2.0 Cable** | 1 | ❌ No | Hub HDMI → Capture Card HDMI IN |
| **Micro-USB to USB-A Data Cable** | 1 | ❌ No | Pico → Hub USB 3.0 port (must support data, not charge-only) |
| **Wired USB Type-A Controller** | 1 | ❌ No | Standard HID controller |
| **20W+ USB-C PD Charger + Cable** | 1 | ❌ No | Powers hub and keeps iPad charged |
| **USB-A to USB-C 3.0 Adapter** | Optional | ❌ No | Needed only if Mac lacks USB-A 3.0 port for capture card |

---

## 2. Solder the USB-A Breakout Board (Only Soldering Step)

1. Set soldering iron to **320°C–350°C**.
2. Insert the 4-pin male header into `VCC`, `D+`, `D−`, `GND`.
3. Keep the **plastic spacer on top** of the PCB and the **long pins pointing UP**.
4. Solder one corner pin first to lock the header straight.
5. Solder the remaining 3 pins.
6. Trim only the short excess pins underneath the PCB; leave top pins intact for jumper wires.
7. Clean flux residue with isopropyl alcohol.

### Continuity Check (Multimeter)

- [ ] `VCC` pin ↔ `VCC` pad: continuity ✅
- [ ] `GND` pin ↔ `GND` pad: continuity ✅
- [ ] `D+` pin ↔ `D+` pad: continuity ✅
- [ ] `D−` pin ↔ `D−` pad: continuity ✅
- [ ] `D+` ↔ `D−`: **no continuity** ❌
- [ ] `VCC` ↔ `GND`: **no continuity** ❌

---

## 3. Jumper Wire Color Code

| Color | Signal | From ➔ To |
| :--- | :--- | :--- |
| 🔴 **Red** | **5V Power** | Breakout `VCC` ➔ Pico **Pin 40 (`VBUS`)** |
| ⚫ **Black** | **Controller GND** | Breakout `GND` ➔ Pico **Pin 38 (`GND`)** |
| 🟢 **Green** | **USB D+** | Breakout `D+` ➔ Pico **Pin 4 (`GP2`)** |
| ⚪ **White** | **USB D−** | Breakout `D−` ➔ Pico **Pin 5 (`GP3`)** |
| 🟡 **Yellow** | **UART TX → RX** | Pico **Pin 1 (`GP0` TX)** ➔ Adapter `RXD` |
| 🔵 **Blue** | **UART RX ← TX** | Pico **Pin 2 (`GP1` RX)** ➔ Adapter `TXD` |
| 🟤 **Brown** | **Serial GND** | Pico **Pin 3 (`GND`)** ➔ Adapter `GND` |

> **Do NOT connect Adapter `VCC` to the Pico.** The Pico is powered by its own Micro-USB cable. Connect only `TXD`, `RXD`, and `GND`.

---

## 4. RP2040 Pin Map (Micro-USB Facing Up)

```text
              [ Micro-USB Port ]
  Pin 1  GP0 (TX)   ●     ●  VBUS (5V)   Pin 40  🔴 Red ➔ Breakout VCC
  Pin 2  GP1 (RX)   ●     ●  VSYS        Pin 39
  Pin 3  GND        ●     ●  GND         Pin 38  ⚫ Black ➔ Breakout GND
  Pin 4  GP2 (D+)   ●     ●  3V3_EN      Pin 37
  Pin 5  GP3 (D-)   ●     ●  3V3         Pin 36
```

| Pico Pin | Label | Wire Color | Connects To |
| :--- | :--- | :--- | :--- |
| **Pin 1** | `GP0` (UART0 TX) | 🟡 Yellow | USB-to-TTL `RXD` |
| **Pin 2** | `GP1` (UART0 RX) | 🔵 Blue | USB-to-TTL `TXD` |
| **Pin 3** | `GND` | 🟤 Brown | USB-to-TTL `GND` |
| **Pin 4** | `GP2` (PIO-USB D+) | 🟢 Green | Breakout `D+` |
| **Pin 5** | `GP3` (PIO-USB D−) | ⚪ White | Breakout `D−` |
| **Pin 38** | `GND` | ⚫ Black | Breakout `GND` |
| **Pin 40** | `VBUS` (5V) | 🔴 Red | Breakout `VCC` |
| **Top Port** | `Micro-USB` | — | Hub USB 3.0 Type-A (via data cable) |

> **PIO-USB note:** GP2 and GP3 are a consecutive GPIO pair required by `Pico-PIO-USB`. GP0 and GP1 stay dedicated to UART0.

---

## 5. Step-by-Step Connections

### Step A — Controller Breakout to Pico
1. Plug the wired USB Type-A controller into the **USB-A Female Breakout Board**.
2. Connect **🔴 Red:** Breakout `VCC` ➔ Pico **Pin 40 (`VBUS`)**.
3. Connect **⚫ Black:** Breakout `GND` ➔ Pico **Pin 38 (`GND`)**.
4. Connect **🟢 Green:** Breakout `D+` ➔ Pico **Pin 4 (`GP2`)**.
5. Connect **⚪ White:** Breakout `D−` ➔ Pico **Pin 5 (`GP3`)**.
6. Keep Green and White wires short; tape connectors to prevent strain.

### Step B — USB-to-TTL Adapter to Pico
1. Set the adapter voltage jumper to **3.3V**.
2. Connect **🟡 Yellow:** Pico **Pin 1 (`GP0` TX)** ➔ Adapter `RXD`.
3. Connect **🔵 Blue:** Pico **Pin 2 (`GP1` RX)** ➔ Adapter `TXD`.
4. Connect **🟤 Brown:** Pico **Pin 3 (`GND`)** ➔ Adapter `GND`.
5. Leave Adapter `VCC` disconnected.
6. Plug the adapter USB end into the **Mac**.

### Step C — Video Path (iPad → Hub → Capture Card → Mac)
1. Plug the **3-in-1 USB-C Hub** into the **iPad** USB-C port.
2. Connect **HDMI 2.0 cable** from Hub `HDMI` port ➔ Capture Card `HDMI IN`.
3. Plug **Capture Card USB** directly into a **USB 3.0 port** on the Mac (use a USB 3.0 USB-A to USB-C adapter if needed).

### Step D — Power Path
1. Plug the **20W+ USB-C PD charger** into the Hub `USB-C PD` port.
2. Confirm the iPad shows charging.

### Step E — Pico HID Device Path to Hub
1. Plug the **Micro-USB to USB-A data cable** into the **Pico Micro-USB port**.
2. Plug the USB-A end into the **Hub USB 3.0 Type-A port**.
3. Confirm the cable is data-capable (not charge-only).

---

## 6. Complete Topology

```mermaid
flowchart LR
    subgraph Game["iPad"]
        IPAD[iPad<br/>Fortnite]
    end

    subgraph Hub["3-in-1 USB-C Hub"]
        HUB[HDMI + USB 3.0 + USB-C PD]
    end

    subgraph Video["Video Path"]
        HDMI[HDMI 2.0 Cable]
        CAP[USB 3.0 Capture Card<br/>UVC 1080p60]
    end

    subgraph Bridge["RP2040 Hardware Bridge"]
        CTRL[Wired Type-A Controller]
        BRK[USB-A Breakout Board<br/>4 pins soldered]
        PICO[Raspberry Pi Pico<br/>GP0/1 UART · GP2/3 PIO-USB · Micro-USB HID]
    end

    subgraph Mac["Mac"]
        MAC[Mac<br/>Vision + Aim Control]
        TTL[CP2102 USB-to-TTL<br/>3.3V Logic]
    end

    IPAD --> HUB
    HUB --> HDMI --> CAP --> MAC
    CHARGER[20W+ USB-C PD Charger] -.-> HUB
    PICO -- "Micro-USB HID Gamepad" --> HUB

    CTRL --> BRK
    BRK -- "Red 5V · Black GND · Green D+ · White D-" --> PICO

    MAC --> TTL
    TTL -- "Yellow RXD <- GP0 TX · Blue TXD -> GP1 RX · Brown GND" --> PICO
```

```text
                 ┌──────────────────────┐
                 │  Wired Controller    │
                 └──────────┬───────────┘
                            │ USB-A
                            ▼
                 ┌──────────────────────┐
                 │ USB-A Breakout Board │
                 │ VCC  GND  D+  D-     │
                 └──┬───┬────┬───┬──────┘
          🔴 Red ───┘   │    │   └─── ⚪ White
          (Pin 40)  ⚫ Black 🟢 Green (Pin 5)
                     (Pin 38) (Pin 4)
                            │
                            ▼
┌──────────┐   ┌─────────────────────────┐   ┌───────────────┐
│  iPad    │   │   Raspberry Pi Pico     │   │  USB-to-TTL   │
│          │   │                         │   │  Adapter 3.3V │
└────┬─────┘   │  Micro-USB (to Hub)     │   │               │
     │         │  Pin 1 GP0  ────────────┼───┤ RXD  🟡 Yellow│
     │ USB-C   │  Pin 2 GP1  ────────────┼───┤ TXD  🔵 Blue  │
     ▼         │  Pin 3 GND  ────────────┼───┤ GND  🟤 Brown │
┌──────────┐   └────────────┬────────────┘   └───────┬───────┘
│ USB Hub  │                │ Micro-USB              │ USB
│ HDMI+USB3│────────────────┘                        ▼
│   + PD   │                                    ┌───────────┐
└─┬──────┬─┘                                    │    Mac    │
  │HDMI  │ USB-C PD ➔ Charger                   └─────▲─────┘
  ▼      ▼                                            │ USB 3.0
┌──────────────┐                                      │
│ Capture Card ├──────────────────────────────────────┘
└──────────────┘
```

---

## 7. Fix 30 FPS & Input Delay

### 7.1 Verify True USB 3.0 Link Speed
```bash
system_profiler SPUSBDataType
```
Find `USB Video`:
- `Up to 480 Mb/s` → **USB 2.0** (causes 30fps cap and high delay)
- `Up to 5 Gb/s` or `10 Gb/s` → **USB 3.0** (required)

If it shows 480 Mb/s:
- Remove any USB 2.0 adapter/hub in the path.
- Use a confirmed **USB 3.0 (5 Gbps+) USB-A to USB-C adapter** or plug directly into the Mac.
- If the capture card itself enumerates only at 480 Mb/s, it uses a USB 2.0 chipset; replace it with a USB 3.0 capture card.

### 7.2 iPad External Display Mode
1. On iPad: **Settings → Display & Brightness → External Display**.
2. Enable **Allow Display Mode Changes**.
3. Select **1080p** (avoid 4K@30Hz negotiation on hubs that are 4K@30Hz / 1080p@60Hz).

### 7.3 Test Capture Modes with FFmpeg
List devices:
```bash
ffmpeg -f avfoundation -list_devices true -i ""
```
Capture card is typically `[0] USB Video`.

Test 720p60:
```bash
ffmpeg -f avfoundation -framerate 60 -video_size 1280x720 -i "0" -t 2 -f null -
```
Test 1080p60:
```bash
ffmpeg -f avfoundation -framerate 60 -video_size 1920x1080 -i "0" -t 2 -f null -
```

> `-list_formats` is a Linux `v4l2` option and is not supported by macOS `avfoundation`. Ignore that error.

### 7.4 Reduce OpenCV Capture Buffering
```python
cap = cv2.VideoCapture(0, cv2.CAP_AVFOUNDATION)
cap.set(cv2.CAP_PROP_BUFFERSIZE, 1)
```

---

## 8. Firmware Quick Reference (RP2040)

- **Native Micro-USB:** TinyUSB HID gamepad (use a known-good iPadOS-compatible HID descriptor such as DualShock 4 USB HID).
- **PIO-USB Host:** `pin_dp = 2` (GP2 D+), `pin_dm = 3` (GP3 D−).
- **UART0:** `GP0` TX / `GP1` RX at **115200 baud**.
- **Core 0:** Native USB HID + UART parsing.
- **Core 1:** PIO-USB host polling + input merge.
- **Failsafe:** If UART stops >100 ms, output neutral AI offsets so physical controller still works.
- **Flashing:** Hold `BOOTSEL` while plugging Pico into Mac → drag `.uf2` onto `RPI-RP2` → unplug → connect to Hub USB 3.0.

---

## 9. Final Verification Checklist

### Soldering & Wiring
- [ ] Only the 4-pin USB-A Breakout Board is soldered; pins point UP
- [ ] Continuity passes on all 4 pins; no bridges between D+/D− or VCC/GND
- [ ] CP2102 jumper set to **3.3V**
- [ ] CP2102 `VCC` is **not connected** to Pico
- [ ] 🔴 Red = Pin 40 (`VBUS`)
- [ ] ⚫ Black = Pin 38 (`GND`)
- [ ] 🟢 Green = Pin 4 (`GP2` D+)
- [ ] ⚪ White = Pin 5 (`GP3` D−)
- [ ] 🟡 Yellow = Pin 1 (`GP0` TX) → Adapter `RXD`
- [ ] 🔵 Blue = Pin 2 (`GP1` RX) → Adapter `TXD`
- [ ] 🟤 Brown = Pin 3 (`GND`) → Adapter `GND`
- [ ] All grounds common

### System & Video
- [ ] Hub powered by 20W+ USB-C PD charger
- [ ] Capture card enumerates as **USB 3.0 (5 Gbps+)**
- [ ] iPad external display set to 1080p (not 4K@30Hz)
- [ ] FFmpeg probe confirms 720p60 or 1080p60
- [ ] Pico Micro-USB connected to Hub USB 3.0 via data cable
- [ ] iPad detects Pico as standard HID gamepad after firmware flash
- [ ] Wired controller buttons register on iPad through PIO-USB host
- [ ] Mac detects CP2102 serial port (`/dev/cu.SLAB_USBtoUART` or `/dev/cu.wchusbserial*`)

---

## 10. Troubleshooting

| Issue | Likely Cause | Fix |
| :--- | :--- | :--- |
| Controller not detected | Cold solder joint or swapped D+/D− | Reflow breakout pins; verify Green=GP2, White=GP3 |
| Controller disconnects | Loose jumpers or high power draw | Shorten D+/D− wires, tape connectors, avoid high-power RGB controllers |
| Pico not seen by iPad | Charge-only Micro-USB cable or bad HID descriptor | Use data cable; flash DS4-compatible HID descriptor |
| No serial port on Mac | TX/RX crossed wrong or 5V jumper | Set adapter to 3.3V; TXD→GP1, RXD→GP0; common GND |
| 30 FPS cap | USB 2.0 path or iPad outputting 4K@30Hz | Use USB 3.0 port/adapter; set iPad to 1080p; test 720p60 |
| High input delay | Frame queue buffering + USB 2.0 bandwidth starvation | Set `CAP_PROP_BUFFERSIZE=1`; fix USB 3.0 link; bypass flaky hub to test |
| Aim jitter | Long unshielded D+/D− wires near power/HDMI | Shorten D+/D− wires, route away from power cables, lower sensitivity/gain |
```
