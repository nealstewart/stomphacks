# USB-MIDI SysEx Command Map and Automated Testing

**Applicability:** Zoom MS-70CDR+, firmware `1.20`
**Verification status:** `STATIC-ONLY` unless marked `VERIFIED-HW`
**Scope:** USB-MIDI SysEx RX command map, volatile edit-buffer control, and automated audio-loopback test boundaries

> **NOTE:** This document states wire-level protocol facts in our own words from
> community documentation (`zoom-zt2`, `zoom-explorer`), hardware captures, and
> static analysis of the MS-70CDR+ firmware `1.20` image. It contains no Zoom
> code, disassembly, or extracted firmware symbols (see
> [ip-and-licensing.md](ip-and-licensing.md)). Unverified opcodes are specific
> to firmware `1.20` and may differ across models or firmware versions.

> **WARNING:** A crashing effect saved into a patch permanently bricks the
> pedal. An interrupted file transfer followed by a power cycle also bricks the
> pedal. Follow [../SAFETY.md](../SAFETY.md) before you send any SysEx message
> to hardware.

---

## 1. Message Framing (`VERIFIED-HW`)

Every Zoom SysEx message uses this frame:

```text
F0 52 00 <DevID> <Cmd> [<Sub> ...] F7
```

| Byte | Meaning | Value on MS-70CDR+ |
|---|---|---|
| `0` | SysEx start | `0xF0` |
| `1` | Zoom manufacturer ID | `0x52` |
| `2` | Device group / channel | `0x00` |
| `3` | Device ID | `0x6E` |
| `4` | Top-level command (`Cmd`) | See Section 2 |
| `5..N-1` | Subcommand and payload | 7-bit MIDI data (`0x00..0x7F`) |
| `N` | SysEx end | `0xF7` |

Universal MIDI Identity Request (`F0 7E 7F 06 01 F7`) is handled separately and returns the pedal model and firmware version (`VERIFIED-HW`).

---

## 2. Top-Level Command Map (`buf[4]`)

Firmware `1.20` dispatches incoming Zoom SysEx commands through three bounded tables (`0x01..0x12`, `0x28..0x33`, and `0x44..0x64`). All other `buf[4]` values are ignored.

| Opcode | Role | Status | Notes |
|---|---|---|---|
| `0x01`, `0x03`, `0x05`, `0x07`, `0x09`, `0x12` | Legacy / auxiliary control commands | `STATIC-ONLY` | Active entries in low table; do not poke blindly. |
| `0x28` | Upload unpacked patch to volatile edit buffer | `STATIC-ONLY` | Unpacks an 848-byte patch into volatile RAM and reloads the DSP without writing flash. Prefer `64 20 00` for MS Plus. |
| `0x2D`, `0x2E`, `0x2F`, `0x33` | Legacy patch / status commands | `STATIC-ONLY` | Active entries in mid table. |
| `0x44` | Patch bank/capacity query (`patch_check`) | `VERIFIED-HW` | Replies with `0x43` containing patch count (`100`), patch size, and slot count (`6`). |
| `0x45` | Patch memory write / slot sync | `VERIFIED-HW` | Writes persistent patch memory. **Do not send with DIY effects.** |
| `0x46` | Patch memory read (`patch_download`) | `VERIFIED-HW` | Reads a saved patch slot. |
| `0x48` | Status / query response helper | `STATIC-ONLY` | Active entry in high table. |
| `0x50` | Editor mode ON | `VERIFIED-HW` | Required before parameter edits and autosave control. |
| `0x51` | Editor mode OFF | `VERIFIED-HW` | Exits editor mode and returns status. |
| `0x52`, `0x53` | PC mode / session control | `VERIFIED-HW` | Used by `zoom-zt2` session wrappers. |
| `0x55`, `0x56`, `0x57`, `0x5A` | Auxiliary session / patch helpers | `STATIC-ONLY` | Active entries in high table. |
| `0x60` | Flash file API (`60 xx`) | `VERIFIED-HW` | Reads, writes, and deletes `.ZD2`, `.ZIC`, and `FLST_SEQ.ZT2`. Use `tools-pedal/pedal_diy.py` only. |
| `0x64` | Extended MS Plus control (`64 xx`) | `VERIFIED-HW` | Main real-time control namespace (Section 3). |

