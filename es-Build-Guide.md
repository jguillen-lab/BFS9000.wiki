# BFS9000 — Guía de montaje

> Esta página está en desarrollo.
> Antes de soldar o montar nada, revisa la lista de materiales y comprueba que tienes la revisión correcta de la PCB.

> 🇬🇧 **Prefer to read this in English?** → [Build-Guide](en-Build-Guide)

## Índice de la guía

Esta guía de montaje está dividida en varias páginas:

1. **Build-Guide** (esta página) — antes de empezar, herramientas, identificar la PCB, orden recomendado de montaje
2. [Soldadura](es-Build-Guide-Soldering) — pasos 1-7: inspección de la PCB hasta los controladores RP2040
3. [Primeras pruebas](es-Build-Guide-First-Tests) — pasos 8-10: primera prueba eléctrica, flasheo inicial, comprobación en Vial
4. [Pantallas y funciones opcionales](es-Build-Guide-Extras) — pasos 11-14: OLED, encoders, touchpad, protección USB
5. [Montaje mecánico y pruebas finales](es-Build-Guide-Assembly) — pasos 15-18: montaje mecánico, switches/keycaps, pruebas por fases, checklist final
6. [Problemas frecuentes](es-Build-Guide-Troubleshooting) — incidencias habituales y cómo resolverlas

---

## Antes de empezar

