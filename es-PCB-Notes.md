# BFS9000 — Notas de la PCB

> 🇬🇧 **Prefer to read this in English?** → [PCB notes](en-PCB-Notes)

Notas técnicas sobre la PCB principal del BFS9000. Las dos mitades usan la misma PCB. La revisión estable actual es la **0.4**.

- Fuentes de KiCad: [`hardware/BFS9000/`](https://github.com/jguillen-lab/BFS9000/tree/main/hardware/BFS9000)
- Archivos de fabricación: [`hardware/production/rev0.4/`](https://github.com/jguillen-lab/BFS9000/tree/main/hardware/production/rev0.4)

---

## Revisiones

| Revisión | Capas | Estado |
| --- | --- | --- |
| 0.2 | 4 | No usar. Tiene un fallo grave causado por una huella de LED incorrecta. Se conserva solo como referencia histórica. |
| 0.3 | 2 | Corrige los fallos de la revisión 0.2 y pasa de cuatro a dos capas. |
| **0.4** | 2 | **Revisión estable actual.** Mantiene las correcciones de la 0.3 y optimiza el diseño. |

---

## Una PCB para las dos mitades

Las dos mitades usan la misma PCB. Lo que hace que cada una sea la izquierda o la derecha es la resistencia de identificación (`LEFT_HAND1` o `RIGHT_HAND1`), que el firmware lee en GP18. Los condensadores `C1` / `C2` también dependen del lado.

Decide qué PCB será cada mitad antes de soldar. La [guía de montaje](es-Build-Guide#identificar-la-pcb) explica cómo marcarlas, y la [página de soldadura](es-Build-Guide-Soldering#3-resistencias-y-componentes-pequeños) enumera estos componentes.

---

## Pines del controlador

La PCB está pensada para la placa RP2040 USB-C 16MB del [BOM](es-BOM#placas-rp2040-usb-c-16mb). El firmware usa estos GPIO:

| Función | GPIO |
| --- | --- |
| Columnas de la matriz 0–10 | GP1, GP2, GP3, GP4, GP5, GP8, GP27, GP19, GP20, GP21, GP22 |
| Filas de la matriz 0–5 | GP9, GP10, GP11, GP12, GP13, GP26 |
| Encoder (A / B) | GP14 / GP15 |
| Enlace entre mitades (serie full-duplex, TX / RX) | GP16 / GP17 |
| Detección izquierda/derecha | GP18 |
| I²C (SDA / SCL): OLED y TPS65 | GP6 / GP7 |
| Datos de los LEDs RGB (62 LEDs por mitad) | GP0 |
| LED RGB de la placa (indicador de Bloq Mayús / Bloq Num) | GP23 |
| Botón **USR** de la placa (saltar al bootloader) | GP24 |

Los diodos van orientados `COL2ROW`. GP23 y GP24 son propios de la placa del BOM: lee el aviso sobre la [Raspberry Pi Pico oficial](es-BOM#placas-rp2040-usb-c-16mb) antes de usar otra placa.

La tabla de la matriz también está como hoja de cálculo: [`PIN-GPIO-COL-ROW.ods`](https://github.com/jguillen-lab/BFS9000/blob/main/hardware/BFS9000/PIN-GPIO-COL-ROW.ods).

---

## Sección TOP y LEDs SIDE

Si quitas la sección `TOP` de la PCB, los LEDs `SIDE` pierden la continuidad de la cadena que pasa por ella. Para que sigan funcionando, puentea `J5` y `J6` (consulta [LEDs RGB](es-Build-Guide-Soldering#4-leds-rgb)).

---

## Fabricación

[`BFS9000-rev0.4-pcb-gerbers-drill.zip`](https://github.com/jguillen-lab/BFS9000/tree/main/hardware/production/rev0.4/pcb) contiene los Gerber y los archivos de taladro, listos para enviar a un fabricante de PCB. Los ajustes de exportación de KiCad usados están como capturas en [`hardware/production/rev0.4/`](https://github.com/jguillen-lab/BFS9000/tree/main/hardware/production/rev0.4). Más detalles en el [README de hardware](https://github.com/jguillen-lab/BFS9000/blob/main/hardware/README.es.md).

---

[Volver a la portada](es-Home) | [Carcasa y piezas mecánicas](es-Case)
