# UI and LCD Isolation

**Applicability:** Zoom MS-70CDR+, firmware `1.20`
**Verification status:** `STATIC-ONLY` unless marked `VERIFIED-HW`
**Scope:** Separation between ZD2 effect plugins and the `160×128` SPI LCD subsystem

> **NOTE:** This document states architectural facts in our own words from
> static analysis of the MS-70CDR+ firmware `1.20` image and 149 stock `.ZD2`
> effects. It contains no Zoom code, disassembly, or extracted firmware symbols
> (see [ip-and-licensing.md](ip-and-licensing.md)). Internal firmware behavior
> and RAM layouts are specific to firmware `1.20`. They are not part of the
> portable ZD2 ABI.

> **WARNING:** A crashing effect in a saved patch permanently bricks the pedal.
> Do not write to undocumented firmware memory or LCD buffers from portable
> effects. Read [../SAFETY.md](../SAFETY.md) before you test code on hardware.

---

## 1. Summary

Static inspection of the firmware `1.20` `ctx` initializer and slot data
structures confirms complete separation between ZD2 plugins and the LCD
subsystem:

- **Full `ctx` audit (`63` entries, `ctx[0..62]`):** Every entry is an audio
  bus pointer (`ctx[0..2]`), a ramp buffer or helper (`ctx[3..10]`), a
  DSP/math/filter/trails/BPM/parameter-read function, or a ROM lookup table.
  `ctx` contains no `set_param`, framebuffer pointer, icon buffer handle, or
  LCD draw function.
- **No pointer chain from `instance[0..3]`:**
  - `instance[0]` indexes an 84-byte (`0x54`) per-slot parameter table in L2
    SRAM via `ctx[40]` (`get_param`). It contains no UI pointers.
  - `instance[3]` points to the slot's 705.6 KB SDRAM delay descriptor. The two
    `2,560`-byte (`160×128` 1-bit) LCD buffers sit after slot 5's delay buffer
    only by linker placement. No pointer links `instance[3]` to them.

---

## 2. Display Ownership

- **Effect icons (`.ZIC` vs. `picEffectType`):** The firmware loads effect
  icons from static `.ZIC` files into a locked icon buffer. It does not render
  the in-blob `picEffectType` bitmap (`VERIFIED-HW` for `.ZIC` display;
  `STATIC-ONLY` for the icon buffer lock).
- **SPI LCD double buffers:** The UI/LCD task owns the two `160×128` 1-bit
  framebuffers (`2,560` bytes each) and flushes them over SPI using semaphore
  and mutex synchronization (`STATIC-ONLY`).
- **Parameter text (`w9` / `GetString`):** `w9` runs on the UI/LCD task when
  the UI draws the effect page or when a knob moves. It receives only a scratch
  text buffer for knob labels and has no handle to the framebuffer
  (`STATIC-ONLY`).

---

## 3. Direct-Memory LCD Hazards

> **WARNING:** Hardcoded firmware `1.20` framebuffer or SPI addresses crash
> other firmware versions and other MS Plus models.

1. **Firmware-version pinning:** Internal LCD buffer addresses and SPI routines
   apply only to MS-70CDR+ firmware `1.20`. Any bench-only probe must verify a
   multi-pointer fingerprint (`ctx` base, `ctx[40]`, `ctx[43]`, and `ctx[44]`)
   and fail closed to a no-op on mismatch.
2. **Execution-context violation:** Calling Task-only SPI routines from the
   audio Swi (`Fx_*`) triggers RTOS exceptions.
3. **Cache coherency:** DSP writes to SDRAM can stay in L1D/L2 cache and fail
   to reach SPI DMA transfers without explicit cache writeback.
4. **UI overwrite race:** The UI/LCD task owns the framebuffer and overwrites
   external pixel writes on the next redraw.

---

## 4. Open Verification Items

The following items are `STATIC-ONLY` and require hardware verification before
reliance:

- [ ] Whether any screen on the MS-70CDR+ reads `picEffectType` inside
      `effectTypeImageInfo`.
- [ ] Whether `w9` (`GetString`) ever runs outside page open and knob edits.
