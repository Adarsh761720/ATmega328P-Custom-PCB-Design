# ATmega328P Custom PCB Design

## Project Overview

This project features a custom-designed PCB based on the ATmega328P microcontroller, created using KiCad.

The board is designed as a basic microcontroller development platform with essential components for power supply, clock generation, reset functionality, and ISP programming.

## Features

- ATmega328P microcontroller
- 16 MHz crystal oscillator
- Reset push button
- Onboard LED indicator
- 330Ω LED current-limiting resistor
- 10kΩ reset pull-up resistor
- 6-pin ISP programming connector
- +5V and GND power input
- Decoupling capacitors

## Software Used

- KiCad – Schematic Design
- KiCad – PCB Layout

## Hardware Components

| Component | Description |
|---|---|
| U1 | ATmega328P |
| Y1 | 16 MHz Crystal |
| SW1 | Reset Push Button |
| D1 | LED |
| R1 | 10kΩ Resistor |
| R2 | 330Ω Resistor |
| J1 | 6-Pin ISP Header |
| J2 | 2-Pin Power Connector |
| C1, C2 | Crystal Capacitors |
| C3, C4, C5 | Capacitors |

## Project Images

### Schematic Design
Add the schematic screenshot here.

### PCB Layout
Add the PCB layout screenshot here.

## Programming

The board includes a 6-pin ISP header for programming the ATmega328P using a compatible AVR ISP programmer.

## Learning Outcomes

- Understanding microcontroller circuit design
- Creating electronic schematics
- PCB component placement
- PCB routing and layout
- Understanding ISP programming connections

## Project Status

PCB schematic and layout design completed.

## Author

Designed as part of my learning journey in PCB Design and Embedded Systems.

Feedback and contributions are welcome!
