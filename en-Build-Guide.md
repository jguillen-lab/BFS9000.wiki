# BFS9000 — Build Guide

> This page is a work in progress.
> Before soldering or assembling anything, review the bill of materials and make sure you have the correct PCB revision.

> 🇪🇸 **¿Prefieres leer esto en español?** → [Build-Guide](es-Build-Guide)

## Guide index

This build guide is split into several pages:

1. **Build-Guide** (this page) — before you start, tools, identifying the PCB, recommended assembly order
2. [Soldering](en-Build-Guide-Soldering) — steps 1-8: PCB inspection through the RP2040 controllers
3. [First tests](en-Build-Guide-First-Tests) — steps 9-12: power-on, initial flashing, matrix test, RGB test
4. [Displays and optional features](en-Build-Guide-Extras) — steps 13-16: OLED, encoders, touchpad, USB protection
5. [Mechanical assembly and final tests](en-Build-Guide-Assembly) — steps 17-20: mechanical assembly, switches/keycaps, staged testing, final checklist
6. [Troubleshooting](en-Build-Guide-Troubleshooting) — common issues and fixes

---

## Before you start

![Fully assembled PCB](https://github.com/jguillen-lab/BFS9000/wiki/images/fully-assembled-pcb.jpg)

The BFS9000 is a custom keyboard based on QMK/Vial firmware, custom hardware and addressable RGB LEDs.

This guide covers the general assembly process. Some features are optional and may require additional components, such as OLED displays, a touchpad or USB protection.

If you do not have much experience building keyboards or soldering PCBs, do not build the whole keyboard in one go. It is much safer to work in stages, test each block, and only continue when that part is working correctly.

The general recommendation is:

1. Build one half of the keyboard first.
2. Check that this half powers on.
3. Test the full key matrix for that half.
4. Test the RGB LEDs for that half.
5. Fix any issue before continuing.
6. Repeat the process with the other half.
7. Perform the final test with both halves assembled.

The firmware identifies which half of the keyboard each PCB is by reading the soldered identification resistor. This makes it possible to fully build the main half first, test it step by step, and then build the secondary half in the same way.

Before you start:

* Read this guide completely at least once.
* Review the bill of materials.
* Decide which PCB will be built as the main half and which one as the secondary half.
* Check the orientation of every component before soldering.
* Do not connect the keyboard over USB until you have visually inspected the solder joints.
* If you are building an advanced option, such as the touchpad or USB protection, review its specific section first.

> Tip: after soldering each important group of components, stop and check continuity, orientation and possible solder bridges.

---

## Bill of materials

The bill of materials is kept on a separate page:

* [BOM](https://github.com/jguillen-lab/BFS9000/wiki/en-BOM)

It is not duplicated here to avoid maintaining the same information in two different places.

Before starting the build, pay special attention to:

* diode quantity;
* hot-swap socket type;
* RGB LED model;
* compatible RP2040 controllers;
* OLED display, if you are using one;
* optional touchpad components;
* optional USB protection components;
* screws, standoffs, case parts and mechanical parts.

---

## Recommended tools

Basic tools:

* Fine-tip soldering iron. I recommend the [[TS100 / TS101](https://s.click.aliexpress.com/e/_c3SMV7bb)](https://s.click.aliexpress.com/e/_c3SMV7bb) if you do not already have one.
* Solder. I use AVALVA Sn60/Pb40 with flux core.
* Flux.
* Tweezers. These are [[cheap and anti-static](https://s.click.aliexpress.com/e/_c3Mx0gjr)](https://s.click.aliexpress.com/e/_c3Mx0gjr), but not especially high quality.
* Flush cutters. These [[cut well and are cheap](https://s.click.aliexpress.com/e/_c3xakqhF)](https://s.click.aliexpress.com/e/_c3xakqhF), but the cut-off lead can fly away quite violently.
* Screwdriver suitable for the screws used in the build.
* Multimeter.
* Kapton tape or electrical tape, if you need to protect nearby areas.
* Isopropyl alcohol for cleaning flux.

Recommended, but not mandatory:

* Magnifying glass or microscope.
* Soldering base or PCB holder.
* Switch puller.
* Protected USB power source or a cheap USB hub for the first power-on test.

---

## Identifying the PCB

The same PCB is used for both sides of the keyboard. Before soldering anything, place both PCBs on the desk in their natural position, as they would sit in the finished keyboard.

Once they are placed correctly, it is highly recommended to mark each PCB with a small piece of electrical tape or masking tape:

* `L` / `R`, if you want to mark left and right.
* `TOP` / `BOTTOM`, to avoid confusing the top and bottom side.
* `MAIN` / `SECONDARY`, if you want to distinguish the main half from the secondary half.

![Labelled PCB](https://github.com/jguillen-lab/BFS9000/wiki/images/face-label.jpg)

This helps prevent mistakes when flipping the PCB during assembly.

### Top side

In the reference configuration used by this guide, the following parts are placed on the top side:

* controller and display headers;
* TRRS connectors;
* encoders;
* underglow LEDs.

Note that not all of these components are soldered from the same side:

* the headers, TRRS connectors and encoders are placed on the top side, but soldered from the bottom side;
* the underglow LEDs are placed and soldered on the top side.

### Bottom side

In the reference configuration used by this guide, most of the remaining components are placed and soldered on the bottom side.

The exception is through-hole components, which may be inserted from one side and soldered from the other depending on the chosen configuration. This guide assumes the same configuration used by me, where the per-key diodes and resistors are soldered from the top side.

Before soldering, always distinguish between:

* through-hole components, which pass through the PCB and are normally soldered from the opposite side;
* SMD or surface-mounted components, which are placed and soldered on the same side;
* mechanical components or connectors, which may be placed on one side but soldered from the other.

Before continuing, clearly identify:

* which PCB will be the left half;
* which PCB will be the right half;
* top side;
* bottom side;
* controller orientation;
* TRRS connector position;
* encoder position;
* underglow LED position;
* per-key LED position.

> Do not continue until the orientation of both PCBs is clear. Many build errors come from soldering a component on the correct side, but on the wrong PCB or with the PCB rotated.

---

## Recommended assembly order

The recommended approach is not to assemble all components on both halves at once. To reduce mistakes, especially if you are not an expert, it is better to build and test the keyboard in blocks.

Recommended strategy:

1. Build the main controller side.
2. Test power and USB detection.
3. Flash the firmware.
4. Test the full matrix for that half.
5. Test the RGB LEDs for that half.
6. Fix any issue before continuing.
7. Build the secondary half.
8. Test the full matrix for that half.
9. Test the RGB LEDs for that half.
10. Connect both halves.
11. Perform the full final test.

Within each half, the recommended assembly order is to go from the lowest components to the tallest ones, leaving the mechanical assembly for the end.

Initial order for each half:

1. Initial PCB inspection.
2. Identification of top side and bottom side.
3. Half identification resistor, if applicable.
4. Diodes.
5. Resistors and small components.
6. RGB LEDs.
7. Hot-swap sockets.
8. Connectors.
9. RP2040 controller.
10. First electrical test.
11. Initial flashing, if needed.
12. Matrix test in Vial.
13. RGB LED test.
14. OLED display, if applicable.
15. Encoders, if applicable.
16. Optional touchpad, if applicable.
17. Optional USB protection, if applicable.
18. Mechanical assembly.
19. Switches and keycaps.
20. Final checklist for that half.

> This order may vary slightly depending on the PCB revision or chosen configuration, but the main idea remains the same: solder one part, test it, fix issues, and then continue.

---

**Next:** [1. Soldering →](en-Build-Guide-Soldering)

---

## Related pages

* [BOM](https://github.com/jguillen-lab/BFS9000/wiki/en-BOM)
* PCB-Notes
* Case-and-mechanical-parts
* OLED-displays
* Touchpad-option
* USB-protection-notes
* QMK-Vial-firmware
* Flashing-guide
