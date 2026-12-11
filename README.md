# Autonomous Fire Car (ESP32)

An **ESP32**-powered autonomous firefighting robot car equipped with flame and gas sensors, dual motor drivers for 4-wheel drive, and a servo-mounted actuator.

## Hardware & Pin Mapping (`damkars.ino`)

| Component | ESP32 GPIO |
| :--- | :--- |
| Flame Sensor | `GPIO 39` |
| MQ-7 Gas Sensor | `GPIO 21` |
| Servo Actuator (`ESP32Servo`) | `GPIO 17` |
| Onboard LED | `GPIO 2` |
| Motor Driver 1 (Left Wheels) | `GPIO 23, 19, 18, 5` |
| Motor Driver 2 (Right Wheels) | `GPIO 22, 15, 4, ...` |

## Repository Structure

- `damkars.ino` — Main autonomous firefighting firmware
- `standalone/` — Individual hardware test sketches (relay and servo modules)

## Dependencies

- Arduino ESP32 Board Package
- `ESP32Servo` library

## Usage

1. Open `damkars.ino` in Arduino IDE or VS Code Arduino extension.
2. Install the `ESP32Servo` library.
3. Select your ESP32 board and flash the firmware.
