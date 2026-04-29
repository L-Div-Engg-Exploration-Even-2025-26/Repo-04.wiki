# Robotic Landmine Detection System (MD-1)

This repository contains the schematic and basic documentation for a robotic landmine detection system using an Arduino-based controller.

## 📷 Schematic Diagram

![Schematic](schematic/md1_schematic.jpg)

## 🧠 System Overview

The system includes:

- **Metal Detector Coil + Analog Circuit**
  - LM358 Op-Amp based signal detection
  - Calibration potentiometer

- **Main Controller**
  - Arduino Uno R3

- **Motor Driver**
  - L298N Dual H-Bridge

- **Sensors**
  - HC-SR04 Ultrasonic Sensor
  - GPS Module (NEO-6M)
  - GSM Module (SIM800L)

- **Alert System**
  - Piezo Buzzer

- **Power Supply**
  - 12V Battery with LM7805 regulator

## ⚙️ Features

- Detects buried metallic objects
- Obstacle avoidance via ultrasonic sensor
- GPS tracking and GSM communication
- Audible alert on detection

## 🚀 Getting Started

1. Clone the repo:
   ```bash
   git clone https://github.com/your-username/robotic-landmine-detector.git