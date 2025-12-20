[![en](https://img.shields.io/badge/lang-en-blue.svg)](README.md)
[![de](https://img.shields.io/badge/lang-de-blue.svg)](README.de.md)

# ハッカー (Hakkā) – An Introduction to SMT Soldering and Microcontroller Programming

![board front](docs/images/hakkaa_top.png)
![board back](docs/images/hakkaa_bottom_unpobulated.png)

## What is the Hakkaa Board?

The **Hakkaa Board** is a small **Persistence of Vision (POV)** hardware kit designed as an
introduction to **SMT soldering** and **microcontroller programming**.

**While the board is being moved**, the LEDs are switched on and off very quickly.
Due to the persistence of human vision and the afterimage effect,
text or images appear to float in mid-air.

At the heart of the board is a powerful **ESP32-C3** microcontroller
based on the **RISC-V architecture**, featuring integrated **WiFi** and **Bluetooth**.

## Features

- ESP32-C3 microcontroller (RISC-V)
- WiFi and Bluetooth
- 8 LEDs
- Shake sensor
- Push button
- Battery powered (3 × AAA)
- USB-C connector for programming

## What can I do with it?

- Display POV text and graphics
- Learn SMT soldering with real hardware
- Program animations and light effects
- Experiment with motion sensors
- Build wireless projects using WiFi or Bluetooth

## Ordering / Manufacturing the Board

All production files (Gerber files) are located in the following directory:

➡️ [`/production`](production)

Inside this directory you will find a ZIP archive containing all required Gerber files.
This ZIP file can be uploaded **directly to a PCB manufacturer**
(e.g. OSH Park, JLCPCB, PCBWay, Aisler)
to order the bare printed circuit board.


## License

### Hardware (PCB)

Licensed under the **CERN Open Hardware Licence – Weakly Reciprocal (CERN-OHL-W) v2.0**.

- License text: https://cern-ohl.web.cern.ch/
- SPDX identifier: CERN-OHL-W-2.0

This license applies to all PCB designs, schematics, layouts, and production files.

---

### Documentation & Graphics

Licensed under the **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)** license.

To view a copy of this license, visit:  
https://creativecommons.org/licenses/by-sa/4.0/

This license applies to all documentation, images, graphics, and written content unless stated otherwise.

---

## Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in this project
shall be licensed under the same terms as the respective part of the project:

- **Hardware contributions** under CERN-OHL-W v2.0  
- **Documentation and graphics** under CC BY-SA 4.0  

without any additional terms or conditions.
