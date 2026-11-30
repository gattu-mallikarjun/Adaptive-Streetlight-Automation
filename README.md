<p align="center">
  <img src="./project_banner.png" alt="Adaptive Streetlight Automation System" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-LPC2148-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Language-Embedded_C-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/IDE-Keil_uVision-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Simulation-Proteus-purple?style=for-the-badge" />
</p>

# Adaptive Streetlight Automation System

An embedded systems project developed at **Vector India** using RTC-based scheduling and LDR-based ambient light detection to automate streetlight operation.

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Hardware Components](#hardware-components)
- [Software and Tools](#software-and-tools)
- [Working Principle](#working-principle)
- [RTC Menu](#rtc-menu)
- [Firmware Source Code](#firmware-source-code)
- [System Architecture](#system-architecture)
- [System Flowchart](#system-flowchart)
- [Proteus Simulation](#proteus-simulation)
- [Actual Hardware Implementation](#actual-hardware-implementation)
- [RTC Battery Backup](#rtc-battery-backup)
- [Testing and Verification](#testing-and-verification)
- [Repository Structure](#repository-structure)
- [Future Enhancements](#future-enhancements)

## Project Overview

The Adaptive Streetlight Automation System is developed using the **LPC2148 ARM7 microcontroller**. It combines Real-Time Clock (RTC) scheduling with an LDR-based ambient light detection mechanism to control streetlight operation.

The system operates within a configured time window. During this period, the LDR sensor monitors ambient light intensity and the controller switches the streetlight ON or OFF according to the configured threshold.

An external interrupt provides access to the RTC menu, allowing the user to set or view date and time information through a 4×4 matrix keypad.

The project was developed at **Vector India** and successfully implemented and tested on an actual LPC2148 development board.

## Features

- RTC-based time scheduling.
- Automatic streetlight control using ambient light detection.
- LDR interfacing through the on-chip ADC.
- LCD 16×2 display for date, time, and system status.
- 4×4 matrix keypad for user input.
- External interrupt (EINT0) for RTC menu access.
- Support for time windows that cross midnight.
- RTC battery-backup support.
- Modular Embedded C firmware.

## Hardware Components

| Component | Purpose |
|---|---|
| LPC2148 ARM7 | Main microcontroller |
| LDR | Ambient light detection |
| LCD 16×2 | Displays date, time, and menu |
| 4×4 Matrix Keypad | User input |
| Push Button | External interrupt input |
| LED | Represents streetlight output |
| 12 MHz Crystal | Main system clock source |
| 32.768 kHz Crystal | RTC clock source |

## Software and Tools

- Embedded C
- Keil µVision
- Proteus ISIS
- LPC2148 ARM7 Development Board

## Working Principle

1. The microcontroller initializes the required peripherals.
2. The RTC maintains and provides the current date and time.
3. The LCD continuously displays RTC information during normal operation.
4. The scheduling module checks whether the current time falls within the configured operating window.
5. Outside the configured time window, the streetlight LED remains OFF.
6. During the active time window, the LDR sensor is read through the ADC.
7. The detected light level is compared with the configured threshold.
8. If the light level is greater than the threshold, the LED turns OFF.
9. If the light level is less than or equal to the threshold, the LED turns ON.
10. Pressing the external interrupt button opens the RTC menu on the LCD.

## RTC Menu

The RTC menu is accessed through the EINT0 external interrupt.

- **Key 1** – Set date and time.
- **Key 2** – View current date and time.
- **Key 3** – Exit the menu and return to automatic operation.

Additional keypad inputs are used during the date and time setting process.

## Firmware Source Code

The firmware is organized into modules to keep peripheral drivers and application logic separate. Open the folders below to browse the corresponding source and header files:

| Firmware module | Purpose |
|---|---|
| [ADC](Firmware/Source/ADC/) | Reads the analog LDR sensor input using the LPC2148 ADC |
| [GPIO](Firmware/Source/GPIO/) | General-purpose input/output control |
| [LCD](Firmware/Source/LCD/) | LCD initialization and display functions |
| [Keypad](Firmware/Source/Keypad/) | Matrix keypad scanning and key input |
| [RTC](Firmware/Source/RTC/) | Real-time clock configuration and date/time handling |
| [LDR](Firmware/Source/LDR/) | LDR reading and light-level processing |
| [Interrupt](Firmware/Source/Interrupt/) | External interrupt handling |
| [Scheduling](Firmware/Source/Scheduling/) | Checks the configured streetlight operating time window |
| [Delay](Firmware/Source/Delay/) | Software delay routines |
| [Common](Firmware/Source/Common/) | Shared definitions and common support code |
| [Main](Firmware/Source/Main/) | Main application logic |
| [Pin Configuration](Firmware/Source/Pin_Configuration/) | Pin configuration and related definitions |

The Keil project is available in [`Firmware/Keil_Project/`](Firmware/Keil_Project/). Open `MINI_PROJECT.uvproj` in Keil µVision to inspect or build the firmware.

## System Architecture

![System Architecture](Documentation/System_Architecture.png)

## System Flowchart

![System Flowchart](Documentation/System_Flowchart.png)

## Proteus Simulation

The Proteus ISIS simulation uses **LPC2138 as a substitute** because LPC2148 is unavailable in the Proteus component library. The embedded firmware target and actual hardware controller are **LPC2148**.

Simulation project files are available in the [`Simulation`](Simulation/) directory. Simulation screenshots are available in [`Images/Simulation`](Images/Simulation/).

The Proteus keypad number mapping may differ from the physical keypad layout. Verify the numeric key mapping when adapting the simulation setup to physical hardware. Software delay values should also be checked against the actual hardware clock configuration.

## Actual Hardware Implementation

The project has been successfully implemented and tested on an actual **LPC2148 ARM7 development board**.

- Hardware photographs: [`Images/Hardware`](Images/Hardware/)
- LCD output photographs: [`Images/LCD_Outputs`](Images/LCD_Outputs/)

## RTC Battery Backup

The LPC2148 RTC supports battery-backed timekeeping through its **VBAT** supply.

Fixed RTC initialization calls such as `SetRTCTimeInfo()` and `SetRTCDateInfo()` should not execute on every startup when retained RTC time is required. Otherwise, the previously stored date and time may be overwritten.

## Testing and Verification

Refer to [`Documentation/Testing_and_Verification.txt`](Documentation/Testing_and_Verification.txt) for the project's testing and verification notes.

## Repository Structure

```text
Adaptive-Streetlight-Automation/
│
├── Firmware/
│   ├── Keil_Project/
│   └── Source/
│       ├── ADC/
│       ├── Common/
│       ├── Delay/
│       ├── GPIO/
│       ├── Interrupt/
│       ├── Keypad/
│       ├── LCD/
│       ├── LDR/
│       ├── Main/
│       ├── Pin_Configuration/
│       ├── RTC/
│       └── Scheduling/
│
├── Hardware/
│   ├── Circuit_Diagram/
│   ├── Components/
│   └── Pin_Connections/
│
├── Simulation/
│   └── Screenshots/
│
├── Documentation/
│   ├── System_Overview.txt
│   ├── Working_Principle.txt
│   ├── RTC_Battery_Backup.txt
│   ├── Module_Description.txt
│   ├── System_Architecture.txt
│   ├── System_Architecture.png
│   ├── System_Flowchart.txt
│   ├── System_Flowchart.png
│   ├── Testing_and_Verification.txt
│   └── Limitations_and_Future_Enhancements.txt
│
├── Images/
│   ├── Hardware/
│   ├── LCD_Outputs/
│   └── Simulation/
│
├── project_banner.png
├── .gitignore
└── README.md
```

## Future Enhancements

- Wireless monitoring and remote control.
- Centralized monitoring of multiple streetlights.
- Fault detection for sensors and streetlight outputs.
- Energy consumption monitoring.
- IoT-based monitoring and reporting.
