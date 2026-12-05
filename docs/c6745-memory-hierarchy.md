# TMS320C6745 Memory and Audio Latency Guide

**Applicability:** Zoom MS Plus series (hardware-verified on MS-70CDR+, firmware `1.20`)
**Verification status:** `VERIFIED-HW` unless marked `STATIC-ONLY`
**Scope:** External SDRAM (EMIFB), L1P/L1D/L2 caches, EDMA3, and DSP access patterns

> **NOTE:** Every audio and parameter handler receives `void **instance` as its
> first argument (see [zd2-abi.md](zd2-abi.md#the-instance)):
> - `instance[0]` — Host parameter object for `get_param`.
> - `instance[1]` — Live `float32` coefficient table (`coef[16]`).
> - `instance[2]` — Per-instance state area (`192` B proven safe floor).
> - `instance[3]` — Pointer to the slot's 3-word external SDRAM descriptor.

The Zoom MS Plus pedals run on a **TI TMS320C6745** DSP. External SDRAM sits
behind a 16-bit bus (**EMIFB**) and two levels of on-chip cache (**L1P / L1D /
L2**). The DSP core executes up to 8 instructions per cycle, while SDRAM is
much slower. Memory access order and buffer spacing decide whether an effect
runs fast or stalls on RAM.

---

## 1. External SDRAM: The 16-Bit EMIFB Bus

The 176-pin **TMS320C6745** has a **16-bit external SDRAM bus** (**EMIFB**).
The MS-70CDR+ has 8 MB of SDRAM in total. It allocates `705,600` bytes
(`176,400` `float32` samples) per effect slot at `instance[3]`.

- **Single `float32` transfer:** One 32-bit float requires **2** 16-bit
  transfers over EMIFB.
- **L1D cache-line fill (`64` B):** Pulling 16 `float32` samples requires
  **32** 16-bit transfers.
- **L2 cache-line fill (`128` B):** Pulling 32 `float32` samples requires
  **64** 16-bit transfers.
- **Page hit (same row):** Consecutive reads in an open SDRAM row stream at
  1 halfword per EMIFB clock after the initial `CAS` delay.
- **Page miss (row conflict):** Jumping to a different row in the same bank
  forces a Precharge (`tRP`) → Activate (`tRCD`) → CAS (`CL`) cycle. Each row
  conflict adds dozens of stall cycles.

### 1.1 Per-Slot SDRAM Buffer (`instance[3]`)

Each effect slot receives a pre-allocated SDRAM delay buffer. A 3-word
(`uint32_t[3]`) descriptor at `instance[3]` defines its bounds:

| Word | Field | Meaning |
|---|---|---|
| `dd[0]` | `base_addr` | Start address of the slot SDRAM buffer (4-byte aligned, non-zero). |
| `dd[1]` | `end_addr` | End address of the buffer (`base_addr + size_bytes`). |
| `dd[2]` | `size_bytes` | Buffer size in bytes (`705,600` B = `176,400` `float32` samples = 4.0 s at 44.1 kHz). |

- **Slot budget:** Stock 4-second delays index up to $D_{\max} = (4000 \times 441) / 10 = 176{,}400$ samples (`705,600` B) inside `[dd[0], dd[1])`. Firmware `1.20` allocates 6 contiguous slots (`4,233,600` B ≈ `4.04 MB` of the 8 MB SDRAM; `STATIC-ONLY`).
- **Confirmed DIY sizes (`VERIFIED-HW`, MS-70CDR+ `1.20`):**
  - `705,536` B (full slot): 8×8 modulated Hadamard FDN reverb with 6-stage
    all-pass diffusion, stereo pre-delay, and `+64`-byte L1D skew pads.
  - `524,352`–`524,544` B (`~512 KB`): stereo `2 × 65,536`-sample ring buffers
    with `+64`-byte skew (`~1.49` s stereo), leaving `~181 KB` free.
  - `164,480` B (`~160.6 KB`): multi-line stereo reverb.
  - `32,768` B (`32 KB`): `2 × 4,096`-sample stereo pitch buffers.
- **Recommended DIY cap:** Keep normal designs at or below **`529,200` bytes**
  (3.0 s mono / 1.5 s stereo) to retain a 1.0 s (`176,400` B) safety margin.

> **CAUTION:** Validate all three words of `instance[3]` before you dereference
> `dd[0]`. During patch changes or browser live-preview, `Fx_*` can run before
> slot pointers are valid. Output silence if any check fails.

```c
const uint32_t * restrict dd = (const uint32_t * restrict)instance[3];
uintptr_t dbaseAddr = 0u;
if (!dd) {
    ok = 0u;
} else {
    uint32_t b = dd[0], e = dd[1], sz = dd[2];
    if (b == 0u || (b & 3u) != 0u || sz < NEED_BYTES || e <= b || (uint32_t)(e - b) != sz) {
        ok = 0u;
    } else {
        dbaseAddr = (uintptr_t)b;
    }
}
```

---

## 2. Cache Hierarchy (L1D → L2 → SDRAM)

Three on-chip memory blocks sit between CPU registers and external SDRAM:

- **L1P (`32 KB`):** Direct-mapped program cache (`32`-byte line = 8 instructions).
- **L1D (`32 KB`):** 2-way set-associative data cache (`64`-byte line = 16 `float32` samples).
- **L2 (`256 KB`):** 4-way set-associative unified cache/SRAM (`128`-byte line = 32 `float32` samples).

When `Fx_*` loads a sample (`LDW`), the hardware checks **L1D → L2 → EMIFB/SDRAM**:

| Memory Tier | Size and Layout | Line Size | Approx. Latency | Typical Contents |
|---|---|---|---|---|
| **Registers** | 64 × 32-bit (`A0..A31`, `B0..B31`) | 4 B / 8 B | **1 cycle** (up to 2 loads/cycle) | Unpacked `instance[2]` state (`st_*`), block constants (`k_*`), active samples. |
| **L1D Cache** | 32 KB, 2-way | **64 B** (16 floats) | **1 cycle** (4 delay slots hidden by `SPLOOP`) | `ctx[1]` bus (`128` B), `instance[1]` (`64` B), `instance[2]` (`192` B), stack (`B15`), active delay taps. |
| **L2 Cache / SRAM** | 256 KB, 4-way | **128 B** (32 floats) | **~8–12 cycles** (L1D miss → L2 hit) | Firmware `ctx`, audio buses (`ctx[0..2]`), ramp buffers (`ctx[7..10]`), and per-slot parameter state in L2 SRAM (`STATIC-ONLY`, FW `1.20`); cached `.text`, `.const`, and short delay lines (`<= 32–64 KB`). |
| **EMIFB SDRAM** | 8 MB off-chip (`705,600` B/slot) | 64 B / 128 B fills | **~65–85 cycles** (page hit)<br>**~110–150+ cycles** (row conflict) | Long delays, loopers, and multi-tap reverb tanks (6 contiguous slots = `4.04 MB`). |

### 2.1 TI C674x Cache and Stack Rules

- **L1D is read-allocate only:** An L1D write miss does not fetch a 64-byte
  line into L1D. It streams through the 4-entry write buffer to L2/SDRAM
  without evicting hot L1D read lines. Sequential writes (`buf[wpos] = x`) do
  not pollute L1D lines that hold active read taps (`buf[rpos]`).
- **L2 is write-allocate:** L2 caches both reads and writes in 128-byte lines.
- **Hot audio buses stay on-chip (`STATIC-ONLY`, FW `1.20`):** The firmware
  places `ctx`, `ctx[0..2]`, and `ctx[7..10]` in on-chip L2 SRAM. Audio-bus
  accesses do not stall on EMIFB/SDRAM.
- **Stack memory depends on thread tier:** `Fx_*` runs in the audio Swi on the
  shared TI SYS/BIOS system stack. Control handlers and `ctx+52..80` timers run
  on dedicated Task stacks (as small as `2 KB`). Keep stack arrays small (see
  [rtos-execution-model.md](rtos-execution-model.md)).

### 2.2 L1D Address Mapping

The 2-way L1D cache forms a table of **`128` sets (rows) × `2` ways (columns)**
(`256` sets if no L1D is reserved as SRAM). Each cell holds one tag and one
**64-byte line** (16 `float32` samples). The CPU splits every 32-bit address
into three fields:

```
31                    13 12          6 5            0
+-----------------------+-------------+--------------+
|        Tag (19)       | Set Idx (7) | Offset (6)   |
+-----------------------+-------------+--------------+
  "which 8 KB region?"    "which row?"  "byte 0..63"
```

1. The CPU selects one row: `row = cache[Set_Index]`.
2. The CPU compares `Tag` against `row[0].tag` and `row[1].tag`.
3. On a hit, the CPU returns the word at `Offset` in 1 cycle.
4. On a miss, the CPU fetches 64 bytes from L2/SDRAM and replaces the older
   way.

### 2.3 Cycle Budget per Audio Block

At `44.1 kHz` with 16 stereo frames per block, the pedal calls `Fx_*` every
**`362.8` microseconds** (`2,756.25` calls/sec). At `300`–`375 MHz`, the entire
6-slot chain plus firmware shares `110,000`–`135,000` cycles per block
(`~7,000`–`8,400` cycles per stereo sample). One SDRAM row-conflict miss
(`~120` cycles) costs as much as hundreds of pipelined float multiplies and
adds (`MPYSP` / `ADDSP`).

---

## 3. EDMA3 and Cache Coherency

The TMS320C6745 includes an **EDMA3** DMA controller:

- **Firmware audio I/O:** The firmware uses EDMA3 to transfer 16-frame audio
  blocks between **McASP** (ADC/DAC) and internal RAM in the background.
- **Direct physical access:** EDMA3 and peripheral controllers (McASP, SPI)
  bypass L1D and L2 caches and access physical memory directly. The firmware
  manages cache writeback and invalidation for its own DMA buffers.
- **ZD2 plugins:** Dynamically loaded `.ZD2` effects do not own EDMA channels
  or interrupts. They read and write memory through L1D and L2 caches.

---

## 4. Four Common DSP Access Patterns

```
  C674x Core (A0..A31, B0..B31)
       │  2x 32-bit loads/cycle (.D1 + .D2)
       ▼
  ┌────────────────────────────────────────────────────────┐
  │ L1D Cache (32 KB, 2-Way Set-Associative, 64 B Line)    │ ◄── Pattern A: ctx[1] (128 B) & instance[2] (192 B)
  │   1 Line = 16 consecutive float32 samples              │     stay 100% pinned here (0 misses in loop)
  └───────────────────────────┬────────────────────────────┘
                              │ L1D Miss (64 B fill, ~8-12 cycles from L2)
                              ▼
  ┌────────────────────────────────────────────────────────┐
  │ L2 Unified Cache (256 KB, 4-Way, 128 B Line)           │ ◄── Pattern C: 32 KB pitch ring buffer
  │   1 Line = 32 consecutive float32 samples              │     fits inside L2 when not evicted by other slots
  └───────────────────────────┬────────────────────────────┘
                              │ L2 Miss (32 or 64 x 16-bit transfers over EMIFB)
                              ▼
  ┌────────────────────────────────────────────────────────┐
  │ EMIFB 16-Bit External SDRAM (8 MB total; 705 KB/slot)  │ ◄── Pattern B & D: Multi-second delays & multi-line
  │   RowHit: ~65-85 cycles   RowConflict: ~110-150 cycles │     tanks (spatial locality & set skew critical!)
  └────────────────────────────────────────────────────────┘
```

### 4.1 Pattern A: Register-Only State (Filters, Drives, Dynamics)

1. Copy `instance[2]` (`<= 188` B, at most 3 L1D lines) into local C variables
   (`st_*`) before the 16-sample loop.
2. Compute block-rate knob math (`sinf`, `rcp`, `expf`) once before the loop.
3. Inside the loop, touch only `eff[i0]` (Left, 1 L1D line) and `eff[i0 + 16]`
   (Right, 1 L1D line).
4. **Result:** 0 L1D misses, 0 L2 accesses, and 0 SDRAM transfers inside the
   sample loop.

### 4.2 Pattern B: Sequential Single- or Dual-Tap Delay

1. Advance `wpos` by `+1` sample (`+4` bytes) per frame.
2. Read `buf[(wpos - D) & mask]`, which also advances by `+1` sample per frame.
3. Each tap misses L1D at most once per 16-sample block when it crosses a
   64-byte boundary. The other 15 frames hit L1D in 1 cycle.
4. Four-point cubic interpolation (`16` B wide) stays inside one L1D line 81%
   of the time.
5. **Result:** At most 1 cache-line fill per tap per block (`~6` cycles/sample
   amortized even on an SDRAM miss).

### 4.3 Pattern C: 1D Search / Mini-WSOLA Pitch Shifters

A WSOLA grain crossfade searches `[-128..+128]` samples (`256` floats = `1,024`
B = `16` L1D lines) to minimize $\sum_{k=0}^{15} |\text{ref}[k] - \text{cand}[k]|$.

1. Copy `ref[16]` (`64` B = 1 L1D line) to the stack (`B15`) once before the
   search.
2. Run a coarse scan across the `1,024`-byte window first to warm the 16 L1D
   lines in order.
3. Refine within `+-8` samples (`+-32` B) using lines already in L1D.
4. Limit searches to at most 1 per 16-frame block.

### 4.4 Pattern D: Multi-Line Reverb Tanks and L1D Hash Collisions

A `.ZD2` effect has no `malloc()`. You slice the flat `instance[3]` SDRAM array
(`float *sdram = (float *)dd[0]`) with pointer offsets.

#### Power-of-Two Collision Trap

If a reverb places **8 ring buffers of `1024` floats (`4096` B = `0x1000` B)**
back to back, all 4 even buffers share the same L1D Set Index (`bits 12..6`):

```c
float *dline_0 = sdram + 0 * 1024;   // base + 0x0000
float *dline_1 = sdram + 1 * 1024;   // base + 0x1000
float *dline_2 = sdram + 2 * 1024;   // base + 0x2000
```

```
Address        | Tag (31..13) | Set Index (12..6) | Offset (5..0)
---------------+--------------+-------------------+--------------
base + 0x0000  | ...000       | 0000000  (Set 0)  | 000000
base + 0x2000  | ...001       | 0000000  (Set 0)  | 000000
base + 0x4000  | ...010       | 0000000  (Set 0)  | 000000
base + 0x6000  | ...011       | 0000000  (Set 0)  | 000000
```

All 4 even buffers map to `cache[0]`, and all 4 odd buffers map to `cache[64]`.
Because each set has only 2 ways, touching 4 buffers per sample evicts lines
before `wpos + 1` can reuse the other 15 floats. This causes conflict misses on
every sample.

#### Fix: `+64`-Byte (`+16`-Float) Stride Padding

Add 1 unused cache line (`64` B = `16` floats) after each buffer (`1040`-float
stride), while keeping `wpos & 1023u` for wrapping:

```c
float * restrict dline_0 = sdram + 0u * 1040u;   // base + 0x0000
float * restrict dline_1 = sdram + 1u * 1040u;   // base + 0x1040
float * restrict dline_2 = sdram + 2u * 1040u;   // base + 0x2080
```

Adding `0x40` (`64` B) increments bit 6 (the lowest Set Index bit) and keeps
64-byte alignment. It costs only `512` B across 8 buffers (`0.07%` of the
slot):

```
Address        | Tag (31..13) | Set Index (12..6) | Offset (5..0)
---------------+--------------+-------------------+--------------
base + 0x0000  | ...000       | 0000000  (Set 0)  | 000000
base + 0x2080  | ...001       | 0000010  (Set 2)  | 000000
base + 0x4100  | ...010       | 0000100  (Set 4)  | 000000
base + 0x6180  | ...011       | 0000110  (Set 6)  | 000000
```

All 8 buffers now map to 8 separate sets (`cache[0, 2, 4, 6]` and
`cache[65, 67, 69, 71]`). Fetches drop from 128 per block to 8 per block
(**16× fewer RAM stalls**).

---

## 5. Practical Rules for Effect Authors

1. Unpack `instance[2]` into local C variables before the 16-sample loop.
2. Move transcendental math (`sin`, `cos`, `tan`, `exp`, `log`, `pow`, `1/x`)
   out of the 16-sample loop.
3. Pad parallel power-of-two SDRAM buffers by `+64` bytes (`+16` floats) to
   avoid 2-way L1D set collisions.
4. Copy small search windows to the stack once and limit SDRAM searches to 1
   per 16-frame block.
5. Prefer short inline math (`_rcpsp`, `_rsqrsp`, or polynomials) over random
   lookups in large `.const` tables.
