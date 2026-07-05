# BFS9000 — Guía de montaje: Primeras pruebas

[← Volver al índice de la Build Guide](es-Build-Guide)

---

## 14. Primera prueba eléctrica

Antes de conectar el teclado al PC principal:

-   Revisa visualmente todas las soldaduras.
    
-   Comprueba que no hay cortocircuito entre VBUS/VCC y GND.
    
-   Si tienes dudas, usa un hub USB barato o protegido.
    
-   No conectes todavía accesorios opcionales si no son necesarios para la primera prueba.
    

Primera comprobación:

1.  Conecta el teclado.
    
2.  Comprueba si el controlador arranca.
    
3.  Comprueba si el sistema detecta un dispositivo USB.
    
4.  Si hay olor, calor o comportamiento extraño, desconecta inmediatamente.
    

---

## 15. Flasheo inicial

El BFS9000 usa firmware QMK/Vial.

Solo se puede flashear la mitad de la RP2040 que esté conectada por USB en ese momento. Por eso el proceso se repite una vez por cada mitad: conecta una, ponla en modo bootloader, fláshala, desconéctala, conecta la otra mitad y repite.

**Cómo entrar en modo bootloader:**

-   **Método universal** (funciona siempre, incluso si el controlador está en blanco): mantén pulsado el botón **BOOT**, pulsa y suelta **RST**, y después suelta **BOOT**.
-   **Una vez ya tienes firmware flasheado**: basta con pulsar el botón **USR**.
-   **Si usas mi keymap**: también puedes entrar en bootloader con una combinación de teclas, sin tocar ningún botón físico.

**Proceso de flasheo:**

1.  Conecta por USB únicamente la mitad que vas a flashear.
2.  Ponla en modo bootloader (ver arriba).
3.  La RP2040 aparecerá como una unidad de almacenamiento USB (`RPI-RP2`).
4.  Copia el archivo de firmware (`.uf2`) correspondiente a esa mitad a la unidad. El controlador se reiniciará solo en cuanto termine de copiarse.
5.  Desconecta esa mitad, conecta la otra y repite el proceso.

**De dónde sacar el firmware:**

-   Firmware precompilado (`.uf2`), listo para copiar: [firmware/releases](https://github.com/jguillen-lab/BFS9000/tree/main/firmware/releases)
-   Código fuente, para compilarlo tú mismo: [keyboards/jguillen_lab/bfs9000](https://github.com/jguillen-lab/BFS9000/tree/main/firmware/vial-qmk/keyboards/jguillen_lab/bfs9000)
-   Mi keymap, para importar directamente desde Vial: [jguillen.vil](https://github.com/jguillen-lab/BFS9000/blob/main/firmware/jguillen.vil)
-   Todo lo relacionado con firmware: [firmware/](https://github.com/jguillen-lab/BFS9000/tree/main/firmware)

---

## 16. Comprobación en Vial

Después de flashear:

1.  Abre Vial.
    
2.  Comprueba que el teclado aparece correctamente.
    
3.  Abre el tester de matriz.
    
4.  Pulsa todas las teclas.
    
5.  Comprueba encoders, si aplica.
    
6.  Comprueba OLED, si aplica.
    
7.  Comprueba RGB.
    
8.  Comprueba touchpad, si aplica.
    

---

[← Soldadura](es-Build-Guide-Soldering) | [Volver al índice](es-Build-Guide) | [Pantallas y funciones opcionales →](es-Build-Guide-Extras)
