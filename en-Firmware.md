# BFS9000 — Firmware

> 🇪🇸 **¿Prefieres leer esto en español?** → [Firmware](es-Firmware)

The BFS9000 runs **QMK + Vial** on the RP2040 controller of each half. This page explains how to install it and what the BFS9000 keymap adds. To build it from source, see the [firmware README](https://github.com/jguillen-lab/BFS9000/tree/main/firmware).

---

## 1. Download

Compiled firmware is published in the repository [Releases](https://github.com/jguillen-lab/BFS9000/releases?q=firmware), with tags `firmware/bfs9000-vX.Y.Z`. Use the latest one.

Each release includes these files:

| File | What it is for |
| --- | --- |
| `jguillen_lab_bfs9000_vial_vX.Y.Z_en.uf2` | The firmware to flash, with the help texts in English (US layout). |
| `jguillen_lab_bfs9000_vial_vX.Y.Z_es.uf2` | The firmware to flash, with the help texts in Spanish (Spanish layout). |
| `jguillen_lab_bfs9000_vial_vX.Y.Z_en.elf`, `..._es.elf` | Build artefacts for debugging. Not needed for flashing. |

Choose the `.uf2` in your language. Both halves use the same `.uf2` file and must always run the same release. Releases before `v1.2.0` have a single `.uf2` file, in Spanish.

---

## 2. Flashing

1. Connect only the half you are going to flash.
2. Put it into bootloader mode (see below).
3. The RP2040 shows up as a USB drive called `RPI-RP2`.
4. Copy the `.uf2` file to that drive. The controller reboots on its own when the copy finishes.
5. Disconnect it and repeat with the other half.

**Bootloader mode**, from the most universal to the most convenient:

* **BOOT + RST:** hold **BOOT**, press and release **RST**, then release **BOOT**. Always works, even on a blank controller.
* **USR button:** once the BFS9000 firmware is installed, press **USR** on the controller.
* **Key combination:** with the default keymap, hold the **Fn** key (right thumb, layer 1) and press the top-left corner key (**Print Screen**) or the top-right corner key (**keypad minus**). It reboots the half connected over USB.

> The USR and RST buttons only exist on the RP2040 board listed in the [BOM](en-BOM#rp2040-usb-c-16mb-boards). Do not use an official Raspberry Pi Pico with this firmware.

---

## 3. Vial

[Vial](https://get.vial.today/) lets you change the keymap, macros, tap dances, combos and lighting without rebuilding the firmware. It is available as a desktop app and as a web app (Chrome/Edge).

* **Unlock:** some Vial options ask you to unlock the keyboard. Hold the keys in the **Print Screen** and **X** positions of the default keymap until Vial unlocks it.
* **My keymap:** you can load the keymap I use with **File → Load saved layout**, using [jguillen.vil](https://github.com/jguillen-lab/BFS9000/blob/main/firmware/jguillen.vil).
* **Keeping your configuration:** from `v1.1.0` on, flashing a new release keeps what you saved with Vial. It is only reset when the EEPROM layout changes, and the release notes say so when that happens. Even so, save a backup with **File → Save current layout** before flashing.

### VIA (experimental)

There is also an experimental VIA firmware. It builds, but it has not been tested on the keyboard yet, and it is not attached to the releases. It has the same keymap and features as the Vial firmware, but the tap dances are fixed and there are no combos, key overrides or QMK settings. Switching between Vial and VIA resets the configuration. To build it and load it in VIA, see the [firmware README](https://github.com/jguillen-lab/BFS9000/tree/main/firmware#via-firmware).

---

## 4. BFS9000 features

* **Typing Heatmap:** select *Typing Heatmap* in Vial's lighting menu. Cold keys and the underglow show the colour chosen in **RGB Color**, keys warm up towards red as you type, and **RGB Speed** sets how fast they cool down.
* **Idle timeout:** the lighting turns off after 10 minutes without using keys, encoder or trackpad, on both halves at once, and comes back with any input.
* **Lock indicators:** the controller LED of the left half shows **Caps Lock** and the one on the right half shows **Num Lock**.
* **Help key:** the custom keycode **Ayuda** (in Vial, under the user keycodes). Hold it and press any key: instead of typing, the right OLED shows what that key does. Also hold **Shift** (or **AltGr** with the Spanish texts) to see the character the key types with it. The `_en` firmware shows the texts in English and assumes the US layout; the `_es` firmware shows them in Spanish and assumes the Spanish layout (see the [firmware README](https://github.com/jguillen-lab/BFS9000/tree/main/firmware)).
* **OLED displays, encoder and trackpad (TPS65):** supported by the firmware if they are installed. The same firmware works with or without the trackpad.

---

[Back to Home](en-Home) | [First tests](en-Build-Guide-First-Tests)
