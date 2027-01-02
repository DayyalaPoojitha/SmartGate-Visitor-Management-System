# SmartGate-Visitor-Management-System
<p align="center">
  <img src="https://github.com/user-attachments/assets/4d8f37be-931c-40b0-bdf9-79956c95e7f3" width="760"/>
</p>

<p align="center">
  ARM7 LPC2148 &nbsp; | &nbsp; Embedded C &nbsp; | &nbsp; Visitor Management &nbsp; | &nbsp; RTC-Based Tracking
</p>
  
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
## System Architecture

The ARM7 LPC2148 microcontroller acts as the central controller of the SmartGate system. It manages visitor authentication, entry and exit operations, RTC-based timestamp recording, administrator authentication and communication with external interfaces.

The system uses Flash memory to store authorized Visitor IDs, while RAM maintains visitor entry/exit status, occupancy and visit duration.

```mermaid
flowchart TD
    subgraph INPUTS["Inputs and Clock"]
        A["4x4 Keypad"]
        B["SW1 - Entry<br/>P0.18"]
        C["SW2 - Exit<br/>P0.19"]
        D["SW3 - Admin<br/>EINT1"]
        E["RTC Module"]
    end

    subgraph LPC2148["ARM7 LPC2148 Controller"]
        G["ARM7 LPC2148"]
        F["Flash Program Memory<br/>Authorized Visitor IDs"]
        H["RAM<br/>Visitor Records"]
        I["GPIO / VIC / Interrupt"]
        J["ID Validation and<br/>Authentication"]

        G <--> F
        G <--> H
    end

    subgraph OUTPUTS["Display and Serial Communication"]
        K["16x2 LCD Display"]
        L["UART0 / MAX232"]
        M["PC Serial Terminal"]

        L --> M
    end

    A --> G
    B --> G
    C --> G
    D --> G
    E <--> G
    G --> K
    G --> L
```

**System Working:**

- The 4x4 keypad accepts visitor IDs and administrator credentials.
- SW1 registers visitor entry.
- SW2 registers visitor exit.
- SW3 triggers the EINT1 administrator interrupt.
- The RTC provides date and time information.
- Flash memory stores predefined authorized Visitor IDs.
- RAM maintains visitor status, occupancy and duration.
- The LCD displays system information and messages.
- UART0 sends timestamped event logs to the PC terminal.

---
## Hardware Components

| Component | Purpose |
|---|---|
| LPC2148 Development Board | Main system controller |
| 16x2 LCD | Visitor information and system status display |
| 4x4 Keypad | Visitor ID, password and RTC input |
| SW1 – Entry Switch | Visitor entry registration |
| SW2 – Exit Switch | Visitor exit registration |
| SW3 – Admin Switch | Administrator interrupt request |
| RTC Module | Date and time tracking |
| Flash Program Memory | Stores authorized Visitor IDs |
| RAM | Maintains visitor status, occupancy and duration |
| UART0 / MAX232 | Serial communication with PC |
| PC Serial Terminal | Monitoring and event log capture |
| Regulated Power Supply | Power for system operation |

---
### UART Log

The UART communication log captured from the PC terminal during SmartGate system operation is shown below([complete UART log](Keilproject/TerminalLog.txt)):

```text
SMARTGATE READY | 12/12/2026 10:09:12
10:09:23 EINT1 ADMIN REQUEST
10:09:34 AUTHENTICATION SUCCESS
ADMIN SESSION CLOSED
10:09:39 EINT1 ADMIN REQUEST
10:09:46 AUTHENTICATION SUCCESS
ADMIN SESSION CLOSED
10:09:56 ID=2001 INVALID ID ACCESS DENIED
10:10:25 ID=1001 ENTRY | INSIDE=01
10:10:33 ID=1001 ENTRY REJECTED | ALREADY INSIDE
10:10:40 ID=1002 ENTRY | INSIDE=02
10:11:07 ID=1001 EXIT | DURATION=00:00:43 | INSIDE=01
10:11:20 ID=1002 EXIT | DURATION=00:00:40 | INSIDE=00
10:11:29 EINT1 ADMIN REQUEST
10:11:31 AUTHENTICATION FAILED (1/3)
ADMIN SESSION CLOSED
10:11:43 AUTHENTICATION FAILED (2/3)
ADMIN SESSION CLOSED
10:11:52 AUTHENTICATION FAILED (3/3)
10:11:53 ADMIN LOCKED FOR 30 S
```

---
## Proteus Circuit Simulation

The SmartGate Visitor Management System is simulated using Proteus ISIS to verify the circuit connections and observe the system functionality before hardware implementation.

<p align="center">
   <img src="https://github.com/user-attachments/assets/08cdf011-a5f6-4c47-ae06-9e94bec8f030" width="760" />
