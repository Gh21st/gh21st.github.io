# Layout Level Cache

**Solo project · CMPE 640 (Custom VLSI Design, graduate) · Fall 2026**

[← Back to portfolio](../)

## Status 

Finished. I need to check with professor on whether I can upload the code and diagrams. May add full read miss functionality at a later date or redesign the cache block as the current hierarchy is not intuitive for a LRU scheme. After learning about gate sizing and non-cmos architecture I very much want to either redo some of the logic.


## Overview

A 2-way set-associative cache with an LRU replacement scheme, designed and tested in structural VHDL, then taken to full custom layout in Cadence Virtuoso and verified with DRC and LVS.

Every module above the leaf cells is structural VHDL built only from port-mapped gates, so the design imports directly into Cadence as a schematic hierarchy. The leaf cells (inverter, transmission gate, NAND/NOR/AND/OR, weak keeper inverter) were drawn by hand at the transistor level.

## Media 

Simulation waveforms of the structural VHDL, captured in Vivado xsim.

### Full chip

![Full chip simulation waveform](chip_test_waveform.png)

The top-level chip running the course stimulus. The CPU side issues reads and writes over `cpu_add`/`cpu_data` with `start` and `cpu_rd_wrn`, and `busy` stays high while each request is serviced. On a read miss, `mem_en` pulses, the block address appears on `mem_add`, and four bytes come back on `mem_data` before the requested byte is driven onto `cpu_data`.

### Controller

![Controller testbench waveform](controller_tb_waveform.png)

The 13-state controller on its own, stepped through a write miss, write hit, read hit and read miss. `state[12:0]` is the one-hot state vector. During the read miss, the 3-bit timer (`cnt`) counts out the memory wait, then `fill`, `data_sel` and four `cache_we` pulses write the incoming bytes into the block while `byte_sel` steps through 1, 2, 3, 0.

### Cache block

![Cache block testbench waveform](cache_block_tb_waveform.png)

The 2-way storage array with tag compare and LRU. `0x22` is written to address `0x05` and read back, then `0x66` is written to `0x15`, which maps to the same set with a different tag. LRU sends the second write to the other way, so both reads that follow hit: `0x15` returns `0x66` and `0x05` still returns `0x22`.

## Specifications

| Parameter | Value |
|---|---|
| Organization | 2-way set-associative |
| Replacement policy | LRU (one bit per set) |
| Write miss policy | No write-allocate |
| Cache size | 32 bytes (2 ways × 4 sets × 4-byte blocks) |
| Address | 6 bits: 2-bit tag, 2-bit set index, 2-bit byte offset |
| Data width | 8 bits (CPU and memory) |
| Clock | 10 MHz, state changes on the falling edge |
| Reset | Asynchronous, active high at the pin |
| Read hit | 2 cycles |
| Write hit / write miss | 3 cycles |
| Read miss | 19 cycles (4-byte block fill from memory) |
| Control | 13-state Mealy FSM with 3-bit timer |
| Tools | Structural VHDL, Vivado xsim, Cadence Virtuoso, DRC, LVS |

## Architecture

| Block | Function |
|---|---|
| Controller | One-hot FSM (next-state logic, state register, 3-bit timer) that drives every control signal on the chip |
| Cache block | Two direct-mapped ways, a tag comparator per way for hit detection, and the per-set LRU bits |
| Cache way | 4 blocks × 4 bytes of latch-based storage, with a 2-bit tag and a valid bit per block |
| Address / data registers | Capture the CPU request on the falling edge that sees `start` and hold it for the whole operation |
| Data-select mux | Picks the cache write data: CPU data on a write hit, memory data during a read-miss fill |
| Byte-offset mux | Picks the byte offset: the CPU's offset, or the controller's `byte_sel` during a fill |
| Output register | Holds the byte returned to the CPU and drives `cpu_data` through a tri-state buffer |

## State Machine

The controller is one-hot: each of the 13 states has its own flip-flop, so next-state logic for each state is a short AND/OR of the current state and the inputs (`start`, `rw`, `hit`, timer count). Most control outputs are the OR of the next-state bits that assert them, registered on the same edge as the state, so they come out glitch-free. The exceptions are the Mealy outputs: the address and data register loads (`addr_le = OFF · start`, `data_le = OFF · start · !rw`) are gated directly from the inputs. That lets the CPU request be captured on the same edge that leaves OFF, without spending a dedicated capture state.

