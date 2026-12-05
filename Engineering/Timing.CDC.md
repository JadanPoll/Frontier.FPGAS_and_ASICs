# Clock-domain crossing and metastability

Mechanism, synchronization patterns, MTBF and examples in Xilinx flows. Device-specific attributes are examples, not portable semantics. Review protocol assumptions, reconvergence and physical timing independently.

## Clock Domain Crossing — Theory and Implementation

### Physical Cause of Metastability

**The flip-flop as a dynamic system:**

A flip-flop's storage element is a cross-coupled inverter pair — a bistable circuit with two stable equilibria (0 and 1) and one unstable equilibrium at approximately VDD/2. When data arrives at the D input too close to the clock edge (violating setup time), the latch enters the metastable (unstable equilibrium) region.

Once in the metastable state, the circuit diverges from the equilibrium exponentially:

```
V_out(t) = V_meta × e^(t / τ)

Where:
  V_meta = initial deviation from the metastable voltage (≈ VDD/2)
  τ      = time constant of the feedback inverter loop
           On TSMC 28nm: τ ≈ 25–35 ps (from device characterization data)
  t      = time elapsed since the triggering clock edge
```

The flip-flop resolves to a stable value only when V_out exceeds the switching threshold of the downstream logic (~0.3 × VDD for strong-side, ~0.7 × VDD for weak-side input). The probability of still being metastable at time T is:

```
P(metastable at T) = (T_W / T_CLK) × e^(-T / τ)

Where:
  T_W   = metastability window width = setup time + hold time ≈ 60–100 ps
  T_CLK = clock period of the capturing domain
  T     = time elapsed since clock edge = T_CLK - t_setup - t_logic_downstream
```

### MTBF Calculation

**Mean Time Between Failures:**

```
MTBF = (T_CLK / (f_data × T_W)) × e^(T_resolve / τ)

Where:
  f_data    = rate of asynchronous data transitions (Hz)
  T_resolve = time available for resolution = T_CLK - t_logic - t_setup_FF2

For XC7S50 -1 speed grade:
  τ ≈ 30 ps   (speed file characterization)
  T_W ≈ 70 ps
  T_CLK = 5 ns (200 MHz capture clock)
  t_logic + t_setup ≈ 1.2 ns (routing + setup of second FF)
  T_resolve = 5 - 1.2 = 3.8 ns
  f_data = 100 MHz
```

```
MTBF = (5×10⁻⁹ / (100×10⁶ × 70×10⁻¹²)) × e^(3.8×10⁻⁹ / 30×10⁻¹²)
     = (5×10⁻⁹ / 7×10⁻⁶) × e^(126.7)
     ≈ 7.14×10⁻⁴ × 5.3×10⁵⁴
     ≈ 3.8×10⁵¹ seconds
     ≈ 1.2×10⁴⁴ years
```

This astronomical MTBF is why a two-FF synchronizer is universally sufficient. Each order of magnitude in `T_resolve / τ` contributes an additional 10 orders of magnitude to MTBF. A third synchronizer FF (rarely needed) adds another ~60 orders of magnitude.

### CDC Implementation Patterns

**Pattern 1 — Single-bit synchronizer (the universal primitive):**

```systemverilog
module sync_1bit #(parameter STAGES = 2) (
    input  wire clk_dst,
    input  wire rst_n,
    input  wire async_in,
    output wire sync_out
);
    (* ASYNC_REG = "true" *)
    (* DONT_TOUCH = "true" *)  // prevent retiming across synchronizer
    reg [STAGES-1:0] sync_ff;

    always_ff @(posedge clk_dst or negedge rst_n)
        if (!rst_n) sync_ff <= '0;
        else        sync_ff <= {sync_ff[STAGES-2:0], async_in};

    assign sync_out = sync_ff[STAGES-1];
endmodule
```

**Pattern 2 — Multi-bit CDC via handshake:**

For multi-bit data buses, synchronizing each bit independently causes skew — different bits may be captured in different cycles, giving a corrupt intermediate value. The handshake protocol ensures atomicity:

```systemverilog
// Sender (domain A):
always_ff @(posedge clk_a) begin
    if (send_req && !busy) begin
        data_reg <= data_in;   // latch data
        req_toggle <= ~req_toggle;  // toggle request signal
    end
end

// req_toggle crosses via 2-FF synchronizer to domain B
// Domain B: when synced_req_toggle changes, data_reg is stable and can be sampled
// Sender waits for ack before sending next value

// Key property: data_reg is only written when busy=0 (handshake complete)
// Data is stable for multiple cycles of domain B — no multi-bit metastability
```

**Pattern 3 — Gray-code counter for FIFO pointers:**

```systemverilog
// Write pointer in domain A — use gray encoding
function automatic [N-1:0] bin2gray(input [N-1:0] bin);
    return bin ^ (bin >> 1);
endfunction

always_ff @(posedge clk_a)
    wr_ptr_bin <= wr_ptr_bin + wr_en;

assign wr_ptr_gray = bin2gray(wr_ptr_bin);
// wr_ptr_gray is synchronized to domain B via 2-FF synchronizer
// Only 1 bit changes per increment → metastability affects at most 1 bit
```

**Pattern 4 — Pulse synchronizer:**

For single-cycle pulses, direct 2-FF synchronization may miss short pulses. Convert to level (toggle), synchronize the level, then detect the edge in the destination domain:

```systemverilog
// Source domain: convert pulse to toggle
always_ff @(posedge clk_src)
    if (pulse_in) toggle_src <= ~toggle_src;

// 2-FF synchronize the toggle
sync_1bit sync (.clk_dst(clk_dst), .async_in(toggle_src), .sync_out(toggle_dst));

// Destination domain: detect edge of synchronized toggle = pulse
reg toggle_dst_d;
always_ff @(posedge clk_dst)
    toggle_dst_d <= toggle_dst;

assign pulse_dst = toggle_dst ^ toggle_dst_d;  // XOR = edge detect = pulse
```

### `set_false_path` vs. `set_max_delay -datapath_only` for CDC

This is a critical distinction that trips up many designers:

**`set_false_path -from [get_clocks clk_a] -to [get_clocks clk_b]`:**
- Tells Vivado to completely ignore setup and hold checks on this path.
- The path is not routed with any timing awareness — it gets whatever routing is left over.
- Vivado makes no effort to minimize the routing delay.
- Correct for paths with a proper synchronizer in place — the synchronizer handles metastability, so the timing of the raw crossing path is irrelevant.

**`set_max_delay -datapath_only -from [src] -to [dst]`:**
- Tells Vivado the path has a maximum delay constraint but the clock period does not apply.
- Vivado routes the path with timing awareness, minimizing routing delay.
- Used when the crossing path delay itself matters — for example, a 3-stage pipeline with a tight budget, or when using a combinational CDC path (rare, advanced use).
- The `-datapath_only` flag removes clock skew from the calculation.

For standard synchronizer-based CDC crossings, `set_false_path` is correct. For any CDC path where routing delay is bounded by design intent, use `set_max_delay -datapath_only`.

Source material: [Vivado.Synthesis_and_Primitives.md](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs/blob/81b91d30532b7e93897256bc28fa3ecd8e535ea5/EDA/Vivado.Synthesis_and_Primitives.md) · [Architecture.md](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs/blob/81b91d30532b7e93897256bc28fa3ecd8e535ea5/Devices/FPGA.AMD.Spartan7.XC7S50/Architecture.md). Extracted from historical notes; numerical claims, device applicability and tool-version behavior require verification against the relevant manuals and pinned sources.
