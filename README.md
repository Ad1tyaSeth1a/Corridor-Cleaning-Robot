# Corridor-Cleaning-Robot

A custom-decorated 4WD Arduino-based autonomous floor and corridor cleaning robot featuring ultrasonic obstacle avoidance and a relay-controlled rotating mop with an integrated water supply.

## Hardware Components
- Arduino Uno
- L298N Dual H-Bridge Motor Driver
- Ultrasonic Sensor (HC-SR04)
- Servo Motor
- 5V Relay Module
- DC Motors (4WD chassis + rear rotating mop)
- Integrated Water Supply System for the mop
- Barrel Jack, Power Switch & Parallel LiPo Battery Holders
- Custom decorated outer body

## Pin Mapping
| Component | Arduino Pin | Notes |
| :--- | :---: | :--- |
| L298N IN1–IN4 | `8, 9, 10, 11` | Right: OUT1–OUT2, Left: OUT3–OUT4 |
| L298N ENA / ENB | `3 / 6` | PWM speed control |
| Ultrasonic Trig / Echo | `12 / 13` | Obstacle detection |
| Servo Motor | `4` | Mechanism actuation |
| 5V Relay IN | `7` | Controls rotating mop (avoid pin `5`) |

## Getting Started
1. Open the `.ino` sketch in the Arduino IDE.
2. Select your board and COM port.
3. Verify the wiring matches the pin mapping table above.
4. Upload the code to the Arduino.