</p>

### Simulation Procedure

1. Open `smartgate.DSN` from the [Proteus](Proteus) directory.
2. Double-click the LPC2148 microcontroller.
3. Browse and select the compiled `smartgate.hex` file.
4. Click the **Play** button to start the simulation.
5. Observe the LCD output and system responses.

### Keypad Mapping in Proteus

The Proteus keypad uses the following key mapping:

| Required Key | Proteus Key |
|---|---|
| 1, 2, 3 | 7, 8, 9 |
| 7, 8, 9 | 1, 2, 3 |
| * | ON/C |
| # | = |
| D | + |

---

## Firmware Features

| Module | Function |
|---|---|
| GPIO | Entry and exit switch handling |
| LCD Driver | LCD initialization and information display |
| Keypad Driver | Visitor ID and password input |
| Flash Database | Authorized Visitor ID validation |
| RTC | Date and time tracking |
| Timer | Administrator lockout and session timeout |
| EINT1 / VIC | Administrator interrupt handling |
| Authentication | Password verification and access control |
| RTC Configuration | Date and time editing |
| UART0 | Timestamped event logging |
| Visitor Management | Entry, exit and occupancy management |
| Record Management | Duplicate entry prevention and invalid exit detection |
| Main Integration | Coordination of all system modules |

---

## Operating Modes

The SmartGate system operates in three modes:

- **Visitor Entry Mode:** Allows authorized visitors to register their entry using a valid Visitor ID and SW1 switch. The system records the entry timestamp using the RTC and increments the occupancy count.

- **Visitor Exit Mode:** Allows visitors to register their exit using a valid Visitor ID and SW2 switch. The system records the exit timestamp, calculates visit duration and decrements the occupancy count.

- **Administrator Mode:** Provides password-protected access through the SW3 external interrupt (EINT1). The administrator can configure the RTC date and time using the keypad and LCD interface.

The system ensures secure visitor management by validating IDs and preventing duplicate entries and invalid exit operations.
## Project Implementation Gallery
### 1. Hardware Setup

<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/12ad625c-73e5-4672-8c39-0ef891ff16be" width="400"/>
      <br/>
      <b>SmartGate System Ready</b>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/d689c311-8238-4062-8a74-709eaa238b0b" width="400"/>
      <br/>
      <b>SmartGate Hardware Overview</b>
    </td>
  </tr>
</table>

### 2. Admin Authentication

<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/74d77aab-54bd-44e9-a447-f6aed0dcd2b7" width="400"/>
      <br/>
      <b>Admin Password Entry</b>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/0f7a3d99-9a52-41b7-a25f-526e6189b969" width="400"/>
      <br/>
      <b>Admin Authentication Success</b>
    </td>
  </tr>
  <tr>
    <td align="center">
  <img  src="https://github.com/user-attachments/assets/4e1dc6ec-9123-46df-bd75-485639939029" width="400" />
  <br/>
  <b> RTC SetTime</b>
    </td>
     <td align="center">
  <img  src="https://github.com/user-attachments/assets/4fbdfbf8-43be-4e7f-926f-18c16589a5bd" width="400" />
  <br/>
  <b> RTC Denied–Visitors Currently Inside </b>
    </td>
  </tr>
  <tr>
    <td align="center">
 <img src="https://github.com/user-attachments/assets/08516e14-35cd-48b3-a275-253b7153e70f" width="400" />
  <br/>
  <b> Invalid password entered</b>
    </td>
     <td align="center">
  <img src="https://github.com/user-attachments/assets/77367959-fe5f-4676-ac8b-94f027ad7bf1" width="400"/>
  <br/>
  <b> 2Tries-left </b>
    </td>
  </tr>
  <tr>
    <td align="center">
 <img src="https://github.com/user-attachments/assets/756ffbb0-4258-467d-8f99-ce180659d963" width="400" />
  <br/>
  <b> 1Try-left</b>
    </td>
     <td align="center">
  <img src="https://github.com/user-attachments/assets/18d1c199-6cf2-4e26-9052-8074bf2d7f4e" width="400"/>
  <br/>
  <b> Locked-30sec </b>
    </td>
  </tr>
</table>


### 3.Visitor Entry and Exit Management

