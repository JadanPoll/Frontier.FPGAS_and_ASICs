# 7-series memory and arithmetic

BRAM, FIFO and DSP48E1 contracts, datapaths, inference and implementation details. Check exact part capabilities and primitive parameter rules.

## Block RAM — RAMB18E1 and RAMB36E1

### Physical Architecture

**Tile organization:**

The XC7S50 contains 75 RAMB36E1 physical tiles. Each can be configured as:
- One RAMB36E1 (36Kb, True Dual Port or Simple Dual Port)
- Two independent RAMB18E1 (18Kb each), sharing the physical tile but operating independently

Total BRAM capacity: 75 × 36Kb = 2,700Kb = 337.5 KB.

**BRAM cascade placement:**

BRAM tiles occupy dedicated columns in the device floorplan. Like DSP48E1, they have dedicated cascade ports (`CASCADEOUTA`, `CASCADEOUTB`) that connect directly to the adjacent BRAM in the column — bypassing INT routing. This allows wide or deep memory arrays to be built from cascaded BRAMs with no routing delay between tiles.

### Port Configurations

**True Dual Port (TDP) mode:**

Both Port A and Port B are fully independent. Each has its own:
- Clock (`CLKA` / `CLKB`)
- Address (`ADDRA` / `ADDRB`)
- Data in/out (`DIA` / `DOA`, `DIB` / `DOB`)
- Write enable (`WEA` / `WEB`)
- Enable (`ENA` / `ENB`)

In TDP mode on RAMB36E1, each port is limited to 18-bit data width (plus 2 parity bits). For 36-bit width, use SDP mode.

**Simple Dual Port (SDP) mode:**

Port A is dedicated write; Port B is dedicated read. This removes the 18-bit width restriction and allows the full 36-bit (plus 4 parity bits) width. Effectively converts the BRAM into a single-clock or dual-clock 36-bit SRAM.

**Asymmetric port widths:**

TDP mode permits each port to have a different data width, as long as both are valid widths (1, 2, 4, 9, 18 for RAMB36E1). This enables patterns like:
- Port A writes 32-bit words; Port B reads individual bytes (4-bit port).
- Port A writes 1-bit serial data; Port B reads 16-bit parallel words.

The address range automatically adjusts — a narrower port has a proportionally larger address space covering the same physical storage.

**Width × Depth configurations (RAMB36E1):**

| Data Width (bits) | Depth (entries) | Parity Bits Included |
|---|---|---|
| 1 | 32,768 | No |
| 2 | 16,384 | No |
| 4 | 8,192 | No |
| 9 | 4,096 | Yes (1 per 8 data bits) |
| 18 | 2,048 | Yes |
| 36 | 1,024 | Yes (SDP mode only) |
| 72 | 512 | Yes (SDP TDP combined) |

### Read-Write Collision Behavior

When both ports address the same memory location in the same clock cycle, the behavior is determined by the `WRITE_MODE_A/B` parameter:

**`READ_FIRST`:** The read operation completes first — the old (pre-write) data appears on the read port. The write then commits. This is the safest mode for applications where reads and writes to the same address occur simultaneously and the read result matters.

**`WRITE_FIRST`:** The new (post-write) data immediately appears on the read port of the same port doing the write (write-through behavior). Reads from the other port may see the old value depending on timing. Useful for single-port SRAM-like semantics.

**`NO_CHANGE`:** The read output does not change during a write cycle. The output register holds its previous value. Lowest power consumption — recommended for write-only operations on one port where the read output is irrelevant.

### Output Register and Timing

The optional output register (`DOA_REG = 1`) adds a second pipeline stage to the read path:

```
Without output register: CLK → 1 cycle → data at DOA (Fmax limited by BRAM read + output routing)
With output register:    CLK → 2 cycles → data at DOA (Fmax improved; extra latency)
```

The output register is physically inside the BRAM tile, not in fabric. Enabling it increases the achievable Fmax for the memory read path because the critical path is split: the BRAM array access occurs in cycle 1, and the output registers sample the result in cycle 2 with a shorter timing arc to the fabric.

### Initialization

