# Hardware Pin Configuration

This document describes the hardware interfacing and pin mapping of the ARM7 LPC2148 microcontroller with the peripherals used in the SmartGate Visitor Management System.

## 1. LCD Interface (16x2 – 8-bit Mode)

The 16x2 LCD is interfaced with the LPC2148 through GPIO pins. It displays visitor information, RTC date and time, system messages and occupancy status.

| LCD Signal | LPC2148 Pin | Description |
|:---:|:---:|---|
| RS | P0.16 | Register Select |
| RW | GND | Write operation |
| EN | P0.17 | Enable control |
| D0 | P0.8 | Data bit 0 |
| D1 | P0.9 | Data bit 1 |
| D2 | P0.10 | Data bit 2 |
| D3 | P0.11 | Data bit 3 |
| D4 | P0.12 | Data bit 4 |
| D5 | P0.13 | Data bit 5 |
| D6 | P0.14 | Data bit 6 |
| D7 | P0.15 | Data bit 7 |

## 2. Keypad Interface (4x4 Matrix)

The 4x4 matrix keypad is used to enter visitor identification numbers, administrator passwords and RTC configuration values.

| Keypad Line | Key Arrangement | LPC2148 Pin | Configuration |
|:---:|:---:|:---:|:---:|
| Row 1 | 1, 2, 3, A | P1.16 | Output |
| Row 2 | 4, 5, 6, B | P1.17 | Output |
| Row 3 | 7, 8, 9, C | P1.18 | Output |
| Row 4 | *, 0, #, D | P1.19 | Output |
| Column 1 | 1, 4, 7, * | P1.20 | Input |
| Column 2 | 2, 5, 8, 0 | P1.21 | Input |
| Column 3 | 3, 6, 9, # | P1.22 | Input |
| Column 4 | A, B, C, D | P1.23 | Input |

**Keypad operation:** The four row pins are configured as outputs, while the four column pins are configured as inputs to detect key presses.

## 3. Push Button Interface

Three push buttons are connected to the LPC2148 to control visitor entry, visitor exit and administrator access.

| Switch | Microcontroller Pin | Function | Pull-up Resistor |
|:---:|:---:|---|:---:|
| SW1 | P0.18 | Visitor Entry | R2 – 10 kΩ |
| SW2 | P0.19 | Visitor Exit | R3 – 10 kΩ |
| SW3 | P0.3 (EINT1) | Administrator Request | R1 – 10 kΩ |

The switches use active-low logic with external 10 kΩ pull-up resistors connected to +3.3 V.

## 4. UART0 Serial Communication

UART0 provides serial communication between the LPC2148 controller and the PC terminal. It is used to transmit visitor entry and exit records, authentication results and administrator activity logs.

| UART Signal | LPC2148 Pin | PC / Serial Converter Connection |
|:---:|:---:|---|
| TXD0 | P0.0 | RXD |
| RXD0 | P0.1 | TXD |

**Serial Communication Configuration**

- Baud Rate: 9600 bps
- Data Bits: 8
- Parity: None
- Stop Bits: 1

A USB-to-Serial converter is used for communication with the PC during real hardware operation.

## 5. Power Supply and Clock Configuration

The following connections provide the required operating voltage and clock signals for the microcontroller and RTC.

| Connection | Specification | Purpose |
|---|---|---|
| LPC2148 Supply | +3.3 V | Microcontroller power |
| Ground | GND | Common ground reference |
| Main Crystal | 12 MHz | Main oscillator clock |
| RTC Crystal | 32.768 kHz | Real-time clock operation |

---

**Note:** All peripheral connections must follow the LPC2148 pin configuration and the corresponding hardware circuit design.