<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/906921c1-15cb-4000-a9cc-e5ec6d16aeb7" width="400"/>
      <br/>
      <b>Visitor ID Entry</b>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/56d30f0e-2ee2-402e-9396-6088d004dc4c" width="400"/>
      <br/>
      <b>Visitor Entry Success</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/7643cad1-f060-4fec-a1ec-fb87fc3183d9" width="400"/>
      <br/>
      <b>Visitor Exit ID Entry</b>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/6029c398-4b5f-47e8-b408-6c7ac96a8c3d" width="400"/>
      <br/>
      <b>Visitor Exit Success</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/155254c8-ebe5-4241-850e-b29cbe51019d" width="400"/>
      <br/>
      <b>Invalid Visitor ID Entered</b>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/3190c21a-fe77-4994-910d-1cbec08ae120" width="400"/>
      <br/>
      <b>Invalid Visitor Message</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/a5cf15fc-2310-4169-bcd6-9bdb21a76301" width="400"/>
      <br/>
      <b>Visitor ID Validation Failed</b>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/3190c21a-fe77-4994-910d-1cbec08ae120" width="400"/>
      <br/>
      <b>Invalid Exit Message</b>
    </td>
  </tr>
</table>

## Development Environment

| Tool | Usage |
|---|---|
| Keil µVision | Embedded C development and firmware compilation |
| Proteus | Circuit design and microcontroller simulation (if used) |
| ARM7 LPC2148 | Hardware development and testing |
| PC Serial Terminal | UART communication and event log monitoring |

## Development Workflow

The SmartGate system is developed using a modular approach. Individual hardware interfaces and firmware modules are developed and tested separately before integrating them into the complete visitor management system.

```mermaid
flowchart LR
    A[Embedded C Development] --> B[Keil µVision]
    B --> C[Firmware Compilation]
    C --> D[Hardware Testing]
    D --> E[Module Verification]
    E --> F[System Integration]
    F --> G[Functional Demonstration]
```

## Functional Verification

| Area | Observation Focus |
|---|---|
| LCD | Display messages, visitor status and error information |
| Keypad | Visitor ID, password and RTC input |
| GPIO Switches | Visitor entry and exit registration |
| Flash Database | Authorized and unauthorized ID validation |
| RTC | Accurate date and time recording |
| Visitor Management | Entry, exit, occupancy and visit duration |
| Authentication | Password verification and administrator access |
| EINT1 / VIC | External interrupt-based administrator request |
| Timer | Password lockout and administrator session timeout |
| UART0 | Timestamped event logging and PC communication |
| RTC Configuration | Valid date/time updates and invalid input rejection |

## Technical Limitations

- Authorized Visitor IDs are predefined in Flash memory; adding or removing IDs requires firmware modification.
- The administrator password is fixed and requires reprogramming to change.
- Visitor records are maintained in RAM and are lost when the system is reset or powered off.
- Historical visitor logs require PC-side UART terminal capture.
- Visitor authentication is based on ID validation and does not independently verify personal identity.
- Remote monitoring and administration are not available in the basic version.
- Hardcoded credentials provide limited security and are not suitable for production-level deployment.

---

## Future Enhancements

- Integration of external EEPROM for permanent storage of visitor records and transaction history.
- Administrator-based visitor registration and deletion without firmware modification.
- Dynamic administrator password modification.
- ESP8266 Wi-Fi integration for remote monitoring and configuration.
- Cloud-based visitor monitoring and occupancy reports.
- RFID-based visitor identification for improved authentication.
- Cloud synchronization with local EEPROM for offline data availability.
- Network-based RTC time synchronization.
- Enhanced security using encrypted authentication and credential storage.

---

## Engineering Outcomes

The SmartGate project provides practical experience with:

- ARM7 LPC2148 microcontroller programming.
- Embedded C programming and modular firmware development.
- GPIO configuration and peripheral interfacing.
- 16x2 LCD interfacing and display control.
- 4x4 matrix keypad scanning and user input handling.
- Flash memory-based database management.
- RTC interfacing and date/time manipulation.
- Timer programming and timeout management.
- External interrupt handling using EINT1 and VIC.
- Password-based authentication and access control.
- UART0 serial communication and event logging.
- Visitor entry/exit tracking and occupancy management.
- Embedded system debugging and hardware testing.

## Author

**Dayyala Poojitha**<br>
Embedded Systems Project<br>
**Project:** SmartGate – Authorized Visitor Management System with Password-Protected RTC Configuration<br>
**Microcontroller:** ARM7 LPC2148<br>
**Programming Language:** Embedded C<br>
**Development Tools:** Keil µVision and Proteus<br>
**GitHub Profile:** [@DayyalaPoojitha](https://github.com/DayyalaPoojitha)<br>
**Project Repository:** [SmartGate-Visitor-Management-System](https://github.com/DayyalaPoojitha/SmartGate-Visitor-Management-System)


---

<p align="center">
  **SmartGate**<br>
  Authorized Visitor Management System with Password-Protected RTC Configuration<br>
  <i>ARM7 LPC2148 | Embedded C | Embedded Systems</i>
</p>