![Placa completamente soldada](https://github.com/jguillen-lab/BFS9000/wiki/images/fully-assembled-pcb.jpg)

El BFS9000 es un teclado personalizado basado en firmware QMK/Vial, hardware propio y LEDs RGB direccionables.

Esta guía cubre el montaje general del teclado. Algunas funciones son opcionales y pueden requerir componentes adicionales, como OLED, touchpad o protección USB.

Si no tienes mucha experiencia montando teclados o soldando PCBs, no montes todo el teclado de una vez. Es mucho más seguro avanzar por partes, probar cada bloque y continuar solo cuando esa parte funcione correctamente.

La recomendación general es:

1.  Montar primero una mitad del teclado.
    
2.  Probar que esa mitad arranca.
    
3.  Probar la matriz de teclas completa de esa mitad.
    
4.  Probar los LEDs RGB de esa mitad.
    
5.  Corregir cualquier problema antes de seguir.
    
6.  Repetir el proceso con la otra mitad.
    
7.  Hacer la prueba final con ambas mitades montadas.
    

El firmware identifica qué parte del teclado es cada PCB mediante la resistencia de identificación soldada. Por eso es posible montar primero la parte principal, probarla por completo, y después montar la parte secundaria siguiendo el mismo proceso.

Antes de empezar:

-   Lee esta guía completa al menos una vez.
    
-   Revisa la lista de materiales.
        
-   Decide qué PCB vas a montar como parte principal y cuál como parte secundaria.
    
-   Verifica la orientación de cada componente antes de soldar.
    
-   No conectes el teclado por USB hasta haber revisado visualmente las soldaduras.
    
-   Si estás montando una opción avanzada, como touchpad o protección USB, revisa primero su sección específica.
    

> Consejo: después de soldar cada grupo importante de componentes, haz una pausa y revisa continuidad, orientación y posibles puentes de estaño.
    

---

## Lista de materiales

La lista de materiales está en una página separada:

-   [BOM.es](https://github.com/jguillen-lab/BFS9000/wiki/es-BOM)
    

No se duplica aquí para evitar que la información se desactualice en dos sitios distintos.

Antes de empezar el montaje, revisa especialmente:

-   cantidad de diodos;
    
-   tipo de sockets hotswap;
    
-   modelo de LEDs RGB;
    
-   controladores RP2040 compatibles;
    
-   OLED, si vas a montarlo;
    
-   componentes opcionales del touchpad;
    
-   componentes opcionales de protección USB;
    
-   tornillería, separadores, carcasa y piezas mecánicas.
    

---

## Herramientas recomendadas

Herramientas básicas:

-   Soldador de punta fina. Recomiendo el [TS100 / TS101](https://s.click.aliexpress.com/e/_c3SMV7bb) si no tienes ya uno
    
-   Estaño. Uso AVALVA Sn60/Pb40 con flux en el núcleo.
    
-   Flux.
    
-   Pinzas. [Baratas y antiestáticas](https://s.click.aliexpress.com/e/_c3Mx0gjr), pero no de muy buena calidad.
    
-   Alicates de corte. Estos [cortan bien y son baratos](https://s.click.aliexpress.com/e/_c3xakqhF), pero despiden el corte de forma violenta.
    
-   Destornillador adecuado para la tornillería.
    
-   Multímetro.
    
-   Cinta Kapton o aislante, si hace falta proteger zonas cercanas.
    
-   Alcohol isopropílico para limpiar flux.
    

Recomendado, pero no obligatorio:

-   Lupas o microscopio.
    
-   Base de soldadura o soporte para PCB.
        
-   Extractor de switches.
    
-   Fuente USB con protección o hub USB barato para la primera prueba.
    

---

## Identificar la PCB

La misma PCB sirve para los dos lados del teclado. Antes de soldar nada, coloca las dos placas sobre la mesa en su posición natural, como quedarían montadas en el teclado final.

Una vez colocadas, es muy recomendable marcar cada una con un trozo pequeño de cinta aislante o cinta de carrocero:

-   `L` / `R`, si quieres marcar izquierda y derecha.
    
-   `TOP` / `BOTTOM`, para no confundir la cara superior e inferior.
    
-   `MAIN` / `SECONDARY`, si quieres diferenciar la parte principal de la secundaria.

![Placa etiquetada ](https://github.com/jguillen-lab/BFS9000/wiki/images/face-label.jpg)    

Esto evita errores al girar la PCB durante el montaje.

### Cara superior

En la configuración de referencia de esta guía, en la cara superior van colocados:

-   headers de los controladores y pantalla;
    
-   conectores TRRS;
    
-   encoders;
    
-   LEDs underglow.
    

Ten en cuenta que no todos estos componentes se sueldan desde la misma cara:

-   los headers, conectores TRRS y encoders se colocan en la cara superior, pero se sueldan desde la cara inferior;
    
-   los LEDs underglow se colocan y se sueldan en la cara superior.
    

### Cara inferior

En la configuración de referencia de esta guía, en la cara inferior van colocados y soldados la mayoría de componentes restantes.

La excepción son los componentes de agujero pasante que, según la configuración elegida, pueden colocarse por una cara y soldarse por la otra. En esta guía se asume la configuración usada por mí, donde los diodos por tecla y las resistencias se sueldan por la cara superior.

Antes de soldar, diferencia siempre entre:

-   componentes de agujero pasante, que atraviesan la PCB y normalmente se sueldan desde la cara opuesta;
    
-   componentes SMD o de superficie, que se colocan y se sueldan sobre la misma cara;
    
-   componentes mecánicos o conectores, que pueden colocarse por una cara pero soldarse por la otra.
    

Antes de continuar, identifica claramente:

-   qué PCB será la mitad izquierda;
    
-   qué PCB será la mitad derecha;
    
-   cara superior;
    
-   cara inferior;
    
-   orientación de los controladores;
    
-   posición de los conectores TRRS;
    
-   posición de los encoders;
    
-   posición de los LEDs underglow;
    
-   posición de los LEDs por tecla;    

> No avances hasta tener clara la orientación de ambas placas. Muchos errores de montaje vienen de soldar un componente en la cara correcta, pero en la PCB equivocada o con la placa girada.

---

## Orden recomendado de montaje

El orden recomendado no es montar todos los componentes de las dos mitades a la vez. Para reducir errores, especialmente si no eres experto, es mejor montar y probar el teclado por bloques.

La estrategia recomendada es:

1.  Montar el controlador principal.
    
2.  Probar alimentación y detección USB.
    
3.  Flashear firmware.
    
4.  Probar la matriz completa de esa parte.
    
5.  Probar los LEDs RGB de esa parte.
    
6.  Corregir cualquier fallo antes de continuar.
    
7.  Montar la parte secundaria.
    
8.  Probar la matriz completa de esa parte.
    
9.  Probar los LEDs RGB de esa parte.
    
10.  Conectar ambas partes.
    
11.  Hacer la comprobación final completa.
    

Dentro de cada mitad, el orden de montaje recomendado es ir de componentes más bajos a componentes más altos, dejando el montaje mecánico para el final.

Orden inicial por cada mitad:

1.  Inspección inicial de la PCB.
    
2.  Identificación de cara superior y cara inferior.
    
3.  Resistencia de identificación de parte, si aplica.
    
4.  Diodos.
    
5.  Resistencias y componentes pequeños.
    
6.  LEDs RGB.
    
7.  Sockets hotswap.
    
8.  Conectores.
    
9.  Controlador RP2040.
    
10.  Primera prueba eléctrica.
    
11.  Flasheo inicial, si procede.
    
12.  Prueba de matriz en Vial.
    
13.  Prueba de LEDs RGB.
    
14.  OLED, si aplica.
    
15.  Encoders, si aplica.
    
16.  Touchpad opcional, si aplica.
    
17.  Protección USB opcional, si aplica.
    
18.  Montaje mecánico.
    
19.  Switches y keycaps.
    
20.  Checklist final de esa mitad.
    

> Este orden puede cambiar ligeramente según la revisión de PCB o la configuración elegida, pero la idea principal se mantiene: soldar una parte, probarla, corregir errores y continuar.

---

**Siguiente:** [1. Soldadura →](es-Build-Guide-Soldering)

---

## Páginas relacionadas

-   [BOM.es](https://github.com/jguillen-lab/BFS9000/wiki/es-BOM)
    
-   PCB-Notes.es
    
-   Case-and-mechanical-parts.es
    
-   OLED-displays.es
    
-   Touchpad-option.es
    
-   USB-protection-notes.es
    
-   QMK-Vial-firmware.es
    
-   Flashing-guide.es
