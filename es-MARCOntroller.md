# BFS9000 — MARCOntroller

> 🇬🇧 **Prefer to read this in English?** → [MARCOntroller](en-MARCOntroller)

**MARCOntroller** controla la iluminación del teclado desde el ordenador por USB, usando los comandos VialRGB que ya incluye el [firmware](es-Firmware). También puede exponer la iluminación a **Home Assistant** mediante MQTT.

Incluye:

- una **UI de escritorio** para cambiar color, brillo, efecto y velocidad, y controlar LEDs individuales;
- una **CLI** para pruebas rápidas y scripts;
- un **agente MQTT** que crea una luz en Home Assistant;
- un modo **servicio del sistema** para mantener el agente funcionando en segundo plano.

La guía completa (todos los comandos, los campos de configuración y cómo compilarlo) está en el [README de MARCOntroller](https://github.com/jguillen-lab/BFS9000/blob/main/software/MARCOntroller/README.es.md).

---

## 1. Descarga

Los binarios para Windows, Linux y macOS (x86_64 y ARM64) se publican en las [Releases](https://github.com/jguillen-lab/BFS9000/releases?q=marcontroller) del repositorio, con etiquetas `marcontroller-vX.Y.Z`. Descarga el de tu sistema. En Linux y macOS, dale permisos de ejecución con `chmod +x`.

---

## 2. Primeros pasos

Crea la configuración y abre la UI de escritorio:

```text
marcontroller config init
marcontroller ui
```

Desde la `v0.3.0`, MARCOntroller busca por defecto el BFS9000 (**VID `FEED`**, **PID `9000`**). Con versiones anteriores, añade `--pid 9000` a cada comando, por ejemplo `marcontroller --pid 9000 config init`.

La UI y el agente MQTT leen esa configuración. La CLI funciona directamente, por ejemplo:

```text
marcontroller solid-rgb --r 255 --g 0 --b 255
```

> Sustituye `marcontroller` por el nombre del archivo que descargaste, por ejemplo `marcontroller-windows-x86_64.exe`.

---

## 3. Home Assistant

Necesitas un broker MQTT que ya use Home Assistant (por ejemplo, el complemento Mosquitto).

1. Rellena la sección MQTT (host, puerto, usuario y contraseña) en la pestaña **Config** de la UI, o en `config.toml` (`marcontroller config path` indica dónde está).
2. Arranca el agente con `marcontroller agent`, o instálalo como servicio desde la UI para que arranque con el ordenador.
3. Home Assistant lo detecta automáticamente: una entidad **light** para el teclado y una entidad **number** para la velocidad del efecto.

El agente marca el teclado como no disponible cuando se desconecta, y mantiene Home Assistant sincronizado con los cambios hechos desde Vial o desde la UI.

---

[Volver a la portada](es-Home) | [Firmware](es-Firmware)
