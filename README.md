# SmartGate-Visitor-Management-System
<img width="1600" height="1200" alt="project_overview" src="https://github.com/user-attachments/assets/4d8f37be-931c-40b0-bdf9-79956c95e7f3" />
<p align="center">
ARM7 LPC2148   |   Embedded C   |   Visitor Management   |   RTC-Based Tracking
  
An embedded-based smart visitor management system for authorized entry/exit monitoring, secure authentication, and real-time occupancy tracking.

## Project Overview

| Attribute | Details |
|---|---|
| Project | SmartGate |
| Domain | Embedded Systems |
| Microcontroller | ARM7 LPC2148 |
| Programming Language | Embedded C |
| Firmware IDE | Keil µVision |
| Display | 16x2 LCD |
| User Input | 4x4 Matrix Keypad |
| Visitor Authentication | Flash-based ID Database |
| Time Management | Internal RTC |
| Entry / Exit Control | GPIO Switches (SW1 / SW2) |
| Administrator Access | External Interrupt (EINT1) |
| Communication | UART0 |
| Serial Interface | MAX232 |
| Visitor Records | RAM |
| Output Interface | LCD and PC Serial Terminal |

---

## About the Project

SmartGate is an ARM7 LPC2148-based Authorized Visitor Management System developed using Embedded C.

The system allows only predefined authorized Visitor IDs stored in Flash program memory. Visitors enter their IDs through a 4x4 keypad, while dedicated GPIO switches are used to register entry and exit operations.

The internal Real-Time Clock (RTC) records visitor entry and exit timestamps and helps calculate visit duration and maintain current occupancy. A dedicated external interrupt (EINT1) provides password-protected administrator access for RTC date and time configuration.

A 16x2 LCD is used to display visitor information, system status and error messages, while UART0 communication provides timestamped event logs to a PC terminal.

### Key Features

- Predefined authorized Visitor ID validation using Flash memory.
- Keypad-based visitor ID authentication.
- Separate entry and exit registration using GPIO switches.
- RTC-based date and time recording.
- Automatic visitor duration calculation.
- Real-time visitor occupancy monitoring.
- Prevention of duplicate visitor entries.
- Rejection of invalid visitor exit operations.
- Password-protected administrator authentication.
- External interrupt (EINT1)-based administrator access.
- Secure RTC date and time configuration.
- Temporary administrator lockout after three failed password attempts.
- 16x2 LCD-based status and error display.
- UART0-based timestamped event logging.
- Modular Embedded C firmware development.

---


