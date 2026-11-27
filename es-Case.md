# BFS9000 — Carcasa y piezas mecánicas

> 🇬🇧 **Prefer to read this in English?** → [Case and mechanical parts](en-Case)

La carcasa y las placas son opcionales. Los archivos están en [`hardware/enclosures/rev0.4/`](https://github.com/jguillen-lab/BFS9000/tree/main/hardware/enclosures/rev0.4): los `.3mf` son para imprimir en 3D y los `.dxf` para cortar con láser o CNC.

---

## Versiones de la carcasa

| Versión | Archivos | Descripción |
| --- | --- | --- |
| **A** | `A_*` | Carcasa seccionable (versión modular). |
| **B** | `B_*` | Carcasa para el teclado completo, sin ventana. |
| **C** | `C_*` | Carcasa para el teclado completo, con una ventana que deja ver el dibujo de la PCB (logo, código QR, dedicatoria…). |

Cada versión tiene una parte superior (`*_switch`) y dos variantes de la parte inferior: la normal y la `*_tps65`, preparada para el trackpad TPS65. Elige solo una parte inferior.

Los archivos `X_*` son piezas para el alojamiento del TPS65, útiles si montas el teclado sin él y decides añadirlo más adelante.

---

## Placas para láser o CNC

| Archivo | Pieza | Grosor |
| --- | --- | --- |
| `CNC_bottom.dxf` | Placa inferior | 3 mm |
| `CNC_switch.dxf` | Placa de switches | 1,5–2,0 mm (se recomienda 1,5–1,7 mm) |
| `CNC_screen.dxf` | Protector de pantallas y controlador | 2 mm |

Con 2 mm, los switches tienden a salirse con facilidad de la placa, porque su pestaña de retención está pensada para 1,5 mm.

La placa de switches y la placa inferior también están como archivos de fabricación de KiCad en [`hardware/production/rev0.4/plates/`](https://github.com/jguillen-lab/BFS9000/tree/main/hardware/production/rev0.4/plates). Normalmente se fabrican en PMMA.

---

## Piezas impresas auxiliares

En [`hardware/other/`](https://github.com/jguillen-lab/BFS9000/tree/main/hardware/other):

| Archivo | Uso |
| --- | --- |
| `screen_spacer.3mf` | Separador que deja cada pantalla paralela al controlador. |
| `screen_protector_riser_top.3mf`, `screen_protector_riser_bottom.3mf` | Elevadores del protector de pantallas. |
| `D31_spacer.3mf` | Separador para la zona de D31, solo con separadores de 10 mm. |
| `diode_leg_bender.3mf` | Plantilla para doblar las patas de los diodos de inserción. |

---

## Tornillos y separadores

El [BOM](es-BOM#lista-de-materiales) incluye los tornillos, separadores y tuercas M2. La página de [Montaje mecánico](es-Build-Guide-Assembly#16-montaje-mecánico) explica cómo va cada pieza.

---

[Volver a la portada](es-Home) | [Notas de la PCB](es-PCB-Notes)
