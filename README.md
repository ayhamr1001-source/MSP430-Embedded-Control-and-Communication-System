<div align="center">

# 🎛️ Real-Time Stepper-Motor Control System
### Joystick · UART · Interrupt-Driven FSM · Script Engine

*Digital Computer Structure (361-1-4191) — Ben-Gurion University of the Negev*

![C](https://img.shields.io/badge/Firmware-C-blue?style=for-the-badge)
![MSP430](https://img.shields.io/badge/MCU-TI%20MSP430-red?style=for-the-badge)
![CCS](https://img.shields.io/badge/IDE-Code%20Composer%20Studio-orange?style=for-the-badge)
![UART](https://img.shields.io/badge/Link-RS--232%20%7C%209600%208N1-green?style=for-the-badge)
![Real-Time](https://img.shields.io/badge/Timing-Hard%20Real--Time-critical?style=for-the-badge)

</div>

---

## 📖 Overview

A control system for a **stepper-motor–based machine** that can be driven in two ways:

- **Manually**, with an analog **joystick**, and
- **Remotely**, from a **PC GUI** over an asynchronous serial (RS-232) link.

The emphasis is on **high performance under hard real-time constraints** and **high positioning accuracy**. The firmware is an **interrupt-driven, event-based real-time system** running on an MSP430 microcontroller; the PC hosts a GUI used to set parameters, send commands and script files, and display results.

---

## ✨ Features at a glance

| # | Mode | Weight | What it does |
|---|------|:------:|--------------|
| 1 | **Manual motor control** | 35% | Joystick sets the motor pointer's angle dynamically over a full **360°**, with step rate adjustable between **5 Hz and 50 Hz** |
| 2 | **Joystick PC painter** | 30% | The joystick acts as a pencil on the PC screen; pressing it cycles **Draw → Erase → Neutral** |
| 3 | **Stepper-motor calibration** | 5% | Measures the real number of steps per revolution and the actual step angle **φ** of this specific motor |
| 4 | **Script mode** | 30% | Runs high-level command scripts stored in the MCU's **Flash** (up to **3 files**), selected from the PC menu |

---

## 🧱 Architecture

### Software design rules

- **Simple FSM paradigm** — each system state's code runs in response to a **UART RX interrupt** coming from the PC (classified as *Command* or *Data*)
- **Layered abstraction** — application / FSM → API → HAL → **BSP**; portable across the MSP430 family by swapping **only the BSP layer**
- **No busy-wait delays** — polling delays are forbidden except for push-button debounce inside the ISR
- **Starts asleep** — after RESET, the MCU enters a low-power sleep state; RESET is used only to initialize the system
- **Controlled only through the PC link and the joystick** — no switches, push-buttons, or keypad
- **All script files live in Flash only** (RAM is too small to hold them)
- **Developed in CCS** (Eclipse-based IDE)

### High-level state machine

```mermaid
stateDiagram-v2
    [*] --> Sleep: RESET
    Sleep --> Manual: RX cmd — manual control
    Sleep --> Painter: RX cmd — painter
    Sleep --> Calibration: RX cmd — calibrate
    Sleep --> Script: RX cmd — run script
    Manual --> Sleep: RX cmd — stop
    Painter --> Sleep: RX cmd — stop
    Calibration --> Sleep: RX cmd — finish
    Script --> Sleep: script ends / sleep opcode
```

> Simplified view — the full detailed FSM is part of the pre-lab design report.

---

## 🔌 Hardware

### Analog joystick

The joystick outputs two analog voltages, `Vrx` and `Vry`, that are sampled by the MCU's ADC:

| Stick position | Output voltage |
|----------------|----------------|
| Centered (not tilted) | `Vcc / 2 = 3.3 V / 2 = 1.65 V` |
| Tilted toward **+x / +y** | rises proportionally within **1.65 V → 3.3 V** |
| Tilted toward **−x / −y** | falls proportionally within **1.65 V → 0 V** |

A push on the stick head (`PB`) is used by the painter to change drawing mode.

<p align="center">
  <img src="assets/joystick.png" width="620" alt="Analog joystick module with axis directions and pin labels"><br>
  <em>Analog joystick — axis directions and pin-out (GND, 3.3 V, X axis, Y axis, push-button).</em>
</p>

### Stepper motor and driver board

A **28BYJ-48** stepper motor is driven through an interface board that sits between the low-power MCU and the higher-power motor load. The MCU drives the four phase inputs (`Phase_A … Phase_D`); the board needs a 5 V supply.

<p align="center">
  <img src="assets/stepper-motor-28byj-48.png" width="330" alt="28BYJ-48 stepper motor with driver board">
  &nbsp;&nbsp;
  <img src="assets/stepper-driver-board.png" width="400" alt="Driver board pin-out with phase inputs, 5V and GND">
  <br>
  <em>28BYJ-48 stepper motor with its driver board, and the board's pin-out (MCU phase inputs, step-indicator LEDs, motor connector, 5 V / GND).</em>
</p>

---

## ⚙️ Driving the motor

The motor turns by one **step angle φ** per iteration of the drive sequence (nominally **φ = 0.088°**). Running the sequence cyclically produces continuous rotation; the **rate of change (5 – 50 Hz)** sets the rotation speed.

### Full-step, clockwise

Each of the four phases is energized in turn. Repeating the table cyclically gives continuous clockwise motion.

<p align="center">
  <img src="assets/full-step-sequence.png" width="700" alt="Full-step clockwise drive table and waveforms for Phase A to D"><br>
  <em>Full-step drive sequence and the corresponding phase waveforms. (Table header, in Hebrew: “interface-card pin connected to the MCU”.)</em>
</p>

### Full-step, counter-clockwise

Apply the same table in **reverse order**.

<p align="center">
  <img src="assets/ccw-step-sequence.png" width="430" alt="Full-step counter-clockwise drive table"><br>
  <em>Counter-clockwise sequence.</em>
</p>

### Half-step

Half-stepping uses an 8-state sequence for **φ / 2** resolution (applied in reverse order for the opposite direction).

<p align="center">
  <img src="assets/half-step-sequence.png" width="640" alt="Half-step drive table with 8 states"><br>
  <em>Half-step drive sequence.</em>
</p>

---

## 📐 Calibration

Open-loop control means the **real** step angle differs slightly from motor to motor, so every unit must be calibrated:

1. The user commands **continuous rotation** from the PC menu at a speed slow enough to see the pointer pass the **black calibration mark** (the zero-angle reference).
2. The firmware keeps a step **counter**: it resets to zero when the rotation starts and stops counting when the user ends it after exactly one full revolution.
3. The PC displays the **steps per revolution** and the computed step angle:

```
φ = 360° / (steps counted in one full revolution)
```

> Because the system is open-loop, the pointer must also be **homed to angle zero** (via a user prompt) before manual joystick control begins.

---

## 🎨 Joystick painter

The joystick moves a "pencil tip" on the PC screen. Pressing the stick head cycles through three modes:

| Mode | Behavior |
|------|----------|
| ✏️ **Draw** | Moving the stick paints |
| 🧽 **Erase** | Moving the stick erases |
| 🎯 **Neutral** | Moves the cursor without changing the canvas |

Latency between stick movement and cursor movement is the key design metric; the benchmark is the ability to draw clean, symmetric geometric shapes.

---

## 📜 Script mode

The PC sends a text script to the MCU **character by character** over UART. The MCU stores it in **Flash** (up to **three files**), acknowledges to the PC, and begins executing it. The user can choose which stored script to run, independent of the other modes.

**Storage model.** A file is a contiguous run of characters that starts at a file pointer and ends with an `EOF` character. A `struct` manages the Flash file system with at least:

- the number of files currently stored
- an array of pointers to the file names
- an array of pointers to the start of each file
- an array with each file's size

### Command set

| Opcode | Instruction | Operand(s) | Description |
|:------:|-------------|------------|-------------|
| `0x01` | `blink_rgb` | `x` | Blink the RGB LED `x` times with delay `d` |
| `0x02` | `rlc_leds` | `x` | Rotate a single lit LED **left** circularly, `x` times, delay `d` |
| `0x03` | `rrc_leds` | `x` | Rotate a single lit LED **right** circularly, `x` times, delay `d` |
| `0x04` | `set_delay` | `d` | Set the delay `d` (units of **10 ms**; default **50**) |
| `0x05` | `clear_all_leds` | – | Clear all LEDs |
| `0x06` | `stepper_deg` | `p` | Point the motor to angle `p` and show the angle dynamically on the PC |
| `0x07` | `stepper_scan` | `l, r` | Scan once from left angle `l` to right angle `r`; show the start/final angles on the PC as the pointer reaches them |
| `0x08` | `sleep` | – | Put the MCU into sleep mode |

### Example script

Scripts are plain text — each instruction is its opcode followed by its operands, written as hex bytes:

<p align="center">
  <img src="assets/script-file-example.png" width="220" alt="Script1.txt shown in Notepad">
</p>

| Hex line | Instruction |
|----------|-------------|
| `0102` | `blink_rgb 2` |
| `041E` | `set_delay 30` |
| `0201` | `rlc_leds 1` |
| `0302` | `rrc_leds 2` |
| `05` | `clear_all_leds` |
| `0623` | `stepper_deg 35` |
| `0101` | `blink_rgb 1` |
| `07143C` | `stepper_scan 20,60` |
| `08` | `sleep` |

---

## 💻 PC application

The PC side is a **GUI** that talks to the MCU over **RS-232 (async serial)**. It provides:

- a menu for the four modes above
- parameter entry and high-level commands
- file transfer (script upload, character by character)
- live visualization (painter canvas, motor angle, calibration results)

Default serial settings:

```
9600 baud · 8 data bits · 1 start bit · 1 stop bit · no parity
```

<!--
════════════════════════════════════════════════
 ADD YOUR OWN CONTENT HERE (uncomment and edit)
════════════════════════════════════════════════

## 🎬 Demo
![Demo](assets/demo.gif)

## 📊 Measured results
| Metric | Value |
|--------|-------|
| Measured steps / revolution | XXXX |
| Measured step angle φ       | 0.0XX° |
| Joystick → motor latency    | XX ms |
-->

---

## 📁 Repository structure

```
.
├── CCS/
│   ├── src/        # *.c  — firmware sources (app / API / HAL / BSP layers)
│   └── include/    # *.h  — headers
├── PC_side/        # GUI application sources + ReadMe
├── docs/           # Pre-lab report (FSM diagram, theory answers)
└── assets/         # Figures used in this README
```

> Adjust the tree to match your actual repository layout.

---

## 🛠️ Tools & concepts

`C` · `MSP430` · `Code Composer Studio` · `UART / RS-232` · `ADC` · `Timers` · `Interrupt-driven design` · `Finite-state machines` · `Flash memory management` · `Low-power modes`

---

## 🙏 Credits

Project definition from the *Digital Computer Structure* (361-1-4191) course, Ben-Gurion University of the Negev (© Hanan Ribo). Hardware photos and drive-sequence figures are taken from the course project specification.
