# BFS9000 — Build Guide: Mechanical assembly and final tests

[← Back to Build Guide index](en-Build-Guide)

---

## 16. Mechanical assembly

Before closing the keyboard:

* Make sure the PCB is clean.
* Check that there are no metal particles or debris.
* Check that all hot-swap sockets are properly soldered.
* Make sure the controllers, OLED displays and encoders do not collide with the case.
* Test the fit of plates, standoffs and screws without forcing anything.

### Plates you will need

First, make sure you have all the plates you need. You can 3D print them, or have them cut with a laser, CNC, etc. You will find them in:

[`hardware/enclosures/rev0.4`](https://github.com/jguillen-lab/BFS9000/tree/main/hardware/enclosures/rev0.4)

There you will find three different case versions:

* **A_\*** — sectioned plates (modular version).
* **B_\*** — plates for the full keyboard version, without a window.
* **C_\*** — plates for the full keyboard version, with a window to show off the silkscreen artwork.

Each of these versions includes two bottom plate variants: a standard one and one prepared for the TPS65. In addition, you will find, separately:

* The laser-cut files for the **bottom plate**, meant to be cut in **3 mm**.
* The files for the **switch plate**, meant to be cut in **1.5 mm or 2.0 mm**. **1.5–1.7 mm is recommended**: at 2 mm, switches tend to pop out easily (for example while cleaning the keyboard), since the retention tab is designed for that thickness.
* The files for the **display and controller protector**, meant to be cut in **2 mm**.

Finally, inside **X_\*** you will find an extra part for anyone who does not want the TPS65 at first, but decides to add it later.

### Place the guide switches

Start by inserting a few switches in the corners and centre of the switch plate (the matching 3D-printing files are the ones with **"switch"** in the name). These switches act as a guide to correctly align the rest of the build.

Once they are in the correct positions, install the **M2 5 mm** screws together with the **10 mm** standoffs (**7 mm** also works).

![Switch plate with standoffs](https://github.com/jguillen-lab/BFS9000/wiki/images/switch_plate_with_spacers.jpg)

### Prepare the displays

Fit the **`screen_spacer.3mf`** spacer onto each display so it sits parallel to the controller. While you are at it, print everything else you will need for this stage:

* `screen_protector_riser_bottom.3mf` — x4
* `screen_protector_riser_top.3mf` — x4
* `screen_spacer.3mf` — x2
* `D31_spacer.3mf` — x2 *(only if you are going to use 10 mm standoffs instead of 7 mm for the PCB)*

![Display spacer](https://github.com/jguillen-lab/BFS9000/wiki/images/screen_separator_a.jpg)

> The photo shows tape left over from initial assembly. It is not necessary — I simply never got around to removing it.

Fit the spacer as shown in the picture. Apply a small amount of hot glue, insert the display into the connector, and press gently until it seats.

![Display seated in the spacer](https://github.com/jguillen-lab/BFS9000/wiki/images/screen_separator_b.jpg)

> ⚠️ Be careful with the temperature of the hot glue, and keep it away from the connector or the display pins.

The final result should look like this:

![Display mounted, final result](https://github.com/jguillen-lab/BFS9000/wiki/images/screen_separator_c.jpg)

### Install the display risers

The standoffs you will use for the risers are **10 mm**. Check the reference photo:

![Display riser](https://github.com/jguillen-lab/BFS9000/wiki/images/screen_riser.jpg)

The assembly should end up like this:

![Display risers installed](https://github.com/jguillen-lab/BFS9000/wiki/images/screen_separator_d.jpg)

### Fit the display protector

Finally for this stage, fit the acrylic display protector with **M2 5 mm** screws.

![Display protector](https://github.com/jguillen-lab/BFS9000/wiki/images/screen_protector_a.jpg)

The final result should look like this:

![Display protector installed](https://github.com/jguillen-lab/BFS9000/wiki/images/screen_protector_b.jpg)

And this is how it looks on the finished keyboard:

![Display protector on the finished keyboard](https://github.com/jguillen-lab/BFS9000/wiki/images/screen_protector_c.jpg)

*Display protector cut by Exclusivas Artesanas Manuel Suárez. Special thanks to Yeray.*

### D31 area

This step depends on which standoffs you chose for the PCB:

* If you chose the **10 mm** standoffs, fit the printed `D31_spacer.3mf` part together with a **4 mm** spacer.
* If you chose the **7 mm** standoffs, **do not** fit the printed part.

All of this happens over the hole next to the **D31** component.

![D31 area, printed part](https://github.com/jguillen-lab/BFS9000/wiki/images/d31_spacer_a.jpg)

Using a **10 mm** screw, fasten the assembly to the bottom plate, leaving it as shown in the photo:

![D31 area, screw on the bottom plate](https://github.com/jguillen-lab/BFS9000/wiki/images/d31_spacer_b.jpg)

### Close the bottom plate

Screw down the whole bottom plate **except** the screw next to D31 (that one is already in place from the previous step).

![Bottom plate screwed down](https://github.com/jguillen-lab/BFS9000/wiki/images/bottom_plate_a.jpg)

With all the screws tightened, fit the **3 mm stainless steel** spacer as shown in the photo:

![Final stainless steel spacer](https://github.com/jguillen-lab/BFS9000/wiki/images/bottom_plate_b.jpg)

---

## 17. Switches and keycaps

Before inserting the remaining switches:

* Check that the hot-swap sockets are firmly attached.
* Align the switch legs.
* Do not force a switch if it does not go in straight.
* Check that the legs are not bending.

You should already have the guide switches installed in the corners and centre (see the previous section, "Mechanical assembly"). From there:

1. Insert the remaining switches.
2. Check from the back that all switches went in correctly.
3. Install keycaps.

---

## 18. Step-by-step testing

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

## 19. Final checklist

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
