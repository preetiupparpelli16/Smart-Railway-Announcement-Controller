# Smart-Railway-Announcement-Controller
An embedded systems project using ARM7 LPC2148 to manage railway platform time displays and automate train arrival/departure announcements using RTC, LCD, keypad, interrupt handling, LEDs, and buzzer.

---

## 🚆 Project Introduction

The Smart Railway Announcement Controller is an embedded systems project designed to simulate a smart railway platform information and announcement system using the LPC2148 ARM7 microcontroller. It integrates a Real-Time Clock (RTC), 16×2 LCD, matrix keypad, train schedule database, administrator dashboard, status LEDs, and a buzzer. The system displays real-time clock information, train schedules, arrival and departure times, platform numbers, and train status on an LCD.
The LPC2148 processes train schedules and compares them with RTC time to display appropriate train announcements and control status indicators.
An administrator can access a configuration menu through an external interrupt switch and use the keypad to enter a PIN and modify supported settings.

**Project Domain:** Embedded Systems / Embedded C
**Microcontroller:** ARM7 LPC2148
**Programming Language:** Embedded C
**IDE:** Keil µVision
**Display:** 16×2 LCD

---

## 📌 1. Project Overview

The Smart Railway Platform Controller displays real-time clock information, train schedules, arrival and departure times, platform numbers, and train status on an LCD. The system uses the LPC2148 microcontroller to process train schedules and compare them with RTC time. Based on the schedule, it displays train announcements and controls status LEDs and a buzzer.

An administrator can access a configuration menu through an external interrupt switch and use the keypad to enter a PIN and modify supported settings.

This project demonstrates embedded programming, peripheral interfacing, interrupt handling, RTC operation, LCD communication, keypad scanning, and real-time schedule processing.

---

## ✨ 2. Features

1. Real-time clock display using the internal RTC.
2. Date display in DD/MM/YYYY format.
3. Train arrival and departure information.
4. Train number, name, destination, and platform display.
5. Automatic schedule comparison using RTC.
6. Scrolling text for long train names and destinations.
7. Administrator dashboard with PIN verification.
8. External interrupt-based administrator access.
9. Keypad-based menu navigation.
10. LED-based train status indication.
11. Buzzer-based train arrival indication.
12. Configurable train information and RTC settings, where supported by the firmware.

---

## 🧰 3. Technologies Used

| Component | Technology |
|---|---|
| Microcontroller | LPC2148 ARM7 |
| Programming Language | Embedded C |
| IDE | Keil µVision |
| Display | 16x2 LCD |
| Timekeeping | Internal RTC |
| Input | Matrix Keypad |
| Interrupt | External Interrupt (EINT1) |
| Indicators | LEDs and Buzzer |
| Architecture | ARM7 |
| Firmware | Modular C source and header files |

---

## 📊 4. System Block Diagram

The following diagram illustrates the overall system architecture of the Smart Railway Announcement Controller.

```mermaid
flowchart TB
    PS[Power Supply]
    RTC[Internal RTC]
    KP[Matrix Keypad]
    AS[Admin Switch]
    EI[EINT1 Interrupt]
    DB[Train Schedule Database]

    MCU["LPC2148 ARM7<br/>Microcontroller"]

    LCD[16x2 LCD]
    GL[Green LED]
    YL[Yellow LED]
    RL[Red LED]
    BZ[Buzzer]

    subgraph FW["Firmware"]
        MA[Main Application]
        PD[Peripheral Drivers]
        TS[Train Scheduler]

        MA --> PD
        MA --> TS
    end

    PS --> MCU
    RTC --> MCU
    KP --> MCU
    AS --> EI
    EI --> MCU
    DB --> MCU

    MCU --> LCD
    MCU --> GL
    MCU --> YL
    MCU --> RL
    MCU --> BZ
    MCU --> MA

    style MCU fill:#dbeafe,stroke:#2563eb,stroke-width:2px
    style FW fill:#fef3c7,stroke:#d97706,stroke-width:2px
    style MA fill:#dcfce7,stroke:#16a34a
```
### Block Diagram Description

- **LPC2148:** Controls the entire system and manages train schedules.
- **RTC:** Provides the current date and time.
- **LCD:** Displays time and train information.
- **Keypad:** Used to enter and update train details.
- **Admin Switch:** Enables administrator mode using an external interrupt.
- **Train Database:** Stores train schedules and platform information.
- **LEDs:** Indicate train status.
- **Buzzer:** Gives an alert when a train arrives.
- **Power Supply:** Provides power to the complete system.

---

## 🔄 5. System Flowchart

The following flowchart illustrates the main firmware execution sequence of the Smart Railway Announcement Controller.