BRAM content can be pre-loaded at configuration time using `INIT_xx` parameters (for RAMB18E1: `INIT_00` through `INIT_1F`; for RAMB36E1: `INIT_00` through `INIT_3F`). Each parameter is 256 bits (64 hex digits).

The `INITP_xx` parameters initialize parity bits. For a bootloader or ROM implementation:

```systemverilog
RAMB36E1 #(
    .INIT_00(256'h0000...),   // First 256 bits of content
    .INIT_01(256'h...),
    // ... through INIT_3F
    .WRITE_WIDTH_A(36),
    .READ_WIDTH_B(36),
    .RAM_MODE("SDP"),
    .DOB_REG(0)
) boot_rom (
    .CLKBWRCLK(clk),
    .ADDRARDADDR(14'b0),      // Port A unused (write port in SDP)
    .CLKARDCLK(1'b0),
    .ADDRBRDADDR(addr),       // Port B read address
    .DOBDO(data_out),
    .ENARDEN(1'b0),
    .ENBWREN(1'b1),
    .REGCEAREGCE(1'b1),
    .REGCEB(1'b1),
    .RSTRAMARSTRAM(1'b0),
    .RSTRAMB(1'b0),
    .RSTREGARSTREG(1'b0),
    .RSTREGB(1'b0),
    .WEBWE(8'b0)
);
```

For practical use, Vivado's `$readmemh` synthesis directive is a cleaner alternative for initializing inferred BRAM.

## Hardened FIFO — FIFO18E1 and FIFO36E1

### Architecture — Why Hardened FIFOs Exist

A FIFO implemented in fabric requires:
1. A dual-port memory (BRAM or distributed RAM).
2. Read and write pointer registers.
3. Full and empty flag logic.
4. For asynchronous (dual-clock) FIFOs: Gray-code encoders for both pointers, two 2-FF synchronizer chains (one in each clock domain), and comparison logic to generate FULL/EMPTY flags.

The gray-code synchronization scheme is non-trivial and error-prone to implement manually. The RAMB36E1 tile contains this entire circuit — pointers, synchronizers, gray coders, and flag generators — in hardened silicon. `FIFO36E1` and `FIFO18E1` expose it as a ready-to-use primitive.

### Gray-Code Synchronization Internals

**Why gray code for CDC FIFOs:**

Write and read pointers are multi-bit values. Sending a binary counter value across a clock domain creates a CDC hazard — a counter transition from `0111` to `1000` changes 4 bits simultaneously. Any of those 4 bits may be in a metastable state when sampled by the receiving clock. A 2-FF synchronizer cannot guarantee resolution of all 4 bits within one clock period.

Gray code solves this: the encoding `0100` → `1100` (gray code for 3 → 4) changes exactly 1 bit. A 2-FF synchronizer needs to resolve only one metastable bit per transition — a much weaker requirement.

**The hardened FIFO's pointer scheme:**

```
Write domain:
  wr_ptr_bin (binary counter, incremented on each write)
  wr_ptr_gray = wr_ptr_bin XOR (wr_ptr_bin >> 1)  // binary → gray
  wr_ptr_gray → 2-FF synchronizer → read domain
  
Read domain:
  rd_ptr_bin (binary counter, incremented on each read)
  rd_ptr_gray = rd_ptr_bin XOR (rd_ptr_bin >> 1)
  rd_ptr_gray → 2-FF synchronizer → write domain
  
EMPTY flag (generated in read domain):
  empty = (synced_wr_ptr_gray == rd_ptr_gray)
  
FULL flag (generated in write domain):
  full = (wr_ptr_gray == {~synced_rd_ptr_gray[MSB:MSB-1], synced_rd_ptr_gray[MSB-2:0]})
  // (XOR of top 2 bits with synchronized read pointer, rest equal)
```

This entire logic is instantiated in silicon within the BRAM tile. There is no fabric consumption for the synchronizers, comparators, or gray coders.

**When to use `FIFO36E1` vs. a hand-built FIFO:**

Always use `FIFO36E1` for CDC data transfer unless:
- The FIFO depth or width does not fit (`FIFO36E1` maximum: 512 words × 72 bits, or 32K × 1 bit).
- You need a custom almost-full/almost-empty threshold not supported by the primitive.
- You need simultaneous read and write from the same domain through arbitrary addresses — the FIFO primitive does not support random access.

