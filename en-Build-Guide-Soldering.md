# BFS9000 — Build Guide: Soldering

[← Back to Build Guide index](en-Build-Guide)

### On this page

- [1. Initial PCB inspection](#1-initial-pcb-inspection)
- [2. Half identification resistor](#2-half-identification-resistor)
- [3. Diodes](#3-diodes)
- [4. Resistors and small components](#4-resistors-and-small-components)
- [5. RGB LEDs](#5-rgb-leds)
- [6. Hot-swap sockets](#6-hot-swap-sockets)
- [7. Connectors](#7-connectors)
- [8. RP2040 controllers](#8-rp2040-controllers)

---

🎥 The soldering process clips below were recorded together with **Óscar López** — thank you!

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

Keep in mind that some diodes share their spot with a stabilizer. In that case you have two options: solder the diode on the opposite side of the PCB from usual (the component side), or solder it on the usual side but carefully trim the excess solder so the PCB stays completely flat. If you skip this, the stabilizer will not sit straight and you will end up with problems on those keys. In the end, even though it's not the usual way, I solder all my own diodes on the side where the diode itself is visible... although in the videos I do it the conventional way.

![Soldering a diode that shares its spot with a stabilizer](https://github.com/jguillen-lab/BFS9000/wiki/images/stabilizer-and-through-hole-component-soldering.jpg)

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

**Process clips** (tap a thumbnail to open the full-resolution version):

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/00-bend-the-diodes.webp" width="100%" alt="Bend the diodes">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/00-bend-the-diodes.webp)
*Bend the diodes*

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/01-insert-the-diodes.webp" width="100%" alt="Insert the diodes">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/01-insert-the-diodes.webp)
*Insert the diodes*

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/02-solder-the-diodes.webp" width="100%" alt="Solder the diodes">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/02-solder-the-diodes.webp)
*Solder the diodes*

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/03-solder-diode-d31.webp" width="100%" alt="Solder diode D31">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/03-solder-diode-d31.webp)
*Solder diode D31*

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

**Process clips** (tap a thumbnail to open the full-resolution version):

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/04-solder-the-resistors.webp" width="100%" alt="Solder the resistors">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/04-solder-the-resistors.webp)
*Solder the resistors*

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/05-solder-the-capacitor.webp" width="100%" alt="Solder the capacitor">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/05-solder-the-capacitor.webp)
*Solder the capacitor*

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

**Process clips** (tap a thumbnail to open the full-resolution version):

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/06-solder-the-leds.webp" width="100%" alt="Solder the LEDs">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/06-solder-the-leds.webp)
*Solder the LEDs*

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

**Process clips** (tap a thumbnail to open the full-resolution version):

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/07-solder-the-hotswap-sockets.webp" width="100%" alt="Solder the hot-swap sockets">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/07-solder-the-hotswap-sockets.webp)
*Solder the hot-swap sockets*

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

**Process clips** (tap a thumbnail to open the full-resolution version):

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/08-solder-the-2-54mm-pin-headers-20p.webp" width="100%" alt="Solder the 2.54 mm pin headers (20p)">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/08-solder-the-2-54mm-pin-headers-20p.webp)
*Solder the 2.54 mm pin headers (20p)*

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/09-solder-the-2-54mm-pin-headers-4p.webp" width="100%" alt="Solder the 2.54 mm pin headers (4p)">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/09-solder-the-2-54mm-pin-headers-4p.webp)
*Solder the 2.54 mm pin headers (4p)*

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/10-solder-the-trrs-connector.webp" width="100%" alt="Solder the TRRS connector">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/10-solder-the-trrs-connector.webp)
*Solder the TRRS connector*

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/11-solder-the-encoder.webp" width="100%" alt="Solder the encoder">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/11-solder-the-encoder.webp)
*Solder the encoder*

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/12-solder-the-jumper.webp" width="100%" alt="Solder the jumper">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/12-solder-the-jumper.webp)
*Solder the jumper*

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

**Process clips** (tap a thumbnail to open the full-resolution version):

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/13-remove-the-pins.webp" width="100%" alt="Remove the excess pins">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/13-remove-the-pins.webp)
*Remove the excess pins*

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/14-prepare-the-controller-for-soldering.webp" width="100%" alt="Prepare the controller for soldering">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/14-prepare-the-controller-for-soldering.webp)
*Prepare the controller for soldering*

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/15-solder-the-controller.webp" width="100%" alt="Solder the controller">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/15-solder-the-controller.webp)
*Solder the controller*

---

[Back to index](en-Build-Guide) | [First tests →](en-Build-Guide-First-Tests)
