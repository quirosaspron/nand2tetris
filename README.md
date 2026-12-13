# Nand2Tetris · From NAND gates to a Jack game

A course project that builds the 16-bit Hack computer layer by layer, starting with logic gates in HDL and ending with a falling-block game written in Jack. The repository includes the hardware designs, the software toolchain, and Jack operating-system routines.

![Jack gameplay alongside the VM instructions, stack, and RAM in the Nand2Tetris Web IDE](assets/tetris.gif)

*The game runs in the Nand2Tetris Web IDE with the VM instructions, stack, and RAM visible. The clip ends at the replay prompt.*

## Run the game

1. Download or clone this repository.
2. Open the [Nand2Tetris VM Emulator](https://nand2tetris.github.io/web-ide/vm).
3. In the **VM Code** panel, load the [`projects/tetris`](projects/tetris) folder. The compiled `.vm` files are included.
4. Enable the keyboard and run. Use **← / →** to move, **↑** to rotate, and **Q** to end the round. At the replay prompt, press **R** to play again or **Q** to quit.

## What's in the repository

| Course project | What it builds | Code |
| --- | --- | --- |
| 1 · Boolean logic | Uses NAND as the starting point for gates, multiplexers, and demultiplexers. | [Gate HDL](projects/project1) |
| 2 · Boolean arithmetic | Combines adders and bitwise logic into a 16-bit ALU. | [ALU.hdl](projects/project2/ALU.hdl) |
| 3 · Sequential logic | Builds stateful bits, registers, RAM, and a program counter. | [Memory and register HDL](projects/project3) |
| 4 · Machine language | Exercises Hack assembly with multiplication and a program that fills the screen in response to keyboard input. | [Assembly programs](projects/project4) |
| 5 · Computer architecture | Connects the CPU, instruction ROM, RAM, and memory-mapped I/O. | [Computer.hdl](projects/project5/Computer.hdl) · [CPU.hdl](projects/project5/CPU.hdl) |
| 6 · Assembler | Resolves labels and variables and encodes Hack assembly as machine instructions. | [C++ assembler](projects/assembler) |
| 7 · VM translator, part I | Translates stack arithmetic and memory-segment access into Hack assembly. | [Project 7](projects/vm/project7) |
| 8 · VM translator, part II | Adds branching, function calls, and returns. | [Project 8](projects/vm/project8) |
| 9 · Jack application | Implements the falling-block game, including collision checks, a next-piece preview, line clears, and replay. | [Game source and VM files](projects/tetris) |
| 10 · Syntax analysis | Tokenizes Jack and parses its grammar into an XML representation. | [Jack analyzer](projects/analyzer) |
| 11 · Code generation | Compiles Jack classes into VM commands using a symbol table and a VM writer. | [Jack compiler](projects/compiler) |
| 12 · Operating system | Implements Jack routines for memory, arrays, strings, arithmetic, the screen, and keyboard input. | [OS routines and tests](projects/OS) |

The software toolchain starts with [Jack source](projects/tetris/Main.jack). The compiler emits [VM commands](projects/tetris/Main.vm), the VM translator emits Hack assembly, and the assembler produces machine code for the Hack CPU. The demo above runs the VM commands directly in the emulator.

## Inside the Hack CPU

The A register supplies an address and can feed the ALU. The D register supplies the other ALU operand. The ALU's zero and negative flags inform the jump logic, which controls whether the program counter advances or loads the address in A. [CPU.hdl](projects/project5/CPU.hdl)

```mermaid
flowchart TD
    I[Instruction] --> A[A register]
    A --> Y[A or memory input]
    M[Memory data] --> Y
    Y --> F[16-bit ALU]
    D[D register] --> F
    F -->|Result| D
    F -->|Result| A
    F -->|Zero and negative flags| J[Jump logic]
    I -->|Jump bits| J
    J -->|Load decision| P[Program counter]
    A -->|Jump address| P
```

### Inside the ALU

Each input can be zeroed and bitwise-negated. The function bit selects either bitwise AND or 16-bit addition. The output can then be negated before the ALU computes the zero and negative flags. [ALU.hdl](projects/project2/ALU.hdl)

```mermaid
flowchart TD
    X[X] --> PX[Zero or negate X]
    Y[Y] --> PY[Zero or negate Y]
    PX --> A[AND]
    PY --> A
    PX --> B[ADD]
    PY --> B
    A --> S[Function mux]
    B --> S
    S --> N[Optional output negation]
    N --> O[16-bit output]
    N --> F[Zero and negative flags]
```
