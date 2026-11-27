# BFS9000 — Guía de montaje: Primeras pruebas

[← Volver al índice de la Build Guide](es-Build-Guide)

---

## 8. Primera prueba eléctrica

Antes de conectar el teclado al PC principal:

- Revisa visualmente todas las soldaduras.
- Comprueba que no hay cortocircuito entre VBUS/VCC y GND.
- Si tienes dudas, usa un hub USB barato o protegido.
- No conectes todavía accesorios opcionales si no son necesarios para la primera prueba.

Primera comprobación:

1. Conecta el teclado.
2. Comprueba si el controlador arranca.
3. Comprueba si el sistema detecta un dispositivo USB.
4. Si hay olor, calor o comportamiento extraño, desconecta inmediatamente.

---

## 9. Flasheo inicial

El BFS9000 usa firmware QMK/Vial.

Solo se puede flashear la mitad de la RP2040 que esté conectada por USB en ese momento. Por eso el proceso se repite una vez por cada mitad: conecta una, ponla en modo bootloader, fláshala, desconéctala, conecta la otra mitad y repite.

**Cómo entrar en modo bootloader:**

- **Método universal** (funciona siempre, incluso si el controlador está en blanco): mantén pulsado el botón **BOOT**, pulsa y suelta **RST**, y después suelta **BOOT**.
- **Una vez ya tienes firmware flasheado**: basta con pulsar el botón **USR**.
- **Si usas mi keymap**: también puedes entrar en bootloader con una combinación de teclas, sin tocar ningún botón físico.

**Proceso de flasheo:**

1. Conecta por USB únicamente la mitad que vas a flashear.
2. Ponla en modo bootloader (ver arriba).
3. La RP2040 aparecerá como una unidad de almacenamiento USB (`RPI-RP2`).
4. Copia el archivo de firmware (`.uf2`) de tu idioma (`_en` o `_es`) a la unidad. Las dos mitades usan el mismo archivo y deben llevar la misma versión. El controlador se reiniciará solo en cuanto termine de copiarse.
5. Desconecta esa mitad, conecta la otra y repite el proceso.

**De dónde sacar el firmware:**

- Firmware precompilado (`.uf2`), listo para copiar: [Releases de GitHub](https://github.com/jguillen-lab/BFS9000/releases) (las etiquetadas `firmware/bfs9000-v*`)
- Código fuente, para compilarlo tú mismo: [keyboards/jguillen_lab/bfs9000](https://github.com/jguillen-lab/BFS9000/tree/main/firmware/vial-qmk/keyboards/jguillen_lab/bfs9000)
- Mi keymap, para importar directamente desde Vial: [jguillen.vil](https://github.com/jguillen-lab/BFS9000/blob/main/firmware/jguillen.vil)
- Todo lo relacionado con firmware: [firmware/](https://github.com/jguillen-lab/BFS9000/tree/main/firmware)

---

## 10. Prueba de matriz en Vial

Después de flashear, prueba la matriz antes de seguir.

Proceso recomendado:

1. Abre Vial.
2. Comprueba que el teclado se detecta correctamente.
3. Abre el tester de matriz.
4. Prueba cada posición de switch de la mitad actual.
5. Confirma que responden todas las posiciones esperadas.
6. Corrige cualquier problema de matriz antes de continuar.

Posibles fallos en este punto:

- diodo al revés;
- diodo mal soldado;
- socket hotswap mal soldado;
- pata de switch doblada;
- resistencia de identificación de mitad incorrecta;
- problema de soldadura del controlador.

No sigas con la siguiente fase del montaje hasta que funcione la matriz completa de esa mitad.

---

## 11. Prueba de LEDs RGB

Después de la prueba de matriz, comprueba los LEDs RGB de la mitad actual.

Proceso recomendado:

1. Activa un modo RGB sencillo.
2. Comprueba que se encienden todos los LEDs de esa mitad.
3. Comprueba que los colores se ven uniformes.
4. Comprueba que la cadena de LEDs no se corta en ningún punto.
5. Prueba algunos colores o efectos, si están disponibles.
6. Corrige cualquier problema de LEDs antes de continuar.

Si la cadena se corta en un LED concreto, revisa ese LED y el anterior.

Posibles fallos en este punto:

- LED mal orientado;
- LED dañado;
- soldadura fría;
- cortocircuito entre pads del LED;
- entrada o salida de datos mal soldada;
- problema de alimentación o de masa.

---

[← Soldadura](es-Build-Guide-Soldering) | [Volver al índice](es-Build-Guide) | [Pantallas y funciones opcionales →](es-Build-Guide-Extras)
