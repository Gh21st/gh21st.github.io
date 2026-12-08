# Embedded Processor on FPGA

**Solo project · CMPE 316 (Programmable Logic Devices) · Fall 2026**

[← Back to portfolio](../)

## Status 

Finished. No plans to add new functionality. I need to check with the professor on whether I can upload the code. 

## Overview

A 16-bit soft microcontroller designed in SystemVerilog and implemented on a Digilent Nexys A7 (Artix-7) FPGA.

- 5-bit opcode supporting ALU operations, PC control with subroutine and jump capability, and separate memory and I/O operations
- Harvard architecture with separate program and data buses
- Program memory interfaced over AXI
- Each module verified with its own testbench before integration

## Specifications

| Parameter | Value |
|---|---|
| Data width | 16-bit |
| Opcode width | 5-bit |
| Architecture | Harvard (separate program and data buses) |
| Program memory interface | AXI |
| Clock | 100 MHz |
| Reset | Asynchronous |
| Control | 12-state Mealy FSM (fetch-decode-execute) |
| Target board | Digilent Nexys A7 (Artix-7) |
| Tools | AMD Vivado, SystemVerilog |

## Design Notes

- **Control unit:** Built a 12-state Mealy FSM to run the fetch-decode-execute loop.
- **Timing debug:** Traced a timing failure to an extra register in the ALU module.
- **Verification:** Every module was tested in isolation with a testbench before system integration.
