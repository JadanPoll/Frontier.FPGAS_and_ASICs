# 7-series clocking and I/O

Clock networks, MMCM/PLL, SelectIO, serialization and programmable delays. Distinguish HR/HP bank and device-specific availability. See [CDC](../../Engineering/Timing.CDC.md) for crossing design.

## I/O Primitives — Buffers, Delays, and SERDES

### IBUF / OBUF / IOBUF

**Physical path:**

Every signal entering or exiting the FPGA must pass through an IOB (I/O Block) tile. The IOB tile contains input buffers (ILOGIC), output buffers (OLOGIC), and programmable delay elements. On Spartan-7, all I/O banks are HR (High Range) — maximum VCCO 3.3V, maximum toggle frequency ~250 MHz for LVCMOS.

`IBUF`, `OBUF`, and `IOBUF` are the software handles to the physical buffer circuits. Vivado auto-inserts them on top-level ports during synthesis. Direct instantiation gives explicit control over:

| Parameter | `IBUF` | `OBUF` | `IOBUF` |
|---|---|---|---|
| `IOSTANDARD` | ✓ | ✓ | ✓ |
| `DRIVE` | — | ✓ (4–24 mA) | ✓ |
| `SLEW` | — | ✓ (SLOW/FAST) | ✓ |
| `IBUF_LOW_PWR` | ✓ | — | ✓ |

**Differential buffers:**

`IBUFDS` and `OBUFDS` implement LVDS, MINI_LVDS, and RSDS differential I/O. On HR banks, there is no on-chip differential termination — a 100Ω external resistor across the differential pair at the receiver is required. Without termination, signal reflections at the unterminated end cause bit errors at high frequencies.

```systemverilog
// LVDS differential input pair:
IBUFDS #(
    .IOSTANDARD ("LVDS"),
    .DIFF_TERM  ("FALSE")  // No on-chip termination on HR banks — must be external
) diff_in (
    .I  (clk_p),   // positive pin
    .IB (clk_n),   // negative pin
    .O  (clk_se)   // single-ended to fabric
);

// LVDS differential output pair:
OBUFDS #(
    .IOSTANDARD ("LVDS"),
    .SLEW       ("SLOW")
) diff_out (
    .I  (data_out),
    .O  (data_p),
    .OB (data_n)
);
```

---

### IDELAYE2 — Programmable Input Delay

**Tap resolution and calibration:**

Each IDELAYE2 tap introduces a delay of:

```
tap_delay = 1 / (32 × 2 × F_REFCLK)

At F_REFCLK = 200 MHz:
tap_delay = 1 / (32 × 2 × 200 × 10^6) = 78.125 ps per tap
Max delay  = 31 taps × 78.125 ps = 2.42 ns
```

The formula derives from the IDELAYCTRL calibration mechanism. The IDELAYCTRL monitors the 200 MHz reference clock and continuously adjusts the analog delay circuits in each IDELAYE2 so that 32 taps equals exactly one half-period of the reference (2.5 ns at 200 MHz). This calibration compensates for process, voltage, and temperature (PVT) variation — without IDELAYCTRL, tap delay is uncalibrated and varies by ±40% across PVT corners.

**IDELAYCTRL requirement:**

One `IDELAYCTRL` primitive must be instantiated per I/O bank containing IDELAYE2 instances. It must be clocked at exactly 200 MHz (±10 MHz). Vivado issues DRC error `REQP-1712` if IDELAYE2 is present without a valid IDELAYCTRL.

**IDELAY_TYPE modes:**

| Mode | Description | Use Case |
|---|---|---|
| `"FIXED"` | Delay set at configuration time by `IDELAY_VALUE` | Stable PCB environment, known trace delay |
| `"VARIABLE"` | Delay adjustable at runtime via `CE` and `INC` | Adaptive systems, sweep during calibration |
| `"VAR_LOAD"` | Delay loaded from `CNTVALUEIN` bus | Fast load from a controller |

