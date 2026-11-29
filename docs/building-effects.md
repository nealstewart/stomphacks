# Building an effect

You write two files: a `manifest.json` (the effect's identity and its knobs)
and a C kernel (the audio math). One command turns them into an installable
effect:

```
.venv/bin/python3 tools/zd2_make_effect.py effects/gain/manifest.json
```

Output lands in `effects/gain/build/`: the upload pair (`XXGAIN.ZD2` +
`XXGAIN.ZIC`), review disassemblies, and a `REPORT.md` whose checks must ALL pass
before the effect goes near a pedal.

The pipeline generates everything around your kernel: the entry stub, init,
bypass handling, the parameter table, the edit handlers, the icon. All of it
from the documented ABI, which is in [zd2-abi.md](zd2-abi.md). The ZD2
container and the ZIC icon are synthesized from scratch too, so nothing from a
stock Zoom file enters the build. See
[ip-and-licensing.md](ip-and-licensing.md) for what that means.

Start by copying [../effects/gain/](../effects/gain/). It is a one-knob level
trim, the simplest complete effect, and it is hardware-proven. Rename its
identity fields, then replace the math.

## What you need

1. TI C6000 Code Generation Tools 8.5.0 (`cl6x`, `asm6x`, `lnk6x`), free from
   TI, and shipped with Code Composer Studio.
2. Python 3 and the deps:
   `python3 -m venv .venv && .venv/bin/pip install -r requirements.txt`
3. A clone of https://github.com/mungewell/zoom-zt2 inside this repo, at
   `zoom-zt2/` in the root. It does the ZD2 file handling and the MIDI
   transfers.

No stock effect file is needed, and none ships here.

## The manifest

```json
{
  "name": "MyEffect",        // catalogue name, 10 chars or less
  "filename": "XXEFFECT",    // pedal flash filename, 8 chars of A-Z 0-9 _.
                             // The first 2 are a namespace prefix: XX for
                             // playground builds, or your registered author
                             // prefix (id-scheme.md). The build enforces it.
  "id": "07001040",          // your effect ID, see effect-ids.md
  "author": "your_nickname", // your row in ids/effect-authors.json. Leave
                             // this line out until you have one: a
                             // playground build with an XX filename does
                             // not need it.
  "version": "1.00",
  "display": "MY EFFECT",    // the text drawn on the icon. The name field is
                             // NOT what the pedal shows you.
  "badge": "MY",             // icon corner badge
  "description": "...",      // container text, and the app display
  "kernel": "myeffect.c",
  "state_bytes": 16,         // per-instance state, zeroed at init. 0 to 188.
  "scaffold": "cleanroom",   // the default, and the only supported value here.
  "dspload": 8,              // the pedal TRUSTS this number. Declare honestly.
  "params": [
    { "name": "Level",       // 12 chars or less
      "max": 100,            // knob range 0..max, in integer clicks
      "default": 80,
      "curve": "stock_vol",  // optional: the decoded stock VOL curve. Unity at
                             // 80, +3.5 dB at 100. The kernel then reads
                             // coeff[slot] directly as an amplitude.
      "explanation": "Output level. 80 is unity gain." }
  ]
}
```

One to ten knobs, in UI order (the pedal pages 4 knobs across up to 3
pages). The build hands the knobs coefficient slots 5 to 14 in order; it keeps
slots 2 and 3 out of that order on purpose, because the pedal firmware writes
a zero into slot 3 every time the tuner closes (a knob living there would
silently lose its setting after any tuner use) and slot 2 is the stock
output-level convention. A manifest can still ask for one of those two with
an explicit `"slot"`, and the build prints a warning when it does. Pick the
id per [effect-ids.md](effect-ids.md), and the filename per
the prefix convention in [id-scheme.md](id-scheme.md): 2 prefix letters plus
up to 6 name characters, XX for playground builds, your registered author
prefix for effects you release. The build refuses a filename that does not
match its author and id, so a copied example fails loudly instead of
colliding silently with someone else's effect on the pedal.

About `dspload`: every effect declares a DSP load number, and the pedal trusts
it completely. It sums the DECLARED values of a patch and refuses to add an
effect that would exceed its budget, without ever measuring what your effect
really costs. So declare an honest number. A trivial gain or utility effect
declares 8, which is what stock effects of that size declare.

The less common keys:

| Key | What it does |
|---|---|
| values: ["A", "B"] | (on a param) Makes the knob a selector: the pedal renders these labels instead of an integer. 5 chars or less displays fully. The wfsplit/wfswap/wfmerge manifests show it in use. |
| bpm_sync: true | (on a param) Sets bit `0x20` on the parameter entry so the firmware re-invokes its edit handler whenever the pedal's global BPM changes (use with a custom C edit handler + `sh_note_to_ms`). |
| kernel_section: "text" | Put the kernel in .text instead of the 1472-byte .audio section. For big kernels. Stock-precedented: the big stock reverbs run entirely from .text. Budget 16 KB. |
| allow_stack: true | Let the kernel use the stack and callee-saved registers. Stock-precedented. Calls are still banned, and this needs opt_for_space: null, because any -ms level makes the compiler CALL a save helper. |
| opt_for_space: 3 | The default. Plain -O2 (null) unrolls hard, and a kernel can quintuple in size and blow the .audio budget. |
| init_edit_calls: true | The default. Keep it. Init calls every edit handler, which is how your knob values survive the init re-run the firmware does on EVERY chain edit. Without it, knobs silently revert to defaults whenever the user edits the chain. |
| strip: true | The default. The shipped blob loses its debug symbols, which are 40% of the file and which the loader never reads. |
| footswitch: {} | Opt into the firmware's momentary footswitch mode. See [Footswitch](#footswitch-momentary-unlatch-mode) below. |

## Footswitch: momentary (UNLATCH) mode

The footswitch is normally a latch: tap on, tap off. The firmware also has a
momentary mode, where the effect is ON only while the switch is held. Stock
effects like EXCITER expose it as a trailing ON/OFF parameter whose values
render LATCH / UnLATCH. The whole feature is firmware-owned: your kernel only
ever sees the bypass crossfade ramping in `coeff[SH_COEFF_BYPASS]` and cannot
tell a tap from a hold, so a kernel that handles bypass correctly gets
momentary for free.

Opting in takes a top-level `footswitch` block plus one trailing toggle
param (hardware-validated on an MS-70CDR+, 2026-07-25):

```json
"footswitch": {},
"params": [
  { "name": "Level", "max": 100, "default": 80,
    "explanation": "..." },
  { "name": "ON/OFF",           // the toggle: LAST param, after your knobs
    "values": ["LATCH", "UNLATCH"],
    "default": 0,               // LATCH: plain latching, the stock behaviour
    "footswitch_toggle": true,  // this param is the footswitch-mode toggle
    "trailing": true,           // shown after the knobs, not on a knob page
    "explanation": "LATCH: press toggles. UNLATCH: on only while held." }
]
```

The toggle must be the LAST param, `trailing: true` keeps it off the knob
pages (the pedal shows it in the param scroll, after your knobs), and the
`footswitch` block's defaults are the validated stock values; there is
nothing to configure in it.

The builder then emits four container pieces, found the hard way on
hardware: the toggle param with the stock footswitch flags, the firmware
config table wired into the caller struct, a special-function marker on the
bypass entry, and a table-end split so the pedal's param walk reaches the
toggle. Any one missing and the feature silently does not fire. REPORT.md
verifies all four, and a manifest without the keys builds byte-identical to
the pre-footswitch pipeline.

On the pedal: at LATCH the footswitch is completely normal, including the
hold-for-tuner shortcut. At UNLATCH the effect is ON only while pressed, the
tuner shortcut is suppressed (the manual documents that), and the pedal
draws its own UNLATCH banner across the icon. The defaults reproduce plain
latching, so shipping the toggle on an existing effect changes nothing
until the player selects UNLATCH.

What does NOT work, hardware-proven, so you do not spend a session on it:
folding footswitch mode into one of your normal UI selectors as a third
value. The firmware ignores the mode flags on a UI knob, and the combined
table shape mis-parses into a phantom parameter. The mode lives in a
separate trailing toggle, and it is strictly two states.

Momentary pairs naturally with an effect whose ON state selects something
rather than bypasses something: the validation build was a bus merger whose
footswitch picks between two effect groups, so UNLATCH gives
hold-one-group, release-for-the-other switching.

## Custom C edit handlers

By default, the cleanroom scaffold generates an assembly edit handler for each
knob that scales `0..max` linearly to `0.0..1.0` in `coeff[slot]`. When a knob
needs non-linear scaling, multi-slot updates, or host BPM sync (`"bpm_sync":
true`), you can write its edit handler directly in your `.c` file — no extra
manifest key is required:

* **Naming convention:** The generated `build/sh_params.h` defines
  `SH_EDIT_<NAME>` for every parameter using the exact same uppercased,
  sanitized identifier convention as `SH_PARAM_<NAME>` (e.g. a `"Time"` knob
  gets `SH_PARAM_TIME` and `SH_EDIT_TIME`, which expands to `Aw_P<k>_edit_c`).
* **Automatic discovery:** After `cl6x` compiles `kernel_c.obj`,
  `tools/zd2_make_effect.py` scans its symbol table; any parameter whose
  `Aw_P<k>_edit_c` symbol is defined is automatically wired through an assembly
  trampoline that fetches the raw click via `ctx+160` (`get_param`) and calls
  your C handler `(int click, float *coeff, void **ctx, int slot)`.
* **Sharing one helper across multiple knobs:** If two knobs (such as `Time L`
  and `Time R`) need the same logic, write one `static void edit_time(int
  click, float *coeff, void **ctx, int slot)` helper and bind both generated
  hooks to it:
  ```c
  SH_BIND_EDIT(SH_EDIT_TIME_L, edit_time)
  SH_BIND_EDIT(SH_EDIT_TIME_R, edit_time)
  ```
* **BPM-sync helper (`sh_note_to_ms`):** Calls the firmware's `ctx+136`
  `note_to_ms(note_idx, max_ms)` function and returns `1..max_ms`, or `0` if
  the host pointer is `NULL` or the result is out of range—so your handler can
  fall back to a safe default instead of writing an invalid delay length.

See [zd2-abi.md](zd2-abi.md#custom-c-edit-handlers-and-bpm_sync) for the full
contract, note-division index table, and register rules.

## Time and BPM sync

To sync a delay time or modulation rate to the pedal's global BPM:

* **In `manifest.json`:** Set `"bpm_sync": true` on the parameter so the
  firmware sets bit `0x20` on its table entry and re-invokes its edit handler
  whenever global BPM changes (not only when the user turns the knob).
* **In your `.c` edit handler:** Define `SH_EDIT_<NAME>` and call
  `sh_note_to_ms(ctx, note_idx, max_ms)` (a fail-closed wrapper around
  `ctx+136`), which returns the integer duration in ms (`1..max_ms`) for a
  zero-based note index (`0` = `1/16`, `3` = `1/8`, `6` = `1/4`, `7` = `1/4.`,
  up to `22` = `1/4 x16`), or `0` if unavailable.
* **Single-knob ms + sync pattern:** Map `0..ms_clicks` linearly to
  `min_ms..max_ms`, and clicks above `ms_clicks` to `note_idx = click -
  (ms_clicks + 1)`, falling back to a default ms value if `sh_note_to_ms`
  returns `0`:

```json
{ "name": "Time", "max": 687, "default": 300, "bpm_sync": true,
  "values_after": 680, "labels": ["1/16","1/8T","1/16.","1/8","1/4T","1/8.","1/4","1/4."] }
```

```c
void SH_EDIT_TIME(int click, float *coeff, void **ctx, int slot) {
    float ms = 300.0f;
    if (click <= 680) {
        ms = 20.0f + (float)click;
    } else {
        int synced = sh_note_to_ms(ctx, click - 681, 700);
        ms = (synced > 0) ? (float)synced : 500.0f;
    }
    coeff[slot] = ms;   /* read in SH_AUDIO_FN as coef[SH_PARAM_TIME] */
}
```

See [zd2-abi.md](zd2-abi.md#bpm-sync-note-indices-ctx136) for the complete
note-index and LCD glyph table.

## LFOs and modulation

Because `sinf`/`cosf` compile into banned runtime calls, modulation effects
generate LFOs inline inside the kernel:

* **Self-contained phase accumulator:** Store `float phase` in `instance[2]`
  (`state_bytes`), advance it by `freq_hz / 44100.0f` per sample (wrapping in
  `[0, 1)`), and shape it with a call-free waveform (triangle, parabolic sine,
  or Bhaskara/cubic approximation). For multi-phase chorus/phasers, derive
  `120°`/`240°` or quadrature outputs from one `(sin, cos)` pair.
* **BPM-synced LFOs:** Use `"bpm_sync": true` and `sh_note_to_ms(ctx, note_idx,
  max_ms)` in the rate knob's C edit handler to convert the synced period in ms
  to `freq_hz = 1000.0f / ms` (or store the normalized phase increment in
  `coeff[slot]`).
* **Host Q31 LFO ramps (`ctx[5]`/`ctx[9]`/`ctx[10]`):** Stock modulation
  effects sometimes stream Q31 ramps from `ctx+40`; for DIY kernels, keeping
  the LFO accumulator in `instance[2]` is simpler, avoids host ramp-slot
  dependencies, and is confirmed on hardware.

## External SDRAM delay buffers

`instance[2]` is for small per-instance scalar and filter state (`192` bytes
proven floor). Delay lines, reverbs, pitch shifters, and loopers use the
external SDRAM buffer at `instance[3]` (`705,600`-byte slot limit on the
16-bit EMIFB bus):

* **Always validate `instance[3]` first:** Read `dd = (const uint32_t *)instance[3]`
  and verify `dd != NULL`, `dd[0]` is 4-byte aligned and non-zero, `dd[2] >=
  NEED_BYTES`, and `dd[1] - dd[0] == dd[2]`; fail closed to silence otherwise.
* **Use power-of-two ring lengths** with bitmask indexing (`& (N - 1)`) and
  `+64`-byte (`+16`-float) skew between adjacent buffers to avoid L1D cache-set
  thrashing.

See [c6745-memory-hierarchy.md](c6745-memory-hierarchy.md) for the full
C6745 cache/SDRAM layout and confirmed slot sizes (up to the full `705,600`-byte
slot).

## The kernel

The generated `build/sh_params.h` defines the macros.

* Signature: `void SH_AUDIO_FN(void **instance, void **ctx)`, called once per
  audio block.
* The effect bus is `(float *)ctx[1]` (`SH_CTX_EFF`), processed IN PLACE: 16
  frames of channel A at [0..15], channel B at [16..31] (`SH_CH_B_OFFSET`).
  44.1 kHz, float32.
* Knob values live in `const float *coef = (const float *)instance[1]` at
  `coef[SH_PARAM_<NAME>]`: by default `0..1` (`knob/max`), `0..1.5` amplitude
  for `"curve": "stock_vol"`, or whatever scaled value a custom `SH_EDIT_<NAME>`
  C handler writes (see [Custom C edit handlers](#custom-c-edit-handlers) and
  [Time and BPM sync](#time-and-bpm-sync)).
* `coef[SH_COEFF_BYPASS]` is the firmware's bypass crossfade, ramping `0..1`.
  Mix `dry * (1 - fade) + wet * fade` and bypass is exact and click-free.
* Per-instance scalar state lives at `instance[2]`, `state_bytes` of it, zeroed
  at init, with `SH_STATE_GUARD` written at `SH_STATE_GUARD_WORD` so the
  kernel can fail closed before `_init` completes.
* External SDRAM delay/reverb buffers live at `instance[3]` (up to `705,600`
  bytes per slot; always validate its 3-word header before reading or writing).

Beyond `ctx[1]` (and read-only `ctx[0]` `SH_CTX_GTRIN` / `ctx+136` `sh_note_to_ms`
documented in [zd2-abi.md](zd2-abi.md)), do not touch undocumented context slots:
several hold live firmware state that will freeze the pedal if written to.

### The guard prologue, and the output clamp

These are mandatory. Both exist because their absence crashed a real pedal.

The firmware can run your audio function against an instance whose init has not
run yet. This is routine, not rare: the pedal LIVE-PREVIEWS every effect the
user scrolls past in the browser. A kernel that computes with garbage
coefficients writes Inf or NaN onto the bus, and the pedal's audio then latches
silent until it is power-cycled.

So every kernel does this:

```c
    unsigned ok = 1;
#ifdef SH_STATE_GUARD
    if (((const uint32_t *)instance[2])[SH_STATE_GUARD_WORD]
            != SH_STATE_GUARD)
        ok = 0;                  /* init has not run yet */
#endif
    float fade = coef[SH_COEFF_BYPASS];
    if (!(fade >= 0.0f && fade <= 1.0f))
        ok = 0;                  /* garbage or NaN fade */
    /* ...the same range check for every coefficient you consume... */

    if (!ok) {                   /* write SILENCE. Never forward whatever the
                                  * transitional bus happens to hold. */
        for (i = 0; i < SH_FRAMES; i++) {
            eff[i]                  = 0.0f;
            eff[i + SH_CH_B_OFFSET] = 0.0f;
        }
        return;
    }
    ...
    /* and at EVERY bus write. NaN fails any comparison, so this scrubs NaN,
     * Inf and torn-read garbage from everything you write. */
    if (!(out > -8.0f && out < 8.0f)) out = 0.0f;
    eff[i] = out;
```

The +/-8 bound: nothing legitimate in the shipped effects exceeds about 3.5.
Widen it if your kernel's honest output can approach 8. The cost is a couple of
float compares per sample, which is nothing.

One trade-off worth knowing. A math bug that produces NaN now sounds like quiet
one-sample dropouts instead of latching the pedal. When you are debugging
suspected kernel math, take the clamp out temporarily to make the bug audible,
then put it back.

One more way to defeat the guard, learned from a real crash: checking the
coefficients once at the top of the block, but then reading `coef[...]` again
inside the sample loop (declaring the coefficient pointer `volatile` forces
exactly that, because the compiler then reloads it from memory on every use).
The firmware can update coefficient memory while your block is running, so
those fresh reads can see values the check at the top never saw, and the loop
computes with unchecked data. Read each coefficient into a local variable
once, check the locals, and use only the locals in the loop. That is what the
gain kernel does.

### SAFE-DSP rules

The verifier enforces a discipline on the kernel, and each rule has a concrete
reason:

* No calls, which is what "leaf function" means. A call needs code to land in,
  and the blob links no runtime library; the firmware resolves no symbols for
  you either. A call to anything outside the blob is a jump into nowhere.
* No divides and no stdlib math are the same rule in disguise. This DSP has no
  divide instruction and no math library, so `/` and `sinf` both compile into
  calls to runtime helpers that are not in the blob. Use reciprocal and inline
  approximations instead.
* No stack and no callee-saved registers go together. The calling convention
  says registers A10..A15 and B10..B15 belong to the caller, so a kernel that
  touches them must save them first, and saving needs a stack frame. A kernel
  that stays out of both cannot corrupt the firmware's register state and
  needs no prologue at all.
* No statics. A static variable would land in a writable data section the blob
  does not carry, and even if it loaded, one static would be shared by every
  running instance of your effect. Per-instance state lives in `instance[2]`
  (`state_bytes` in the manifest), allocated per instance and zeroed at init.

Watch register pressure. Per-sample smoothing inside an interleaved loop can
push the compiler into callee-saved registers, which forces a stack frame that
the verifier rejects. The fixes that worked: smooth the staged values, and
share derived products across the two channels.

Big kernels can escape the no-stack rule with `allow_stack` and
`kernel_section`. "No calls" is absolute.

### Smoothing

A knob write is a step. Every audible-path parameter needs smoothing or it
zipper-clicks on a fast twist. For a level-like knob: `"curve": "stock_vol"` in
the manifest, plus a one-pole in the kernel, tau about 11 ms:

```c
    s += 0.002f * (target - s);    /* per sample, at 44.1 kHz */
```

`effects/gain/gain.c` is the reference.

### Signal levels

A guitar into the pedal measures about 0.24 average and 0.70 peak of float full
scale. That was measured on one rig, judged by ear.

It matters because desktop algorithms usually assume a signal that reaches
+/-1.0. Ported straight over, anything with a level-dependent nonlinearity is
inaudibly subtle at pedal levels. Such a port needs drive staging around its
nonlinearity: multiply the input by D, divide the output by D.

## What REPORT.md proves

The build is not done until every check in `build/REPORT.md` passes:

* Structural: the generated tables, handlers and descriptor match the manifest
  and the documented ABI. The relocations are only the three types the loader
  supports.
* SAFE-DSP asserts on the kernel (leaf, no stack, no calls), unless the
  manifest relaxed them.
* Provenance: the blob is the generated scaffold plus your compiled kernel, and
  the container and icon are synthesized from scratch. No stock file enters
  the build anywhere.
* CRC, and a byte-exact container round-trip.
* The container envelope: the constant 120 at header offset 4, a valid
  checksum, the MS Plus target bit, sections that tile the file exactly to
  the trailer, the constant-zero header bytes, a group byte that matches the
  effect ID, and a printable name and version. The icon's structure is
  checked the same way (the pedal parses it too). Every stock effect and
  icon satisfies these invariants, the build fails if its output does not,
  and the installer independently refuses to upload a file that fails them.

A build with a failed check never goes near a pedal, and never gets
distributed. See [ip-and-licensing.md](ip-and-licensing.md).

## Installing it

That is hardware territory. [../SAFETY.md](../SAFETY.md) has the procedure:
install the icon with the effect, read it back and compare, uninstall first
when replacing, and never save a patch that contains it.

The short version of everything that has ever gone wrong: read SAFETY.md.

## Needs investigating

* The real size of the `instance[2]` state grant. 192 bytes is proven. Stock
  effects have been seen using more.
