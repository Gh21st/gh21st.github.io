# Embedded Processor on FPGA

**Solo project · CMPE 316 (Programmable Logic Devices) · Fall 2026**

[← Back to portfolio](../)

## Status

Finished. No plans to add new functionality. I need to check with the professor on whether I can upload the code.

## Media 

Nothing yet. I plan to add a video of a custom program running on the board soon.
## Overview

A soft microcontroller designed from scratch in SystemVerilog and implemented on a Digilent Nexys A7-100T (Artix-7) FPGA. It has an 8-bit datapath and 16-bit instruction words, and runs a custom 28-instruction ISA at 100 MHz.

- 5-bit opcode covering ALU operations, flag control, immediate loads, data memory and I/O access, and PC control (jump, conditional jump, call, return, halt)
- Harvard architecture with separate program and data memories and buses
- Program memory is a dual-port block RAM that can be loaded and read back over JTAG → AXI from the Vivado Tcl console, with no re-synthesis needed
- 12-state Mealy FSM control unit running the fetch-decode-execute loop
- Each module was verified with its own self-checking testbench before integration, then the full CPU was verified by running a program that covers every instruction

## Specifications

| Parameter | Value |
|---|---|
| Datapath width | 8-bit |
| Instruction width | 16-bit (one or two words per instruction) |
| Opcode width | 5-bit (28 instructions defined, 4 reserved codes decode as NOP) |
| Architecture | Harvard (separate program and data buses) |
| Register file | 16 × 8-bit general-purpose registers (R0–R15), 2 read ports, 1 write port |
| Program memory | 256 × 16-bit true dual-port block RAM |
| Program memory interface | JTAG-to-AXI master → AXI BRAM controller (Port A, 32-bit); PC fetch on Port B (16-bit) |
| Data memory | 256 × 8-bit block RAM |
| Status flags | Carry (C), Zero (Z), Negative (N) |
| Subroutines | Single-level `CALL`/`RET` via a hardware return-address register |
| Output | 8-bit I/O register, shown in binary on the 8-digit 7-segment display |
| Clock | 100 MHz (10 ns period) |
| Reset | Asynchronous, active high (BTNR) |
| Control | 12-state Mealy FSM (fetch-decode-execute) |
| Target board | Digilent Nexys A7-100T (xc7a100tcsg324-1) |
| Tools | AMD Vivado, SystemVerilog |

### Implementation Results (post-route)

| Metric | Result |
|---|---|
| Worst negative slack (setup) | +0.443 ns at 100 MHz |
| Worst hold slack | +0.022 ns |
| Timing | All user-specified constraints met |
| Slice LUTs | 3,075 (4.85%) |
| Slice registers | 2,767 (2.18%) |
| Block RAM tiles | 5.5 (4.07%) |
| DSP slices | 0 |
| Synthesis | 0 errors, 0 critical warnings |

*Resource totals include the JTAG-to-AXI master and AXI BRAM controller IP used to load program memory.*

## Architecture

```mermaid
flowchart LR
    JTAG["JTAG-to-AXI<br/>master"] -->|AXI4-Lite| BCTRL["AXI BRAM<br/>controller"]
    BCTRL -->|Port A, 32-bit| PMEM["Program memory<br/>256 × 16 BRAM"]
    PC["Program counter<br/>+ return register"] -->|address| PMEM
    PMEM -->|"inst (Port B)"| CTRL["Control unit<br/>12-state FSM"]
    PMEM -->|"immediate / jump target"| PC
    CTRL -->|"jump / call / ret / incr"| PC
    CTRL -->|"addresses, wr_en, mux_sel"| RF["Register file<br/>16 × 8"]
    RF -->|"Rd, Rr"| ALU["ALU<br/>+ C/Z/N flags"]
    CTRL -->|"opcode, valid"| ALU
    ALU -->|"flags"| CTRL
    ALU -->|"result"| WMUX(("write<br/>mux"))
    PMEM -->|"LDI immediate"| WMUX
    DMEM -->|"RD data"| WMUX
    WMUX --> RF
    RF -->|"Rr = address, Rd = data"| DMEM["Data memory<br/>256 × 8 BRAM"]
    DMEM --> IOREG["I/O register"]
    IOREG --> LED["7-segment<br/>driver"]
```

### Modules

| Module | Role |
|---|---|
| `design_1.v` | Board top level: connects the Nexys A7 pins to the CPU and 7-segment driver |
| `cpu.sv` | CPU top level: integrates every block below, plus the write-data mux, data SRAM, I/O register and debug read-back mux |
| `control.sv` | Instruction register, opcode decode and the 12-state fetch-decode-execute FSM |
| `program_counter.sv` | 8-bit PC with jump, call, return and increment, plus a single return-address register |
| `reg_file.sv` | 16 × 8-bit register file with registered inputs and two asynchronous read ports |
| `alu.sv` | 8-bit ALU with registered inputs and outputs; holds the C, Z and N flag registers |
| `led_driver.v` | Multiplexes the 8 output bits across the 8 seven-segment digits, each showing `0` or `1` |
| Vivado IP | `jtag_axi_0`, `axi_bram_ctrl_0`, `blk_mem_gen_0` (program memory) |

