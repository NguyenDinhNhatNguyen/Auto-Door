# Automatic Door

Course project for Electronic Devices and Circuits (CE124.Q14), University of Information Technology (UIT), VNU-HCM. Instructor: Dr. Tran Quang Nguyen. January 2026.

A model of an automatic sliding door. Two motion sensors detect people, an STM32F407VET6 decides when to open and close, and an L298N H-bridge drives a 12 V DC motor. Two limit switches tell the controller when the door is fully open or fully closed. The course is about electronic devices, so most of the work was on the power stage: picking the driver, checking currents and voltages, and wiring the 12 V, 5 V and 3.3 V parts together safely.

<div align="center">
  <img width="2048" height="1536" alt="Door model" src="https://github.com/user-attachments/assets/2e30c013-486f-4acd-89c4-63dba893672b" />
  <img width="2048" height="1536" alt="Control circuit" src="https://github.com/user-attachments/assets/cf816f0d-6245-458d-9640-94c6357d80dc" />
  <img width="2048" height="1536" alt="Motor and mechanism" src="https://github.com/user-attachments/assets/4eb75b44-c244-41c4-ac3a-3a185391c3e2" />
</div>

## Parts

| Part | Notes |
|------|-------|
| STM32F407VET6 | 168 MHz, 3.3 V logic, push-pull outputs |
| L298N dual H-bridge | motor supply 12 V (up to 46 V), 2 A peak per channel, logic high from 2.3 V so it accepts 3.3 V inputs; needs a heatsink above about 1 A |
| DC motor | 12 V |
| 2 motion sensors | digital outputs, either one opens the door |
| 2 limit switches | LS1 = door fully closed, LS2 = door fully open |

All supplies share a common ground.

## Wiring

From `Core/Src/main.c` and `auto_door.ioc`:

| Signal | Pin |
|--------|-----|
| L298N IN1 / IN2 | PB0 / PB1 |
| Limit switch LS1 (closed) | PA1 |
| Limit switch LS2 (open) | PA2 |
| Motion sensors 1 / 2 | PA3 / PA4 |
| Debug LED (on while motion is detected) | PA6 |

## How it works

The main loop runs every 10 ms:

| Situation | Motor |
|-----------|-------|
| Motion detected, door not fully open | open (PB0 high, PB1 low) |
| Motion detected, LS2 reached | stop |
| No motion for less than 3 s | keep opening until LS2, then stop |
| No motion for 3 s or more, LS1 not reached | close (PB0 low, PB1 high) |
| No motion, LS1 reached | stop (both low) |

Any new motion resets the 3 second timer, so the door reopens if someone walks in while it is closing.

## Building

Open the project in STM32CubeIDE, build, and flash it with an ST-Link.

## Team

| Name | Student ID | Work |
|------|------------|------|
| Le Hung Phat | 23521139 | System integration, firmware logic, schematic |
| Nguyen Thanh Hieu | 23520486 | L298N and motor analysis, power and thermal calculations |
| Tran Quang Nhat | 23521102 | STM32 interface, Proteus simulation, wiring |
| Nguyen Dinh Nhat Nguyen | 23521043 | Sensors, mechanical build, calibration |
| Ngo Tien Dat | 23520254 | Testing, measurements, debugging |
