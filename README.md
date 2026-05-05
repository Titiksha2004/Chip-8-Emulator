
# CHIP-8 Emulator

## Overview

I implemented a **CHIP-8 emulator** in C that simulates the behavior of the CHIP-8 virtual machine, including its instruction set, memory model, and display system. This project demonstrates low-level system design, emulation techniques, and an understanding of classic interpreted architectures.

## What is CHIP-8?

CHIP-8 is a simple, interpreted programming language developed in the 1970s, commonly used to build retro-style games. It is widely used as a beginner-friendly platform for learning emulation.

---

## Features

* **Complete Instruction Set**

  * Implements most/all standard CHIP-8 opcodes

* **Memory Emulation**

  * 4KB memory space with program loading at `0x200`

* **Registers**

  * 16 general-purpose registers (`V0`–`VF`)
  * Index register (`I`)
  * Program counter (`PC`)

* **Stack & Subroutines**

  * Supports nested function calls using a stack

* **Timers**

  * Delay timer and sound timer

* **Graphics**

  * 64×32 monochrome display
  * Sprite rendering using XOR drawing

* **Input Handling**

  * 16-key hexadecimal keypad

---

## How It Works

1. Load a CHIP-8 ROM into memory starting at `0x200`
2. Fetch instruction from memory using the program counter
3. Decode opcode
4. Execute instruction
5. Update timers and display
6. Repeat cycle

---

## Technologies Used

* C Programming
* SDL / Graphics library (if used)
* Low-level bit manipulation

---

## Build & Run

### Compile

```bash id="yz7yzg"
gcc main.c -o chip8
```

### Run

```bash id="m1gr2k"
./chip8 roms/PONG.ch8
```

---

## Project Structure

```id="p0c8zd"
.
├── src/          # Emulator source code
├── roms/         # Sample CHIP-8 ROMs
├── include/      # Headers
├── Makefile
└── README.md
```

---

## Key Concepts Demonstrated

* Emulation and virtual machines
* Instruction decoding
* Bitwise operations
* Memory and register management
* Game loop design

---

## Limitations

* Limited sound support (if not implemented)
* No advanced CHIP-8 variants (SCHIP/XO-CHIP)
* Basic graphics scaling

---

## Future Improvements

* Add sound using audio libraries
* Support SCHIP / XO-CHIP extensions
* Improve rendering and scaling
* Debugger and instruction tracing

---

## Example ROMs

* Pong
* Tetris
* Space Invaders

---

