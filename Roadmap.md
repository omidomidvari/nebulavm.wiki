# Roadmap

This page tracks documentation and implementation work. Verify feature status
against the source before relying on an item marked planned.

## Current implementation

- 8-bit VM with two general registers, flags, byte-addressed memory, and 25
  instruction opcodes (`0x00`–`0x18`).
- TypeScript VM in `src/nebulavm.ts`.
- A JavaScript assembler in `nebulalaassembeler.js`; its supported syntax and
  current `STA` opcode mismatch are documented in the [[Programming Guide|2]].
- Browser canvas renderer and `localStorage` byte-array helper.
- Interrupt controller with queued dispatch.

## Work to prioritize

- Keep the assembler's opcode table synchronized with the VM decoder.
- Add assembler tests for every supported instruction, operand, label, and
  malformed input.
- Add VM tests for all instructions, edge cases, invalid programs, and
  interrupt behavior.
- Define and implement MMIO input/output before documenting mouse, keyboard,
  or text ports as available.
- Make interrupt dispatch behavior bounded and specify handler priority.
- Add a reliable browser UI startup guide and clarify the Node.js/browser API
  boundary.
- Keep README, Wiki, and source examples synchronized.

## Proposed future work

- Labels, comments, and diagnostics in the assembler.
- Breakpoints and an interactive debugger.
- Explicit interrupt vectors and documented interrupt semantics.
- A documented memory map and input events.
- Browser and Node.js integration examples.
