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
