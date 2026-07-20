# Binary-Coded-Decimal-BCD-to-7-Segment-Display-Driver-Circuit

This repository contains the design, implementation, and documentation for a hardware-based digital circuit that converts a 4-bit Binary Coded Decimal (BCD) input into a human-readable numeric digit (0–9) on a 7-segment common cathode display. 

The system relies entirely on discrete combinational logic gate ICs on a breadboard, demonstrating foundational digital system principles without the use of microcontrollers or programmable devices.

---

## 📌 Project Overview
* **Objective:** Map 4-bit binary inputs (representing 0–9) to specific high/low output pins matching the segments of a standard 7-segment display.
* **Academic Context:** Developed as part of the **CSE345: Operating System** course (Spring 2025, Section 01).
* **Course Instructor:** Dr. Md Sawkat Ali, Associate Professor, Department of Computer Science and Engineering.
* **Contributors:** 
  * Md Sarafat Alam Mozumder (ID: 2022-3-60-061)
  * Sadia Islam Dia (ID: 2022-3-60-062)
* **Date of Submission:** May 20, 2025

---

## 🛠️ Component List
* **Breadboard** & connecting jumper wires
* **Power Supply:** 9V Battery with Clip Connector
* **Input Stage:** BCD input circuit (manual switches / digital counter representing lines D, C, B, A)
* **Logic Gate Array:** 7400-series logic ICs (AND, OR, NOT, etc.)
* **Display Component:** 7-Segment Common Cathode Display
* **Current Limiting:** Resistors (e.g., $270\Omega$) for segment protection

---

## ⚙️ Working Principle & Logic Design

A 4-bit input ($D, C, B, A$) provides 16 possible states. Values from `0000` to `1001` map directly to decimal digits $0-9$. Inputs from `1010` through `1111` are treated as **Don't Care (X)** conditions, allowing for optimized Boolean expressions via Karnaugh Map (K-map) simplification.

### Truth Table
| Digit | D | C | B | A | a | b | c | d | e | f | g |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|  **0**  | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 0 |
|  **1**  | 0 | 0 | 0 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
|  **2**  | 0 | 0 | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 |
|  **3**  | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 |
|  **4**  | 0 | 1 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 |
|  **5**  | 0 | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 1 |
|  **6**  | 0 | 1 | 1 | 0 | 1 | 0 | 1 | 1 | 1 | 1 | 1 |
|  **7**  | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
|  **8**  | 1 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
|  **9**  | 1 | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 |

---

## 📂 Repository Contents
* `BCD to 7-segment report.pdf` - Complete project documentation detailing K-maps, Boolean simplification equations, and conclusions.
* `BCD to 7-segment using decoder.jpeg` - High-resolution static image of the fully wired breadboard hardware displaying an output (e.g., the number `9`).
* `BCD to 7-segment using decoder.mp4` - Video demonstration verifying the real-time operation of the circuit across the full 0–9 digit scope.

---

## 🚀 Applications
The discrete logic framework established in this project is fundamental to:
1. **Digital Timekeeping:** Converting binary timestamp counters inside computerized clocks to readable matrix segments.
2. **Measurement Displays:** Formatting numerical readouts in basic calculators, digital voltmeters, ammeters, and frequency meters.
3. **Hardware Counter Modules:** Visually outputting industrial step counts or timers.