**Source-synchronous alignment example:**

In a parallel camera interface (e.g., 8-bit parallel at 100 MHz), each data bit arrives at a slightly different time due to PCB trace length mismatch. IDELAYE2 allows per-bit alignment:

```
Bit 0 trace: 3.2 cm → ~220 ps delay → use 3 taps to add ~235 ps to match bit 7
Bit 7 trace: 4.8 cm → ~330 ps delay → reference (no delay added)
→ Result: all 8 bits arrive aligned at the sampling clock edge
```

```systemverilog
// Per-bit IDELAY for parallel interface alignment:
genvar i;
generate
    for (i = 0; i < 8; i++) begin : data_delay
        IDELAYE2 #(
            .IDELAY_TYPE  ("VAR_LOAD"),
            .IDELAY_VALUE (0),
            .REFCLK_FREQUENCY(200.0),
            .DELAY_SRC    ("IDATAIN"),
            .DATA_TYPE    ("DATA")
        ) idelay_i (
            .IDATAIN    (raw_data[i]),
            .DATAOUT    (delayed_data[i]),
            .C          (clk),
            .CE         (1'b0),
            .INC        (1'b0),
            .LD         (load_delay[i]),
            .LDPIPEEN   (1'b0),
            .CNTVALUEIN (delay_value[i]),  // per-bit delay from calibration
            .CNTVALUEOUT(),
            .CINVCTRL   (1'b0),
            .REGRST     (1'b0)
        );
    end
endgenerate

// One IDELAYCTRL per bank — clocked at exactly 200 MHz:
IDELAYCTRL idelayctrl_bank0 (
    .REFCLK (clk_200),
    .RST    (idelayctrl_rst),
    .RDY    (idelayctrl_ready)
);
```

---

### ISERDESE2 / OSERDESE2 — High-Speed Serial I/O

**Deserialization architecture:**

`ISERDESE2` captures high-speed serial data from a pad and deserializes it to a wider parallel word at a lower fabric frequency. It operates using two clocks:
- `CLK` — the bit-rate clock (e.g., 400 MHz for 400 Mbps data)
- `CLKDIV` — the word-rate clock = CLK / DATA_WIDTH (e.g., 50 MHz for 8-bit words at 400 MHz bit rate)

Internally, ISERDESE2 contains a chain of flip-flops clocked by both rising and falling edges of `CLK` (in DDR mode), capturing `DATA_WIDTH` bits per `CLKDIV` period.

**DATA_WIDTH and DATA_RATE combinations:**

| DATA_RATE | DATA_WIDTH | Effective Bit Rate |
|---|---|---|
| `"SDR"` | 2, 3, 4, 5, 6, 7, 8 | CLK × 1 |
| `"DDR"` | 4, 6, 8 | CLK × 2 |

For 8-bit DDR mode at CLK = 200 MHz: effective bit rate = 400 Mbps, CLKDIV = 50 MHz.

**BITSLIP alignment:**

The ISERDESE2 receiver does not know which bit in the incoming stream is the first bit of a word boundary. BITSLIP shifts the word alignment by one bit per pulse. A standard calibration procedure:
1. Transmitter sends a known training pattern (e.g., `8'b10110001`).
2. Receiver compares received word to expected pattern.
3. If mismatch, pulse BITSLIP once and check again.
4. Repeat until the received word matches — alignment is found.
5. Lock the alignment and begin normal data reception.

