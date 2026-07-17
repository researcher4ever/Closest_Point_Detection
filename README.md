# EEPROM-Based Closest Point Detection System

## Overview

The **EEPROM-Based Closest Point Detection System** is a digital hardware project implemented entirely in **Proteus Design Suite**. The system reads a set of 2D points stored in an EEPROM and determines the pair of points with the minimum Euclidean distance. In cases where multiple pairs have the same minimum distance, a custom metric is computed to select the optimal pair.

Unlike software implementations, this project performs all computations using **digital logic hardware**, including logic gates, counters, comparators, adders, shift registers, multiplexers, and EEPROM memory, without the use of any microcontroller or processor.

This project demonstrates digital system design, modular hardware development, memory interfacing, and sequential control logic.

---

## Features

- Reads point coordinates directly from EEPROM memory.
- Iterates through all unique pairs of points.
- Computes the squared Euclidean distance between each pair.
- Detects the pair with the minimum distance.
- Uses a custom metric as a tie-breaker when distances are equal.
- Displays the final result on dual 7-segment displays.
- Eliminates redundant comparisons using hardware logic.
- Built entirely using digital components in Proteus.

---

## Hardware Modules

The design consists of the following reusable hardware modules:

- Half Adder
- Full Adder
- 4×4 Binary Multiplier
- Divider Circuit (Repeated Subtraction)
- Binary-to-BCD Converter
- EEPROM Interface
- Address Counters
- Comparators
- Shift Registers
- Point Storage Registers
- Distance Calculation Unit
- Metric Calculation Unit
- 7-Segment Display Driver

---

## Working Principle

1. The first EEPROM address stores the total number of points.
2. Point coordinates are read sequentially from EEPROM.
3. Two hardware counters generate all valid point pairs.
4. The coordinates of each pair are loaded into registers.
5. The squared Euclidean distance is computed using dedicated arithmetic modules.
6. If the computed distance is smaller than the stored minimum, the result is updated.
7. If two pairs have the same minimum distance, a custom metric is calculated and compared.
8. The selected result is converted into BCD and displayed on dual 7-segment displays.

---

## Components Used

Major components used in the implementation include:

- EEPROM (2732)
- 74161 Synchronous Counters
- 74283 4-Bit Binary Adders
- 7485 Magnitude Comparators
- 74179 Shift Registers
- 74157 Multiplexers
- 7474 D Flip-Flops
- AND, OR, XOR, NOT, and NOR Logic Gates
- Clock Generator
- Dual 7-Segment Displays

---

## Software Used

- Proteus Design Suite

---

## Project Structure

```text
├── README.md
├── EEPROM-Based Closest Point Detection System.pdsprj
├── Project Report.docx
├── Bill Of Materials.pdf
```

---

## Design Highlights

- Fully hardware-based implementation with no software computation.
- Modular architecture using reusable digital building blocks.
- EEPROM-based storage and retrieval of coordinate data.
- Hierarchical circuit design for improved scalability.
- Sequential control using counters and registers.
- Optimized logic to avoid duplicate point comparisons.
- Real-time output through 7-segment displays.

---

## Skills Demonstrated

- Digital Logic Design
- Combinational and Sequential Circuit Design
- Digital Arithmetic Circuits
- Memory Interfacing
- Hardware Optimization
- Modular Circuit Design
- Proteus Simulation and Verification

---

## Simulation

The entire system was designed, simulated, and verified in **Proteus Design Suite**. The simulation validates the hardware logic for reading point data from EEPROM, computing distances, selecting the optimal point pair, and displaying the final output on 7-segment displays.

---

## Authors

- Akash R
- Amruta Valli Musti

---

## License

This project is intended for educational, research, and portfolio purposes.
