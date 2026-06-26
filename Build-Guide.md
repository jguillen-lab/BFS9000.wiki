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
* Check your PCB revision.
* Decide which PCB will be built as the main half and which one as the secondary half.
* Check the orientation of every component before soldering.
* Do not connect the keyboard over USB until you have visually inspected the solder joints.
* If you are building an advanced option, such as the touchpad or USB protection, review its specific section first.

> Tip: after soldering each important group of components, stop and check continuity, orientation and possible solder bridges.

---

## Bill of materials

The bill of materials is kept on a separate page:

* [BOM](BOM)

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

* Fine-tip soldering iron.
* Solder.
* Flux.
* Tweezers.
* Flush cutters.
* Screwdriver suitable for the screws used in the build.
* Multimeter.
* Kapton tape or electrical tape, if you need to protect nearby areas.
* Isopropyl alcohol for cleaning flux.

Recommended, but not mandatory:

* Magnifying glass or microscope.
* Soldering base or PCB holder.
* Continuity tester.
* Switch puller.
* Protected USB power source or a cheap USB hub for the first power-on test.

---

## Identifying the PCB

The same PCB is used for both sides of the keyboard. Before soldering anything, place both PCBs on the desk in their natural position, as they would sit in the finished keyboard.

Once they are placed correctly, it is highly recommended to mark each PCB with a small piece of electrical tape or masking tape:

* `L` / `R`, if you want to mark left and right.
* `TOP` / `BOTTOM`, to avoid confusing the top and bottom side.
* `MAIN` / `SECONDARY`, if you want to distinguish the main half from the secondary half.

This helps prevent mistakes when flipping the PCB during assembly.

### Top side

In the reference configuration used by this guide, the following parts are placed on the top side:

* controller headers;
* TRRS connectors;
* encoders;
* underglow LEDs.

Note that not all of these components are soldered from the same side:

* the headers, TRRS connectors and encoders are placed on the top side, but soldered from the bottom side;
* the underglow LEDs are placed and soldered on the top side.

### Bottom side

In the reference configuration used by this guide, most of the remaining components are placed and soldered on the bottom side.

The exception is through-hole components, which may be inserted from one side and soldered from the other depending on the chosen configuration. This guide assumes the same configuration used by the author, where the per-key diodes and resistors are soldered from the top side.

Before soldering, always distinguish between:

* through-hole components, which pass through the PCB and are normally soldered from the opposite side;
* SMD or surface-mounted components, which are placed and soldered on the same side;
* mechanical components or connectors, which may be placed on one side but soldered from the other.

Before continuing, clearly identify:

* which PCB will be the left half;
* which PCB will be the right half;
* which PCB will be the main half;
* which PCB will be the secondary half;
* top side;
* bottom side;
* controller orientation;
* TRRS connector position;
* encoder position;
* underglow LED position;
* per-key LED position;
* hardware revision.

> Do not continue until the orientation of both PCBs is clear. Many build errors come from soldering a component on the correct side, but on the wrong PCB or with the PCB rotated.

---

## Recommended assembly order

The recommended approach is not to assemble all components on both halves at once. To reduce mistakes, especially if you are not an expert, it is better to build and test the keyboard in blocks.

Recommended strategy:

1. Build the main half.
2. Test power and USB detection.
3. Flash the firmware if needed.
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
2. Identification of top side, bottom side and half role.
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

The firmware identifies the keyboard half by reading the identification resistor soldered on the PCB.

Before soldering it:

* Decide whether this PCB will be the main half or the secondary half.
* Check the value required for that role.
* Check the correct position on the PCB.
* Make sure you are soldering it on the correct PCB and the correct side.

Process:

1. Place both PCBs in their natural keyboard position.
2. Mark which one will be the main half and which one will be the secondary half.
3. Locate the identification resistor footprint.
4. Solder the correct resistor for that half.
5. Visually inspect the solder joints.
6. Do not continue until the role of the PCB is clear.

> This step is important because the same PCB can be used for both halves. A wrong identification resistor can make the firmware detect the half incorrectly.

---

## 3. Diodes

Diodes are directional components. Installing them backwards may cause a key, row or column not to work correctly.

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

After soldering, check:

* that there are no solder bridges;
* that no diode is reversed;
* that the remaining legs cannot touch other pads.

---

## 4. Resistors and small components

Before soldering:

* Check the value of each component.
* Check whether it has orientation.
* Check whether it belongs to an optional feature.

Recommended process:

1. Place the components on the PCB.
2. Check values and positions.
3. Solder using a small amount of solder.
4. Inspect with magnification or good lighting.

---

## 5. RGB LEDs

The addressable RGB LEDs are one of the most delicate parts of the build.

Before soldering:

* Check the exact LED model.
* Check the orientation.
* Identify data input and data output.
* Review the order of the LED chain.

Recommended process:

1. Place one LED.
2. Check its orientation.
3. Solder carefully.
4. Repeat by sections.
5. If possible, test the chain before installing all LEDs.

A wrongly oriented or damaged LED may break the chain from that point onwards.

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

* [BOM](BOM)
* PCB-Notes
* Case-and-mechanical-parts
* OLED-displays
* Touchpad-option
* USB-protection-notes
* QMK-Vial-firmware
* Flashing-guide