```systemverilog
// Asynchronous FIFO across two clock domains:
FIFO36E1 #(
    .DATA_WIDTH        (36),         // 32 data + 4 parity
    .FIFO_MODE         ("FIFO36"),
    .FIRST_WORD_FALL_THROUGH("TRUE"), // FWFT: data appears before RD_EN
    .DO_REG            (1),          // output register (adds 1 cycle latency)
    .EN_SYN            ("FALSE"),    // FALSE = async (dual-clock) mode
    .INIT              (72'h0),
    .SRVAL             (72'h0),
    .ALMOST_FULL_OFFSET (13'h80),    // assert AF when 128 from full
    .ALMOST_EMPTY_OFFSET(13'h80)
) async_fifo (
    .WRCLK       (clk_write),
    .WREN        (wr_en),
    .DI          (wr_data),
    .FULL        (fifo_full),
    .ALMOSTFULL  (fifo_almost_full),
    .WRCOUNT     (wr_count),
    .WRERR       (wr_error),

    .RDCLK       (clk_read),
    .RDEN        (rd_en),
    .DO          (rd_data),
    .EMPTY       (fifo_empty),
    .ALMOSTEMPTY (fifo_almost_empty),
    .RDCOUNT     (rd_count),
    .RDERR       (rd_error),

    .RST         (rst),              // async reset — asserted in write domain
    .RSTREG      (1'b0)
);
```

## DSP48E1 — Complete Datapath Reference

### Physical Architecture

**Tile layout:**

Each DSP48E1 tile is approximately 4× the height of a CLB tile in the physical device view. The tiles form vertical stripes in the device floorplan. On XC7S50, there are 120 DSP48E1 tiles.

**Full datapath:**

```
A[29:0] ──→ [A register (opt)] ──→┐
                                   ├──→ Pre-Adder: AD = D ± A[24:0]  ──→┐
D[24:0] ──→ [D register (opt)] ──→┘                                     │
                                                                          ├──→ Multiplier: M = AD × B (43-bit)
B[17:0] ──→ [B register (opt)] ─────────────────────────────────────────┘
                                                                          
C[47:0] ──→ [C register (opt)] ──→────────────────────────────────────────→┐
                                                                            ├──→ Post-Adder/ALU: P = Z ± (W + X + CIN)
PCIN[47:0] (from previous DSP) ──→ Z selector ───────────────────────────→│
P[47:0] (feedback)              ──→                                         │
                                                                            │
M (from multiplier above)       ──→ X selector ───────────────────────────→│
A:B (concatenated 48-bit)       ──→                                         │
                                                                            ▼
                                                              P[47:0] → [P register (opt)] → PCOUT
                                                              
                                        Pattern Detector: compares P to configurable mask/pattern
                                        → PATTERNDETECT, PATTERNBDETECT outputs
```

### Pipeline Registers

Every stage in the DSP datapath has optional input/output registers. Registering intermediate stages allows the DSP to operate at full clock frequency (550+ MHz) by splitting the datapath into balanced pipeline stages.

| Register | Parameter | Latency Added | Typical Use |
|---|---|---|---|
| A input register | `AREG = 1 or 2` | 1 or 2 cycles | High-Fmax designs |
| B input register | `BREG = 1 or 2` | 1 or 2 cycles | High-Fmax designs |
| D input register | `DREG = 1` | 1 cycle | When D path is used |
| AD (pre-adder) register | `ADREG = 1` | 1 cycle | When pre-adder is used |
| M (multiplier) register | `MREG = 1` | 1 cycle | Almost always set in FIR filters |
| C input register | `CREG = 1` | 1 cycle | When C path is used |
| P output register | `PREG = 1` | 1 cycle | Almost always set |

**Latency vs. throughput:**

A fully registered DSP48E1 (all registers enabled) has 3–4 cycles of pipeline latency but can accept a new input every clock cycle. An unregistered DSP48E1 has zero latency but runs at a much lower clock frequency — the combinational path through the multiplier alone is typically 2–3 ns, limiting Fmax to ~350 MHz.

