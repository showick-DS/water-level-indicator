# WATER LEVEL INDICATOR

### Arduino-Based Water Level Monitoring & Alert System

> A compact embedded system that monitors water level using ultrasonic distance sensing and provides real-time visual and audible alerts when the water reaches critical levels.

---

## Overview

The **Water Level Indicator** is an embedded IoT project built around an **Arduino Nano** and an **HC-SR04 ultrasonic sensor**.

The system continuously measures the distance between the sensor and the water surface, converts that measurement into a water-level reading, and displays the current status on an **OLED display**.

When the water reaches a predefined critical level, the system activates a **buzzer alert** to notify the user.

The project combines ultrasonic sensing, microcontroller programming, OLED visualization, and threshold-based alert logic into a simple real-world monitoring system.

---

## Features

* 📏 Ultrasonic water-level measurement
* ⚡ Arduino Nano based control system
* 📺 Real-time OLED display
* 🔔 Audible high-level warning
* 📊 Continuous level monitoring
* 🚨 Configurable threshold-based alerts
* 🧩 Modular hardware components
* 🖥️ 3D model of the system included

---

## System Architecture

```text
                WATER SURFACE
                     │
                     │ Ultrasonic Pulse
                     ▼
               ┌─────────────┐
               │   HC-SR04   │
               │   Sensor    │
               └──────┬──────┘
                      │
                 Distance Data
                      │
                      ▼
               ┌─────────────┐
               │ Arduino Nano│
               │             │
               │ Level Logic │
               └──────┬──────┘
                      │
             ┌────────┴────────┐
             │                 │
             ▼                 ▼
       ┌───────────┐      ┌──────────┐
       │ OLED      │      │  Buzzer  │
       │ Display   │      │  Alert   │
       └───────────┘      └──────────┘
```

---

## Hardware

| Component                    | Purpose                                |
| ---------------------------- | -------------------------------------- |
| **Arduino Nano**             | Main microcontroller                   |
| **HC-SR04**                  | Measures distance to the water surface |
| **OLED Display**             | Displays water-level information       |
| **Buzzer**                   | Provides an audible warning            |
| Jumper Wires                 | Component connections                  |
| Breadboard / Prototype Setup | Circuit assembly                       |

---

## How It Works

The system operates in four main stages:

### 1. Distance Measurement

The **HC-SR04 ultrasonic sensor** sends an ultrasonic pulse toward the water surface.

The returning echo is used to calculate the distance between the sensor and the water.

### 2. Water-Level Calculation

The measured distance is converted into a corresponding water-level value based on the dimensions and configuration of the container.

Conceptually:

```text
Water Level = Container Height − Measured Distance
```

### 3. OLED Visualization

The calculated water level and system status are displayed on the OLED in real time.

### 4. Critical-Level Alert

When the measured water level crosses the configured threshold, the Arduino activates the buzzer.

```text
Normal Level
     ↓
Continuous Monitoring
     ↓
Threshold Reached
     ↓
Buzzer Activated
     ↓
User Alert
```

---

## Repository Structure

```text
water-level-indicator/
│
├── Arduino-Nano/
│   └── Arduino source code
│
├── HC-SR04/
│   └── Ultrasonic sensor resources
│
├── OLED-Display/
│   └── OLED display resources
│
├── Final_model.glb
│   └── 3D model of the project
│
├── index.html
│   └── Project / model viewer
│
└── README.md
```

---

## Circuit Components

### Arduino Nano

Acts as the central controller, reading sensor measurements and controlling the display and alert system.

### HC-SR04

The ultrasonic sensor provides non-contact distance measurements by measuring the time taken for an ultrasonic pulse to return after reflecting from the water surface.

### OLED Display

Provides a compact real-time interface for displaying the measured water level and system state.

### Buzzer

Provides an audible warning when the water reaches the configured critical threshold.

---

## Applications

The system can be adapted for:

* Household water tanks
* Overhead tank monitoring
* Small-scale reservoirs
* Water storage containers
* Industrial level-monitoring prototypes
* Embedded systems demonstrations
* IoT-based water management systems

---

## 3D Model

The repository includes a `.glb` model representing the physical setup of the project.

**Model:** `Final_model.glb`

The accompanying `index.html` can be used to view the 3D representation in a browser.

---

## Future Improvements

Potential extensions include:

* 📱 Mobile notifications
* 🌐 Wi-Fi connectivity
* ☁️ Cloud-based monitoring
* 📈 Historical water-level graphs
* 🔋 Low-power operation
* 📡 Remote tank monitoring
* 🤖 Predictive water-consumption analysis
* Multiple sensor support
* Automatic pump control

---

## Technologies

**Hardware**

* Arduino Nano
* HC-SR04 Ultrasonic Sensor
* OLED Display
* Buzzer

**Software**

* Arduino C/C++
* Embedded sensor processing
* OLED display programming
* HTML / Web-based 3D visualization

---

## Project Goal

The goal of this project is to demonstrate how inexpensive embedded hardware can be used to build a practical **real-time water-level monitoring and alert system**.

By combining sensing, computation, visualization, and automated alerts, the project provides a foundation that can be extended into a connected IoT water-management system.

---

## License

This project is licensed under the **MIT License**.

---

### Built with Arduino Nano, ultrasonic sensing, and a little bit of engineering.
