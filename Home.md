# NebulaVM Wiki

This Wiki documents the implementation on the repository's `main` branch. The
VM is an 8-bit virtual machine with two general registers, a program counter,
flags, byte-addressed memory, and a small instruction set.

> **Implementation note:** Some older Wiki examples describe hardware ports,
> assembler features, or APIs that are not implemented. The pages here focus
> on behavior present in the source.

## Quick links

- [[Programming Guide|2]]
- [[VM and UI Reference|3]]
- [[Storage Reference|4]]
- [[Roadmap]]
- [[News and known limitations|news]]

## Build and test

From the repository root, with Node.js installed:

```bash
npm ci
npm run build
npm test
```

Run `npm run dev` to start the TypeScript compiler in watch mode. Stop it with
`Ctrl+C`.

## VM overview

`NebulaVM` defaults to 256 bytes of memory. `flash()` loads a `Uint8Array`,
clears the previous memory contents, resets registers, and starts execution.
`step()` executes one instruction; `run(maxCycles)` executes until `HLT` or
the cycle limit. `getState()` returns registers, cycle count, halt state, and
a copy of memory.

Registers are `A`, `B`, `PC`, `ZF` (zero flag), `CF` (carry/borrow flag), and
`OF` (reserved; current instructions do not update it).

## Instruction reference

Operands are one byte. `LDA` and `LDB` take immediate values; `STA`, `LDM`,
and `STM` take memory addresses; `JZ` and `JMP` take absolute byte addresses.

| Opcode | Instruction | Operand | Behavior |
| --- | --- | --- | --- |
| `00` | `HLT` | — | Halt execution |
| `01` | `LDA` | value | Load A |
| `02` | `LDB` | value | Load B |
| `03` | `ADD` | — | A = A + B, modulo 256 |
| `04` | `SUB` | — | A = A - B, modulo 256 |
| `05` | `CMP` | — | Compare A and B; update ZF and CF |
| `06` | `JZ` | address | Jump if ZF is set |
| `07` | `JMP` | address | Unconditional absolute jump |
| `08` | `SEI` | — | Enable interrupts |
| `09` | `CLI` | — | Disable interrupts |
| `0A` | `MUL` | — | A = A * B, modulo 256 |
| `0B` | `DIV` | — | A = floor(A / B); division by zero raises interrupt `06` |
| `0C` | `AND` | — | Bitwise A AND B into A |
| `0D` | `OR` | — | Bitwise A OR B into A |
| `0E` | `XOR` | — | Bitwise A XOR B into A |
| `0F` | `NOT` | — | Invert A as an 8-bit value |
| `10` | `SHL` | — | Shift A left by one |
| `11` | `SHR` | — | Shift A right by one |
| `12` | `STA` | address | Store A to memory |
| `13` | `LDM` | address | Load A from memory |
| `14` | `STM` | address | Store B to memory |
| `15` | `INC` | — | Increment A |
| `16` | `DEC` | — | Decrement A |
| `17` | `SWAP` | — | Swap A and B |
| `18` | `NOP` | — | No operation |

## Memory and display

Memory is a byte array. The current `UIEngine` reads byte `255` as a horizontal
screen coordinate and draws a green rectangle at `(memory[255], 100)` on a
256×256 canvas. The engine does **not** currently implement the Wiki's
previously claimed mouse, keyboard, GPU-mode, or terminal-output ports.

See [[Programming Guide|2]] for runnable examples.