```systemverilog
ISERDESE2 #(
    .DATA_RATE       ("DDR"),
    .DATA_WIDTH      (8),
    .INTERFACE_TYPE  ("NETWORKING"),
    .NUM_CE          (2),
    .IOBDELAY        ("BOTH"),          // delay both clock and data paths
    .DYN_CLKDIV_INV_EN("FALSE"),
    .DYN_CLK_INV_EN  ("FALSE"),
    .OFB_USED        ("FALSE"),
    .SERDES_MODE     ("MASTER")
) iserdes_inst (
    .CLK        (clk_400),              // bit clock
    .CLKB       (~clk_400),             // inverted bit clock (DDR)
    .CLKDIV     (clk_50),              // word clock = CLK/8
    .CLKDIVP    (1'b0),
    .D          (data_from_idelay),     // from IDELAYE2 output
    .DDLY       (1'b0),
    .CE1        (1'b1), .CE2(1'b1),
    .RST        (rst),
    .BITSLIP    (bitslip_pulse),
    .Q1         (q_word[0]),           // Q1 = oldest bit
    .Q2         (q_word[1]),
    .Q3         (q_word[2]),
    .Q4         (q_word[3]),
    .Q5         (q_word[4]),
    .Q6         (q_word[5]),
    .Q7         (q_word[6]),
    .Q8         (q_word[7]),           // Q8 = newest bit
    .O          (),
    .SHIFTOUT1  (), .SHIFTOUT2  (),
    .SHIFTIN1   (1'b0), .SHIFTIN2(1'b0)
);
```

## Clocking Primitives — BUFG, BUFR, MMCM, PLL

### The Clock Distribution Hierarchy

```
External oscillator → IOB (IBUF/IBUFDS) → BUFG → H-Tree root
                                                      │
                                        ┌─────────────┴──────────────┐
                                  HROW (region 0)              HROW (region 1)
                                        │                            │
                              Clock Spine (N/S)            Clock Spine (N/S)
                                        │                            │
                              FF clock inputs                FF clock inputs
                              (hardwired, not PIPs)
```

**H-Tree skew properties:**

The H-Tree is a balanced binary tree of copper wires physically designed so all leaf nodes (FF clock inputs) have equal electrical path length from the root. On XC7S50, this achieves chip-wide clock skew below ~200 ps. BUFGs are required to drive the H-Tree — routing a clock through the INT fabric would produce skew measured in nanoseconds.

**Maximum active clocks:**

- 32 BUFG primitives available on XC7S50 total.
- Maximum 12 active clocks within any single clock region simultaneously (DRC error `CLOCK-012` if exceeded).
- BUFR is regional and does not count against the global BUFG limit.

### BUFGCE — Clock Buffer with Enable

`BUFGCE` (Global Clock Buffer with Clock Enable) is a variant of BUFG with an enable input. When `CE = 0`, the clock output is held low — no transitions reach the flip-flops fed by this buffer.

This is **true clock gating** — unlike FF-level CE which merely prevents the FF from updating, BUFGCE stops the clock signal itself from propagating. The clock tree capacitance in the gated region stops switching, saving both FF dynamic power and the significant clock tree power.

```systemverilog
BUFGCE clk_gate (
    .I  (clk_in),
    .CE (subsystem_active),  // 0 = clock stopped, 1 = clock running
    .O  (clk_gated)
);
```

**Glitch-free requirement:** The CE input must be synchronous with the clock for glitch-free switching. Asserting CE asynchronously may cause a partial clock pulse at the output, which can corrupt flip-flop state. The standard pattern: gate CE with a FF in the domain being gated, ensure CE changes only when the clock output would be low (for active-high clock).

### MMCME2 vs. PLLE2 — Choosing the Right Block

Both are clock synthesis blocks (PLL-like), but with different capabilities:

| Feature | `PLLE2_BASE/ADV` | `MMCME2_BASE/ADV` |
|---|---|---|
| Output clocks | 6 (`CLKOUT0–5`) | 7 (`CLKOUT0–6`) |
| Fractional divide | No | Yes (`CLKOUT0` only, 0.125 steps) |
| Dynamic phase shift | No | Yes (`PSEN/PSINCDEC`, ~14 ps steps) |
| Spread spectrum | No | Yes (for EMI reduction) |
| Intrinsic jitter | Lower | Higher (more complex analog circuit) |
| VCO frequency range | 600–1200 MHz | 600–1200 MHz (Spartan-7) |

