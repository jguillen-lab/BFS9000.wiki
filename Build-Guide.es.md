
# BFS9000 — Guía de montaje

> Esta página está en desarrollo.  
> Antes de soldar o montar nada, revisa la lista de materiales y comprueba que tienes la revisión correcta de la PCB.


## Índice

- [Antes de empezar](#antes-de-empezar)
- [Lista de materiales](#lista-de-materiales)
- [Herramientas recomendadas](#herramientas-recomendadas)
- [Identificar la PCB](#identificar-la-pcb)
- [Orden recomendado de montaje](#orden-recomendado-de-montaje)
- [1. Inspección inicial de la PCB](#1-inspección-inicial-de-la-pcb)
- [2. Resistencia de identificación de parte](#2-resistencia-de-identificación-de-parte)
- [3. Diodos](#3-diodos)
- [4. Resistencias y componentes pequeños](#4-resistencias-y-componentes-pequeños)
- [5. LEDs RGB](#5-leds-rgb)
- [6. Sockets hotswap](#6-sockets-hotswap)
- [7. Conectores](#7-conectores)
- [8. Controladores RP2040](#8-controladores-rp2040)
- [9. Primera prueba eléctrica](#9-primera-prueba-eléctrica)
- [10. Flasheo inicial](#10-flasheo-inicial)
- [11. Comprobación de matriz en Vial](#11-comprobación-de-matriz-en-vial)
- [12. Comprobación de LEDs RGB](#12-comprobación-de-leds-rgb)
- [13. Pantallas OLED](#13-pantallas-oled)
- [14. Encoders](#14-encoders)
- [15. Touchpad opcional](#15-touchpad-opcional)
- [16. Protección USB opcional](#16-protección-usb-opcional)
- [17. Montaje mecánico](#17-montaje-mecánico)
- [18. Switches y keycaps](#18-switches-y-keycaps)
- [19. Pruebas por fases](#19-pruebas-por-fases)
- [20. Checklist final](#20-checklist-final)
- [Problemas frecuentes](#problemas-frecuentes)
    

----------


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
    

----------

## Lista de materiales

La lista de materiales está en una página separada:

-   [BOM.es](https://chatgpt.com/g/g-p-699c4640c8c4819195e790294cbd6166-qmk/c/BOM.es)
    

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
    

----------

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
    

----------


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

----------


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

----------

## 1. Inspección inicial de la PCB

Antes de soldar:

-   Revisa que la PCB no tenga golpes, pistas dañadas o pads levantados.
    
-   Comprueba que no haya restos metálicos.
    
-   Verifica la serigrafía de orientación.
    
-   Comprueba visualmente los pads de los LEDs RGB, ya que suelen ser una zona crítica.
    
----------

## 2. Diodos

Los diodos son componentes con orientación. Montarlos al revés puede hacer que una tecla, fila o columna no funcione correctamente. Los diodos vienen marcados con unas líneas verticales. Tienes que hacerlas coincidir con la línea de la serigrafía de la placa. Hay un diodo por cada tecla más uno por encoder. Si decides utilizar los 1N4148 DO-35 tendrás que soldar en la letra "B" y si usas los SMD en la letra "A". 

![Serigrafía de los diodos](https://github.com/jguillen-lab/BFS9000/wiki/images/diode-silk.jpg)

Adicionalmente hay que soldar el Diodo Schottky D31 (cerca del lugar en el que va la RP2040). Yo normalmente lo sueldo en la misma cara de los diodos de la matriz, pero puedes ponerlo en la superior. Es indiferente.

![Diodo Schottky D31](https://github.com/jguillen-lab/BFS9000/wiki/images/diode-D31.jpg)

Antes de soldar:

-   Localiza la marca de orientación en la PCB.
    
-   Localiza la banda del diodo.
    
-   Asegúrate de que todos siguen la misma orientación indicada por la serigrafía.
    

Proceso recomendado:

1.  Coloca los diodos en sus posiciones.
    
2.  Comprueba la orientación de todos antes de soldar.
    
3.  Suelda una pata de cada diodo.
    
4.  Revisa que estén bien asentados.
    
5.  Suelda la otra pata.
    
6.  Corta el sobrante de las patas, si corresponde.
    
::TODO:: Añadir vídeo o GIF del proceso.

Después de soldar, revisa:

-   que no haya puentes de estaño;
    
-   que ningún diodo esté invertido;
    
-   que las patas sobrantes no puedan tocar otros pads.
    

----------

## 3. Resistencias y componentes pequeños

Vas a tener que soldar tres resistencias por PCB:

* una resistencia para la línea SDA;
* una resistencia para la línea SCL;
* una resistencia para que el firmware pueda detectar automáticamente si esa PCB corresponde a la parte derecha o a la parte izquierda del teclado.

Las resistencias de pull-up de las líneas SDA y SCL son obligatorias. Su función es mantener ambas líneas en estado ALTO (1 lógico) de forma estable, ya que los dispositivos de un bus I2C no fuerzan la línea a nivel alto: solo pueden llevarla a BAJO (0 lógico / tierra).

La resistencia de detección de lado no es estrictamente obligatoria a nivel eléctrico, pero el firmware actual cuenta con ella para identificar automáticamente cada parte del teclado. Si quieres usar otro método de detección, tendrás que modificar el firmware.

Todas las resistencias usadas en esta parte son resistencias de 1/4 W y 2.2 kΩ. No tienen polaridad, así que pueden soldarse en cualquiera de las dos orientaciones.

En mi montaje suelo colocarlas como aparecen en la imagen de cabecera de la Wiki, pero la orientación física no afecta a su funcionamiento.

Además, tendrás que soldar un condensador en C1 y/o C2, según la cara de la placa. En C1 para la parte derecha y en C2 para la parte izquierda.

Resumen de posiciones:

R3: pull-up de una línea I2C.
R4: pull-up de la otra línea I2C.
RIGHT_HAND1: resistencia de identificación para la parte derecha.
LEFT_HAND1: resistencia de identificación para la parte izquierda.
C1 / C2: condensadores según el lado en el que se vaya a utilizar la PCB.

Antes de soldar la resistencia de identificación, asegúrate de que has decidido qué PCB será la parte derecha y cuál será la parte izquierda.

Antes de soldar:

-   Comprueba el valor de cada componente.
    
-   Comprueba si tiene orientación.
    
-   Revisa si pertenece a una función opcional.
    

Proceso recomendado:

1.  Presenta los componentes sobre la PCB.
    
2.  Verifica valores y posiciones.
    
3.  Suelda con poco estaño.
    
4.  Revisa con lupa o buena iluminación.
    
::TODO:: Añadir vídeo o GIF del proceso.

----------

## 4. LEDs RGB

Los LEDs RGB direccionables son una de las partes más delicadas del montaje. En el BFS9000 tendrás que soldar LEDs en cada lado del teclado, pero no todos van colocados en la misma cara de la PCB.

Hay dos tipos principales de LEDs:

* **LEDs por tecla**: van soldados en la misma cara que los sockets hotswap, es decir, en la parte inferior de la PCB.
* **LEDs underglow**: van soldados en la cara superior de la PCB, la misma cara donde se colocan el controlador, los conectores y las teclas.

Todas las posiciones de los LEDs están numeradas en la PCB. Esta numeración no es solo una referencia visual: también indica el orden de la cadena de datos de los LEDs.

La cadena de LEDs sigue este orden:

1. `MLED1` a `MLED29`
   LEDs de la parte `MAIN` del teclado. Corresponden a la zona principal, donde está la mayor parte de las teclas. Son LEDs por tecla.

2. `MULED1` a `MULED3`
   LEDs `MAIN UNDERGLOW`. Son los LEDs underglow de la parte principal.

3. `TLED1` a `TLED6`
   LEDs de la parte `TOP`, correspondientes a las teclas de función.  Son LEDs por tecla.

4. `SLED1` a `SLED22`
   LEDs de la parte `SIDE`. Son LEDs por tecla de la zona lateral.

5. `SULED1` a `SULED2`
   LEDs `SIDE UNDERGLOW`. Son los LEDs underglow de la parte lateral.

Por tanto, el orden recomendado de soldadura es:

1. `MLED`
2. `MULED`
3. `TLED`
4. `SLED`
5. `SULED`

Ese orden coincide con el recorrido de la cadena de datos. Esto es importante para diagnosticar fallos.

Por ejemplo, si sueldas desde `MLED1` hasta `MLED5` y solo se encienden hasta `MLED3`, el problema estará normalmente en `MLED3` o en `MLED4`:

* `MLED3` podría estar encendido, pero no estar enviando correctamente la señal al siguiente LED.
* `MLED4` podría no estar recibiendo señal, alimentación o masa correctamente.
* También puede haber una o varias patas mal soldadas en cualquiera de esos dos LEDs.

Cuando una cadena de LEDs se corta, el fallo suele estar en el último LED que funciona o en el primero que deja de funcionar. Por eso es buena idea probar por tramos y no soldar todos los LEDs antes de hacer la primera comprobación.

Si vas a partir el teclado y eliminar la parte `TOP`, ten en cuenta que los LEDs de la parte `SIDE` dejarán de recibir la continuidad de la cadena a través de esa zona. Para que los LEDs `SIDE` funcionen sin la parte `TOP`, tendrás que puentear `J5` y `J6`.

![Puente J5 J6](https://github.com/jguillen-lab/BFS9000/wiki/images/J5-J6-bridge.jpg)

Antes de alimentar la PCB, revisa especialmente:

* orientación de cada LED;
* puentes de estaño entre pads;
* patas sin soldar;
* continuidad de alimentación;
* continuidad de datos entre el último LED funcional y el primero que no enciende.


Antes de soldar:

-   Comprueba el modelo exacto de LED.
    
-   Comprueba la orientación de cada LED antes de soldarlo. El punto serigrafiado junto al pad debe coincidir con la pata del LED que tiene el corte diagonal. Además, estos LEDs se sueldan con la parte iluminada mirando hacia abajo; mientras los estás soldando, no verás la cara que emite la luz.

-   Identifica entrada y salida de datos.
    
-   Revisa el orden de la cadena LED.

![Posición de los LEDs](https://github.com/jguillen-lab/BFS9000/wiki/images/led-position.jpg)


Proceso recomendado:

1.  Coloca un LED.
    
2.  Verifica orientación.
    
3.  Suelda con cuidado.
    
4.  Repite por secciones.
    
5.  Si es posible, prueba la cadena antes de montar todos los LEDs.
    

Si un LED está mal orientado o dañado, puede cortar la cadena a partir de ese punto.

::TODO:: Añadir vídeo o GIF del proceso.

----------

## 5. Sockets hotswap

Los sockets hotswap permiten montar switches sin soldarlos directamente.

Antes de soldar:

-   Comprueba que cada socket encaja plano contra la PCB.
    
-   Verifica que está colocado en el lado correcto.
    
-   Asegúrate de que no queda inclinado.
    

Proceso recomendado:

1.  Coloca varios sockets.
    
2.  Sujeta la PCB de forma estable.
    
3.  Suelda un pad de cada socket.
    
4.  Comprueba que el socket sigue plano.
    
5.  Suelda el segundo pad.
    
6.  Repite hasta completar la PCB.
    

Un socket mal soldado puede provocar que una tecla falle de forma intermitente.

----------

## 6. Conectores

Esta sección cubre conectores externos y conectores entre partes del teclado.

Antes de soldar:

-   Comprueba la orientación.
    
-   Comprueba que el conector queda alineado con la carcasa o el borde de la PCB.
    
-   Verifica que no queda levantado.
    

Proceso recomendado:

1.  Presenta el conector sin soldar.
    
2.  Comprueba alineación mecánica.
    
3.  Suelda primero un pin o anclaje.
    
4.  Revisa que sigue recto.
    
5.  Suelda el resto.
    

----------

## 7. Controladores RP2040

Los controladores son una parte crítica del montaje.

Antes de soldar:

-   Comprueba el modelo exacto del controlador.
    
-   Comprueba la orientación.
    
-   Verifica qué lado debe mirar hacia arriba.
    
-   Decide si lo vas a soldar directamente o montar con sockets.
    

Proceso recomendado:

1.  Presenta el controlador en la PCB.
    
2.  Comprueba orientación y alineación.
    
3.  Si usas sockets, suelda primero los sockets.
    
4.  Si sueldas directo, revisa dos veces antes de hacerlo.
    
5.  Comprueba que el botón reset/boot queda accesible si es necesario.
    

No conectes todavía por USB si no has revisado antes posibles cortos entre alimentación y masa.

----------

## 8. Pantallas OLED

La pantalla OLED es opcional si tu configuración la usa.

Antes de soldar:

-   Comprueba el pinout.
    
-   Comprueba la orientación de GND, VCC/VDD, SCL/SCK y SDA.
    
-   Verifica si la pantalla necesita socket o separación respecto a la PCB.
    
-   Asegúrate de que no toca componentes que puedan provocar un corto.
    

Proceso recomendado:

1.  Comprueba el pinout del módulo OLED.
    
2.  Presenta la pantalla antes de soldar.
    
3.  Monta sockets si están previstos.
    
4.  Comprueba altura y alineación.
    
5.  Suelda solo cuando todo encaje correctamente.
    

----------

## 9. Encoders

Si tu configuración incluye encoders, móntalos después de los componentes bajos y antes del cierre mecánico definitivo.

Antes de soldar:

-   Comprueba orientación.
    
-   Comprueba que encaja con la placa/carcasa.
    
-   Revisa que el eje queda recto.
    

Proceso recomendado:

1.  Inserta el encoder.
    
2.  Comprueba que queda apoyado en la PCB.
    
3.  Suelda las patas mecánicas.
    
4.  Suelda las patas eléctricas.
    
5.  Comprueba giro y pulsación, si el encoder tiene botón.
    

----------

## 10. Touchpad opcional

El touchpad es una función opcional y puede requerir componentes específicos.

Esta guía solo cubre el punto dentro del orden general de montaje.  
Para una explicación completa, se recomienda crear una página separada:

-   Touchpad-option.es
    

Antes de montarlo:

-   Comprueba que tienes todos los componentes necesarios.
    
-   Verifica orientación del módulo.
    
-   Revisa pogo pins, conectores o microswitches si forman parte del montaje.
    
-   Comprueba compatibilidad con la revisión de PCB y firmware.
    

----------

## 11. Protección USB opcional

Si tu configuración incluye protección USB, móntala solo si tienes claro qué componentes corresponden a tu revisión.

Antes de soldar:

-   Comprueba encapsulado.
    
-   Comprueba orientación.
    
-   Verifica continuidad y posibles cortos antes de conectar por USB.
    

----------

## 12. Montaje mecánico

Antes de cerrar el teclado:

-   Comprueba que la PCB está limpia.
    
-   Verifica que no hay restos metálicos.
    
-   Comprueba que todos los sockets están bien soldados.
    
-   Asegúrate de que los controladores, OLED y encoders no chocan con la carcasa.
    
-   Prueba el encaje de placas, separadores y tornillos sin forzar.
    

Proceso recomendado:

1.  Coloca separadores.
    
2.  Presenta la PCB.
    
3.  Presenta placa superior o inferior, si aplica.
    
4.  Comprueba alineación.
    
5.  Atornilla sin apretar del todo.
    
6.  Ajusta posición.
    
7.  Aprieta progresivamente.
    

----------

## 13. Switches y keycaps

Antes de insertar switches:

-   Comprueba que los sockets hotswap están bien sujetos.
    
-   Alinea las patas del switch.
    
-   No fuerces un switch si no entra recto.
    
-   Revisa que las patas no se doblan.
    

Proceso recomendado:

1.  Coloca algunos switches en las esquinas.
    
2.  Comprueba que la placa queda alineada.
    
3.  Inserta el resto de switches.
    
4.  Revisa por detrás que todos han entrado correctamente.
    
5.  Coloca keycaps.
    

----------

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
    

----------

## 15. Flasheo inicial

El BFS9000 usa firmware QMK/Vial.

Esta sección debe completarse con el método recomendado para la revisión actual.

Pendiente de documentar:

-   nombre exacto del target QMK;
    
-   método para entrar en bootloader;
    
-   comando de compilación;
    
-   comando de flasheo;
    
-   archivo de firmware precompilado, si se proporciona;
    
-   diferencias entre mitades, si aplica.
    

----------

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
    

----------

## 17. Pruebas por fases

El BFS9000 debe probarse por fases. Esto permite encontrar errores cuando todavía son fáciles de corregir.

### Prueba de la parte principal

Conecta solo la parte principal.

Comprueba:

1. El sistema detecta el teclado por USB.
2. Vial detecta el teclado.
3. La matriz responde completa en el tester de Vial.
4. Todas las teclas de esa mitad funcionan.
5. Los encoders funcionan, si están montados.
6. Los OLED funcionan, si están montados.
7. Todos los LEDs RGB de esa mitad encienden.
8. La cadena RGB no se corta en ningún punto.

No continúes con la otra mitad hasta que esta prueba esté superada.

### Prueba de la parte secundaria

Cuando la parte principal funcione correctamente, repite el proceso con la parte secundaria.

Comprueba:

1. Que la resistencia de identificación corresponde a la parte que quieres montar.
2. Que la matriz de esa mitad responde correctamente.
3. Que todos los LEDs RGB de esa mitad funcionan.
4. Que no hay LEDs apagados, colores incorrectos ni cortes en la cadena.
5. Que los componentes opcionales de esa mitad funcionan, si están montados.

### Prueba con ambas partes conectadas

Cuando ambas mitades funcionen por separado, conecta el teclado completo.

Comprueba:

1. La parte principal sigue detectándose por USB.
2. La parte secundaria responde correctamente.
3. Todas las teclas de ambas mitades funcionan.
4. Los LEDs RGB de ambas mitades funcionan.
5. Los encoders, OLED y touchpad funcionan, si están montados.
6. No hay reinicios, desconexiones ni comportamiento extraño.

Si aparece un fallo al conectar ambas partes, vuelve atrás y prueba cada mitad por separado.

## 18. Checklist final

Antes de dar el montaje por terminado:

-   Todas las teclas responden.
    
-   No hay teclas que fallen de forma intermitente.
    
-   Los LEDs RGB funcionan.
    
-   La cadena RGB no se corta.
    
-   El brillo se puede controlar.
    
-   Vial detecta el teclado.
    
-   Los encoders funcionan, si están montados.
    
-   Los OLED funcionan, si están montados.
    
-   El touchpad funciona, si está montado.
    
-   No hay componentes calientes.
    
-   La carcasa cierra sin forzar.
    
-   Los switches están bien asentados.
    
-   Las keycaps no rozan.
    

----------

## Problemas frecuentes

### Una tecla no funciona

Posibles causas:

-   diodo invertido;
    
-   diodo mal soldado;
    
-   socket hotswap mal soldado;
    
-   pata del switch doblada;  

Comprobaciones:

1.  Revisa el switch.
    
2.  Revisa el socket.
    
3.  Revisa el diodo.
    
4.  Comprueba continuidad.    

----------

### Una fila o columna completa no funciona

Posibles causas:

-   pista dañada;
    
-   pin del controlador sin soldar;
    
-   diodos mal orientados en grupo;
    
-   error de firmware;
    
-   corto o puente de estaño.
    

Comprobaciones:

1.  Revisa visualmente la zona.
    
2.  Comprueba continuidad.
    
3.  Revisa soldaduras del controlador.
    
4.  Comprueba el esquema o asignación de pines.
    

----------

### Un LED no enciende

Posibles causas:

-   LED mal orientado;
    
-   LED dañado por calor;
    
-   mala soldadura;
    
-   problema en la entrada de datos;
    
-   problema en alimentación.
    

Comprobaciones:

1.  Revisa orientación.
    
2.  Revisa soldaduras.
    
3.  Comprueba si los LEDs posteriores funcionan.
    
4.  Si la cadena se corta en ese punto, revisa ese LED y el anterior.
    

----------

### Vial no detecta el teclado

Posibles causas:

-   firmware incorrecto;
    
-   teclado en bootloader;
    
-   cable USB defectuoso;
    
-   controlador mal flasheado;
    
-   problema de USB o soldadura.
    

Comprobaciones:

1.  Prueba otro cable USB.
    
2.  Comprueba si el sistema detecta el dispositivo.
    
3.  Entra en bootloader.
    
4.  Reflashea el firmware correcto.
    
5.  Revisa soldaduras del controlador.
    

----------

### El OLED no funciona

Posibles causas:

-   pinout incorrecto;
    
-   OLED montado al revés;
    
-   soldadura deficiente;
    
-   firmware sin OLED activado;
    
-   dirección I2C distinta.
    

Comprobaciones:

1.  Revisa GND/VCC/SCL/SDA.
    
2.  Comprueba continuidad.
    
3.  Revisa configuración de firmware.
    
4.  Prueba otro módulo OLED si tienes uno disponible.
    

----------

### El encoder no responde

Posibles causas:

-   patas mal soldadas;
    
-   encoder mal asentado;
    
-   firmware sin encoder activado;
    
-   asignación incorrecta en firmware.
    

Comprobaciones:

1.  Revisa soldaduras.
    
2.  Comprueba giro y pulsación.
    
3.  Revisa configuración de QMK/Vial.
    
4.  Comprueba continuidad de las patas.
    

----------

### El touchpad no responde

Posibles causas:

-   módulo mal orientado;
    
-   pogo pins sin contacto;
    
-   microswitches o imanes mal alineados;
    
-   firmware sin soporte touchpad;
    
-   problema en bus I2C o expansor, si aplica.
    

Comprobaciones:

1.  Revisa montaje mecánico.
    
2.  Comprueba contacto de pogo pins.
    
3.  Revisa alimentación.
    
4.  Revisa configuración del firmware.
    
5.  Comprueba logs o salida de depuración, si está disponible.
    

----------

## Páginas relacionadas

-   [BOM.es](https://chatgpt.com/g/g-p-699c4640c8c4819195e790294cbd6166-qmk/c/BOM.es)
    
-   PCB-Notes.es
    
-   Case-and-mechanical-parts.es
    
-   OLED-displays.es
    
-   Touchpad-option.es
    
-   USB-protection-notes.es
    
-   QMK-Vial-firmware.es
    
-   Flashing-guide.es