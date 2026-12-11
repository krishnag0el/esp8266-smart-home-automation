# System Architecture

## Overview

The ESP8266 NodeMCU acts as the central processing
unit of the smart home automation system.

## Input Subsystem

- PIR sensor: detects motion.
- LDR: measures ambient light intensity.
- BME280: planned environmental monitoring.

## Processing Subsystem

The ESP8266 processes sensor inputs and executes
the automation logic.

## Output Subsystem

- Relay module: load switching.
- LED: visual indication.
- Buzzer: audible alerts.
- DC fan: planned controlled output.

## User Interface

- JHD162A: character-based information display.
- 12864: graphical interface and user navigation.

## Communication

- GPIO: sensor and actuator interfacing.
- I2C: planned sensor communication.
- SPI: planned SD card communication.
- UART: serial debugging.
- Wi-Fi: remote monitoring and control.

## Data Storage

The 12864 controller includes an SD card slot.
Its compatibility and interface will be investigated
before implementation.
