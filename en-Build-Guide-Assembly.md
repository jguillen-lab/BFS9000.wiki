# BFS9000 — Build Guide: Mechanical assembly and final tests

[← Back to Build Guide index](en-Build-Guide)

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

[← Displays and optional features](en-Build-Guide-Extras) | [Back to index](en-Build-Guide) | [Troubleshooting →](en-Build-Guide-Troubleshooting)
