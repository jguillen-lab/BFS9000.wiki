# BFS9000 — Guía de montaje: Montaje mecánico y pruebas finales

[← Volver al índice de la Build Guide](es-Build-Guide)

---

## 15. Montaje mecánico

Antes de cerrar el teclado:

-   Comprueba que la PCB está limpia.
    
-   Verifica que no hay restos metálicos.
    
-   Comprueba que todos los sockets están bien soldados.
    
-   Asegúrate de que los controladores, OLED y encoders no chocan con la carcasa.
    
-   Prueba el encaje de placas, separadores y tornillos sin forzar.
    

### Placas necesarias

Lo primero es tener todas las placas necesarias. Puedes imprimirlas en 3D o mandarlas a cortar por láser, CNC, etc. Las encontrarás en:

[`hardware/enclosures/rev0.4`](https://github.com/jguillen-lab/BFS9000/tree/main/hardware/enclosures/rev0.4)

Ahí encontrarás tres versiones distintas de carcasa:

-   **A_\*** — placas seccionables (versión modular).
-   **B_\*** — placas para la versión completa del teclado, sin ventana.
-   **C_\*** — placas para la versión completa del teclado, con ventana para ver la serigrafía.

Dentro de cada una de estas versiones hay dos variantes de placa inferior: una estándar y otra preparada para el TPS65. Además, encontrarás por separado:

-   Los ficheros para corte por láser de la **placa inferior**, pensada para cortarse en **3 mm**.
-   Los ficheros de la **placa de switches**, pensada para cortarse en **1.5 mm o 2.0 mm**. Se recomienda **1.5–1.7 mm**: con 2 mm los switches tienden a salirse con facilidad (por ejemplo al limpiar el teclado), ya que la pestaña de retención está diseñada para ese grosor.
-   Los ficheros de la **protección de pantalla y controlador**, pensada para cortarse en **2 mm**.

Por último, dentro de **X_\*** encontrarás una pieza adicional por si al principio no quieres montar el TPS65 pero te animas a añadirlo más adelante.

### Coloca los switches guía

Empieza introduciendo algunos switches en las esquinas y en el centro de la placa de switches (los ficheros de impresión 3D correspondientes son los que llevan **"switch"** en el nombre). Estos switches sirven de guía para alinear correctamente el resto del montaje.

Una vez colocados en las posiciones correctas, introduce los tornillos **M2 de 5 mm** junto con los espaciadores de **10 mm** (también valen los de **7 mm**).

![Placa de switches con espaciadores](https://github.com/jguillen-lab/BFS9000/wiki/images/switch_plate_with_spacers.jpg)

### Prepara las pantallas

Coloca el separador **`screen_spacer.3mf`** en cada pantalla para que queden paralelas al controlador. Aprovecha este paso para imprimir todo lo que vas a necesitar en esta fase:

-   `screen_protector_riser_bottom.3mf` — x4
-   `screen_protector_riser_top.3mf` — x4
-   `screen_spacer.3mf` — x2
-   `D31_spacer.3mf` — x2 *(solo si vas a usar espaciadores de 10 mm en lugar de 7 mm para la PCB)*

![Separador de pantalla](https://github.com/jguillen-lab/BFS9000/wiki/images/screen_separator_a.jpg)

> En la foto se ve cinta adhesiva colocada durante el montaje inicial. No es necesaria, simplemente no llegué a retirarla en su momento.

Coloca el separador como se muestra en la imagen. Aplica una pequeña cantidad de silicona caliente, introduce la pantalla en el conector y presiona ligeramente hasta que asiente.

![Pantalla encajada en el separador](https://github.com/jguillen-lab/BFS9000/wiki/images/screen_separator_b.jpg)

> ⚠️ Ten cuidado con la temperatura de la silicona caliente y evita que entre en contacto con el conector o los pines de la pantalla.

El resultado final debe quedar así:

![Pantalla montada, resultado final](https://github.com/jguillen-lab/BFS9000/wiki/images/screen_separator_c.jpg)

### Monta los elevadores de pantalla

Los espaciadores que usarás para los elevadores son de **10 mm**. Consulta la foto de referencia:

![Elevador de pantalla](https://github.com/jguillen-lab/BFS9000/wiki/images/screen_riser.jpg)

El conjunto debe quedar montado así:

![Elevadores de pantalla montados](https://github.com/jguillen-lab/BFS9000/wiki/images/screen_separator_d.jpg)

### Coloca el protector de pantalla

Por último en esta fase, coloca el protector de metacrilato de la pantalla con tornillos **M2 de 5 mm**.

![Protector de pantalla](https://github.com/jguillen-lab/BFS9000/wiki/images/screen_protector_a.jpg)

El resultado final debe quedar así:

![Protector de pantalla montado](https://github.com/jguillen-lab/BFS9000/wiki/images/screen_protector_b.jpg)

Y así queda en el teclado terminado:

![Protector de pantalla en el teclado terminado](https://github.com/jguillen-lab/BFS9000/wiki/images/screen_protector_c.jpg)

*Protector de pantalla cortado por Exclusivas Artesanas Manuel Suárez. Agradecimiento especial a Yeray.*

### Zona del D31

Este paso depende de qué espaciadores hayas elegido para la PCB:

-   Si elegiste los espaciadores de **10 mm**, coloca la pieza impresa `D31_spacer.3mf` junto con un espaciador de **4 mm**.
-   Si elegiste los espaciadores de **7 mm**, **no** coloques la pieza impresa.

Todo esto se realiza sobre el agujero cercano al componente **D31**.

![Zona del D31, pieza impresa](https://github.com/jguillen-lab/BFS9000/wiki/images/d31_spacer_a.jpg)

Con un tornillo de **10 mm** fija el conjunto a la placa inferior, dejándolo como se ve en la foto:

![Zona del D31, tornillo en la placa inferior](https://github.com/jguillen-lab/BFS9000/wiki/images/d31_spacer_b.jpg)

### Cierra la placa inferior

Atornilla toda la placa inferior **excepto** el tornillo cercano al D31 (ese ya quedó colocado en el paso anterior).

![Placa inferior atornillada](https://github.com/jguillen-lab/BFS9000/wiki/images/bottom_plate_a.jpg)

Con todos los tornillos ya apretados, coloca el separador de **3 mm en acero inoxidable** como se muestra en la foto:

![Separador final de acero inoxidable](https://github.com/jguillen-lab/BFS9000/wiki/images/bottom_plate_b.jpg)

---

## 16. Switches y keycaps

Antes de insertar el resto de switches:

-   Comprueba que los sockets hotswap están bien sujetos.
    
-   Alinea las patas del switch.
    
-   No fuerces un switch si no entra recto.
    
-   Revisa que las patas no se doblan.
    

Ya deberías tener colocados los switches guía de las esquinas y el centro (ver el apartado anterior, «Montaje mecánico»). A partir de ahí:

1.  Inserta el resto de switches.
    
2.  Revisa por detrás que todos han entrado correctamente.
    
3.  Coloca keycaps.
    

---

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

---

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
    

---

[← Pantallas y funciones opcionales](es-Build-Guide-Extras) | [Volver al índice](es-Build-Guide) | [Problemas frecuentes →](es-Build-Guide-Troubleshooting)
