# 🤖 Autonomous Obstacle & Cliff Avoidance Robot – MSP430

## 📌 Project Overview

This project implements an autonomous mobile robot using the MSP430 LaunchPad, L298N motor driver, and dual N20 DC gear motors.

The robot is powered by a 7.4V Li-ion battery pack. A buck converter steps down the voltage to 3.3V to safely power the MSP430 microcontroller and sensors.

The robot can:
- Detect obstacles in front
- Detect cliffs on the right side
- Make autonomous navigation decisions
- Perform directional correction without human control

This project demonstrates practical embedded systems integration including sensor interfacing, motor control, GPIO configuration, and hardware debugging.

---

## 🧩 Hardware Components

- MSP430 LaunchPad
- L298N Dual H-Bridge Motor Driver
- 2 × N20 DC Gear Motors
- IR Obstacle Sensor (Front)
- IR Cliff Sensor (Right)
- 7.4V Li-ion Battery Pack
- Buck Converter (7.4V → 3.3V)
- Robot Chassis with Castor Wheel

---

## 🔌 Hardware Connections

| Component | MSP430 Pin | Description |
|------------|------------|-------------|
| Obstacle Sensor OUT | P1.x | Active-Low Digital Input |
| Cliff Sensor OUT | P1.x | Active-Low Digital Input |
| L298N IN1 | P2.x | Motor A Direction |
| L298N IN2 | P2.x | Motor A Direction |
| L298N IN3 | P2.x | Motor B Direction |
| L298N IN4 | P2.x | Motor B Direction |
| Buck Converter Output | 3.3V | MSP430 & Sensor Supply |
| Battery (7.4V) | L298N VIN | Motor Power Supply |

All grounds are connected together (Common Ground Architecture).

Internal pull-down resistors are enabled for sensor inputs to prevent floating states.

---

## ⚙️ System Working Logic

The robot continuously monitors sensor inputs and executes the following logic:

### ➤ Normal Condition
- No obstacle
- No cliff  
→ Move Forward

### ➤ Obstacle Detected (Active-Low)
- Stop
- Reverse
- Turn Right
- Resume Forward

### ➤ Cliff Detected (Active-Low)
- Stop
- Reverse
- Turn Left
- Resume Forward

Motor direction is controlled via GPIO outputs connected to L298N IN1–IN4 pins.

Control logic is implemented in Embedded C using conditional decision-based programming and delay-based timing.

---

## 🧠 Control Strategy

- Polling-based sensor monitoring
- Conditional state-driven behavior
- Active-low digital signal handling
- GPIO-based motor direction control
- Delay-based motion timing

---

## 🔍 Debugging & Optimization

During development, the following issues were resolved:

- Ground instability
- Sensor polarity inversion
- Floating GPIO inputs
- Motor noise interference
- Unintended motor oscillation

Solutions applied:

- Common ground wiring
- Internal pull-down configuration
- Proper power regulation
- Stable buck converter supply
- Clean routing and wiring practice

---

## 💡 Skills Demonstrated

- Embedded C Programming
- MSP430 GPIO Configuration
- Motor Driver Integration (L298N)
- Active-Low Signal Processing
- Power Management using Buck Converter
- Real-Time Decision Logic
- Hardware-Software Debugging

---

## 🚀 Applications

- Autonomous Robotics
- Sensor-Based Embedded Systems
- Educational Robotics Platforms
- Edge Device Control Systems

---
