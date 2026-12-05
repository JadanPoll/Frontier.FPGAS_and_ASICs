# 7-series logic primitives

LUTs, carry chains, flip-flops and shift registers. Device resource counts and availability vary; Vivado mapping attributes live in [Vivado synthesis](../../EDA/Vivado.Synthesis.md).

## The Logic Fabric — LUT, Carry, and Mux Primitives

### LUT6 — Internal Architecture

**Physical structure:**

A LUT6 is a 64-bit SRAM array with a 6-bit address bus. The six logic inputs (A1–A6) form the 6-bit address. The SRAM cell at that address drives the output:

```
f(A6, A5, A4, A3, A2, A1) = INIT[ A6×32 + A5×16 + A4×8 + A3×4 + A2×2 + A1 ]
```

At the transistor level, a LUT6 is a balanced binary tree of 63 pass-transistor 2:1 multiplexers, with 64 SRAM cells at the leaves. The signal propagates through 6 levels of multiplexer from leaf to output. Every possible 6-input Boolean function has the same propagation delay through this structure — the INIT content affects which output value emerges, not how long it takes.

**Implication:** This constant-delay property is fundamental to why FPGA timing analysis is tractable. Every LUT6 in the design has the same timing model regardless of the function it implements. In contrast, standard-cell ASIC timing models vary per gate type (NAND2 vs. NOR4 vs. XOR2 have different delays). The FPGA's uniformity makes STA (Static Timing Analysis) much simpler.

**Fractured LUT operation (LUT6 as dual LUT5):**

The same 64-bit SRAM can serve two independent 5-input functions simultaneously. Input A6 is not used as a data input in fractured mode — instead it serves as a path-select signal. The lower 32 bits implement one function on inputs A1–A5 (output O5), and the upper 32 bits implement another function on the same inputs A1–A5 (output O6).

Constraint: **both functions must share the same 5 inputs (A1–A5).** If two logic functions require different input sets, they cannot share a fractured LUT, and Vivado must use two separate LUT sites.

**Why this matters for timing:**

The O5 and O6 outputs of a fractured LUT connect to different downstream BELs within the slice. O5 connects to the lower flip-flop and to F7MUX; O6 connects to the upper flip-flop and to the main fabric routing. When Vivado packs two unrelated signals into a fractured LUT, their routing paths inside the slice may add unexpected hold-time differences. In timing-critical paths, forcing a signal through a fractured LUT occasionally introduces hold violations that are difficult to diagnose without examining the implemented primitive in the device view.

**INIT parameter encoding:**

The INIT is specified as a hex string of 2^N/4 hex digits for a LUTN:

```systemverilog
// LUT2 INIT encoding:
//   Bit 3: O when I1=1, I0=1
//   Bit 2: O when I1=1, I0=0
//   Bit 1: O when I1=0, I0=1
//   Bit 0: O when I1=0, I0=0
//
// XOR: output = I0 ^ I1 → truth table: 0110 → INIT = 4'h6
LUT2 #(.INIT(4'h6)) xor2 (.O(out), .I0(a), .I1(b));

// XNOR: output = ~(I0 ^ I1) → truth table: 1001 → INIT = 4'h9
LUT2 #(.INIT(4'h9)) xnor2 (.O(out), .I0(a), .I1(b));

// LUT6 6-input AND: only all-ones input → 1
// Bit 63 of INIT = 1, all others 0 → INIT = 64'h8000000000000000
LUT6 #(.INIT(64'h8000000000000000)) and6 (
    .O(out), .I0(a), .I1(b), .I2(c), .I3(d), .I4(e), .I5(f)
);
```

**Decoding an INIT from the schematic:**

Vivado's schematic view displays each LUT's INIT value in hex. To reverse-engineer the function:
1. Convert the hex INIT to binary (64 bits for LUT6).
2. For each input combination (0 to 63), the output is the bit at that index.
3. The Boolean expression can be extracted by finding all minterms (indices where the bit is 1).

This is how bitstream reverse engineering tools recover the logic netlist from an unencrypted bitstream — each LUT's INIT value is stored in a defined set of configuration frame bits.

---

### MUXF7 and MUXF8

**Hardwired multiplexer hierarchy:**

Within each slice, there is a hardwired 2:1 multiplexer (MUXF7) that combines the O6 outputs of two adjacent LUTs (LUT positions A and B in the slice), controlled by a third signal routed on a dedicated internal wire (not the general INT fabric). Above it, an MUXF8 combines two MUXF7 outputs.

This creates a three-level hierarchy for function extension:
- **LUT6 alone:** any 6-input function
- **LUT6 + MUXF7:** any 7-input function (at the cost of two LUTs + one MUXF7)
- **LUT6 + MUXF7 + MUXF8:** any 8-input function (at the cost of four LUTs + two MUXF7s + one MUXF8)