**When to choose PLL:**

The PLL (`PLLE2`) has lower intrinsic output jitter — typically 50–100 ps RMS less than the MMCM. For applications where clock quality is paramount (ADC sampling clocks, high-speed SERDES reference clocks), prefer PLL. If you need fractional frequency synthesis or dynamic phase shift, MMCM is required.

**VCO frequency constraint:**

Both blocks require the internal VCO to operate between 600 and 1200 MHz (for Spartan-7). This constraint is hard — violating it causes the PLL/MMCM to either fail to lock or produce a noisy, unreliable output.

```
F_VCO = F_IN × (CLKFBOUT_MULT / DIVCLK_DIVIDE)
F_OUTn = F_VCO / CLKOUTn_DIVIDE

Verify: 600 ≤ F_VCO ≤ 1200 MHz
```

**Worked example — 24 MHz crystal input, need 200 MHz, 100 MHz, 48 MHz:**

```
Goal: F_VCO in range, all outputs derivable from it

Try: DIVCLK_DIVIDE = 1, CLKFBOUT_MULT = 50
  F_VCO = 24 × 50 / 1 = 1200 MHz  ✓ (at upper limit)

  CLKOUT0_DIVIDE = 6   → 1200/6  = 200 MHz  ✓
  CLKOUT1_DIVIDE = 12  → 1200/12 = 100 MHz  ✓
  CLKOUT2_DIVIDE = 25  → 1200/25 = 48 MHz   ✓
```

```systemverilog
MMCME2_BASE #(
    .CLKIN1_PERIOD   (41.667),  // 24 MHz → 41.667 ns period
    .CLKFBOUT_MULT_F (50.0),    // VCO = 1200 MHz
    .DIVCLK_DIVIDE   (1),
    .CLKOUT0_DIVIDE_F(6.0),     // 200 MHz
    .CLKOUT1_DIVIDE  (12),      // 100 MHz
    .CLKOUT2_DIVIDE  (25),      // 48 MHz
    .CLKOUT0_PHASE   (0.0),
    .CLKOUT1_PHASE   (0.0),
    .CLKOUT2_PHASE   (0.0)
) mmcm_i (
    .CLKIN1   (clk_24_in),
    .CLKFBIN  (clkfb),
    .CLKFBOUT (clkfb),
    .CLKOUT0  (clk_200_raw),
    .CLKOUT1  (clk_100_raw),
    .CLKOUT2  (clk_48_raw),
    .LOCKED   (pll_locked),
    .PWRDWN   (1'b0),
    .RST      (1'b0)
);

// Buffer all outputs — never use unbuffered MMCM outputs in fabric
BUFG bg0 (.I(clk_200_raw), .O(clk_200));
BUFG bg1 (.I(clk_100_raw), .O(clk_100));
BUFG bg2 (.I(clk_48_raw),  .O(clk_48));
```

**Critical rule:** Assert reset on all logic clocked by MMCM/PLL outputs until `LOCKED` is high. Before lock, the output frequency is undefined — it may be zero, it may be at a partial intermediate frequency, it may be glitching. Any flip-flop that captures data before lock may be in an indeterminate state that is never cleaned up by a reset that arrives after lock.

Source material: [Vivado.Synthesis_and_Primitives.md](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs/blob/81b91d30532b7e93897256bc28fa3ecd8e535ea5/EDA/Vivado.Synthesis_and_Primitives.md) · [Architecture.md](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs/blob/81b91d30532b7e93897256bc28fa3ecd8e535ea5/Devices/FPGA.AMD.Spartan7.XC7S50/Architecture.md). Extracted from historical notes; numerical claims, device applicability and tool-version behavior require verification against the relevant manuals and pinned sources.
