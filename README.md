# Smart Alert — ESP32 Hardware Bring-Up Test

This repository contains an early hardware-validation sketch used during development of the broader Smart Alert IoT system.

## What This Test Covers

The current ESP32 program validates:

- I2C LCD discovery and output
- red, green and white status LEDs
- active/passive buzzer behaviour
- timed visual and audible status patterns

The code is intentionally simple and is useful for confirming wiring and peripheral behaviour before adding networking and sensor-message handling.

## Relationship to the Main Smart Alert Project

This is the **hardware bring-up repository**. The more complete PlatformIO implementation, including Wi-Fi/MQTT reception and JSON sensor handling, is maintained separately in `smart_alert_git`.

## Status

**Component test / development artefact.** It should not be interpreted as the complete Smart Alert application.

## Author

**Yange Henry Terzugwe**  
Embedded Systems & IoT
