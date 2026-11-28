# BFS9000 — Firmware

> 🇬🇧 **Prefer to read this in English?** → [Firmware](en-Firmware)

El BFS9000 usa **QMK + Vial** en el controlador RP2040 de cada mitad. Esta página explica cómo instalarlo y qué añade el keymap del BFS9000. Para compilarlo desde el código, consulta el [README del firmware](https://github.com/jguillen-lab/BFS9000/blob/main/firmware/README.es.md).

---

## 1. Descarga

El firmware compilado se publica en las [Releases](https://github.com/jguillen-lab/BFS9000/releases?q=firmware) del repositorio, con etiquetas `firmware/bfs9000-vX.Y.Z`. Usa la más reciente.

Cada versión incluye estos archivos:

| Archivo | Para qué sirve |
| --- | --- |
| `jguillen_lab_bfs9000_vial_vX.Y.Z_en.uf2` | El firmware que hay que flashear, con los textos de ayuda en inglés (distribución US). |
| `jguillen_lab_bfs9000_vial_vX.Y.Z_es.uf2` | El firmware que hay que flashear, con los textos de ayuda en español (distribución española). |
| `jguillen_lab_bfs9000_vial_vX.Y.Z_en.elf`, `..._es.elf` | Artefactos de compilación para depurar. No hacen falta para flashear. |

Elige el `.uf2` de tu idioma. Las dos mitades usan el mismo archivo `.uf2` y deben llevar siempre la misma versión. Las versiones anteriores a la `v1.2.0` tienen un solo `.uf2`, en español.

---

## 2. Flasheo

1. Conecta solo la mitad que vas a flashear.
2. Ponla en modo bootloader (ver abajo).
3. La RP2040 aparece como una unidad USB llamada `RPI-RP2`.
4. Copia el archivo `.uf2` a esa unidad. El controlador se reinicia solo al terminar la copia.
5. Desconéctala y repite con la otra mitad.

**Modo bootloader**, del más universal al más cómodo:

- **BOOT + RST:** mantén pulsado **BOOT**, pulsa y suelta **RST** y después suelta **BOOT**. Funciona siempre, incluso con el controlador en blanco.
- **Botón USR:** una vez instalado el firmware del BFS9000, pulsa **USR** en el controlador.
- **Combinación de teclas:** con el keymap por defecto, mantén la tecla **Fn** (pulgar derecho, capa 1) y pulsa la tecla de la esquina superior izquierda (**Impr Pant**) o la de la esquina superior derecha (**menos del teclado numérico**). Reinicia la mitad conectada por USB.

> Los botones USR y RST solo existen en la placa RP2040 de la [BOM](es-BOM#placas-rp2040-usb-c-16mb). No uses una Raspberry Pi Pico oficial con este firmware.

---

## 3. Vial

[Vial](https://get.vial.today/) permite cambiar el keymap, las macros, los tap dances, los combos y la iluminación sin recompilar el firmware. Está disponible como aplicación de escritorio y como aplicación web (Chrome/Edge).

- **Desbloqueo:** algunas opciones de Vial piden desbloquear el teclado. Mantén pulsadas las teclas de las posiciones de **Impr Pant** y **X** del keymap por defecto hasta que Vial lo desbloquee.
- **Mi keymap:** puedes cargar el keymap que uso con **File → Load saved layout**, usando [jguillen.vil](https://github.com/jguillen-lab/BFS9000/blob/main/firmware/jguillen.vil).
- **Conservar tu configuración:** desde la `v1.1.0`, flashear una versión nueva conserva lo que guardaste con Vial. Solo se reinicia cuando cambia la estructura de la EEPROM, y las notas de la versión lo indican cuando ocurre. Aun así, guarda una copia con **File → Save current layout** antes de flashear.

### VIA (experimental)

También hay un firmware VIA experimental. Compila, pero todavía no se ha probado en el teclado y no se adjunta a las releases. Tiene el mismo keymap y las mismas funciones que el firmware Vial, pero los tap dance son fijos y no hay combos, key overrides ni QMK settings. Cambiar entre Vial y VIA reinicia la configuración. Para compilarlo y cargarlo en VIA, consulta el [README del firmware](https://github.com/jguillen-lab/BFS9000/blob/main/firmware/README.es.md#firmware-via).

---

## 4. Funciones del BFS9000

- **Typing Heatmap:** elige *Typing Heatmap* en el menú de iluminación de Vial. Las teclas frías y la iluminación inferior muestran el color elegido en **RGB Color**, las teclas se calientan hacia el rojo al escribir y **RGB Speed** define lo rápido que se enfrían.
- **Apagado por inactividad:** la iluminación se apaga tras 10 minutos sin usar teclas, encoder ni trackpad, en las dos mitades a la vez, y vuelve con cualquier pulsación.
- **Indicadores de bloqueo:** el LED del controlador de la mitad izquierda muestra **Bloq Mayús** y el de la mitad derecha **Bloq Num**.
- **Tecla de ayuda:** el keycode propio **Ayuda** (en Vial, entre los keycodes de usuario). Mantenla y pulsa cualquier tecla: en lugar de escribir, la OLED derecha muestra qué hace esa tecla. Si además mantienes **Shift** (o **AltGr** con los textos en español), muestra el carácter que escribe la tecla con él. El firmware `_en` muestra los textos en inglés y supone la distribución US; el `_es` los muestra en español y supone la distribución española (consulta el [README del firmware](https://github.com/jguillen-lab/BFS9000/blob/main/firmware/README.es.md)).
- **Pantallas OLED, encoder y trackpad (TPS65):** el firmware los admite si están montados. El mismo firmware funciona con trackpad o sin él.

---

[Volver a la portada](es-Home) | [Primeras pruebas](es-Build-Guide-First-Tests)
