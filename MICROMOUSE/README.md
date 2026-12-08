# Micromouse Robot

**Team project (Lead) · UMBC IEEE · Fall 2026 – Present**

[← Back to portfolio](../)

## Status 

In-Progress. Currently finalizing part list and schematic. Code will be private until competition. 

| Area | State |
|---|---|
| Parts list & schematic | Being finalized (KiCad) |
| PCB / chassis layout | Next, once the schematic is frozen |
| Firmware architecture | Core structure written: boot, menu, run sequence, core-to-core messaging |
| Maze solving | Running in the simulator |
| Hardware drivers & motion control | Planned for when boards arrive |

## Overview

Leading a team of 4 undergraduates building an autonomous maze-solving robot for the **IEEE SAC 2027** Micromouse competition.

I'm personally responsible for the high-level FreeRTOS software design, the parts list and the schematic. I am working collaboratively on the PCB design and testing.

### What is Micromouse?

A Micromouse is a small, fully autonomous robot that has to find its way from a corner of a 16×16 maze to the goal in the center. Nobody controls it during the run, and it doesn't know the maze ahead of time. It first explores to map the walls, then uses that map for the fastest run it can make to the center. The score is based on that fastest time.

## Media

> **Coming eventually.** PCB and Schematic design, video of bot

- **Presentation: ieee_micromouse_presentation** slides covering the project goals, the hardware and software design, and the team's progress. *[Presentation](ieee_micromouse_presentation.pdf)*
- **Simulator demo video:** a recording of the maze-solving code running in the IEEE UCLA Micromouse simulator, showing the mouse exploring an unknown maze, building its wall map, and then making its fast run to the center. *[Video](micromouse_simulator_working.mp4)*

## Specifications

| Component | Detail |
|---|---|
| Controller | NodeMCU-32S (ESP32-WROOM-32 module) |
| RTOS | ESP-IDF FreeRTOS |
| Software | Multi-threaded, with tasks pinned to specific cores |
| Debug link | Bluetooth |
| Mechanical | PCB-as-chassis |
| Tools | KiCad, ESP-IDF |

### Why the ESP32?

The ESP32 has two cores, so the slow, heavy work (maze solving) and the time-critical work (motor and sensor control) can each run on their own core without slowing each other down. The Chip has extensive documentation and its own FreeRTOS implementation with multi-core support. It also has hardware pulse counters for reading wheel encoders, PWM for the motors, ADCs for the IR wall sensors, and built-in Bluetooth for wireless debugging. The chip was also available in the lab so it was an easy choice. 

## Architecture

- **Core 0:** Boot setup and the maze pathfinding algorithm.
- **Core 1:** Peripheral control; executes movement instructions sent from Core 0.
- **Inter-task communication:** A FreeRTOS queue carries movement instructions between cores, which avoids atomicity problems when reading and writing multi-bit instructions.
- **Power safety:** A voltage divider from the battery to an ESP32 I/O pin detects a near-dead battery and triggers an emergency shutdown.

### Software layers

The firmware is split into layers so each piece can be written and tested on its own:

| Layer | Core | Role |
|---|---|---|
| Boot & supervisor | 0 | Starts the hardware in a safe state, runs a self-test, and handles the button/LED menu |
| Run sequence | 0 | Decides what to do: explore, return to start, then make the fast run |
| Maze | 0 | Stores the wall map and runs the flood-fill pathfinding |
| Movement API | 0 | Turns "move forward / turn left" into commands for Core 1 |
| Control loop | 1 | Runs at a fixed 1 kHz rate and is the only task that touches the sensors and motors |
| Motion | 1 | Speed profiles, PID control, and wall-following corrections |
| Hardware layer | 1 | Low-level drivers for the motors, encoders, IR sensors, gyro, buttons, and LEDs |

Because only the control loop on Core 1 touches the hardware, two tasks never fight over the same peripheral. Core 0 sends movement commands over one queue and gets "done" or "fault" replies back over another.

### Same code on the simulator and the robot

The maze-solving code is written against the same movement interface the simulator uses (move forward, turn, read walls). On the robot, those calls send commands to Core 1. In the simulator, they control the simulated mouse. This means the exact pathfinding code tested in the simulator is the code that runs on the robot.

### Run flow

1. **Power on:** motors are disabled and PWM outputs are set to zero before anything else starts.
2. **Self-test:** the gyro and battery voltage are checked. If either fails, the mouse stops and flashes an error code on its LEDs.
3. **Menu:** one button picks the exploration time limit (shown on two LEDs), and the other button starts the run.
4. **Explore:** the mouse maps the maze at a safe search speed until it has a path to the goal or the time limit runs out.
5. **Fast run:** the mouse uses the map to drive the best path to the center at a much higher speed.
6. **Faults:** a low battery or motion fault stops the motors and shows a distinct LED blink pattern. During a run, a button acts as a reset, so the mouse can be picked up and put back at the start. The maze map is kept in memory between runs.

## Testing & Debug

- Each component of the embedded stack is tested in isolation.
- Peripheral control code is verified on the bench: multimeters for the IR sensors, oscilloscopes for the PWM motor signals, and a function generator to emulate encoder signals.
- Maze-solving code is tested separately in the IEEE UCLA Micromouse simulator. This tests our speed and exploration runs directly through calling the simulator's API.
- Bluetooth is used to stream variables during debug runs, possibly either using preemption to interrupt control or being called for this purpose.


## Planned Work

- Position recovery algorithms to correct for drift caused by wheel slippage.
- Finish the schematic and lay out the PCB, which will also serve as the chassis.
- Write the real hardware drivers and motion control (speed profiles and PID) once the boards are built.
- Tune sensors and speeds on a practice maze ahead of the competition.
- PCB and Schematic Design 

## Skills

Embedded C · FreeRTOS (multi-core task design, queues) · ESP-IDF · KiCad schematic and PCB design · Control systems · Graph search / pathfinding · Bench testing with lab equipment · Technical team leadership