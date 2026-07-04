# BFS9000 — Guía de montaje: Montaje mecánico y pruebas finales

[← Volver al índice de la Build Guide](es-Build-Guide)

---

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
    

---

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
