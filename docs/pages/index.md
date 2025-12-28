[![en](https://img.shields.io/badge/lang-en-blue.svg)](index.md)
[![de](https://img.shields.io/badge/lang-de-blue.svg)](index.de.md)

# Hakkā Board – Assembly Guide

## About the Board

The **Hakkaa Board** is a **Persistence of Vision (POV)** kit based on a powerful
**ESP32-C3** microcontroller (RISC-V architecture) with integrated **WiFi** and **Bluetooth**,
8 LEDs, and a shake sensor.

**While the board is being moved**, the LEDs are switched on and off very rapidly.
Due to the persistence of human vision and the afterimage effect, text or images
appear to float in mid-air.

The board can do much more – we are excited to see what you will create with it.

---

## Notes on SMD Soldering

SMD soldering is not significantly more difficult than soldering through-hole components.
This is especially true when the components are not very small, as is the case with the
Hakkaa board.

A short SMD soldering guide with the most important points is printed directly on the PCB.
If you have never soldered before and feel unsure, you can always watch a SMD soldering tutorial 
 on the internet.

---

## Recommended Soldering Order

### 1. C1 – 100 nF  
**Decoupling capacitor**  
Stabilizes the supply voltage and serves as a short-term energy source during moments of
high current demand.

![C1](assets/C1.png)

---

### 2. C2 – 47 µF  
**Decoupling capacitor**  
Stabilizes the supply voltage and serves as a short-term energy source during moments of
high current demand.

Note: the C1 and C2 can be switched around, they are in parallel and so their order doesn't matter.

![C2](assets/C2.png)

---

### 3. R1 – R8 – 1 kΩ  
**Current-limiting resistors for LEDs**  
They limit the current through the LEDs and determine their brightness.

![R1-R8](assets/R1R8.png)

---

### 4. D1 – D8 – LEDs  

**Light-Emitting Diodes (LEDs)** are semiconductor devices that emit light when current
flows through them.

Like all diodes, LEDs only allow current to flow in one direction and must therefore be
installed with the correct polarity.

![LED Polarity](assets/polarity.png)  

Note: If you are at 39C3 the side with the shorter gap should be to the right hand side.
      You can test this with a multimeter to ensure red (vcc) on the right and black (ground)
      on the left lights up the LED.

The PCB has a white marking indicating where the larger metal pad of the LED must be placed.
On this board, the LEDs are mounted **upside down**, which makes soldering slightly more
challenging.

This creates a small gap between the PCB pad and the LED pad that must be bridged with
sufficient solder. Be careful not to overheat the LED, as the housing can melt and damage
the component.

For this reason, the kit includes two spare LEDs.

![LED1–LED8](assets/LED1LED8.png)

---

### 5. U1 – ESP32-C3  
**Microcontroller module**  

A compact module containing the processor and memory that controls the board.

⚠️ The **USB-C connector must face outward**.

![U1](assets/U1.png)

---

### 6. U2 – Shake Sensor  

Acts like a switch that is triggered by sideways movement.

A pull-up resistor inside the microcontroller ensures that the input pin connected to the
shake sensor remains at a defined voltage. This suppresses external interference signals.
The pull-up resistor must be enabled in software.

![U2](assets/U2.png)

---

### 7. SW – Push Button  

A mechanical switch that closes the circuit for as long as it is pressed.

A pull-up resistor inside the microcontroller ensures that the input pin connected to the
button remains at a defined voltage. This suppresses external interference signals.
The pull-up resistor must be enabled in software.

![SW](assets/SW.png)

---

### 8. BT1 – Battery Holder  

Holds **three AAA batteries** connected in series.
Each battery provides 1.5 V, resulting in a total supply voltage of **4.5 V**.

Shorten the cables to the correct length with wire cutters and solder them on. It helps to tin the stripped cable ends beforehand. When soldering the cables, pay attention to the polarity. The red cable is the positive pole and the black cable is the negative pole.
Once the cables are correctly positioned, you should secure the battery holder with double-sided sticky tape.

⚠️ **Important:**  
If the microcontroller board is powered via USB, **at least one battery must be removed**
to prevent overheating. Otherwise, batteries may leak or even explode.

![BT](assets/BT.png)


## Putting the Board into Operation

Congratulations! You have finished soldering the Hakkā Board.

Before connecting the board to a computer, carefully inspect the entire PCB. Check that all components are properly soldered and that there are neither missing nor excessive solder joints. Pay special attention to adjacent pins and pads: make sure they are not accidentally connected by solder bridges and that there are no loose solder droplets on the board. Any such issues could cause short circuits and must be corrected before the first power-up.

Now connect the board to a USB power supply.  
The power LED on the microcontroller module should light up.

If the LED does **not** turn on, or if the board becomes warm or smoke appears, immediately disconnect the power. This indicates a possible short circuit that could damage the board or the power supply. (Most good power supplies will limit the current or shut down automatically, which is normal in this situation.)

If the LED does not light up, visually inspect the board again for solder bridges or incorrect connections. Using a multimeter can also help identify problems. If needed, seek assistance or consult general hardware troubleshooting guides.

If the LED lights up normally, you can now connect the board to your computer.  
The next step is to install the firmware and verify the correct operation of all components using the **End-of-Line (EOL) test**.

To proceed, follow the instructions in the firmware repository:

https://github.com/hakkaatachi/hakkaa-firmware
