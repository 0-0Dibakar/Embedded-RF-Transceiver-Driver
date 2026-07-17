# Embedded RF Transceiver Driver

## Overview

This project implements a modular, simulation-based embedded RF transceiver driver framework in C. It models an RF front-end driver communicating over a virtual SPI bus and exposes a realistic API for configuration, register programming, calibration, interrupts, logging, and command-line control.

## Architecture

Application -> RF Driver API -> SPI Driver -> Virtual RF Chip

## Key Capabilities

- Simulated SPI communication layer
- Virtual register map for RF control/status registers
- Driver state machine: OFF -> INIT -> READY -> TX/RX -> SLEEP -> ERROR
- Calibration flow for frequency, power, IQ, and temperature compensation
- Interrupt controller with callback support
- Structured logging to logs/driver.log
- Interactive CLI menu
- Unit tests for SPI, driver, register access, calibration, and interrupts

## Folder Structure

- include/: public headers
- src/: implementation files
- tests/: unit tests
- docs/: design and protocol notes
- logs/: runtime log output

## Build Instructions

```bash
mkdir build
cd build
cmake ..
cmake --build .
```

## Run Instructions

```bash
./EmbeddedRFDriver
```

## Example Output

```text
Embedded RF Driver
=========================
1 Initialize Device
2 Configure RF
3 Read Register
4 Write Register
5 Run Calibration
6 Enter TX Mode
7 Enter RX Mode
8 Read RSSI
9 Device Status
10 Shutdown
0 Exit
```

## Future Enhancements

- Add a real hardware abstraction layer for actual SPI devices
- Integrate with a hardware-in-the-loop simulator
- Support asynchronous event scheduling and RTOS tasks
- Extend register map to a full modem-RF feature set
