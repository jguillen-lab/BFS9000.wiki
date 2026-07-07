# BFS9000 — Guía de montaje: Soldadura

[← Volver al índice de la Build Guide](es-Build-Guide)

### En esta página

- [1. Inspección inicial de la PCB](#user-content-1-inspección-inicial-de-la-pcb)
- [2. Diodos](#user-content-2-diodos)
- [3. Resistencias y componentes pequeños](#user-content-3-resistencias-y-componentes-pequeños)
- [4. LEDs RGB](#user-content-4-leds-rgb)
- [5. Sockets hotswap](#user-content-5-sockets-hotswap)
- [6. Conectores](#user-content-6-conectores)
- [7. Controladores RP2040](#user-content-7-controladores-rp2040)

---

🎥 Los vídeos del proceso de soldadura que aparecen a continuación se grabaron junto con **Óscar López** — ¡gracias!

---

## 1. Inspección inicial de la PCB

Antes de soldar:

-   Revisa que la PCB no tenga golpes, pistas dañadas o pads levantados.
    
-   Comprueba que no haya restos metálicos.
    
-   Verifica la serigrafía de orientación.
    
-   Comprueba visualmente los pads de los LEDs RGB, ya que suelen ser una zona crítica.
    
---

## 2. Diodos

Los diodos son componentes con orientación. Montarlos al revés puede hacer que una tecla, fila o columna no funcione correctamente. Los diodos vienen marcados con unas líneas verticales. Tienes que hacerlas coincidir con la línea de la serigrafía de la placa. Hay un diodo por cada tecla más uno por encoder. Si decides utilizar los 1N4148 DO-35 tendrás que soldar en la letra "B" y si usas los SMD en la letra "A". 

![Serigrafía de los diodos](https://github.com/jguillen-lab/BFS9000/wiki/images/diode-silk.jpg)

Adicionalmente hay que soldar el Diodo Schottky D31 (cerca del lugar en el que va la RP2040). Yo normalmente lo sueldo en la misma cara de los diodos de la matriz, pero puedes ponerlo en la superior. Es indiferente.

![Diodo Schottky D31](https://github.com/jguillen-lab/BFS9000/wiki/images/diode-D31.jpg)

Ten en cuenta que algunos diodos quedan situados en el mismo espacio que un estabilizador. En esos casos tienes dos opciones: soldar el diodo por la cara contraria a la habitual (la cara del componente de la PCB), o soldarlo como siempre pero cortando bien el sobrante de estaño para que la PCB quede completamente plana. Si no lo tienes en cuenta, el estabilizador no quedará recto y te dará problemas con esas teclas. Yo, al final, aunque no es lo habitual, estoy soldando todos los diodos por la cara en la que se ve el diodo... aunque en los vídeos lo hago como se hace convencionalmente.

![Soldadura de un diodo que comparte espacio con un estabilizador](https://github.com/jguillen-lab/BFS9000/wiki/images/stabilizer-and-through-hole-component-soldering.jpg)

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
    
**Vídeos del proceso** (toca una miniatura para abrir la versión en alta resolución):

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/00-bend-the-diodes.webp" width="100%" alt="Doblar los diodos">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/00-bend-the-diodes.webp)
*Doblar los diodos*

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/01-insert-the-diodes.webp" width="100%" alt="Insertar los diodos">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/01-insert-the-diodes.webp)
*Insertar los diodos*

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/02-solder-the-diodes.webp" width="100%" alt="Soldar los diodos">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/02-solder-the-diodes.webp)
*Soldar los diodos*

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/03-solder-diode-d31.webp" width="100%" alt="Soldar el diodo D31">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/03-solder-diode-d31.webp)
*Soldar el diodo D31*

Después de soldar, revisa:

-   que no haya puentes de estaño;
    
-   que ningún diodo esté invertido;
    
-   que las patas sobrantes no puedan tocar otros pads.
    

---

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
    
**Vídeos del proceso** (toca una miniatura para abrir la versión en alta resolución):

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/04-solder-the-resistors.webp" width="100%" alt="Soldar las resistencias">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/04-solder-the-resistors.webp)
*Soldar las resistencias*

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/05-solder-the-capacitor.webp" width="100%" alt="Soldar el condensador">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/05-solder-the-capacitor.webp)
*Soldar el condensador*

---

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

**Vídeos del proceso** (toca una miniatura para abrir la versión en alta resolución):

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/06-solder-the-leds.webp" width="100%" alt="Soldar los LEDs">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/06-solder-the-leds.webp)
*Soldar los LEDs*

---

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

**Vídeos del proceso** (toca una miniatura para abrir la versión en alta resolución):

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/07-solder-the-hotswap-sockets.webp" width="100%" alt="Soldar los sockets hotswap">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/07-solder-the-hotswap-sockets.webp)
*Soldar los sockets hotswap*

---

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
    

**Vídeos del proceso** (toca una miniatura para abrir la versión en alta resolución):

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/08-solder-the-2-54mm-pin-headers-20p.webp" width="100%" alt="Soldar las tiras de pines de 2.54 mm (20p)">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/08-solder-the-2-54mm-pin-headers-20p.webp)
*Soldar las tiras de pines de 2.54 mm (20p)*

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/09-solder-the-2-54mm-pin-headers-4p.webp" width="100%" alt="Soldar las tiras de pines de 2.54 mm (4p)">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/09-solder-the-2-54mm-pin-headers-4p.webp)
*Soldar las tiras de pines de 2.54 mm (4p)*

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/10-solder-the-trrs-connector.webp" width="100%" alt="Soldar el conector TRRS">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/10-solder-the-trrs-connector.webp)
*Soldar el conector TRRS*

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/11-solder-the-encoder.webp" width="100%" alt="Soldar el encoder">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/11-solder-the-encoder.webp)
*Soldar el encoder*

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/12-solder-the-jumper.webp" width="100%" alt="Soldar el jumper">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/12-solder-the-jumper.webp)
*Soldar el jumper*

---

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

**Vídeos del proceso** (toca una miniatura para abrir la versión en alta resolución):

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/13-remove-the-pins.webp" width="100%" alt="Quitar las patas sobrantes">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/13-remove-the-pins.webp)
*Quitar las patas sobrantes*

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/14-prepare-the-controller-for-soldering.webp" width="100%" alt="Preparar el controlador para soldarlo">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/14-prepare-the-controller-for-soldering.webp)
*Preparar el controlador para soldarlo*

[<img src="https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/360/15-solder-the-controller.webp" width="100%" alt="Soldar el controlador">](https://media.githubusercontent.com/media/jguillen-lab/BFS9000/main/media/720/15-solder-the-controller.webp)
*Soldar el controlador*

---

[Volver al índice](es-Build-Guide) | [Primeras pruebas →](es-Build-Guide-First-Tests)
