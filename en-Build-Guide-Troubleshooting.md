# BFS9000 — Build Guide: Troubleshooting

[← Back to Build Guide index](en-Build-Guide)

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

[← Mechanical assembly and final tests](en-Build-Guide-Assembly) | [Back to index](en-Build-Guide)
