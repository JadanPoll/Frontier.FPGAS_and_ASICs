# Power and clock gating

Dynamic and static power, switching activity and clock enables. The examples use 7-series devices; ASIC clock-gating and signoff require their own technology-specific checks.

### Dynamic Power Model

```
P_dynamic = α × C_L × V² × f

Where:
  α   = activity factor (0 to 1 — fraction of cycles where node switches)
  C_L = load capacitance (routing wire + fanout input capacitances)
  V   = supply voltage (1.0V for VCCINT resources)
  f   = clock frequency
```

**Dominant power consumers:**

- **Clock tree:** The H-Tree and all clock spines switch every cycle (α = 1). Total clock tree capacitance is substantial — gating the clock (BUFGCE) for idle subsystems saves significant power.
- **LUT glitching:** LUT outputs may glitch (toggle to incorrect intermediate values) during input transitions before settling to the final value. Each glitch is a full VCCINT swing on the net capacitance — wasted power. Wide combinational trees with many logic levels produce more glitching than short paths.
- **Routing PIPs:** Each PIP is an SRAM-controlled pass transistor. Active nets toggle the capacitance of all connected wire segments. High-fanout nets have high capacitance — one toggle dissipates energy on the entire net.

### Clock Gating Strategies

**Level 1 — FF Clock Enable (CE input):**

The CE input gates data sampling at the FF level. The clock continues to toggle; CE=0 forces the FF to re-latch its current value. Saves ~FF_dynamic × (1 - duty_cycle) power. Does not save clock tree power.

**Level 2 — BUFGCE (true clock gating):**

Stops the clock signal from propagating to the gated region. Saves FF dynamic power plus clock tree power in the gated region. On large idle subsystems, this can reduce power by 60–90%.

```systemverilog
// Glitch-free clock gate pattern:
// CE must be synchronous — use a FF to ensure CE changes when clock is low
always_ff @(posedge clk)
    gate_ff <= subsystem_enable;  // sample enable synchronously

BUFGCE buf_gated (
    .I  (clk),
    .CE (gate_ff),       // synchronously gated CE
    .O  (clk_subsystem)
);
```

**Level 3 — Power domain shutdown (advanced):**

For VCCO banks that are entirely unused (no I/O activity expected for extended periods), the output drivers can be tristated in bulk using Vivado power constraints. Not applicable to VCCINT — the core fabric cannot be partially powered down on Spartan-7.

Source material: [Vivado.Synthesis_and_Primitives.md](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs/blob/81b91d30532b7e93897256bc28fa3ecd8e535ea5/EDA/Vivado.Synthesis_and_Primitives.md) · [Architecture.md](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs/blob/81b91d30532b7e93897256bc28fa3ecd8e535ea5/Devices/FPGA.AMD.Spartan7.XC7S50/Architecture.md). Extracted from historical notes; numerical claims, device applicability and tool-version behavior require verification against the relevant manuals and pinned sources.