```mermaid
stateDiagram-v2
    [*] --> OFF
    OFF --> OFF: start=0
    OFF --> WRITE: start=1, rw=0
    OFF --> READ: start=1, rw=1
    WRITE --> WRITE_MISS: hit=0
    WRITE --> WRITE_HIT: hit=1
    WRITE_MISS --> OFF
    WRITE_HIT --> OFF
    READ --> READ_HIT: hit=1
    READ --> READ_MISS: hit=0
    READ_HIT --> OFF
    READ_MISS --> WAIT
    WAIT --> WAIT: cnt≠5
    WAIT --> PREP: cnt=5
    PREP --> LOAD
    LOAD --> HOLD
    HOLD --> LOAD: cnt≠3
    HOLD --> LOAD_DONE: cnt=3
    LOAD_DONE --> READ_MISS_FINAL
    READ_MISS_FINAL --> OFF
```

| State | What happens | Outputs asserted |
|---|---|---|
| OFF | Idle. Latches the CPU address (and data on a write) when `start` arrives | — |
| WRITE | Tag compare for a write | `busy` |
| WRITE_MISS | No matching tag, so nothing is written | `busy` |
| WRITE_HIT | Writes the CPU byte into the way that hit, updates LRU | `busy`, `lru_we`, cache write |
| READ | Tag compare for a read | `busy` |
| READ_HIT | Drives the cached byte to the CPU, updates LRU | `cd_oe`, `lru_we` |
| READ_MISS | Sends the block address to memory, resets the timer | `busy`, `mem_en`, `ma_oe`, `cnt_rst` |
| WAIT | Counts out the memory latency with the timer | `busy`, `cnt_en` |
| PREP | Selects the LRU way and resets the timer for the fill | `busy`, `fill`, `cnt_rst` |
| LOAD | Writes one memory byte into the LRU way; the first LOAD also writes the tag and valid bit | `busy`, `fill`, `data_sel`, `cache_we` (`tag_we` on byte 0) |
| HOLD | Advances the timer to the next byte | `busy`, `fill`, `data_sel`, `cnt_en` |
| LOAD_DONE | Extra cycle after the last byte | `busy` |
| READ_MISS_FINAL | Drives the requested byte to the CPU, updates LRU | `cd_oe`, `lru_we` |

A read miss runs: start → READ_MISS → 6 × WAIT → PREP → 4 × (LOAD, HOLD) → LOAD_DONE → READ_MISS_FINAL, for 19 cycles in total. The timer does two jobs: it counts the memory latency in WAIT, then its low two bits become `byte_sel`, the byte offset for each fill write.

## Design Decisions

- **FSM redesign:** The original controller was a 19-state Moore machine. Moving to a Mealy design let the request-capture outputs respond to `start` in the same cycle instead of waiting for a dedicated state, and adding a 3-bit timer let the memory wait and the 4-byte fill loop in a few states instead of needing one state per cycle. Together these cut the controller to 13 states and reduced control logic by ~30%.
- **One-hot encoding:** One flip-flop per state costs a few more flip-flops than a binary encoding, but each next-state equation is only one or two gates deep and needs no state decoder. That kept the hand-drawn control logic small and easy to route.
- **Timer reuse:** The 3-bit timer counts the memory wait and then indexes the four bytes of the fill, so the read miss needs no separate byte counter or extra states per byte.
- **LOAD/HOLD alternation:** Each fill byte gets a write cycle and a hold cycle, so memory data and the byte offset settle before the next write starts.
- **Opposite-edge write strobes:** The state register changes on the falling clock edge, and the cache and tag write enables are re-timed through rising-edge flip-flops. This keeps each write pulse inside the window where address and data are stable.
- **LRU in the datapath:** The controller only reports when a way was used (`lru_we`) and when to pick the replacement way (`fill`). The cache block keeps one LRU bit per set and flips it to the way that was not used.
- **Latch-based storage:** Cache bytes, tags and valid bits are D latches: a transmission gate writes the storage node and a weak inverter holds it, with an active-low clear. Each bit is half the size of a master/slave flip-flop.
- **Glitch-free gated clocks:** The CPU registers gate their clock with an enable that is latched while the clock is high, so the gated clock cannot glitch.
- **Pass-transistor muxes and tri-states:** Every 2:1 mux and output enable uses transmission gates rather than static CMOS gates, which cuts transistor count across the 8-bit datapath.
- **Import-friendly VHDL:** No literals, concatenation or signal assignments in structural architectures. Constants tie to `Vdd`/`Gnd` ports and feedback paths use explicit ports, so the netlist maps cleanly onto Cadence schematics with no pass-through cells.

## Verification

- **Functional:** Unit testbenches for the controller and cache block, then the full chip against the course stimulus, all in structural VHDL (waveforms above).
- **Physical:** Full custom layout in Cadence Virtuoso, clean on DRC and LVS against the imported schematic.
- **Layout:** Hierarchical design mixing standard CMOS and pass-transistor logic; all routing done by hand.

## Skills

VHDL · Cadence Virtuoso Layout · Cadence xrun, simVision · Routing and Planning · Digital Design
