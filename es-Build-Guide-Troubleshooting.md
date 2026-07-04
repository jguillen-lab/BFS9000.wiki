# BFS9000 — Guía de montaje: Problemas frecuentes

[← Volver al índice de la Build Guide](es-Build-Guide)

---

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

---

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
    

---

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
    

---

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
    

---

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
    

---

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
    

---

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
    

---

[← Montaje mecánico y pruebas finales](es-Build-Guide-Assembly) | [Volver al índice](es-Build-Guide)