> **CAUTION:** Do not send `0x5B` (factory reset) or undocumented `0x60 xx` file
> commands. See the never-send list in [../SAFETY.md](../SAFETY.md#sysex-you-must-never-send).

---

## 3. Extended Control Subcommands (`0x64 <Sub>`)

Firmware `1.20` dispatches `buf[5]` (`Sub`) through bounded tables covering `0x02..0x0A`, `0x0B..0x0C`, `0x0D..0x23`, `0x24..0x25`, and `0x27..0x49`.

### 3.1 Key Subcommands

| Subcommand | Direction | Role | Status |
|---|---|---|---|
| `64 05` | Host → Pedal | Effect cycling | **HAZARD** (`VERIFIED-HW`): crashes the pedal unless the current patch is empty ([../SAFETY.md](../SAFETY.md)). |
| `64 0B` / `64 0C` | Host → Pedal | Tuner ON / OFF | `VERIFIED-HW` |
| `64 12` | **Pedal → Host only** | Current patch dump (TX reply to `64 13` or slot change) | `STATIC-ONLY` (**RX is a no-op**): sending `64 12` to the pedal does nothing on firmware `1.20`. |
| `64 13` | Host → Pedal | Request current patch (volatile edit buffer) | `VERIFIED-HW`: replies with `64 12` + packed patch + 5-byte CRC32. |
| `64 14` | Host → Pedal | Version / info query | `STATIC-ONLY`: replies with `64 15` carrying two 4-character strings. |
| `64 20` | Host → Pedal | Real-time slot, parameter, and system edit | `VERIFIED-HW` (see Section 4). |

### 3.2 Other Active RX Subcommands (`STATIC-ONLY`)

These `buf[5]` values have non-empty handlers in firmware `1.20` but are not required for automated effect testing:

- `0x02`, `0x04`, `0x0A`
- `0x0D`, `0x0E`, `0x0F`, `0x11`, `0x16`, `0x17`, `0x18`, `0x19`, `0x1A`
- `0x1E`, `0x1F`, `0x21`, `0x22`, `0x23`, `0x24`, `0x25`
- `0x27`, `0x29`, `0x2F`, `0x30`, `0x32`, `0x33`, `0x3F`, `0x42`, `0x44`, `0x46`, `0x47`, `0x48`, `0x49`

None of the `0x64 xx` handlers expose a general-purpose remote procedure call (RPC), an arbitrary memory read/write, a DSP reboot command, or an explicit `FLST_SEQ.ZT2` catalog-reload command.

---

## 4. Real-Time Slot and Parameter Edit (`64 20 00`)

### 4.1 Wire Format

```text
F0 52 00 6E 64 20 00 <slot> <param> <v0> <v1> <v2> <v3> <v4> F7
```

The firmware unpacks bytes `9..13` (`v0..v4`, each 7-bit) into one unsigned 32-bit integer:

```text
value = v0 | (v1 << 7) | (v2 << 14) | (v3 << 21) | (v4 << 28)
```

- The USB-MIDI task pushes `(slot, param, value, port)` into an internal event queue and wakes the main application task (`STATIC-ONLY`).
- System commands (`slot = 0x64`) return an unconditional `64 20 01` ACK echoing the applied value (`VERIFIED-HW`).
- Effect parameter edits (`slot = 0x00..0x05`) return a `64 20 01` ACK only when the value changes (`VERIFIED-HW`).

### 4.2 Effect Slot Targets (`slot = 0x00..0x05`)

| `param` | Action | Value Format | Status |
|---|---|---|---|
| `0x00` | Effect bypass / enable | `0` = bypassed (OFF), `1` = active (ON) | `VERIFIED-HW` |
| `0x01` | **Replace effect in slot** | 32-bit effect ID packed in `v0..v4` (5×7-bit) | `VERIFIED-HW` |
| `0x02..N` | Set effect knob `1..(N-1)` | Knob integer value in `v0..v1` (7-bit LSB/MSB) | `VERIFIED-HW` |

> **CAUTION:** Knob 1 is `param = 0x02`, not `0x01`. Sending `param = 0x01`
> invokes the slot effect-replacement handler and interprets `value` as a
> 32-bit effect ID.

When `param = 0x01` runs, the main application task validates the slot index, acquires the edit mutex, replaces the slot's effect ID in the **volatile edit buffer**, re-initializes the chain, releases the mutex, and updates the UI (`STATIC-ONLY`).

### 4.3 System and Global Targets (`slot = 0x5A, 0x5F, 0x64, 0xFF`)

| `slot` | `param` | Action | Status |
|---|---|---|---|
| `0x64` | `0x00` | Patch level | `STATIC-ONLY` |
| `0x64` | `0x01` | Select active effect slot | `STATIC-ONLY` |
| `0x64` | `0x07` | Insert effect slot | `VERIFIED-HW` (replies with `64 12` patch dump) |
| `0x64` | `0x08` | Delete / clear effect slot | `VERIFIED-HW` (replies with `64 12` patch dump) |
| `0x64` | `0x09` | Move / swap slot | **HAZARD** (`VERIFIED-HW`): values `> 0x0A` freeze the pedal. |
| `0x64` | `0x0F` | Autosave toggle (`0x00` = OFF) | `VERIFIED-HW`: must stay `0x00` during all DIY work (`tools-pedal/pedal_common.py`). |
| `0x5F` | various | Patch name character edits | `STATIC-ONLY` |
| `0x5A`, `0xFF` | various | Internal mode / editor state commands | `STATIC-ONLY` |

---

## 5. Volatile Edit Buffer vs. Flash Storage

1. **Autosave OFF keeps `64 20 00` non-persistent.** While autosave is confirmed OFF (`64 20 00 64 0F 00` ACKed with `0`), slot loads (`param = 0x01`), slot inserts/deletes (`64 07`/`08`), bypass toggles (`param = 0x00`), and knob edits (`param = 0x02..N`) modify only the volatile edit buffer.
2. **Catalog reload is boot-only.** `FLST_SEQ.ZT2` has one loader path invoked at boot/init (`STATIC-ONLY`). A freshly installed filename has loaded without reboot in one `1.20` observation ([../SAFETY.md](../SAFETY.md)), but replacing a same-named file still requires uninstall-first and may require a power cycle if cached.
3. **No SysEx crash recovery.** If a DIY kernel crashes the DSP or latches the audio bus silent with `NaN`/`Inf`, USB-MIDI cannot reboot the pedal. A physical power cycle is required.

---

## 6. Automated Audio-Loopback Test Workflow

When an external USB audio interface loops test audio through the pedal (for example, interface aux send → pedal input → pedal stereo output → interface capture channels), the documented SysEx commands support automated audio verification without manual knob turns:

1. **Pre-flight (guarded):** Run `tools-pedal/safe_connect.py` to confirm firmware identity, Autosave OFF (via `64 20 01` ACK), and a stock-only current patch (`64 13`).
2. **Install and verify (human-confirmed):** Install one DIY effect with `tools-pedal/pedal_diy.py install <FILE.ZD2>` and byte-compare with `tools-pedal/readback.py`. Do not bypass the per-mutation confirmation gate in [../tools-pedal/README.md](../tools-pedal/README.md).
3. **Load into volatile scratch slot:** Send `64 20 00 <slot> 01 <5×7-bit effect_id>` (inserting a slot first with `64 20 00 64 07 <slot>` if empty). Query `64 13` and confirm the effect ID appears in the edit buffer.
4. **Run automated audio sweeps:** Stream deterministic test signals (impulse, sine sweep, stereo L/R test, guitar DI) through the pedal while sending:
   - `64 20 00 <slot> 00 00/01 ...` to verify bypass vs. wet audio
   - `64 20 00 <slot> <02..N> <val> ...` across min/mid/max values to verify knob response, finite output (no `NaN`/silence latch), gain staging, and stereo image
5. **Restore and uninstall:** Clear the scratch slot (`64 20 00 64 08 <slot>` or load a stock effect ID), verify `64 13` is stock-only, and remove the effect with `tools-pedal/pedal_diy.py uninstall <FILE.ZD2>`.

### What SysEx Cannot Test

- **LCD and icon rendering:** SysEx cannot read back the `160×128` framebuffer to verify `.ZIC` icons or `GetString` knob labels on screen.
- **Crash recovery:** A hard DSP fault or `NaN` audio latch still requires a physical power cycle.

---

## 7. Open Verification Items

The following items are `STATIC-ONLY` and require hardware verification on a stock effect first before use with DIY effects:

- [x] Confirm `64 20 00 <slot> 01 <5×7-bit effect_id>` loads a stock effect ID into slot `0` and reflects in a subsequent `64 13` patch dump. (`VERIFIED-HW` on MS-70CDR+ fw `1.20` with stock `HDHALL_C.ZD2`, ID `0x09000081`; replies with `64 12` dump.)
- [x] Confirm `64 20 00 <slot> 01 <5×7-bit effect_id>` loads a freshly installed DIY effect without a reboot. (`VERIFIED-HW` on MS-70CDR+ fw `1.20` across 38/38 freshly installed DIY effects.)
- [x] Confirm `64 20 00 64 07 <slot>` and `64 20 00 64 08 <slot>` insert and delete slots cleanly with Autosave OFF. (`VERIFIED-HW` on MS-70CDR+ fw `1.20`; both reply with `64 12` dump.)
- [ ] Confirm whether `64 14` (`64 15` reply) carries any runtime status beyond firmware/preset version strings.

---

## Sources and Provenance

Every fact in this document comes from one of three sources:

1. **Community USB-MIDI documentation:**
   - [mungewell/zoom-zt2](https://github.com/mungewell/zoom-zt2) and
     [thammer/zoom-explorer](https://github.com/thammer/zoom-explorer):
     Zoom SysEx framing (`F0 52 00 <DevID> ... F7`), device IDs (`0x6E` for
     MS-70CDR+), file-transfer commands, and patch/parameter SysEx formats.
2. **Static analysis of the MS-70CDR+ firmware `1.20` updater image (`STATIC-ONLY`):**
   We extracted the C6745 AIS boot image from the official MS-70CDR+ firmware
   `1.20` updater and reconstructed its loaded memory map. We inspected the
   USB-MIDI SysEx RX command dispatcher to map top-level opcodes, subcommands,
   and edit-buffer versus flash-write boundaries.
3. **Hardware USB-MIDI captures on MS-70CDR+ firmware `1.20` (`VERIFIED-HW`):**
   We verified message framing, PC-mode and file-session transfers, Autosave
   toggle commands, and safe install/readback workflows with `tools-pedal/` on
   an MS-70CDR+ running firmware `1.20`.
