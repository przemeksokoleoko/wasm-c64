# wasm-c64

An experimental Commodore 64 emulator written in Rust and compiled to WebAssembly, with optional native rendering code.

## Current assessment

**This is a C64 emulator prototype, not a complete or broadly compatible C64 implementation.** It demonstrates the basic structure of a machine with 6510 CPU execution, C64 memory banking, ROM-backed memory, keyboard input, a small part of VIC-II register handling, and text-mode rendering.

### Implemented

- 6510-style CPU execution and a web/native VM wrapper
- C64 RAM and BASIC, KERNAL, and character ROM mapping
- 64 KB memory map with 6510 port-based bank selection
- CIA1 keyboard matrix input
- One CIA1 timer A implementation
- Basic VIC-II sprite positions, colors, scrolling flags, screen dimensions, and text/multicolor register state
- WebAssembly browser integration and native/WebGL rendering demonstrations
- Limited unit tests for CPU addressing, instructions, memory operations, and CIA input/timers

### Partial or unfinished

- **VIC-II:** raster interrupts and raster timing are incomplete, and sprite collision, priority, memory pointers, DMA, and true raster-accurate rendering are not implemented.
- **Graphics:** the WebGL renderer supports basic text and multicolor text modes. It does not provide complete bitmap rendering or the full VIC-II behavior.
- **CIA:** only part of CIA1 timer A and keyboard matrix handling exist. CIA2, timer B, TOD, serial I/O, joystick/paddle ports, and full IRQ behavior are missing.
- **CPU:** many unofficial instructions are placeholders; several do not implement their effects or real cycle timing.
- **Timing:** the VM uses approximate cycles per millisecond rather than cycle-accurate C64 timing.
- **Interrupt handling:** IRQ/NMI and BRK behavior need broader and more accurate implementation.
- **Memory behavior:** ROM/RAM banking is partial and I/O mirroring/edge cases need more work.

### Not implemented

- SID audio and SID register synthesis
- 1541 drive emulation and IEC serial-bus disk commands
- D64/D71/D81 disk images or disk loading
- Tape/Datasette support
- Cartridge and expansion-port behavior
- Joysticks, mouse, and paddles
- Complete light pen support
- Cycle-accurate raster execution and DMA
- A practical load/program workflow and save state support

## Known build issues

The repository does not currently provide a root Rust workspace. `make test` runs `cargo test` from `rust/`, where no `Cargo.toml` exists.

The Rust crates also use the removed `box_syntax` feature in files such as `rust/lib/c64memmap/src/ramrom.rs`. Modern Rust installations will require modernization to regular `Box` initialization.

The ROM assets are included in the C64 build, but compatibility with real C64 ROMs and software licensing should be reviewed before redistribution.

## Recommended next steps

1. **Restore build health**
   - Add a workspace `Cargo.toml` covering the library and executable crates.
   - Replace `box_syntax` and the `#![feature(box_syntax)]` declaration with standard Rust `Box`/array initialization.
   - Make WebAssembly targets, release builds, native builds, and tests reproducible.

2. **Make the CPU reliable first**
   - Complete every official 6502/6510 instruction and addressing mode.
   - Correct BRK, IRQ, NMI, RTI, and decimal-mode behavior.
   - Implement real per-instruction cycle counts and page-crossing timing.
   - Add CPU conformance tests or a well-known 6502 test suite.

3. **Modernize the memory and I/O foundation**
   - Implement complete `$0000/$0001` banking behavior, I/O mirroring, and cartridge areas.
   - Separate CIA1 and CIA2 implementations.
   - Add VIC-II memory pointer registers and complete CIA timer/IRQ behavior.

4. **Implement VIC-II in stages**
   - Advance raster state at exact cycle boundaries.
   - Implement VIC interrupts, screen and border timing, banking, collision registers, sprite priority, and multicolor sprites.
   - Expand the renderer to full text, bitmap, extended-background, multicolor-bitmap, sprite, and collision behavior.

5. **Add SID and input support**
   - Implement SID voice registers, ADSR, oscillator state, filters, and audio output.
   - Add keyboard matrix, joystick, and optionally mouse/paddle input.

6. **Add external storage**
   - Implement IEC bus behavior and a basic 1541 drive.
   - Add D64 loading and the PRG/CRT formats needed for useful demos and games.
   - Add Datasette/tape support only after CPU, VIC-II, SID, CIA, and IEC are stable.

7. **Establish compatibility measurements**
   - Add a deterministic test harness and known-good ROM-independent test programs.
   - Build a game/demonstration compatibility list.
   - Track CPU, VIC-II, SID, CIA, floppy, and timing conformance separately instead of claiming full compatibility prematurely.
