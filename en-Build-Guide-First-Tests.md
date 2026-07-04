# BFS9000 — Build Guide: First tests

[← Back to Build Guide index](en-Build-Guide)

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

[← Soldering](en-Build-Guide-Soldering) | [Back to index](en-Build-Guide) | [Displays and optional features →](en-Build-Guide-Extras)
