# 🌌 NebulaVM Wiki: Technical Specifications & Port Map
**Hardware Version:** 1.0.0-beta  
**Architecture:** 8-Bit Unified Memory RISC

Welcome to the official NebulaVM Wiki. This documentation provides the technical details required to develop for the NebulaVM ecosystem, covering memory layout, instruction sets, and hardware interfacing.

---

## 1. Memory Map (Address Space)
NebulaVM utilizes a flat **256-byte** memory model. This space is shared between executable code, data storage, and Memory-Mapped I/O (MMIO).


| Address Range | Function | Access | Description |
| :--- | :--- | :--- | :--- |
| `0x00 - 0xEF` | **General RAM** | R/W | Primary space for program instructions and variables. |
| `0xF0 - 0xF9` | **System Stack** | R/W | Reserved for future subroutine support (PUSH/POP). |
| `0xFA` | **Mouse X** | R | MMIO: Returns current cursor X position (scaled 0-255). |
| `0xFB` | **Mouse Y** | R | MMIO: Returns current cursor Y position (scaled 0-255). |
| `0xFC` | **Key Buffer** | R | MMIO: Stores the ASCII value of the last key pressed. |
| `0xFD` | **Math Aux** | R/W | Auxiliary register for high-precision overflow storage. |
| `0xFE` | **GPU Control** | R/W | Toggles display modes (0: Text, 1: Graphics). |
| `0xFF` | **Video Out** | R/W | **Primary Port:** Linked to `uiengine.ts`. Data here drives the visualizer. |

---

## 2. Instruction Set Architecture (ISA)
NebulaVM instructions are 1 or 2 bytes long. The first byte is always the **Opcode**, followed by an optional **Operand**.

### Data Movement
*   **0x01 [VAL] (LDA):** Load immediate value into Register A.
*   **0x02 [VAL] (LDB):** Load immediate value into Register B.
*   **0x04 [ADDR] (STA):** Store value in Register A to specific Memory Address.
*   **0x07 (MOV AB):** Copy value from Register A to Register B.

### Arithmetic & Logic
*   **0x03 (ADD):** Adds A + B. Result stored in A. Sets Zero Flag (ZF) if result is 0.
*   **0x08 (SUB):** Subtracts B from A. Result stored in A.
*   **0x09 (INC):** Increments Register A by 1.
*   **0x0A (DEC):** Decrements Register A by 1.

### Control Flow
*   **0x05 [ADDR] (JMP):** Unconditional jump. Sets PC to [ADDR].
*   **0x0B [ADDR] (JZ):** Jump to [ADDR] only if Zero Flag (ZF) is 1.
*   **0x00 (HLT):** Stops CPU execution.

---

## 3. The SDK Component Layers

### `/src/uiengine.ts`
The UI Engine acts as the "Monitor" for the VM. It polls memory address `0xFF` (Video Out) at 60Hz. 
- In **Graphical Mode**, it renders a pixel at coordinates defined by the data in `0xFF`.
- In **Terminal Mode**, it interprets `0xFF` as an ASCII character and appends it to the console log.

### `/filemgr/fileengine.ts`
The File Engine simulates a persistent "Hard Drive".
- **Format:** Saves programs as Base64 encoded strings in browser `localStorage`.
- **Naming:** Files are indexed by a 4-byte header followed by the program name.

### `math.ts`
Provides the hardware-level constraints:
- **Modulo 256:** All operations automatically wrap (e.g., `255 + 1 = 0`).
- **Bitwise Logic:** Provides AND, OR, and XOR utilities for the VM's internal ALU.

---

## 4. Programming Best Practices
1.  **Looping:** Always use `JMP` back to the start of your logic to prevent the Program Counter (PC) from running into the MMIO addresses at the end of the memory map.
2.  **Resetting:** Use the `filemgr` to clear memory before flashing a new program to avoid "ghost bytes" from previous sessions.
3.  **Efficiency:** Since the VM is 8-bit, keep numbers under 255. Use the `Math Aux` (0xFD) address if you need to simulate carries.

---

## 5. Licensing
NebulaVM is licensed under the **GNU GPL v3**. You are encouraged to fork the `src/` and add custom opcodes or hardware ports, provided your changes remain open-source.

---
*Wiki maintained by homemovie. Last updated: 2025.*

