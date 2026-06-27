# BFS9000 — Build Guide

> This page is a work in progress.
> Before soldering or assembling anything, review the bill of materials and make sure you have the correct PCB revision.

## Index

* [Before you start](#before-you-start)
* [Bill of materials](#bill-of-materials)
* [Recommended tools](#recommended-tools)
* [Identifying the PCB](#identifying-the-pcb)
* [Recommended assembly order](#recommended-assembly-order)
* [1. Initial PCB inspection](#1-initial-pcb-inspection)
* [2. Half identification resistor](#2-half-identification-resistor)
* [3. Diodes](#3-diodes)
* [4. Resistors and small components](#4-resistors-and-small-components)
* [5. RGB LEDs](#5-rgb-leds)
* [6. Hot-swap sockets](#6-hot-swap-sockets)
* [7. Connectors](#7-connectors)
* [8. RP2040 controllers](#8-rp2040-controllers)
* [9. First electrical test](#9-first-electrical-test)
* [10. Initial flashing](#10-initial-flashing)
* [11. Matrix test in Vial](#11-matrix-test-in-vial)
* [12. RGB LED test](#12-rgb-led-test)
* [13. OLED displays](#13-oled-displays)
* [14. Encoders](#14-encoders)
* [15. Optional touchpad](#15-optional-touchpad)
* [16. Optional USB protection](#16-optional-usb-protection)
* [17. Mechanical assembly](#17-mechanical-assembly)
* [18. Switches and keycaps](#18-switches-and-keycaps)
* [19. Step-by-step testing](#19-step-by-step-testing)
* [20. Final checklist](#20-final-checklist)
* [Troubleshooting](#troubleshooting)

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

* [BOM](https://github.com/jguillen-lab/BFS9000/wiki/BOM)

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

## 1. Initial PCB inspection

Before soldering:

* Check that the PCB has no dents, damaged traces or lifted pads.
* Make sure there are no metal particles or debris.
* Check the orientation markings on the silkscreen.
* Visually inspect the RGB LED pads, as they are usually a critical area.

Do not power the PCB yet if you see any obvious damage.

---

## 2. Half identification resistor

The firmware identifies which half of the keyboard each PCB is by reading the soldered identification resistor.

Before soldering it:

* Decide whether this PCB will be used as the right half or the left half.
* Make sure both PCBs are placed in their natural keyboard position.
* Check the correct footprint before soldering.
* Use `RIGHT_HAND1` for the right half.
* Use `LEFT_HAND1` for the left half.

The resistor itself has no polarity, so its physical orientation does not matter. What matters is soldering it in the correct position for the side you want that PCB to become.

> If you want to use a different side-detection method, you will need to modify the firmware.

---

## 3. Diodes

Diodes are directional components. Installing them backwards may cause a key, row or column not to work correctly.

The diodes are marked with vertical lines. These lines must match the line shown on the PCB silkscreen. There is one diode per key, plus one diode per encoder.

If you use 1N4148 DO-35 diodes, solder them in the position marked `B`. If you use SMD diodes, solder them in the position marked `A`.

![Diode silkscreen](https://github.com/jguillen-lab/BFS9000/wiki/images/diode-silk.jpg)

You also need to solder the Schottky diode `D31`, located near the RP2040 area. I normally solder it on the same side as the matrix diodes, but you can also place it on the top side. It does not matter electrically.

![Schottky diode D31](https://github.com/jguillen-lab/BFS9000/wiki/images/diode-D31.jpg)

Before soldering:

* Locate the orientation mark on the PCB.
* Locate the band on the diode.
* Make sure all diodes follow the orientation indicated by the silkscreen.

Recommended process:

1. Place the diodes in their positions.
2. Check the orientation of all of them before soldering.
3. Solder one leg of each diode.
4. Check that they are properly seated.
5. Solder the other leg.
6. Cut the excess legs, if applicable.

::TODO:: Add video or GIF of the process.

After soldering, check:

* that there are no solder bridges;
* that no diode is reversed;
* that the remaining legs cannot touch other pads.

---

## 4. Resistors and small components

You need to solder three resistors per PCB:

* one resistor for the `SDA` line;
* one resistor for the `SCL` line;
* one resistor so the firmware can automatically detect whether that PCB is the right half or the left half of the keyboard.

The pull-up resistors on the `SDA` and `SCL` lines are required. Their function is to keep both lines in a stable HIGH state, or logical `1`, because devices on an $I^2C$ bus do not actively drive the line high: they can only pull it LOW, or logical `0` / ground.

The side-detection resistor is not strictly required from an electrical point of view, but the current firmware expects it in order to identify each half automatically. If you want to use another detection method, you will need to modify the firmware.

All resistors used in this part are **1/4 W, 2.2 kΩ resistors**. They have no polarity, so they can be soldered in either orientation.

In my build, I usually place them as shown in the Wiki header image, but their physical orientation does not affect how they work.

You will also need to solder a capacitor in `C1` and/or `C2`, depending on the side of the board. Use `C1` for the right half and `C2` for the left half.

Position summary:

* `R3`: pull-up resistor for one $I^2C$ line.
* `R4`: pull-up resistor for the other $I^2C$ line.
* `RIGHT_HAND1`: identification resistor for the right half.
* `LEFT_HAND1`: identification resistor for the left half.
* `C1` / `C2`: capacitors depending on the side where the PCB will be used.

Before soldering the identification resistor, make sure you have decided which PCB will be the right half and which one will be the left half.

Before soldering:

* Check the value of each component.
* Check whether it has orientation.
* Check whether it belongs to an optional feature.

Recommended process:

1. Place the components on the PCB.
2. Check values and positions.
3. Solder using a small amount of solder.
4. Inspect with magnification or good lighting.

::TODO:: Add video or GIF of the process.

---

## 5. RGB LEDs

The addressable RGB LEDs are one of the most delicate parts of the build. On the BFS9000, you need to solder LEDs on each side of the keyboard, but not all of them are placed on the same side of the PCB.

There are two main types of LEDs:

* **Per-key LEDs**: soldered on the same side as the hot-swap sockets, which is the bottom side of the PCB.
* **Underglow LEDs**: soldered on the top side of the PCB, the same side where the controller, connectors and keys are placed.

All LED positions are numbered on the PCB. This numbering is not only a visual reference: it also indicates the order of the LED data chain.

The LED chain follows this order:

1. `MLED1` to `MLED29`
   LEDs for the `MAIN` part of the keyboard. This is the main area, where most keys are located. These are per-key LEDs.

2. `MULED1` to `MULED3`
   `MAIN UNDERGLOW` LEDs. These are the underglow LEDs for the main section.

3. `TLED1` to `TLED6`
   LEDs for the `TOP` part, corresponding to the function keys. These are per-key LEDs.

4. `SLED1` to `SLED22`
   LEDs for the `SIDE` part. These are per-key LEDs for the side section.

5. `SULED1` to `SULED2`
   `SIDE UNDERGLOW` LEDs. These are the underglow LEDs for the side section.

Therefore, the recommended soldering order is:

1. `MLED`
2. `MULED`
3. `TLED`
4. `SLED`
5. `SULED`

This order matches the data-chain path. This is important when diagnosing faults.

For example, if you solder from `MLED1` to `MLED5` and only the LEDs up to `MLED3` turn on, the problem will usually be around `MLED3` or `MLED4`:

* `MLED3` may turn on but fail to send data correctly to the next LED.
* `MLED4` may not be receiving data, power or ground correctly.
* One or more pins may also be poorly soldered on either of those two LEDs.

When an LED chain breaks, the fault is usually at the last LED that works or the first LED that does not turn on. This is why it is a good idea to test in sections instead of soldering every LED before the first check.

If you are splitting the keyboard and removing the `TOP` section, keep in mind that the `SIDE` LEDs will no longer receive chain continuity through that area. To make the `SIDE` LEDs work without the `TOP` section, you must bridge `J5` and `J6`.

![J5 J6 bridge](https://github.com/jguillen-lab/BFS9000/wiki/images/J5-J6-bridge.jpg)

Before powering the PCB, carefully check:

* orientation of each LED;
* solder bridges between pads;
* unsoldered pins;
* power continuity;
* data continuity between the last working LED and the first LED that does not turn on.

Before soldering:

* Check the exact LED model.
* Check the orientation of each LED before soldering it. The silkscreen dot next to the pad must match the LED pin with the diagonal cut. Also, these LEDs are soldered with the illuminated side facing down towards the PCB; while soldering them, you will not see the light-emitting side.
* Identify data input and data output.
* Review the order of the LED chain.

![LED position](https://github.com/jguillen-lab/BFS9000/wiki/images/led-position.jpg)

Recommended process:

1. Place one LED.
2. Check its orientation.
3. Solder carefully.
4. Repeat by sections.
5. If possible, test the chain before installing all LEDs.

A wrongly oriented or damaged LED may break the chain from that point onwards.

::TODO:: Add video or GIF of the process.

---

## 6. Hot-swap sockets

Hot-swap sockets allow switches to be installed without soldering them directly.

Before soldering:

* Check that each socket sits flat against the PCB.
* Make sure it is placed on the correct side.
* Make sure it is not tilted.

Recommended process:

1. Place several sockets.
2. Keep the PCB stable.
3. Solder one pad of each socket.
4. Check that the socket is still flat.
5. Solder the second pad.
6. Repeat until the PCB is complete.

A poorly soldered socket may cause an intermittent key failure.

---

## 7. Connectors

This section covers external connectors and connectors between keyboard parts.

Before soldering:

* Check the orientation.
* Check that the connector is aligned with the case or PCB edge.
* Make sure it is not lifted.

Recommended process:

1. Place the connector without soldering it.
2. Check mechanical alignment.
3. Solder one pin or mounting tab first.
4. Check that it is still straight.
5. Solder the rest.

---

## 8. RP2040 controllers

The controllers are a critical part of the build.

Before soldering:

* Check the exact controller model.
* Check the orientation.
* Check which side must face up.
* Decide whether you will solder it directly or use sockets.

Recommended process:

1. Place the controller on the PCB.
2. Check orientation and alignment.
3. If using sockets, solder the sockets first.
4. If soldering directly, check twice before doing it.
5. Make sure the reset/boot button remains accessible if needed.

Do not connect the keyboard over USB yet if you have not checked for possible shorts between power and ground.

---

## 9. First electrical test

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

## 10. Initial flashing

The BFS9000 uses QMK/Vial firmware.

This section must be completed with the recommended method for the current revision.

To be documented:

* exact QMK target name;
* method to enter bootloader mode;
* build command;
* flashing command;
* prebuilt firmware file, if provided;
* differences between halves, if applicable.

---

## 11. Matrix test in Vial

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

## 12. RGB LED test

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

## 13. OLED displays

The OLED display is optional if your configuration uses one.

Before soldering:

* Check the pinout.
* Check the orientation of GND, VCC/VDD, SCL/SCK and SDA.
* Check whether the display needs a socket or spacing from the PCB.
* Make sure it does not touch any component that could cause a short.

Recommended process:

1. Check the OLED module pinout.
2. Place the display before soldering.
3. Install sockets if planned.
4. Check height and alignment.
5. Solder only when everything fits correctly.

---

## 14. Encoders

If your configuration includes encoders, install them after the low-profile components and before the final mechanical closure.

Before soldering:

* Check orientation.
* Check that the encoder fits the plate/case.
* Make sure the shaft is straight.

Recommended process:

1. Insert the encoder.
2. Check that it sits flat on the PCB.
3. Solder the mechanical legs.
4. Solder the electrical legs.
5. Check rotation and press action, if the encoder has a button.

---

## 15. Optional touchpad

The touchpad is an optional feature and may require specific components.

This guide only covers its position in the general assembly order.
For a complete explanation, a separate page is recommended:

* Touchpad-option

Before installing it:

* Check that you have all required components.
* Check module orientation.
* Review pogo pins, connectors or microswitches if they are part of the build.
* Check compatibility with the PCB revision and firmware.

---

## 16. Optional USB protection

If your configuration includes USB protection, install it only if you are sure which components match your revision.

Before soldering:

* Check the package.
* Check orientation.
* Check continuity and possible shorts before connecting over USB.

---

## 17. Mechanical assembly

Before closing the keyboard:

* Make sure the PCB is clean.
* Check that there are no metal particles or debris.
* Check that all hot-swap sockets are properly soldered.
* Make sure the controllers, OLED displays and encoders do not collide with the case.
* Test the fit of plates, standoffs and screws without forcing anything.

Recommended process:

1. Install standoffs.
2. Place the PCB.
3. Place the top or bottom plate, if applicable.
4. Check alignment.
5. Install screws without fully tightening them.
6. Adjust the position.
7. Tighten progressively.

---

## 18. Switches and keycaps

Before inserting switches:

* Check that the hot-swap sockets are firmly attached.
* Align the switch legs.
* Do not force a switch if it does not go in straight.
* Check that the legs are not bending.

Recommended process:

1. Place a few switches in the corners.
2. Check that the plate is aligned.
3. Insert the remaining switches.
4. Check from the back that all switches went in correctly.
5. Install keycaps.

---

## 19. Step-by-step testing

The BFS9000 should be tested in stages. This makes it easier to find issues while they are still simple to fix.

### Main half test

Connect only the main half.

Check:

1. The system detects the keyboard over USB.
2. Vial detects the keyboard.
3. The matrix fully responds in the Vial matrix tester.
4. All keys on that half work.
5. Encoders work, if installed.
6. OLED displays work, if installed.
7. All RGB LEDs on that half turn on.
8. The RGB chain does not break at any point.

Do not continue with the other half until this test is passed.

### Secondary half test

When the main half works correctly, repeat the process with the secondary half.

Check:

1. The identification resistor matches the half you want to build.
2. The matrix for that half responds correctly.
3. All RGB LEDs on that half work.
4. There are no dead LEDs, wrong colours or breaks in the chain.
5. Optional components on that half work, if installed.

### Full keyboard test

When both halves work separately, connect the full keyboard.

Check:

1. The main half is still detected over USB.
2. The secondary half responds correctly.
3. All keys on both halves work.
4. RGB LEDs on both halves work.
5. Encoders, OLED displays and touchpad work, if installed.
6. There are no resets, disconnects or strange behaviour.

If a problem appears when both halves are connected, go back and test each half separately.

---

## 20. Final checklist

Before considering the build finished:

* All keys respond.
* No key fails intermittently.
* RGB LEDs work.
* The RGB chain does not break.
* Brightness can be controlled.
* Vial detects the keyboard.
* Encoders work, if installed.
* OLED displays work, if installed.
* The touchpad works, if installed.
* No components get hot.
* The case closes without force.
* Switches are properly seated.
* Keycaps do not rub.

---

## Troubleshooting

### One key does not work

Possible causes:

* reversed diode;
* poorly soldered diode;
* poorly soldered hot-swap socket;
* bent switch leg.

Checks:

1. Check the switch.
2. Check the socket.
3. Check the diode.
4. Check continuity.

---

### A full row or column does not work

Possible causes:

* damaged trace;
* unsoldered controller pin;
* group of diodes with wrong orientation;
* firmware issue;
* short or solder bridge.

Checks:

1. Visually inspect the area.
2. Check continuity.
3. Check controller solder joints.
4. Check the schematic or pin assignment.

---

### One LED does not turn on

Possible causes:

* wrongly oriented LED;
* LED damaged by heat;
* bad solder joint;
* issue on data input;
* power issue.

Checks:

1. Check orientation.
2. Check solder joints.
3. Check whether the following LEDs work.
4. If the chain stops at that point, inspect that LED and the previous one.

---

### Vial does not detect the keyboard

Possible causes:

* wrong firmware;
* keyboard is in bootloader mode;
* faulty USB cable;
* controller not flashed correctly;
* USB or soldering issue.

Checks:

1. Try another USB cable.
2. Check whether the system detects the device.
3. Enter bootloader mode.
4. Reflash the correct firmware.
5. Check controller solder joints.

---

### The OLED does not work

Possible causes:

* wrong pinout;
* OLED installed backwards;
* poor soldering;
* firmware without OLED enabled;
* different I2C address.

Checks:

1. Check GND/VCC/SCL/SDA.
2. Check continuity.
3. Check firmware configuration.
4. Try another OLED module if you have one available.

---

### The encoder does not respond

Possible causes:

* poorly soldered legs;
* encoder not seated correctly;
* firmware without encoder enabled;
* incorrect firmware assignment.

Checks:

1. Check solder joints.
2. Check rotation and press action.
3. Check QMK/Vial configuration.
4. Check continuity on the pins.

---

### The touchpad does not respond

Possible causes:

* module installed in the wrong orientation;
* pogo pins not making contact;
* microswitches or magnets not aligned correctly;
* firmware without touchpad support;
* I2C bus or expander issue, if applicable.

Checks:

1. Check mechanical assembly.
2. Check pogo pin contact.
3. Check power.
4. Check firmware configuration.
5. Check logs or debug output, if available.

---

## Related pages

* [BOM](https://github.com/jguillen-lab/BFS9000/wiki/BOM)
* PCB-Notes
* Case-and-mechanical-parts
* OLED-displays
* Touchpad-option
* USB-protection-notes
* QMK-Vial-firmware
* Flashing-guide