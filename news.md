# News and known limitations

This page replaces the old placeholder update. Check the source on `main`
before relying on older Wiki examples.

## Known limitations

- The assembler and VM currently disagree on the `STA` opcode. See the
  [[Programming Guide|2]].
- The canvas renderer only displays a green rectangle whose horizontal
  coordinate comes from memory address `255`; mouse, keyboard, and text
  MMIO behavior described in older pages is not implemented.
- `FileEngine` uses browser `localStorage` and does not implement automatic
  boot loading or a virtual filesystem.
- Interrupt dispatch is synchronous. A handler that keeps raising interrupts
  can prevent the current dispatch from finishing.
- The `OF` register is present but is not updated by current instructions.

Report problems through the repository's GitHub Issues page.
