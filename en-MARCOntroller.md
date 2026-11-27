# BFS9000 — MARCOntroller

> 🇪🇸 **¿Prefieres leer esto en español?** → [MARCOntroller](es-MARCOntroller)

**MARCOntroller** controls the keyboard lighting from the computer over USB, using the VialRGB commands already included in the [firmware](en-Firmware). It can also expose the lighting to **Home Assistant** through MQTT.

It includes:

* a **desktop UI** to change colour, brightness, effect and speed, and to control individual LEDs;
* a **CLI** for quick tests and scripts;
* an **MQTT agent** that creates a light in Home Assistant;
* a **system service** mode to keep the agent running in the background.

The full guide (all commands, configuration fields and how to build it) is in the [MARCOntroller README](https://github.com/jguillen-lab/BFS9000/tree/main/software/MARCOntroller).

---

## 1. Download

Binaries for Windows, Linux and macOS (x86_64 and ARM64) are published in the repository [Releases](https://github.com/jguillen-lab/BFS9000/releases?q=marcontroller), with tags `marcontroller-vX.Y.Z`. Download the one for your system. On Linux and macOS, make it executable with `chmod +x`.

---

## 2. First steps

Create the configuration and open the desktop UI:

```text
marcontroller config init
marcontroller ui
```

From `v0.3.0` on, MARCOntroller looks for the BFS9000 by default (**VID `FEED`**, **PID `9000`**). With older versions, add `--pid 9000` to every command, for example `marcontroller --pid 9000 config init`.

The UI and the MQTT agent read that configuration. The CLI works directly, for example:

```text
marcontroller solid-rgb --r 255 --g 0 --b 255
```

> Replace `marcontroller` with the name of the file you downloaded, for example `marcontroller-windows-x86_64.exe`.

---

## 3. Home Assistant

You need an MQTT broker that Home Assistant already uses (for example the Mosquitto add-on).

1. Fill in the MQTT section (host, port, user and password) in the **Config** tab of the UI, or in `config.toml` (`marcontroller config path` shows where it is).
2. Start the agent with `marcontroller agent`, or install it as a service from the UI so it starts with the computer.
3. Home Assistant discovers it automatically: a **light** entity for the keyboard and a **number** entity for the effect speed.

The agent reports the keyboard as unavailable when it is disconnected, and keeps Home Assistant in sync with changes made from Vial or the UI.

---

[Back to Home](en-Home) | [Firmware](en-Firmware)
