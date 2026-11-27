# BFS9000 — Case and mechanical parts

> 🇪🇸 **¿Prefieres leer esto en español?** → [Carcasa y piezas mecánicas](es-Case)

The case and plates are optional. The files are in [`hardware/enclosures/rev0.4/`](https://github.com/jguillen-lab/BFS9000/tree/main/hardware/enclosures/rev0.4): the `.3mf` files are for 3D printing, and the `.dxf` files for laser or CNC cutting.

---

## Case versions

| Version | Files | Description |
| --- | --- | --- |
| **A** | `A_*` | Sectionable case (modular version). |
| **B** | `B_*` | Case for the full keyboard, without a window. |
| **C** | `C_*` | Case for the full keyboard, with a window that shows the PCB artwork (logo, QR code, dedication…). |

Each version has a top part (`*_switch`) and two bottom variants: the standard one and the `*_tps65` one, prepared for the TPS65 trackpad. Choose only one bottom.

The `X_*` files are parts for the TPS65 enclosure, useful if you build the keyboard without it and decide to add it later.

---

## Laser or CNC-cut plates

| File | Part | Thickness |
| --- | --- | --- |
| `CNC_bottom.dxf` | Bottom plate | 3 mm |
| `CNC_switch.dxf` | Switch plate | 1.5–2.0 mm (1.5–1.7 mm recommended) |
| `CNC_screen.dxf` | Display and controller protector | 2 mm |

At 2 mm, switches tend to pop out of the switch plate easily, because their retention clip is designed for 1.5 mm.

The switch plate and the bottom plate are also available as KiCad manufacturing files in [`hardware/production/rev0.4/plates/`](https://github.com/jguillen-lab/BFS9000/tree/main/hardware/production/rev0.4/plates). They are normally made from PMMA.

---

## Printed helper parts

In [`hardware/other/`](https://github.com/jguillen-lab/BFS9000/tree/main/hardware/other):

| File | Use |
| --- | --- |
| `screen_spacer.3mf` | Spacer that keeps each display parallel to the controller. |
| `screen_protector_riser_top.3mf`, `screen_protector_riser_bottom.3mf` | Risers for the display protector. |
| `D31_spacer.3mf` | Spacer for the D31 area, only with 10 mm standoffs. |
| `diode_leg_bender.3mf` | Jig to bend the legs of through-hole diodes. |

---

## Screws and standoffs

The [BOM](en-BOM#bill-of-materials) lists the M2 screws, standoffs and nuts. The [Mechanical assembly](en-Build-Guide-Assembly#16-mechanical-assembly) page explains how each part goes together.

---

[Back to Home](en-Home) | [PCB notes](en-PCB-Notes)
