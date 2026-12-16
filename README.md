# ESP32-Web-Server-LED-Control
# ESP32 Wireless 12-LED Web Server Controller

A standalone, browser-controlled 12-LED lighting system powered by the **ESP32 DevKit V1**. Operating in Wi-Fi Access Point (AP) mode, the ESP32 hosts a local web interface at `192.168.4.1`, allowing instant wireless control over 6 Red and 6 Blue LEDs with multiple lighting modes—no external Wi-Fi router or internet connection required.

Created for the **AMIR ECE** YouTube channel.

## Features
* **Standalone Wi-Fi Access Point:** Connects directly to your smartphone or PC without needing an external router.
* **Responsive Web Dashboard:** Clean, mobile-friendly control interface hosted directly on the ESP32 (`http://192.168.4.1`).
* **Multiple Lighting Modes:** Includes individual/group control and dynamic patterns such as **Chaser** and **Center-Out** effects.
* **Low-Latency Local Control:** Fast HTTP request handling for real-time LED switching.

## Hardware Components
* 1x **ESP32 DevKit V1** (30-pin)
* 1x **30-Pin ESP32 Expansion Board** (optional, for stable prototyping)
* 6x **Red LEDs** (5mm)
* 6x **Blue LEDs** (5mm)
* 12x **220Ω Resistors**
* Breadboard & Jumper Wires

## Quick Start
1. **Circuit Assembly:** Connect the 12 LEDs (6 Red, 6 Blue) to the configured ESP32 GPIO pins, placing a 220Ω current-limiting resistor in series with each LED.
2. **Upload Code:** Open the `.ino` file in the Arduino IDE, select **DOIT ESP32 DEVKIT V1** under Boards, and upload the sketch.
3. **Connect via Wi-Fi:** Open your phone or computer's Wi-Fi settings and connect to the ESP32 Access Point network.
4. **Launch Controller:** Open a web browser and go to `http://192.168.4.1` to control the LEDs and switch lighting modes.

## Author
**Amir Mondal** — [AMIR ECE](https://www.youtube.com/@AMIRECE)