```mermaid
flowchart TD
    A([Power ON]) --> B[Initialize Microcontroller]
    B --> C[Initialize RTC and LCD]
    C --> D[Initialize Keypad and LEDs]
    D --> E[Configure Buzzer and EINT1]
    E --> F[Display Welcome Message]
    F --> G[Enter Main Loop]

    G --> H{Admin Request?}

    H -- Yes --> I[Open Admin Dashboard]
    I --> J[Verify PIN]
    J --> K[Update Supported Settings]
    K --> L[Return to Main Loop]

    H -- No --> M[Read RTC Time and Date]
    L --> M

    M --> N[Read Train Database]
    N --> O[Compare Current Time with Schedule]
    O --> P[Determine Train Status]
    P --> Q[Update LEDs and Buzzer]
    Q --> R[Update LCD Display]
    R --> S[Apply Required Delay]
    S --> G

    style A fill:#dcfce7,stroke:#16a34a,stroke-width:2px
    style H fill:#fef3c7,stroke:#d97706,stroke-width:2px
    style G fill:#dbeafe,stroke:#2563eb,stroke-width:2px
```
                       

## Flowchart Explanation

1. The microcontroller initializes all required peripherals.
2. A welcome message appears on the LCD.
3. The program enters its continuous main loop.
4. The system checks whether an administrator request is detected.
5. If an administrator request is detected, the configuration dashboard is opened.
6. Otherwise, the current RTC time and date are read.
7. Train schedules are compared with the current time.
8. The appropriate train status is determined.
9. LEDs and the buzzer are controlled according to the implemented status logic.
10. The LCD displays clock information or train announcements.
11. The process repeats continuously.

---

## 🚆 6. Train Scheduling and Announcement Flowchart

The following flowchart illustrates the train scheduling, arrival detection, and announcement process.

```mermaid
flowchart TD
    A([Start Scheduler]) --> B[Read Current RTC Time]
    B --> C[Scan Train Database]
    C --> D{Train Arrival Within<br/>Next 5 Minutes?}

    D -- Yes --> E[Select Upcoming Train]
    D -- No --> F{Train Currently Within<br/>Arrival and Departure Window?}

    F -- Yes --> G[Select Active Train]
    F -- No --> H[Cycle Through Train Records]

    E --> I[Prepare Train Announcement]
    G --> I
    H --> I

    I --> J[Display Train Number and Name]
    J --> K[Display Destination and Platform]
    K --> L[Update Status Indicators]
    L --> M([Return to Main Loop])

    style A fill:#dcfce7,stroke:#16a34a,stroke-width:2px
    style D fill:#fef3c7,stroke:#d97706,stroke-width:2px
    style F fill:#fef3c7,stroke:#d97706,stroke-width:2px
    style M fill:#dcfce7,stroke:#16a34a,stroke-width:2px
```
 Train Status and LED Indications

The following table describes the train conditions and their corresponding indications.

| Condition | Expected Indication |
|---|---|
| Train is on schedule | 🟢 Green LED |
| Train is approaching | 🟡 Yellow LED |
| Train is delayed | 🔴 Red LED |
| Train has arrived | Arrival indication and Buzzer Pulse |

The exact LED and buzzer behavior depends on the implemented firmware logic and hardware wiring.

---

## 🔌 7. Hardware Pin Configuration

The following table describes the peripheral connections, pin assignments, and their respective purposes. Verify them against the final circuit and board configuration.

| Peripheral | Pin / Interface | Purpose |
|---|---|---|
| LCD Data Bus | P0.6–P0.13 | Transfers LCD commands and characters |
| LCD RS | P0.17 | Selects command or data register |
| LCD EN | P0.18 | Enables LCD data transfer |
| LCD RW | P0.19 | Controls LCD read/write operation |
| Admin Switch | P0.3 / EINT1 | Requests administrator access |
| Keypad Rows | P1.16–P1.19 | Scans keypad rows |
| Keypad Columns | P1.20–P1.23 | Detects keypad input |
| Status LEDs | P1.27, P1.28, P1.29 | Indicates train status |
| Buzzer | P1.26 | Provides an audible indication |
| RTC | Internal LPC2148 RTC | Maintains time and date |

Note: Confirm the pin mappings in "all_peripheral_defines.h" and the actual circuit schematic. Do not rely solely on comments in older source files.

---
## 🧩 8. Software Architecture 

The project follows a modular Embedded C architecture, with separate source and header files for different peripherals and application functions.

```mermaid
flowchart TD
    A[application.c<br/>Main Application]

    A --> B[rtc.c / rtc.h]
    A --> C[lcd.c / lcd.h]
    A --> D[kpm.c / kpm.h]
    A --> E[scheduler.c / scheduler.h]
    A --> F[trainDB.c / trainDB.h]
    A --> G[menu.c / menu.h]
    A --> H[eint1_sw.c / eint1_sw.h]
    A --> I[led_buzz.c / led_buzz.h]
    A --> J[delay.c / delay.h]

    E --> F
    G --> C
    G --> D
    G --> B
    G --> F

    style A fill:#dbeafe,stroke:#2563eb,stroke-width:2px
```
 ## Module Responsibilites

