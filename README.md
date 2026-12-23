# Bluetooth Robotic Arm Car

Mobile platform with a five-servo arm, controlled over Bluetooth.

**Category:** Robotics · **Board:** Arduino Uno

## Overview

A small car carrying a five-servo robotic arm. A phone sends numeric command bytes to drive the car and move each joint.

## Features

- Five independently controlled servo joints
- Forward, reverse, turns and fixed-angle pivots
- Drive speed adjustable from the app

## Components

| Qty | Component |
|----:|-----------|
| 1 | Arduino Uno |
| 1 | HC-05 Bluetooth module |
| 5 | Servo motors (arm and gripper) |
| 1 | L298N motor driver |
| 2 | DC gear motors |
| 1 | Separate 5–6 V, 3 A supply for servos |
| 1 | Motor battery |

## Circuit

![Robotic arm car wiring](docs/circuit.svg)

| Module | Module pin | Arduino Uno pin |
|---|---|---|
| Arm servos | Servo 1 | D8 |
| Arm servos | Servo 2 | D9 |
| Arm servos | Servo 3 | D10 |
| Arm servos | Servo 4 | D11 |
| Arm servos | Servo 5 (gripper) | D12 |
| L298N driver | ENA and ENB | D5 |
| L298N driver | IN1 | A3 |
| L298N driver | IN2 | A2 |
| L298N driver | IN3 | A1 |
| L298N driver | IN4 | A0 |
| HC-05 Bluetooth | VCC | 5V |
| HC-05 Bluetooth | GND | GND |
| HC-05 Bluetooth | TXD | D0 (RX) |
| HC-05 Bluetooth | RXD (via 1k/2k divider) | D1 (TX) |

> **Power:** Servo supply, motor battery and Arduino must share GND.

## Software setup

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. Select **Tools → Board → Arduino Uno** (a Nano works with the same pin numbers).

### Libraries

- Servo (built in)

## Build and upload

1. Clone or download this repository.
2. Open `robotic_arm_car/robotic_arm_car.ino` in the Arduino IDE.
3. Install the libraries listed above with **Library Manager**.
4. **Disconnect the HC-05 TXD wire** while uploading.
5. Select the board and port, then click **Upload**.

## Usage

Configure the buttons of a Bluetooth app (for example a custom MIT App Inventor app) to send these **byte values** at 9600 baud:

| Value | Action |
|---|---|
| 1 / 2 | Forward / reverse |
| 3 / 4 | Turn left / right |
| 5 | Stop |
| 6 / 7 | Short left / right pivot |
| 8 / 9 | Joint 1 + / − |
| 10 / 11 | Joint 2 − / + |
| 12 / 13 | Joint 3 − / + |
| 14 / 15 | Joint 4 + / − |
| 16 / 17 | Gripper close / open (90–150°) |
| > 20 | Set drive speed to that value |

## How it works

A command stays active until the next byte arrives, so holding a joint command moves it one degree every 30 ms.

## Repository layout

```
bluetooth-robotic-arm-car/
├── docs/
│   └── circuit.svg
├── robotic_arm_car/
│   └── robotic_arm_car.ino
├── .gitignore
└── README.md
```

## Troubleshooting

| Problem | Check |
|---|---|
| Servos jitter or the board resets | Use a dedicated servo supply with a common ground. |

## Author

[Mukut313](https://github.com/Mukut313)
