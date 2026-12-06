# STM32F411-ICM20602-1S Flight Controller Board

A 1S flight controller circuit designed in KiCad around the **STM32F411CEUx** microcontroller and **ICM-20602** 6-axis IMU sensor, featuring dual power rails, USB Type-C connectivity, an RC receiver interface, and a 4-channel brushed/DC motor drive stage.

## Circuit & Subsystem Overview
- **MCU & Clock / Debug:** **STM32F411CEUx** (`U4`) with an **8MHz** crystal (`Y1`), boot/reset switches (`SW1`, `SW2`), status LED (`D5`), and 4-pin debug/interface header (`J2`, `SWDIO`/`SWCLK`)
- **IMU Sensor:** **ICM-20602** (`U3`) connected via SPI (`IMU_MISO`, `IMU_MOSI`, `IMU_SCK`, `IMU_CS`) and interrupt line (`IMU_INT`)
- **Power Regulation & USB-C:** **VBAT** input (`J4`) with **PMEG2010AEH** power MUX/protection diodes, **MCP1640Bx-xCHY** (`U2`) 5V boost converter, **SPX3819M5-L-3-3** (`U1`) 3.3V LDO, battery ADC divider (`R12`, `R13`), and **USB Type-C** receptacle (`J3`) protected by **USBLC6-2SC6** (`U5`)
- **Motor Drive & Receiver Interface:** Four motor drive channels (`M1`–`M4`, `PWM1`–`PWM4`) using **AO3400A** MOSFETs (`Q1`–`Q4`) and **SS24** diodes (`D1`–`D4`), plus a 4-pin radio receiver socket (`J1`, `RC_TX`/`RC_RX`)

## Repository Files
- `*.kicad_pro`, `*.kicad_sch`, `*.kicad_pcb` — KiCad project, schematic, and PCB layout files
- `*.gbr` — Gerber fabrication files (`F_Cu`, `B_Cu`, `F_Mask`, `B_Mask`, `F_Silkscreen`, `B_Silkscreen`, `Edge_Cuts`)
- `*.drl` & `*.gbrjob` — Drill and Gerber job files

## Status
- Schematic design documented in KiCad (excluding `*.lck`, `*.kicad_prl`, and `*_Paste.gbr`).
```[cite: 18]

*Verification:* Repo-r **About** section-e description ar root-e `README.md` save korle main page-e flight controller-er sob subsystem (`STM32F411CEUx`, `ICM-20602`, boost/LDO, USB-C, motor stage, RC interface) clean-bhabe dekha jabe[cite: 18].

Etar PCB layout ba Gerber file upload niye kono kaaj baki ache?
