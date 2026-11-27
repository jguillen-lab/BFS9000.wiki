# BFS9000 — PCB notes

> 🇪🇸 **¿Prefieres leer esto en español?** → [Notas de la PCB](es-PCB-Notes)

Technical notes about the BFS9000 main PCB. The same PCB is used for both halves. The current stable revision is **0.4**.

- KiCad sources: [`hardware/BFS9000/`](https://github.com/jguillen-lab/BFS9000/tree/main/hardware/BFS9000)
- Manufacturing files: [`hardware/production/rev0.4/`](https://github.com/jguillen-lab/BFS9000/tree/main/hardware/production/rev0.4)

---

## Revisions

| Revision | Layers | Status |
| --- | --- | --- |
| 0.2 | 4 | Do not use. It has a fatal issue caused by an incorrect LED footprint. Kept only as historical reference. |
| 0.3 | 2 | Fixes the issues of revision 0.2 and moves from four to two layers. |
| **0.4** | 2 | **Current stable revision.** Keeps the fixes of 0.3 and optimises the layout. |

---

## One PCB for both halves

Both halves use the same PCB. What makes each one left or right is the identification resistor (`LEFT_HAND1` or `RIGHT_HAND1`), which the firmware reads on GP18. Capacitors `C1` / `C2` also depend on the side.

Decide which PCB will be each half before soldering. The [Build Guide](en-Build-Guide#identifying-the-pcb) explains how to mark them, and the [soldering page](en-Build-Guide-Soldering#3-resistors-and-small-components) lists these components.

---

## Controller pinout

The PCB is designed for the RP2040 USB-C 16MB board listed in the [BOM](en-BOM#rp2040-usb-c-16mb-boards). The firmware uses these GPIOs:

| Function | GPIO |
| --- | --- |
| Matrix columns 0–10 | GP1, GP2, GP3, GP4, GP5, GP8, GP27, GP19, GP20, GP21, GP22 |
| Matrix rows 0–5 | GP9, GP10, GP11, GP12, GP13, GP26 |
| Encoder (A / B) | GP14 / GP15 |
| Link between halves (full-duplex serial, TX / RX) | GP16 / GP17 |
| Left/right detection | GP18 |
| I²C (SDA / SCL): OLED and TPS65 | GP6 / GP7 |
| RGB LED data (62 LEDs per half) | GP0 |
| Board RGB LED (Caps Lock / Num Lock indicator) | GP23 |
| Board **USR** button (jump to bootloader) | GP24 |

The diodes are oriented `COL2ROW`. GP23 and GP24 are specific to the board in the BOM: read the warning about the [official Raspberry Pi Pico](en-BOM#rp2040-usb-c-16mb-boards) before using another board.

The matrix table is also available as a spreadsheet: [`PIN-GPIO-COL-ROW.ods`](https://github.com/jguillen-lab/BFS9000/blob/main/hardware/BFS9000/PIN-GPIO-COL-ROW.ods).

---

## TOP section and SIDE LEDs

If you remove the `TOP` section of the PCB, the `SIDE` LEDs lose the chain continuity that passes through it. To keep them working, bridge `J5` and `J6` (see [RGB LEDs](en-Build-Guide-Soldering#4-rgb-leds)).

---

## Manufacturing

[`BFS9000-rev0.4-pcb-gerbers-drill.zip`](https://github.com/jguillen-lab/BFS9000/tree/main/hardware/production/rev0.4/pcb) contains the Gerber and drill files, ready to send to a PCB manufacturer. The KiCad export settings used are included as screenshots in [`hardware/production/rev0.4/`](https://github.com/jguillen-lab/BFS9000/tree/main/hardware/production/rev0.4). More details in the [hardware README](https://github.com/jguillen-lab/BFS9000/tree/main/hardware).

---

[Back to Home](en-Home) | [Case and mechanical parts](en-Case)