## Instruction Set

Instruction format: `[15:11]` opcode · `[10:8]` flag selectors (C, Z, N) · `[7:4]` Rd · `[3:0]` Rr. Two-word instructions carry an 8-bit immediate or address in bits `[7:0]` of the second word.

| Opcode | Mnemonic | Operation | Flags |
|---|---|---|---|
| `00000` | NOP | No operation | — |
| `00001` | AND | Rd ← Rd & Rr | Z, N |
| `00010` | XOR | Rd ← Rd ^ Rr | Z, N |
| `00011` | OR | Rd ← Rd \| Rr | Z, N |
| `00100` | ADC | Rd ← Rd + Rr + C | C, Z, N |
| `00101` | ADD | Rd ← Rd + Rr | C, Z, N |
| `00110` | SUBC | Rd ← Rd − Rr − C (C = borrow) | C, Z, N |
| `00111` | SUB | Rd ← Rd − Rr (C = borrow) | C, Z, N |
| `01000` | MULT | Rr:Rd ← Rd × Rr (unsigned, 16-bit result) | C, Z, N |
| `01001` | MULS | Rr:Rd ← Rd × Rr (signed, 16-bit result) | C, Z, N |
| `01010` | NEG | Rd ← −Rd (two's complement) | C, Z, N |
| `01011` | LSR | Logical shift right Rd | C, Z, N |
| `01100` | LSL | Logical shift left Rd | C, Z, N |
| `01101` | ASR | Arithmetic shift right Rd | C, Z, N |
| `01110` | ROR | Rotate right through carry | C, Z, N |
| `01111` | ROL | Rotate left through carry | C, Z, N |
| `10000` | CLF | Clear the selected flags | selected |
| `10001` | STF | Set the selected flags | selected |
| `10010` | LDI | Rd ← k (2 words) | — |
| `10011` | RD | Rd ← DataMem[Rr] | — |
| `10100` | WR | DataMem[Rr] ← Rd | — |
| `10101` | JMP | PC ← k (2 words) | — |
| `10110` | JMPC | PC ← k if any selected flag is set (2 words) | — |
| `10111` | CALL | Save return address, PC ← k (2 words) | — |
| `11000` | RET | PC ← return address | — |
| `11001` | WRIO | IO ← DataMem[Rd] | — |
| `11010` | LDIO | IO ← 8-bit immediate (bits `[7:0]`) | — |
| `11111` | BRK | Halt until reset | — |

For MULT and MULS, the low byte of the product is written to Rd and the high byte to Rr.

## Control Unit

The control unit is a 12-state Mealy FSM. Its outputs depend on both the current state and the decoded instruction, so one state such as `EXEC` or `PC_LD` serves several instruction classes.

```mermaid
stateDiagram-v2
    [*] --> WAIT1 : reset
    FETCH --> DECODE
    DECODE --> EXEC : ALU, RD, WR, WRIO, CLF/STF
    DECODE --> IMM : LDI, JMP, JMPC, CALL
    DECODE --> IO_WB : LDIO
    DECODE --> PC_LD : RET
    DECODE --> HALT : BRK
    DECODE --> WAIT2 : NOP
    EXEC --> ALU_WAIT : ALU op
    EXEC --> REG_WB : RD
    EXEC --> IO_WB : WRIO
    EXEC --> FETCH : WR, CLF, STF
    ALU_WAIT --> REG_WB
    REG_WB --> MUL_HI : MULT/MULS
    REG_WB --> WAIT2 : LDI
    REG_WB --> FETCH
    MUL_HI --> FETCH
    IO_WB --> FETCH
    IMM --> REG_WB : LDI
    IMM --> PC_LD : JMP, JMPC, CALL
    PC_LD --> WAIT1 : PC changed
    PC_LD --> WAIT2 : JMPC not taken
    WAIT1 --> WAIT2
    WAIT2 --> FETCH
    HALT --> HALT
```

| Instruction class | Clock cycles |
|---|---|
| NOP, CLF, STF, WR, LDIO | 3 |
| RD, WRIO | 4 |
| ALU ops, LDI, RET, JMPC (not taken) | 5 |
| MULT, MULS, JMP, JMPC (taken), CALL | 6 |

## Noteworthy Design Decision: Dual-Port, Mixed-Width Program Memory

Program memory is a **true dual-port block RAM with a different width on each port**. This lets a new program be loaded onto the running board without re-synthesizing the design:

- **Port A (32-bit, 128 words)** connects to a JTAG-to-AXI master through an AXI BRAM controller. From the Vivado Tcl console I can write a new program into memory, or read it back to check it, while the board is running.
- **Port B (16-bit, 256 words)** is read-only and addressed directly by the program counter, so instruction fetch never has to arbitrate with the AXI side.

Each 32-bit word on Port A holds two packed instructions (`{instr[2k+1], instr[2k]}`), and the block RAM presents them on Port B as consecutive 16-bit instructions. The program counter and control unit just see a simple 256 × 16 instruction memory.

**Trade-offs:**

- **Latency:** Block RAM has a registered read, so the instruction for a new PC value is not ready right away. The FSM has two wait states (`WAIT1`, `WAIT2`) that run after reset, after a taken jump, call or return, and after instructions that consume a second word. This costs a few cycles per instruction, but it means fetch never reads a stale instruction.
- **Resources:** The JTAG-to-AXI and AXI BRAM controller IP add logic that a plain ROM would not need, but the full design still uses under 5% of the Artix-7's LUTs.
- **Reuse:** The same Port A path let the system testbench load test programs directly into memory, which made it easy to run new test programs.

## Other Design Notes

- **Timing debug:** I traced a timing failure to an unaccounted register in the ALU module. The ALU registers both its inputs and its outputs, and the FSM's `ALU_WAIT` state is sized to match that two-stage latency exactly.
- **Two-word instructions read their operand live:** For `LDI`, `JMP`, `JMPC` and `CALL`, the second word is used straight from the program memory output in the `IMM`/`PC_LD` states instead of being latched in a second register.
- **LDIO reuses existing fields:** The `LDIO` immediate travels to the I/O register over the control unit's existing `{rd_addr, rr_addr}` outputs, so no extra datapath was needed.
- **Single-level subroutines:** `CALL` saves its return address in one dedicated register. This is technically a stack of length 1. 
- **On-board debug port:** With SW15 high, the 7-segment display shows the data memory contents at the address on SW[7:0] instead of the I/O register. This allows for easy debugging. 
- **Coding rules:** Non-blocking assignments in sequential blocks, blocking in combinational blocks, and no inferred latches, all checked in the design checklist.

## Testing and Verification

Verification was built up from the bottom. Each block had its own self-checking testbench and passed before it was integrated with the next. 

| Level | Testbench | Check Content | Result |
|---|---|---|---|
| ALU | `alu_tb.sv` | Every ALU opcode plus CLF/STF; result, C, Z and N checked after every operation, including carry-in, borrow, signed multiply and rotate-through-carry cases | All operations and all C/Z/N checks pass |
| ALU + register file | `alu_rf_wrap_tb.sv` | Z set after reset; write and read back all 16 registers; both read ports on the same and different addresses; results checked against a reference model | 44/44 checks pass |
| PC + program memory | `pc_wrap_tb.sv` | Increment through all 256 addresses; jump / conditional jump; call; return to the saved address; program memory contents at every address | 273/273 checks pass |
| Full CPU | `cpu_tb.sv` | Runs a 185-instruction coverage program (below) and checks the I/O register and 25 data memory locations through the debug read-back port | All 26 checks pass (`ALL TESTS PASS`) |
| Hardware | Nexys A7 | Bitstream loaded on the board; program results read on the 7-segment display through the SW15/SW[7:0] debug port | Bitstream generated; on-board check via debug port |

### System-Level Instruction Coverage Program

The full-CPU test runs an assembly program (`instruction_test.asm`) that exercises every instruction except `LDIO`:

- **One result per instruction:** Each tested operation writes its result to its own data memory location (0x00–0x18). After the program halts, the memory contents show which instruction failed, if any.
- **Flags tested on their own:** The pointer register is always loaded with `LDI`, which never changes the flags, so moving the pointer can't disturb a flag test. Flag-setting instructions are checked indirectly, for example `STF` sets C and an `ADC 00 + 00 + C` stores the result.
- **Backdoor program loading:** The testbench writes the assembled `.hex` file straight into program memory Port A, two instructions per 32-bit word, then hands the port back to the AXI controller.
- **State trace:** Every FSM state transition is logged to `state_log.txt`.

### Board I/O

| Signal | Pin(s) | Function |
|---|---|---|
| `CLK100MHZ` | E3 | 100 MHz system clock |
| `BTNR` | M17 | Asynchronous reset |
| `SW15` | V10 | Display select: 1 = data memory at SW[7:0], 0 = I/O register |
| `SW[7:0]` | J15, L16, M13, R15, R17, T18, U18, R13 | Data memory read-back address |
| `AN[7:0]`, `CA`–`CG`, `DP` | 7-segment display | Output byte, one bit per digit |

## What I Learned

- How to design a multi-cycle control unit around real memory latency, instead of assuming memory responds right away
- How to integrate vendor IP (JTAG-to-AXI, AXI BRAM controller, Block Memory Generator) with hand-written RTL
- How to read Vivado timing reports and trace a failing path back to a specific register
- How much verification effort self-checking, bottom-up testbenches save compared with checking waveforms by hand

## Skills

Testing and Verification · AMD Vivado · SystemVerilog · AXI · Synthesis · FPGA design
