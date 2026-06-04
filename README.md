# Digital Logic Designs & Circuit Verification

This repository contains the design blueprints, truth tables, and state reductions for core sequential logic circuits developed during my 2nd year of ECE studies.

---

## Project 1: Mod-10 Synchronous Counter Design

### Objective
To design a synchronous counter that counts sequences from `0000` (0) to `1001` (9) using JK Flip-Flops and automatically resets to `0000` on the next clock pulse.

### Design Methodology
1. **State Diagram:** Mapped out 10 distinct states.
2. **Excitation Table:** Formulated state transitions using JK Flip-Flop excitation characteristics ($J=0, K=X$, etc.).
3. **Logic Minimization:** Solved four 4-variable Karnaugh Maps (K-Maps) to derive minimal combinational logic for the inputs ($J_A, K_A, J_B, K_B \dots$).

### Optimized Logic Expressions
* **Flip-Flop A (MSB):** $J_A = B \cdot C \cdot D$, $K_A = D$
* **Flip-Flop B:** $J_B = C \cdot D$, $K_B = C \cdot D$
* **Flip-Flop C:** $J_C = A' \cdot D$, $K_C = D$
* **Flip-Flop D (LSB):** $J_D = 1$, $K_D = 1$

---

## Skills Demonstrated
* Sequential Circuit Design
* Synchronous Clock Optimization
* State Transition Minimization (K-Maps)# Mod-10 Synchronous Counter Design & Simulation

## Project Description
A complete implementation and verification of a Mod-10 (BCD) synchronous counter using JK Flip-Flops. This project demonstrates state reduction, excitation tables, and clock synchronization principles.

## Features
* State transition design from 0000 to 1001.
* Minimal logic implementation derived via K-Maps.
* Simulated and verified logic accuracy.

## Technologies Used
* Digital Logic Design Concepts
* Logisim / Multisim (or your specific simulation tool)# Java-programming-challenges
A collection of advanced engineering problems and logic designs implemented in Java