### OPMODE and ALUMODE Encoding

`OPMODE[6:0]` selects which values feed the W, X, Y, Z inputs of the post-adder ALU. `ALUMODE[3:0]` selects the ALU operation.

**OPMODE field breakdown:**

```
OPMODE[6:4] — selects Z input:
  000: Z = 0
  001: Z = PCIN
  010: Z = P (accumulate mode)
  011: Z = C
  100: Z = P >> 17 (MACC_EXTEND mode)
  101: Z = PCIN >> 17

OPMODE[3:2] — selects Y input (typically 0 for multiply mode):
  00: Y = 0
  10: Y = 0 (in OPMODE[3:0] = 0101 — multiply mode)
  11: Y = C

OPMODE[1:0] — selects X input:
  00: X = 0
  01: X = M (multiplier output)
  10: X = P (feedback)
  11: X = A:B (48-bit concatenation of A[11:0]:B[17:0])
```

**Common OPMODE configurations:**

| OPMODE | ALUMODE | Operation | Typical Use |
|---|---|---|---|
| `7'b000_00_01` | `4'b0000` | `P = M` | Simple pipelined multiply |
| `7'b010_00_01` | `4'b0000` | `P = P + M` | Running accumulate (MAC) |
| `7'b011_00_01` | `4'b0000` | `P = C + M` | FIR tap: P = coeff_sum + a×b |
| `7'b000_00_11` | `4'b0000` | `P = A:B` | 48-bit load of A:B value |
| `7'b001_00_01` | `4'b0000` | `P = PCIN + M` | Systolic FIR cascade |
| `7'b010_00_11` | `4'b0000` | `P = P + A:B` | Wide accumulator |
| `7'b000_00_00` | `4'b0000` | `P = 0` | Clear accumulator |

### Pattern Detector

The pattern detector compares the P register output against two 48-bit constants: `PATTERN` and `MASK`. A bit set in MASK means "ignore this bit in the comparison."

```
PATTERNDETECT  = ((P & ~MASK) == (PATTERN & ~MASK))
PATTERNBDETECT = ((P & ~MASK) == (~PATTERN & ~MASK))
```

**Use cases:**

- **Overflow detection:** Set PATTERN to the maximum value for your fixed-point representation and MASK to the sign bit. PATTERNDETECT fires when the accumulator reaches the maximum.
- **Terminal count:** In a counter implemented as a DSP accumulator, set PATTERN to the terminal count value. PATTERNDETECT signals when the counter reaches its target.
- **Convergent rounding:** PATTERNBDETECT is used in the convergent rounding algorithm to detect "round half to even" cases.

### DSP Cascade Chain

The cascade ports (`PCIN → PCOUT`, `ACIN → ACOUT`, `BCIN → BCOUT`) run strictly North in the DSP column — the same directional constraint as CARRY4. A chain of N cascaded DSPs must occupy N consecutive rows in a single DSP column.

**FIR filter systolic array:**

```
Tap 0:  P = coeff[0] × sample[0]       → PCOUT ─→
Tap 1:  P = PCIN + coeff[1] × sample[1] → PCOUT ─→
Tap 2:  P = PCIN + coeff[2] × sample[2] → PCOUT ─→
...
Tap N:  P = PCIN + coeff[N] × sample[N] → result

Each PCIN → PCOUT transition has a fixed 0.1–0.3 ns cell delay
(characterized in the speed file) — no INT routing delay.
```

This zero-routing-overhead cascade is the reason DSP48E1-based FIR filters routinely achieve 500+ MHz on 7-Series devices.

Source material: [Vivado.Synthesis_and_Primitives.md](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs/blob/81b91d30532b7e93897256bc28fa3ecd8e535ea5/EDA/Vivado.Synthesis_and_Primitives.md) · [Architecture.md](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs/blob/81b91d30532b7e93897256bc28fa3ecd8e535ea5/Devices/FPGA.AMD.Spartan7.XC7S50/Architecture.md). Extracted from historical notes; numerical claims, device applicability and tool-version behavior require verification against the relevant manuals and pinned sources.
