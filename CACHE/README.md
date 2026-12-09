# Layout Level Cache

**Solo project · CMPE 640 (Custom VLSI Design, graduate) · Fall 2026**

[← Back to portfolio](../)

## Status 

Finished. I need to check with professor on whether I can upload the code and diagrams. May add full read miss functionality at a later date. After learning about gate sizing and non-cmos architecture I very much want to either redo some of the logic or implement this for future projects.

## Overview

A 2-way set-associative cache with an LRU replacement scheme, designed and tested in structural VHDL, then taken to full custom layout in Cadence Virtuoso and verified with DRC and LVS.

## Specifications

| Parameter | Value |
|---|---|
| Organization | 2-way set-associative |
| Replacement policy | LRU |
| Cache size | 32 bytes |
| Clock | 10 MHz |
| Reset | Asynchronous |
| Read hit | 2 cycles |
| Write hit / write miss | 3 cycles |
| Read miss | 19 cycles |
| Control | 13-state Mealy FSM with 3-bit timer |
| Tools | Structural VHDL, Cadence Virtuoso, DRC, LVS |

## Design Notes

- **FSM redesign:** The original controller was a 19-state Moore machine. Moving to a Mealy design let outputs depend on clocked internal signals, cutting it to 13 states and reducing control logic by ~30%.
- **Timing:** A 3-bit timer in the controller sequences multi-cycle operations such as the read miss.
- **Layout:** Hierarchical design mixing standard CMOS and pass-transistor logic; all routing done by hand.
- **Verification:** Functional testing in VHDL, then physical verification with DRC and LVS.
