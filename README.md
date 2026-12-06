# Introduction to ESP32 and IoT

A collection of beginner-level ESP32 exercises progressing from basic input/output to connected devices. The aim is to understand how embedded software interacts with sensors, actuators and network services before building a small integrated project.

## Contents

| Directory | Topics |
| --- | --- |
| [Day 1](Day%201/) | LEDs, buzzer, serial communication, button debounce, potentiometer, LDR, ADC and DAC |
| [Day 2](Day%202/) | PWM brightness, ultrasonic distance, DHT11, servo, Bluetooth and Wi-Fi modes |
| [Day 3](Day%203/) | Web servers, sensor publishing via ThingSpeak, Blynk control |
| [Project](Project/) | ESP32-controlled LED with light-dependent automatic brightness and manual Blynk slider |

## Getting started

Open a sketch in the Arduino IDE with the ESP32 board package installed. Select the correct board and serial port, check its pin assignments, and install the libraries imported by that sketch. The final project uses an ESP32, LDR, LED and Blynk; it targets ESP32 Arduino core 3.x. Supply your own Wi-Fi and service credentials privately; never reuse example credentials.

## Status

Educational exercises and an integrated lighting-control prototype. The repository is not a production IoT system; wiring, provider accounts and hardware behavior need verification on the intended board.

## Libraries, services, and checks

Use an ESP32 with the peripherals needed by the sketch. The DAC and Bluetooth Classic examples require a board variant that supports those features. The [Espressif Arduino core](https://docs.espressif.com/projects/arduino-esp32/en/latest/) provides WiFi, WiFiClient, WebServer, HTTPClient and BluetoothSerial. The DHT11 and servo sketches additionally import a DHT sensor library and ESP32Servo. The ThingSpeak receiver imports Arduino_JSON. The repository does not pin library versions.

The Day 3 sender and receiver use the [ThingSpeak API](https://www.mathworks.com/help/thingspeak/rest-api.html). The Day 3 Blynk sketches and [nightlamp](Project/Project.ino) use the [Blynk library](https://github.com/blynkkk/blynk-library). Use your own values for <WIFI_SSID>, <WIFI_PASSWORD>, <THINGSPEAK_KEY> and <BLYNK_AUTH_TOKEN> where required by the selected sketch. For the nightlamp, configure a Blynk slider on V0 (0–100) and an auto/manual control on V1 (1 = auto). For a manual check, use Arduino IDE Verify, Upload, and Serial Monitor at the baud rate in the sketch. There is no automated test suite. No sketches were compiled, uploaded, or run during this review.