The following table describes the responsibilities of each source file and header file used in the Smart Railway Announcement Controller project.

| Module | Responsibility |
|---|---|
| `application.c` | Initializes peripherals and runs the main loop |
| `rtc.c`, `rtc.h` | Provides RTC initialization and time/date access |
| `lcd.c`, `lcd.h` | Handles LCD commands, characters, and strings |
| `kpm.c`, `kpm.h` | Scans the keypad and reads user input |
| `scheduler.c`, `scheduler.h` | Processes train schedules and display timing |
| `trainDB.c`, `trainDB.h` | Stores train records and status definitions |
| `menu.c`, `menu.h` | Implements administrator menus and PIN verification |
| `eint1_sw.c`, `eint1_sw.h` | Configures and handles the EINT1 interrupt |
| `led_buzz.c`, `led_buzz.h` | Controls status LEDs and the buzzer |
| `delay.c`, `delay.h` | Provides delay routines |
| `all_peripheral_defines.h` | Contains peripheral definitions and pin mappings |
| `types.h` | Defines project-specific data types |
| `Startup.s` | Provides startup and exception-vector support |


---

## 🚆 9. Sample Train Database

The following table represents the sample train records stored in the system.

| Train Number | Train Name | Destination | Arrival | Departure | Platform |
|---|---|---|---|---|---|
| 12627 | Karnataka Express | New Delhi | 06:30 | 06:35 | 1 |
| 12028 | Shatabdi Express | Chennai | 07:15 | 07:20 | 2 |
| 12785 | Kacheguda Express | Hyderabad | 08:20 | 08:25 | 3 |

These are sample demonstration records. Actual train timings and destinations should be verified before use.

---

## 🔐 10. Administrator Dashboard

The administrator dashboard provides a way to configure supported system settings.

 ## Working Sequence

1. The administrator presses the configured switch.
2. The EINT1 interrupt is triggered.
3. The interrupt handler sets a request flag.
4. The main application detects the flag.
5. The administrator dashboard is opened.
6. The PIN is verified.
7. The administrator can access supported configuration options.
8. The system returns to normal train-display operation.

The interrupt handler should remain short. Lengthy keypad and LCD operations should be performed in the main program rather than inside the interrupt handler.

---
## 📁 11. Repository Structure

The project repository is organized as follows:

```text
Project_No_0A/
├── application.c
├── all_peripheral_defines.h
├── delay.c
├── delay.h
├── eint1_sw.c
├── eint1_sw.h
├── kpm.c
├── kpm.h
├── lcd.c
├── lcd.h
├── led_buzz.c
├── led_buzz.h
├── menu.c
├── menu.h
├── rtc.c
├── rtc.h
├── scheduler.c
├── scheduler.h
├── trainDB.c
├── trainDB.h
├── types.h
└── Startup.s
```

The repository may also contain Keil project configuration files. Keep the project file and required source files so that other developers can rebuild the firmware.

Generated object files and temporary build artifacts are generally unnecessary in a source-code repository.

## 🛠️ 12. How to Build and Run

Requirements

- Keil µVision IDE
- ARM7-compatible compiler and toolchain
- LPC2148 device support
- LPC2148 development board
- 16×2 LCD
- Matrix keypad
- LEDs and current-limiting resistors
- Buzzer and suitable driver circuit
- Admin switch
- Appropriate regulated power supply

## Build Steps

1. Install Keil µVision and the required LPC2148 device support.
2. Open the supplied Keil project file.
3. Verify the target device and startup assembly file.
4. Confirm that all source files are included in the project.
5. Check the include paths and peripheral configuration.
6. Compile and resolve any errors.
7. Connect the peripherals according to the verified hardware pin mapping.
8. Flash the generated firmware onto the LPC2148 board.
9. Power on the board and test the LCD, RTC, keypad, LEDs, buzzer, and administrator switch.

This project uses microcontroller-specific registers and startup code, so it is not intended to be compiled as a standard desktop C application.

---

## 🚀 13. Possible Future Improvements

- Add non-volatile storage for train schedules.
- Improve PIN security and administrator authentication.
- Add keypad debouncing.
- Improve RTC validation and calendar handling.
- Add configurable train-arrival notifications.
- Add a communication interface for external schedule updates.
- Create automated tests for scheduler time-window boundaries.
- Add hardware wiring diagrams and board photographs.
- Add a demonstration video showing the LCD and status indicators.
- Add a ".gitignore" file to exclude unnecessary build artifacts.

---

## 🎯 14. Learning Outcomes

This project provides practical experience in:

- ARM7 microcontroller programming.
- Embedded C development.
- RTC configuration and time management.
- LCD and keypad interfacing.
- External interrupt handling.
- Modular embedded software design.
- GPIO control and peripheral interfacing.
- Schedule-based decision-making.
- Debugging embedded firmware using Keil µVision.

---