**Why this matters for wide multiplexers:**

A 256:1 mux with 8-bit select built from standard LUT fabric would require many logic levels and extensive routing through INT tiles. Using the MUXF7/F8 hierarchy, sections of the mux are computed inside slices using internal wiring — bypassing the INT routing matrix entirely for the selection signal. This reduces both latency and routing congestion.

Vivado infers MUXF7/F8 automatically from wide `case` statements and conditional expressions. Direct instantiation is needed only in hand-optimized netlists or when Vivado's inference produces suboptimal packing.

```systemverilog
// Vivado automatically infers MUXF7 from this 7-input expression:
assign y = sel[6] ? f(a[5:0]) : g(a[5:0]);

// Direct instantiation (rarely needed — Vivado inference is reliable):
MUXF7 mux7 (
    .O  (result),
    .I0 (lut_a_out),  // LUT A output (sel=0)
    .I1 (lut_b_out),  // LUT B output (sel=1)
    .S  (select)
);
```

---

### CARRY4 — Carry Chain Architecture

**Silicon implementation:**

The CARRY4 primitive implements 4 bits of carry-propagate-generate logic in hardwired silicon wiring — the carry signals are not routed through PIPs (Programmable Interconnect Points) but through a dedicated carry chain that runs strictly North (increasing Y coordinate) through adjacent CLB rows.

**Gate-level semantics:**

```
For each bit position i (0 to 3):
  P[i]  = S[i]            // Propagate signal — from LUT O6 output
  G[i]  = DI[i]           // Generate signal  — from LUT O5 output
  
  O[i]  = P[i] XOR CI[i]  // Sum output
  CO[i] = G[i] OR (P[i] AND CI[i])  // Carry output

  Where CI[0] = CI (external carry-in) or CYINIT
        CI[i] = CO[i-1] for i > 0
```

The LUTs adjacent to a CARRY4 are configured by synthesis to produce the P (propagate) and G (generate) signals. For a binary adder, the LUT computes `P = A XOR B` (on O6) and `G = A AND B` (on O5) — using both outputs of the LUT simultaneously, which is a fractured LUT configuration.

**Chaining constraints:**

A 64-bit adder requires 16 CARRY4 primitives. These must occupy 16 consecutive CLB rows in a **single column** (same X, increasing Y). The physical carry wire has no routing flexibility — it connects CO[3] of one CARRY4 to CI of the next via a hardwired metal connection in the silicon. Any Pblock constraint that prevents vertical stacking will cause Vivado to issue a routing error:

```
[Route 35-39] The following unroutable placement was found ... CARRY4 chain
cannot be routed across a horizontal gap.
```

**Population count example (explicit CARRY4):**

```systemverilog
// 8-bit popcount using CARRY4 chain — a classic example of non-arithmetic CARRY4 use
module popcount8 (
    input  wire [7:0] data,
    output wire [3:0] count
);
    wire [3:0] carry;

    // First stage: sum pairs using LUTs to generate partial sums and carries
    // Then chain with CARRY4 for final accumulation
    // (Full implementation is in UG474 Application Note examples)
endmodule
```

## Storage Elements — Flip-Flop Primitives

### The FDRE/FDSE/FDCE/FDPE Family

**Physical BEL architecture:**

Each slice contains 8 flip-flop BELs (2 per LUT position: one for the O5 output, one for the O6 output). Every FF BEL is physically identical in silicon — the FDRE/FDSE/FDCE/FDPE distinction is configured by setting bits in the configuration frame that control:
- Whether the reset input is synchronous or asynchronous.
- Whether the reset state is 0 (reset/clear) or 1 (set/preset).
- The initial value (the `INIT` parameter) loaded during configuration.

**Primitive comparison:**

| Primitive | Reset Type | Reset Polarity | Reset State | `INIT` Default |
|---|---|---|---|---|
| `FDRE` | Synchronous | Active-high `R` | `0` | `1'b0` |
| `FDSE` | Synchronous | Active-high `S` | `1` | `1'b1` |
| `FDCE` | Asynchronous | Active-high `CLR` | `0` | `1'b0` |
| `FDPE` | Asynchronous | Active-high `PRE` | `1` | `1'b1` |

**Why synchronous reset (FDRE) is strongly preferred on FPGAs:**

Asynchronous resets (FDCE/FDPE) create a separate reset routing tree. Every FF using async reset must have its CLR/PRE input routed from the reset source — this is a high-fanout signal that may travel long distances. The timing constraint for async reset is the **recovery/removal check** (analogous to setup/hold, but for the reset de-assertion edge relative to the clock edge). If the reset de-assertion is not synchronous with the clock, the recovery/removal check may fail, causing unpredictable behavior during reset release.

Synchronous reset (FDRE) maps the reset condition to the CE and R inputs, keeping all timing analysis within the clock domain. Reset routing is identical to data routing — no special tree required.

