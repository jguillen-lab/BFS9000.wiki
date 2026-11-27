# BFS9000 — BOM / Bill of Materials

> 🇪🇸 **¿Prefieres leer esto en español?** → [BOM.es](es-BOM)

This page contains the initial bill of materials required to build the **BFS9000** keyboard.

The table includes both the technical component name and a more beginner-friendly name, so the parts are easier to identify even for users without previous keyboard-building or electronics experience.

> [!NOTE]
> The quantities listed here are the quantities required by the project. Many sellers provide these parts in multi-unit packs, so the minimum purchase quantity may be higher than the quantity actually used.
>
> The links are purchase references only. They may change, become unavailable, or vary in price over time. Before ordering, always check the format, dimensions, included quantity, package, orientation and compatibility.

---

## Bill of materials

| Technical part | Common name | Required quantity | Link | Optional | Note |
|---|---:|---:|---|---|---|
| Cherry MX / MX-compatible switch | Mechanical keyboard switch | 114 | [AliExpress](https://s.click.aliexpress.com/e/_EuGC74A) | No | [See note](#switches) |
| Keycaps | Key covers / keycaps | 114 | [AliExpress](https://s.click.aliexpress.com/e/_c2uyiCh9) | No | [See note](#keycaps) |
| SK6803 MINI-E | Individual RGB LEDs | 124 | [AliExpress](https://a.aliexpress.com/_EGzdwAQ) | No | Check orientation before soldering. |
| CL21B105KBFNNNE | 1 uF 0805 capacitor | 2 | [AliExpress](https://a.aliexpress.com/_Eu89EkA) | No | — |
| PMEG3050EP,115 | Schottky Diode | 2 | [AliExpress](https://s.click.aliexpress.com/e/_c4kxRLtD) | No | Check orientation before soldering. |
| SSD1306 0.96" | Small OLED displays | 2 | [AliExpress](https://a.aliexpress.com/_EvXwM1U) | No | [See note](#ssd1306-oled-displays) |
| EC11 20mm Half Shaft | Rotary encoders / knobs | 2 | [AliExpress](https://s.click.aliexpress.com/e/_EHQvwFC) | No | — |
| 1N4148 DO-35 / IN4148 | Keyboard diodes with legs | 116 | [AliExpress](https://s.click.aliexpress.com/e/_EyNjVEK) | No | [See note](#diodes) |
| 2.54mm PH8.5 4p | Tall pin headers | 2 | [AliExpress](https://s.click.aliexpress.com/e/_c4CKzGYj) | No | — |
| 2.54mm PH5 20p | Low pin headers | 4 | [AliExpress](https://s.click.aliexpress.com/e/_ExPZLYA) | No | — |
| RP2040 USB-C 16MB | Pico-style RP2040 clone board | 2 | [AliExpress](https://a.aliexpress.com/_Eu44WHU) | No | [See note](#rp2040-usb-c-16mb-boards) |
| DIP PJ320A | TRRS jack connector | 2 | [AliExpress](https://s.click.aliexpress.com/e/_EIj9h1Y) | No | Connector used to link both halves. |
| POGO 4P | 4-pin pogo connector | 1 | [AliExpress](https://s.click.aliexpress.com/e/_EJsFP7c) | Yes | Only required for the touchpad. |
| D2LS-11 | Small microswitch | 2 | [AliExpress](https://s.click.aliexpress.com/e/_EGLvxrk) | Yes | Only required for the touchpad. |
| MCP23017 | I2C I/O expander | 1 | [AliExpress](https://s.click.aliexpress.com/e/_EuA0Hny) | Yes | Only required for the touchpad. |
| TPS65 | Capacitive trackpad | 1 | [Keycapsss](https://keycapsss.com/Azoteq-ProxSense-I2C-Touch-Sensor-Module-Capacitive-Trackpad/KC10195-65) | Yes | Only required for the touchpad. |
| CC0805KRX7R9BB104 | 100 nF 0805 capacitor | 2 | [AliExpress](https://s.click.aliexpress.com/e/_EymtfyI) | Yes | Only required for USB protection. |
| SI2301CDS-T1-GE3 | SMD MOSFET / transistor | 2 | [AliExpress](https://s.click.aliexpress.com/e/_c2zS2ZHp) | Yes | Only required for USB protection. |
| 2U stabilizer | Stabilizers for long keys | 4 | [AliExpress](https://s.click.aliexpress.com/e/_EI3xtCe) | No | For 2U keys. |
| 4Pole TRRS 3.5 M-M, 0.2m | Short male-to-male TRRS cable | 1 | [AliExpress](https://s.click.aliexpress.com/e/_c2JvglWb) | No | Cable used to connect both halves. |
| Breakable 40-pin 2.54mm pin header | Snap-off pin header strip | 80 | [AliExpress](https://s.click.aliexpress.com/e/_c2zpB4Hz) | No | Cut to the required length. |
| DUROCK MX Hotswap PCB | MX hot-swap sockets | 114 | [AliExpress](https://s.click.aliexpress.com/e/_c4cyYCXZ) | No | Allow switches to be replaced without desoldering. |
| M2 10mm spacer | M2 standoff / spacer | 28 | [AliExpress](https://s.click.aliexpress.com/e/_c39UcRWL) | No | Used to assemble the keyboard layers. |
| M2 4mm threaded nut | M2 threaded insert / nut | 2 | [AliExpress](https://s.click.aliexpress.com/e/_c2zOkHYB) | No | — |
| M2 stainless steel 304 screw, 5mm | M2 screws | 28 | [AliExpress](https://s.click.aliexpress.com/e/_c4WWo0jp) | No | 5 mm screws. |
| M2 stainless steel 304 screw, 10mm | Long M2 screws | 6 | [AliExpress](https://s.click.aliexpress.com/e/_c3DSDHS3) | No | 10 mm screws, used to mount the display risers. |
| 1/4W 2.2k resistor | 2.2 kΩ resistors | 6 | [AliExpress](https://s.click.aliexpress.com/e/_c3jx2mqR) | No | 1/4 W through-hole resistors. |

---

## Optional components

The following parts are not required for a basic keyboard build, but may be needed for extra features.

### Touchpad

- POGO 4P
- D2LS-11
- MCP23017

### USB protection

- CC0805KRX7R9BB104
- SI2301CDS-T1-GE3

---

## Component notes

### Switches

Although the table lists Cherry MX switches, the keyboard is intended for MX-compatible switches. Switch choice is very personal and depends on whether you prefer a linear, tactile or clicky feel.

As a personal reference, I especially like **Kailh Box White** switches for a light, crisp and comfortable clicky typing feel. If you prefer something heavier and more pronounced, **Kailh Box Jade** switches are incredibly satisfying, although they may feel a bit intense for some users.

Before ordering, make sure the switches are compatible with MX hot-swap sockets.

### Keycaps

Keycaps are one of the least fixed parts of the build, because they depend heavily on personal taste and on the layout you want to use.

I usually recommend **OEM profile**, but that is purely personal preference. With this keyboard, you may need to buy a main keycap set with a layout you like and then buy a second cheap set to sacrifice.

In my case, I will probably use blank keycaps to avoid mismatched, incorrect or misleading legends.

You can also buy individual keycaps. This may be cheaper, but special keys require extra care. The tricky part is finding the vertical **2U side keys**, usually equivalent to the numpad `+` and `Enter` keys. If you use profiles such as Cherry or OEM, these can be quite hard to find individually with the correct profile.

Example individual keycaps:

https://s.click.aliexpress.com/e/_c2uyiCh9

### SSD1306 OLED displays

The intended displays are **0.96" SSD1306 OLED** modules.

The important part is not only that they use the SSD1306 controller, but that the pin order matches the PCB. For this keyboard, check especially for this order:

```text
GND  VDD  SCK  SDA
```

Before soldering, compare the silkscreen on the display module with the PCB. Some SSD1306 modules look almost identical but use a different pin order.

### Diodes

The list uses **1N4148 DO-35** diodes, which are through-hole diodes with legs.

A more compact alternative may be **1N4148 SOD-123** diodes.

Personally, I prefer through-hole diodes because of the look, although they take more work because the legs need to be bent and trimmed. A 3D-printable bending jig will be added to make this easier and more consistent.

### RP2040 USB-C 16MB boards

The RP2040 USB-C 16 MB boards used in this project are Pico-style clone boards (YD-RP2040 style), not original Raspberry Pi Pico boards.

Besides the USB-C connector and the 16 MB flash, they have extra parts that the official Pico does not have, and the BFS9000 firmware relies on them:

| Pin / part | On this board | On an official Pico |
| --- | --- | --- |
| GP23 | Onboard RGB LED (WS2812), used as the Caps Lock / Num Lock indicator | Controls the power supply mode |
| GP24 | **USR** button, used to jump to the bootloader | Detects whether USB power (VBUS) is present |
| **RST** button | Resets the controller | Not present |

> ⚠️ **Do not use an official Raspberry Pi Pico with this firmware.** On the half that is not connected over USB, GP24 would read as a pressed USR button and the controller could keep jumping to the bootloader. Use the board listed in the BOM, or another one with the same pinout (WS2812 LED on GP23, USR button on GP24, BOOT and RST buttons).

This matters because they are not 100% compatible with the original pinout. Some features may not behave in the same way, especially protection against dual USB connection between halves.

For normal use, this should not be a problem as long as the keyboard is connected correctly. Still, it is worth knowing before building the keyboard, and it is best to avoid connecting two USB cables at the same time.

---

## Before ordering

- Check that each pack contains enough units.
- Verify physical dimensions for connectors, spacers, screws and displays.
- For SMD components, confirm the package.
- For switches and keycaps, confirm MX compatibility.
- Consider buying a few spare units of small consumables such as diodes, LEDs, resistors, screws and pin headers.
- For OLED displays, pay special attention to the pin order: **GND, VDD, SCK, SDA**.
