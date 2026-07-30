# MasterPi Enhanced

**AI Vision Robotic Arm + Mecanum Chassis Platform**  
Raspberry Pi • 5DOF Arm • OpenCV • LiDAR • GPS • Modular Drone Conversion  
**Property Protection & Autonomous Boundary System**

---

## Overview

This is my heavily customized version of the Hiwonder MasterPi platform. I started with the base kit but significantly upgraded and modified almost every major system using a mix of 3D-printed parts, upgraded electronics, and garage-built components.

I am a recent Computer Science graduate. This project is the practical application of the theory I studied — everything described here as currently working is already implemented and functional on the robot.

I fully rebuilt the platform with upgraded servos, custom 3D-printed TPU tires, improved power delivery, and a completely remapped control layout. The long-term goal is to develop an autonomous **property protection and monitoring system** that can operate on both land and in the air. It will learn the boundaries of owned property, remain inside those boundaries, and eventually decide on its own when to take off or return based on what it detects.

Because the Raspberry Pi 5 only has 8GB of RAM, I am integrating cloud services and containerization (Docker) so heavier machine learning workloads and data processing can be offloaded. This allows the system to continue learning without being limited by local hardware.

I have also spent time studying aerodynamics for wing design and takeoff characteristics, as well as thermodynamics with potential applications in forestry fire monitoring and other environmental use cases. Future payload considerations (additional cameras or other sensors) are part of the design research. While no weapons have been added, the platform’s modular nature means similar systems could theoretically be adapted for government or defense-related applications.

The broader purpose of this project is to demonstrate how far a capable autonomous robot can be taken using accessible tools — a consumer 3D printer, a welder, and common garage parts.

Custom facial recognition code has already been written, but it still requires significant refinement before it performs at the level I want.

---

## Current Capabilities

- Fully rebuilt Mecanum chassis with custom 3D-printed TPU tires for better grip and durability
- 5DOF robotic arm with upgraded high-torque metal gear servos
- End-effector HD camera on a custom mount
- OpenCV vision pipeline (color recognition, object tracking, line following, sorting)
- Custom facial recognition code (functional but still being refined)
- Completely remapped PCA9685 channel layout for cleaner control and future expansion
- Improved power delivery using better diodes, MOSFETs, and filtering capacitors for more stable servo performance
- Running on Raspberry Pi 5 (8GB) with the Hiwonder expansion board + custom wiring
- Cloud + Docker integration in progress to support heavier ML and data workloads

---

## Active Development & Sprint Focus

| Feature                        | Status              | Focus |
|--------------------------------|---------------------|-------|
| 2D LiDAR integration           | In progress         | Mapping, obstacle avoidance, SLAM foundation |
| GPS module                     | In progress         | Outdoor positioning and path logging |
| Custom facial recognition      | In progress         | Improving accuracy and reliability |
| Cloud + containerization       | In progress         | Offload ML training and data processing |
| Sensor fusion                  | Next sprint         | Vision + LiDAR + GPS |
| Property boundary learning     | Planned             | Learn owned land and stay inside boundaries |
| Autonomous takeoff / return    | Planned             | Decide when to take off or land based on conditions |
| Modular drone conversion       | Planned & scoped    | 3D-printed wing modules and flight controller integration |
| Aerodynamics & thermodynamics research | Ongoing        | Wing design, takeoff, environmental applications |
| ROS 2 bring-up                 | Planned             | Higher-level autonomy layer |

---

## Hardware

### Base Platform (Heavily Modified)
- Raspberry Pi 5 (8GB) + Hiwonder expansion board
- Upgraded high-torque metal gear servos throughout the arm
- Custom 3D-printed TPU Mecanum tires (printed for better traction and shock absorption)
- Custom 3D-printed mounts and brackets
- End-effector HD camera on a revised mount
- PCA9685 PWM driver with completely remapped channels
- Improved power stage (better diodes, MOSFETs, and filtering) for cleaner and more reliable servo power
- 18650 Li-ion battery pack with upgraded power distribution

### Currently Being Integrated
- 2D LiDAR unit + custom mount
- GPS module (UART/I²C)
- Supporting power and signal wiring
- Cloud connectivity + Docker containers for ML workloads

### Upcoming Custom Work
- 3D-printed modular wing / airframe components for drone conversion
- Additional structural parts and quick-swap mounting system

---

## Software Stack

- Raspberry Pi OS
- Python 3
- OpenCV for vision
- Custom facial recognition code (still under active development)
- Custom PCA9685 control layer (remapped channels)
- Docker + cloud services for machine learning and data offloading
- LiDAR and GPS drivers currently being integrated
- ROS 2 planned for later autonomy work

---

## Quick Start

1. Flash Raspberry Pi OS and enable I²C + Camera interfaces
2. Install core dependencies:
   ```bash
   sudo apt update
   sudo apt install python3-pip python3-opencv i2c-tools
   pip3 install adafruit-circuitpython-pca9685 adafruit-circuitpython-motor

Confirm the PCA9685 is visible:Bashsudo i2cdetect -y 1(Default address is 0x40)
Clone the repo and run the setup scripts once they are finalized


Project Structure
textMasterPi-Enhanced/
├── README.md
├── docs/
│   ├── hardware.md
│   ├── lidar_setup.md
│   └── gps_setup.md
├── src/
│   ├── arm/
│   ├── chassis/
│   ├── vision/
│   ├── facial_recognition/
│   ├── lidar/
│   └── gps/
├── scripts/
└── requirements.txt

Roadmap

 Full custom rebuild of the MasterPi platform
 Upgraded servos, power delivery, and 3D-printed TPU tires
 Remapped PCA9685 channel layout
 Improve and stabilize custom facial recognition
 Finish LiDAR integration and basic mapping
 Finish GPS integration and position logging
 Cloud + Docker ML offloading
 Sensor fusion (vision + LiDAR)
 Property boundary learning system
 Autonomous takeoff / return logic
 Outdoor navigation and property scanning tests
 3D-printed modular wing system and drone conversion
 Optional ROS 2 layer


PCA9685 Notes
The arm servos are driven by an NXP PCA9685 16-channel 12-bit PWM controller over I²C. I completely remapped the channel layout for better organization and future expansion. The driver provides 4096 steps of resolution and independent channel timing. Full datasheet is kept in /docs.

Credits
Original base kit: Hiwonder
All mechanical upgrades, electrical improvements, 3D-printed parts, software modifications, and integration work: personal project by a recent Computer Science graduate.
Code additions will be released under the MIT License unless noted otherwise.

Status: Active development — LiDAR + GPS + facial recognition + cloud/ML offloading sprint
Last updated: July 2026
