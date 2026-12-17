# ArduinoFarm

Firmware for an automatic plant-watering system, built in 2023 as a group project at UFSC. It is the device side of [automatic-garden-backend](https://github.com/LukasThome/automatic-garden-backend) and [automatic-garden-frontend](https://github.com/LukasThome/automatic-garden-frontend).

- **`arduinofarm_wemos.ino`:** Wemos D1 (ESP8266) reads a soil-moisture sensor and a temperature sensor, shows readings on an RGB LCD, switches a water pump through a relay when moisture drops below the configured threshold, and posts each reading to the back end over Wi-Fi (HTTP + JSON).
- **`released_arquino_nano.ino`:** a version for the Arduino Nano with the LCD messages, including ventilation control.

**Stack:** C++ (Arduino) · ESP8266WiFi · ArduinoJson

## Setup

0. Delete the DB file.
1. Initialize the local Wi-Fi connection.
2. Change the IP number in the code.
3. Start the back-end services.
4. Start the front-end app.
5. Connect the device to a USB port.