**The INIT parameter:**

The `INIT` parameter sets the FF's state immediately after device configuration, before the first clock edge. This is the value the FF holds during the FPGA startup sequence. It differs from the reset value:
- `INIT = 1'b1` means the FF powers up with Q=1 (regardless of whether FDRE or FDSE).
- If `RST` is asserted after configuration, FDRE will clear to 0 regardless of `INIT`.

Use `INIT = 1'b1` when a subsystem should be in an "active" or "enabled" state immediately after power-on, without waiting for the first reset assertion.

```systemverilog
// Standard pipeline register — the most common pattern:
FDRE #(.INIT(1'b0)) pipe_ff (
    .C  (clk),
    .D  (d_in),
    .Q  (q_out),
    .R  (sync_rst),   // synchronous reset — preferred
    .CE (1'b1)        // always enabled — no clock gating
);

// Clock-gated register — CE used for power reduction:
FDRE #(.INIT(1'b0)) gated_ff (
    .C  (clk),
    .D  (d_in),
    .Q  (q_out),
    .R  (sync_rst),
    .CE (data_valid)  // FF only latches when data_valid=1
);
```

**The CE input and power:**

The CE (Clock Enable) input does not gate the clock signal at the FF's clock input. The clock continues to toggle. Instead, CE controls an internal multiplexer that selects between D (new value, CE=1) and Q (current value, CE=0). When CE=0, the FF retains its current value and does not draw dynamic switching power from the data path. The clock tree still dissipates power (the clock input to the FF still toggles).

For gating entire subsystems including their clock tree, use `BUFGCE` (a clock buffer with enable) rather than FF-level CE.

## Shift Register Primitives — SRL16E and SRLC32E

### Architecture

**SRL as reconfigured LUT:**

In a SliceM, the 64-bit SRAM array of a LUT6 can be reconfigured from a truth-table lookup to a shift register. In SRL mode, the SRAM bits form a shift register of depth 16 (SRL16E) or 32 (SRLC32E). Data is shifted in from DIN on each clock edge. The 4-bit (or 5-bit for 32-deep) address input A selects which tap to read out, making it a programmable delay line.

**SRL16E ports:**

| Port | Description |
|---|---|
| `CLK` | Clock input |
| `CE` | Clock enable |
| `D` | Serial data in |
| `A[3:0]` | Read address (selects tap 0–15) |
| `Q` | Registered output at selected tap |
| `Q15` | Fixed output of the final stage (tap 15) — used for cascading |

**SRLC32E** extends depth to 32 bits and adds `Q31` for cascading two primitives to 64-bit depth.

**Resource efficiency:**

| Implementation | Depth | FFs Used | LUT Sites Used |
|---|---|---|---|
| Plain FFs | 16 | 16 | 0 (uses FF BELs only) |
| SRL16E | 16 | 1 (output reg optional) | 1 SliceM LUT |
| SRLC32E | 32 | 1 | 1 SliceM LUT |

A shift register of depth 32 in a single LUT site (with one FF for the optional output register) versus 32 FF BELs — approximately 32× area improvement.

**Direct instantiation — when and why:**

The primary reason to instantiate SRL primitives directly rather than inferring them is to **set the INIT value**. The `INIT` parameter pre-loads the entire shift register content at configuration time, which is useful for:
- Pre-loading a known delay sequence.
- Implementing a constant coefficient shift-and-add circuit.
- Initializing a PRBS (Pseudorandom Binary Sequence) generator to a known seed.

```systemverilog
// Variable-length delay line (0–15 cycles), tap address set at runtime:
SRLC32E #(.INIT(32'h0)) delay_line (
    .CLK (clk),
    .CE  (1'b1),
    .D   (data_in),
    .A   (delay_count),   // dynamic tap selection
    .Q   (data_out),
    .Q31 ()               // unused cascade output
);

// Cascaded 64-bit shift register:
wire cascade_mid;
SRLC32E #(.INIT(32'h0)) srl_lo (
    .CLK(clk), .CE(1'b1), .D(data_in), .A(5'd31), .Q(), .Q31(cascade_mid)
);
SRLC32E #(.INIT(32'h0)) srl_hi (
    .CLK(clk), .CE(1'b1), .D(cascade_mid), .A(5'd31), .Q(data_out_64), .Q31()
);
```

Source material: [Vivado.Synthesis_and_Primitives.md](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs/blob/81b91d30532b7e93897256bc28fa3ecd8e535ea5/EDA/Vivado.Synthesis_and_Primitives.md) · [Architecture.md](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs/blob/81b91d30532b7e93897256bc28fa3ecd8e535ea5/Devices/FPGA.AMD.Spartan7.XC7S50/Architecture.md). Extracted from historical notes; numerical claims, device applicability and tool-version behavior require verification against the relevant manuals and pinned sources.
