# BFS9000 — Build Guide: First tests

[← Back to Build Guide index](en-Build-Guide)

---

## 8. First electrical test

Before connecting the keyboard to your main PC:

* Visually inspect all solder joints.
* Check that there is no short between VBUS/VCC and GND.
* If in doubt, use a cheap or protected USB hub.
* Do not connect optional accessories yet if they are not required for the first test.

First check:

1. Connect the keyboard.
2. Check whether the controller powers on.
3. Check whether the system detects a USB device.
4. If you notice smell, heat or strange behaviour, disconnect immediately.

---

## 9. Initial flashing

The BFS9000 uses QMK/Vial firmware.

You can only flash the RP2040 half that is currently connected via USB. Because of this, the process is repeated once per half: connect one half, put it into bootloader mode, flash it, disconnect it, connect the other half, and repeat.

**How to enter bootloader mode:**

* **Universal method** (always works, even on a blank controller): hold down the **BOOT** button, press and release **RST**, then release **BOOT**.
* **Once firmware is already flashed**: just press the **USR** button.
* **If you use my keymap**: you can also enter bootloader mode with a key combination, without touching any physical button.

**Flashing process:**

1. Connect only the half you are about to flash via USB.
2. Put it into bootloader mode (see above).
3. The RP2040 will show up as a USB mass storage device (`RPI-RP2`).
4. Copy the `.uf2` firmware file in your language (`_en` or `_es`) onto the drive. Both halves use the same file and must run the same release. The controller reboots on its own as soon as the copy finishes.
5. Disconnect that half, connect the other one, and repeat the process.

**Where to get the firmware:**

* Prebuilt firmware (`.uf2`), ready to copy: [GitHub Releases](https://github.com/jguillen-lab/BFS9000/releases) (releases tagged `firmware/bfs9000-v*`)
* Source code, to build it yourself: [keyboards/jguillen_lab/bfs9000](https://github.com/jguillen-lab/BFS9000/tree/main/firmware/vial-qmk/keyboards/jguillen_lab/bfs9000)
* My keymap, to import directly from Vial: [jguillen.vil](https://github.com/jguillen-lab/BFS9000/blob/main/firmware/jguillen.vil)
* Everything firmware-related: [firmware/](https://github.com/jguillen-lab/BFS9000/tree/main/firmware)

---

## 10. Matrix test in Vial

After flashing, test the matrix before moving on.

Recommended process:

1. Open Vial.
2. Check that the keyboard is detected correctly.
3. Open the matrix tester.
4. Test each switch position on the current half.
5. Confirm that every expected key position responds.
6. Fix any matrix issue before continuing.

Possible issues at this point:

* reversed diode;
* poorly soldered diode;
* poorly soldered hot-swap socket;
* bent switch leg;
* wrong half identification resistor;
* controller soldering issue.

Do not continue with the next assembly stage until the full matrix for that half works correctly.

---

## 11. RGB LED test

After the matrix test, check the RGB LEDs for the current half.

Recommended process:

1. Enable a simple RGB mode.
2. Check that all LEDs on that half turn on.
3. Check that colours look consistent.
4. Check that the LED chain does not stop at any point.
5. Test a few colours or effects, if available.
6. Fix any LED issue before continuing.

If the chain stops at a specific LED, inspect that LED and the previous one.

Possible issues at this point:

* wrongly oriented LED;
* damaged LED;
* cold solder joint;
* short between LED pads;
* data input or data output not soldered correctly;
* power or ground issue.

---

[← Soldering](en-Build-Guide-Soldering) | [Back to index](en-Build-Guide) | [Displays and optional features →](en-Build-Guide-Extras)
