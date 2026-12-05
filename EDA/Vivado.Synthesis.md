# Vivado synthesis and implementation

How RTL becomes a mapped design; attributes control optimization, preservation, resource inference and implementation. Device primitive contracts: [7-series logic](../Devices/FPGA.AMD.Series7/Logic.md), [memory/DSP](../Devices/FPGA.AMD.Series7/Memory_and_DSP.md), [clocking/I/O](../Devices/FPGA.AMD.Series7/Clocking_and_IO.md). Constraints: [XDC](Vivado.XDC.md).

## Vivado Compilation Pipeline — What Actually Happens to Your Code

Understanding what Vivado does to your HDL source before it becomes a bitstream is essential context for understanding why synthesis attributes exist and when they are needed. Without this model, attribute usage becomes cargo-cult engineering.

### The Full Pipeline

```
HDL Source (VHDL / Verilog / SystemVerilog)
    │
    ▼ Elaboration (xelab)
    │  - Parses HDL syntax and resolves module hierarchy
    │  - Evaluates generate blocks, parameters, and localparams
    │  - Expands arrays of instances
    │  - Produces an elaborated netlist — pure behavioral, no technology mapping
    │  - This is what you see in "Open Elaborated Design" (the RTL schematic)
    │
    ▼ Synthesis (synth_design)
    │  - Technology mapping: maps RTL constructs to 7-Series primitives
    │  - Boolean minimization: reduces logic using Quine-McCluskey / ESPRESSO variants
    │  - LUT inference: maps any Boolean function of ≤6 inputs to a single LUT6
    │  - Register inference: maps always_ff blocks to FDRE/FDCE/FDSE/FDPE
    │  - Memory inference: maps reg arrays to BRAM or distributed RAM
    │  - Arithmetic inference: maps +/- to CARRY4 chains, * to DSP48E1
    │  - FSM extraction: identifies and re-encodes state machines
    │  - Resource sharing: reuses multipliers/adders across multiple operations
    │  - Register retiming (if enabled): moves FFs across logic levels for timing
    │  - Produces: synthesized netlist checkpoint (.dcp)
    │
    ▼ opt_design
    │  - Constant propagation: eliminates logic driven by compile-time constants
    │  - Dead code sweep: removes cells with no path to any primary output
    │  - Remap: re-maps LUT combinations for better packing density
    │  - Retarget: replaces cells with more efficient primitive equivalents
    │  - This is the stage where signals without KEEP get silently deleted
    │
    ▼ place_design
    │  - Global placement: assigns every cell to a physical site (X,Y coordinate)
    │  - Analytical placement: minimizes estimated wirelength (quadratic HPWL model)
    │  - Timing-driven refinement: moves cells to close estimated slack violations
    │  - Legalization: resolves conflicts where two cells claim the same site
    │  - Uses simulated annealing — non-deterministic unless -seed is fixed
    │
    ▼ phys_opt_design (optional but strongly recommended)
    │  - Post-placement physical optimization
    │  - Cell replication: duplicates high-fanout drivers to reduce net delay
    │  - Physical retiming: moves pipeline registers across logic for timing
    │  - Hold fixing: inserts delay buffers (LUT1 pass-throughs) on hold violations
    │
    ▼ route_design
    │  - Global routing: assigns nets to routing channels
    │  - Detailed routing: assigns specific wire segments and PIPs
    │  - Negotiation-based (PathFinder-style): iteratively penalizes overused segments
    │  - Timing-driven: critical paths get first access to best routing resources
    │  - Produces: fully routed design checkpoint (.dcp)
    │
    ▼ write_bitstream
       - Generates configuration frames from placed and routed netlist
       - Computes CRC-32 over frame data
       - Applies AES-256 encryption if enabled
       - Produces: .bit bitstream file
```

### Why Attributes Exist

At each stage above, Vivado makes heuristic decisions. It guesses the best encoding for your FSM. It guesses whether a memory should go to BRAM or LUT RAM. It guesses whether a chain of FFs can be merged into an SRL. It guesses which signals are "dead" and can be deleted.

Most of the time these guesses are correct. When they are wrong, synthesis attributes are the mechanism for overriding individual decisions without restructuring the entire design. They are surgical — applying to a single signal, module, or instance — and they are embedded in source code where they travel with the design through version control.

**The hierarchy of override mechanisms, from weakest to strongest:**

| Mechanism | Scope | Overrides |
|---|---|---|
| `(* KEEP *)` | Single net | Synthesis dead-code elimination only |
| `(* SHREG_EXTRACT = "no" *)` | Single array | SRL inference only |
| `(* RAM_STYLE *)` | Single array | Memory type inference only |
| `(* FSM_ENCODING *)` | Single FSM register | FSM encoding only |
| `(* DONT_TOUCH *)` | Net or module | All synthesis + implementation optimization |
| Explicit primitive instantiation | Single instance | Entire inference pipeline — direct hardware control |

Understanding this hierarchy prevents the common mistake of applying `DONT_TOUCH` (the nuclear option) when `KEEP` (a surgical option) would have been sufficient.

### How Synthesis Attributes Are Processed

In the HDL parser, `(* attribute = "value" *)` syntax creates an **attribute annotation** attached to the next declaration. These annotations travel with the elaborated netlist object through the entire compilation pipeline.

At synthesis time, Vivado reads each attribute and modifies its optimization behavior accordingly. The attribute is not compiled into logic — it is metadata consumed by the compiler. This means:

- Attributes have no effect on simulation (simulators ignore unknown attributes unless specifically coded to handle them).
- Attributes interact with the Vivado tool version — an attribute valid in Vivado 2019 may have different behavior in Vivado 2023 as the synthesis engine evolves.
- Attribute names are case-insensitive in the parser but conventionally written in ALL_CAPS.
- Attribute values are case-insensitive strings: `"true"` and `"TRUE"` are identical.

## Synthesis Attributes — Complete Reference

### Preservation and Debug Attributes

---

#### `(* KEEP = "true" *)`

**What it does at the hardware level:**

During `opt_design`, Vivado performs a backward traversal of the netlist DAG (Directed Acyclic Graph) from primary outputs. Any node not reachable from a primary output is classified as dead code and pruned. `KEEP` marks the net as a virtual primary output for the purposes of this traversal, forcing the node to be retained.

**Scope:** Synthesis and `opt_design` only. After placement, the net is a physical wire with a specific route — `KEEP` has no effect on whether the implementation stages modify the routing.

**When the optimizer will delete a signal despite your intentions:**

Without `KEEP`, the following patterns are silently pruned:
- Any `wire` that fans out only to another `wire` that is also deleted (cascading deletion).
- Intermediate pipeline registers that drive only other intermediate registers (if the final output is the only "real" sink and Vivado decides to register-retime the whole chain into one stage).
- Debug assignments of the form `assign debug_out = internal_signal` where `debug_out` is never connected to a port.

```systemverilog
// Without KEEP — Vivado deletes debug_sum entirely:
wire [7:0] debug_sum = alu_a + alu_b;  // never drives a port → pruned

// With KEEP — survives opt_design:
(* KEEP = "true" *) wire [7:0] debug_sum = alu_a + alu_b;
```

**Interaction with `MARK_DEBUG`:**

`MARK_DEBUG` implies `KEEP` — any net tagged for ILA probing is automatically preserved. You do not need both attributes on the same net. However, `KEEP` without `MARK_DEBUG` is appropriate when you want the net in the schematic for inspection during bring-up, without committing to a full ILA deployment.

---

#### `(* DONT_TOUCH = "true" *)`

**Internal behavior:**

`DONT_TOUCH` on a net is equivalent to `KEEP` plus a constraint that prevents Vivado's implementation tools from merging, absorbing, or retiming across the net's driver. On a **module or instance**, it creates an optimization boundary — Vivado treats the boundary as if it were a black box during cross-boundary optimizations.

Specifically, `DONT_TOUCH` on an instance prevents:
- **Logic absorption:** Pulling a LUT from inside the module into a LUT outside the module (and vice versa) for packing efficiency.
- **Register retiming:** Moving a flip-flop from inside the module to outside (or vice versa) to balance pipeline stage delays.
- **Cell replication:** Duplicating a high-fanout cell inside the module to reduce net delays.
- **Physical optimization:** `phys_opt_design` will not restructure anything inside or crossing the boundary.

**The QoR (Quality of Results) cost:**

Placing a `DONT_TOUCH` boundary around a sub-module prevents the surrounding logic from being co-optimized with it. In a design where the critical path runs through the boundary, Vivado cannot balance the path by moving logic across it — so you may pay a timing penalty on paths that enter or exit the module.

**Correct use pattern:**

```systemverilog
// Good: applied to a synchronizer chain that must not be retimed or replicated
(* DONT_TOUCH = "true" *)
module cdc_synchronizer #(parameter WIDTH = 1) (
    input  wire             clk_dst,
    input  wire [WIDTH-1:0] async_in,
    output wire [WIDTH-1:0] sync_out
);
    (* ASYNC_REG = "true" *) reg [WIDTH-1:0] ff1, ff2;
    always_ff @(posedge clk_dst) begin
        ff1 <= async_in;
        ff2 <= ff1;
    end
    assign sync_out = ff2;
endmodule

// Bad: applied globally to a large datapath module because "it's timing-closed"
// — this prevents ALL future optimization including fixing new violations introduced
// by unrelated design changes elsewhere
(* DONT_TOUCH = "true" *)
module my_entire_fft ( ... );  // WRONG — too broad
```

---

#### `(* MARK_DEBUG = "true" *)`

**ILA infrastructure integration:**

When `MARK_DEBUG` is present on a net, Vivado's post-synthesis design analysis pass adds the net to an internal debug net database. When you subsequently run **Set Up Debug** (in the GUI: Flow Navigator → Open Synthesized Design → Set Up Debug, or Tcl: `launch_runs impl_1` with debug enabled), Vivado:

1. Instantiates an `xil_defaultlib/ila_0` IP core (or extends an existing one).
2. Adds a probe port to the ILA for each `MARK_DEBUG` net.
3. Wires the probe ports to the nets by inserting the ILA into the post-synthesis netlist.
4. Places the ILA core during `place_design` using the remaining resources.

This entire process is automated — you do not need to manually instantiate the ILA or connect probe ports in your HDL.

**Resource consumption of the auto-inserted ILA:**

For N total probe bits and a capture depth of D samples:

```
BRAM36 consumption ≈ ceil(N / 36) × ceil(log2(D) / log2(512))
LUT consumption    ≈ 100 + (N × 2)   // trigger comparator logic
FF consumption     ≈ N + 64           // probe capture registers + control
```

For 64 probe bits at 1024-sample depth: approximately 2 BRAM36, ~230 LUTs, ~128 FFs.

**Discipline for production designs:**

In a team setting, define a naming convention for debug nets and gate them behind a compile-time parameter:

```systemverilog
parameter DEBUG_ENABLE = 1;
generate
    if (DEBUG_ENABLE) begin
        (* MARK_DEBUG = "true" *) wire [15:0] rx_data_dbg = rx_data;
        (* MARK_DEBUG = "true" *) wire        rx_valid_dbg = rx_valid;
    end
endgenerate
```

Setting `DEBUG_ENABLE = 0` in the production build eliminates all ILA resources at zero cost.

---

### Resource Mapping Attributes

---

#### `(* RAM_STYLE = "block" | "distributed" | "registers" | "ultra" *)`

**How Vivado's memory inference works without this attribute:**

Vivado's synthesizer performs pattern matching on `reg` array declarations followed by synchronous write and read processes. It then applies a cost model based on:

- **Depth × Width:** Memories wider than 16 bits or deeper than 64 entries are generally pushed to BRAM.
- **Read semantics:** Asynchronous reads (combinational `assign` from the array) force distributed RAM — BRAM cannot do zero-latency reads.
- **Port count:** Single-port memories go to RAMB with one port unused. True dual-port memories require RAMB TDP mode.
- **Resource budget:** If the design is already BRAM-limited, Vivado may move borderline memories to distributed RAM.

The heuristic fails most often at the boundary cases — a 128-deep × 8-bit memory could legitimately go either way, and Vivado's choice may not match your intent.

**`"block"` — Physical architecture of RAMB36E1:**

BRAM is synchronous on both read and write. The output is registered, introducing exactly one clock cycle of read latency (two cycles if the optional output register `DOA_REG` is enabled). The read address is sampled on the clock edge, and the data appears at the output one cycle later.

```
Write cycle:  addr → WE=1 → ADDRA sampled → data written to array
Read cycle:   addr → ADDRA sampled → data appears at DOA after 1 cycle
```

The consequence: **you cannot use BRAM for zero-latency lookup tables.** If your design reads a value and immediately uses it in the same combinational path (e.g., a coefficient lookup inside a combinational multiplier tree), BRAM is incorrect and `"distributed"` is required.

**`"distributed"` — LUT RAM in SLICEM:**

Distributed RAM uses the SRAM cells of LUT6 primitives in SliceM tiles as addressable memory. The read path is purely combinational — the address directly selects SRAM cells, and the output is available with LUT propagation delay (~0.5 ns).

Key architectural constraint: distributed RAM consumes SliceM resources. The XC7S50 has 2,400 SliceM tiles, each containing 64 bits of distributed RAM capacity (one 64×1 RAM per LUT, or one 32×2, etc.). Total distributed RAM capacity is approximately `2,400 × 4 × 64 = 614,400 bits ≈ 75 KB`. This pool is shared with all shift register (SRL) usage. Oversubscribing SliceM causes synthesis to fail with a resource overflow error.

**`"registers"` — Plain flip-flops:**

Each bit of storage is a physical FDRE. For a `[7:0] reg [0:15]` array, this maps to 128 flip-flops. Read is combinational (wires from FF outputs); write is synchronous. No inference required — this is simply register file behavior.

Use this only when:
- The array is small enough that FF consumption is acceptable (< ~32 entries × data width).
- You need absolutely deterministic timing (no BRAM or LUT RAM timing uncertainty).
- You need `MARK_DEBUG` on individual elements (BRAM and distributed RAM are atomic — you can't probe individual cells easily).

**`"ultra"` (UltraScale+ only):**

Routes to 288Kb UltraRAM tiles. Not available on any 7-Series device including the XC7S50. Using this attribute on a 7-Series device causes a synthesis error. Documented here because it appears in portable code intended to run on both families.

```systemverilog
// Synthesis automatically picks wrong type at this boundary:
reg [7:0] ambiguous_mem [0:127];   // 128 bytes — could be BRAM or LUT RAM

// Force intent explicitly:
(* RAM_STYLE = "distributed" *) reg [7:0] fast_lut [0:127];   // async reads OK
(* RAM_STYLE = "block" *)       reg [7:0] large_buf [0:1023]; // 1 cycle latency OK
```

---

#### `(* USE_DSP = "yes" | "no" | "simd" *)`

**How arithmetic inference decides without this attribute:**

Vivado's synthesizer recognizes multiply operators (`*`) and multiply-accumulate patterns (`P <= P + A*B`) and maps them to DSP48E1 by default — unless the operands are narrow constants that are cheaper in LUTs (e.g., multiply by a power of 2 becomes a left shift, multiply by 3 becomes `A + (A << 1)`).

The inference can go wrong when:
- A multiply is part of a loop-carried accumulation — Vivado may generate a fabric multiplier and a DSP adder separately.
- Multiple small multiplies could each fit in fabric LUTs but one DSP48E1 could handle them all with pre-adder tricks.
- The design is DSP-limited and you want to explicitly move marginal operations to fabric.

**`"yes"` — DSP48E1 performance advantage:**

The DSP48E1 tile runs at 550+ MHz in -1 speed grade (verified against UG479 Table 2). A fabric 18×18 multiplier built from LUTs typically runs at 150–200 MHz on the same device. On any signal-processing path where a multiply is the critical element, this is a 2.5–3.5× frequency improvement.

Additionally, DSP48E1 cascade ports (`PCIN → PCOUT`) allow chaining multiply-accumulate operations with zero routing delay between stages — the intermediate result never enters the INT routing matrix. A 16-tap FIR filter implemented as a DSP cascade achieves dramatically lower net delay than the same filter built in fabric.

**`"no"` — When to suppress DSP inference:**

DSP48E1 tiles are a finite resource (120 on XC7S50). Common scenarios where `"no"` is correct:
- You have manually instantiated DSP48E1 for a high-performance operation and Vivado is additionally consuming DSPs for secondary low-priority multiplies that don't need the speed.
- A constant-coefficient multiply (e.g., `data * 5`) can be implemented as `(data << 2) + data` — four adder bits from CARRY4, no DSP needed.
- You are implementing a design that must be portable to a device with fewer DSPs and you want to verify it fits without DSP use.

**`"simd"` — Packing two operations into one DSP:**

The DSP48E1 pre-adder operates on 25-bit operands. In SIMD mode, the operand is split into two halves and processed as two independent narrow operations sharing the multiplier pipeline. This halves DSP consumption for narrow-width parallel datapaths at the cost of requiring operand packing/unpacking logic.

```systemverilog
// Force all multiplies in this module to DSP:
(* USE_DSP = "yes" *)
module fir_tap (
    input  wire signed [17:0] coeff, sample,
    input  wire [47:0]        p_in,
    output wire [47:0]        p_out
);
    assign p_out = p_in + coeff * sample;
endmodule
```

---

#### `(* EQUIVALENT_REGISTER_REMOVAL = "no" *)`

**What Vivado does without this attribute:**

During synthesis optimization, Vivado identifies registers whose D inputs are driven by logically identical combinational cones — same function, same input signals. It merges these into a single physical flip-flop, with the single output fanning out to all the original destinations. This is called **register merging** or **equivalent register removal**.

This is correct behavior in most cases — it saves area and reduces routing complexity. It fails when:
- You intentionally want two separate physical FF copies for **fanout reduction** (each copy drives a different half of the load).
- You are implementing **triple modular redundancy (TMR)** for fault tolerance — three copies must remain three separate physical FFs.
- You are doing **timing isolation** — two copies of a register intentionally placed in different areas of the die to give the router flexibility in closing timing to different destination groups.

```systemverilog
// TMR register: three physically separate FFs required
(* EQUIVALENT_REGISTER_REMOVAL = "no" *)
reg [7:0] data_a, data_b, data_c;

always_ff @(posedge clk) begin
    data_a <= data_in;   // these three are logically identical
    data_b <= data_in;   // without the attribute, Vivado collapses to one FF
    data_c <= data_in;   // with it, all three survive as separate physical cells
end

// Voter: take majority
assign data_out = (data_a & data_b) | (data_b & data_c) | (data_a & data_c);
```

---

#### `(* MAX_FANOUT = N *)`

**The fanout problem:**

When one signal drives many loads, the physical net has high capacitance. High capacitance means high net delay (from the RC model: `t = 0.69 × R_driver × C_net`). Additionally, a high-fanout net constrains placement — all loads must be "reachable" within the timing budget from one driver location, which may force suboptimal placement of unrelated logic.

Common high-fanout nets in real designs:
- Global reset (`rst_n`): may fan out to every FF in the design (thousands of loads).
- Clock enables for large datapath stages.
- Configuration registers that control many functional units.

**What `MAX_FANOUT` triggers:**

Setting `MAX_FANOUT = N` on a net (or the register that drives it) tells Vivado to replicate the driving cell as many times as needed so that no single copy drives more than N loads. Each replica is placed near its group of loads, distributing the capacitive load across many local drivers.

The replicas are logically identical — they all compute the same function from the same inputs. The implementation simply creates physical copies with independent routing.

```systemverilog
// Global reset — fan out to thousands of FFs without this would create a
// massive high-delay reset tree that constrains all placement:
(* MAX_FANOUT = 50 *)
reg rst_sync;

// Vivado creates ceil(total_loads / 50) physical copies of rst_sync,
// each driving at most 50 FFs in their local placement area.
```

**Cost:** Each replica is a physical FF or LUT that consumes a BEL site. For a reset driving 5,000 FFs with `MAX_FANOUT = 50`, Vivado creates 100 replica FFs. This is usually a small fraction of total resources but should be accounted for in resource budgets.

---

#### `(* IOB = "true" *)`

**The I/O register path:**

Every IOB (I/O Block) tile contains dedicated registers in its ILOGIC (input side) and OLOGIC (output side) blocks. These registers are physically inside the I/O tile — not in the general fabric CLB array. Placing a flip-flop inside the IOB eliminates an entire routing segment: the path from the pad to a fabric register traverses the IOB → INT routing hierarchy, but a pad → IOB register path uses only internal IOB wiring.

This translates to a measurable timing improvement: typically 0.3–0.7 ns faster setup/hold window on I/O paths, depending on the interface speed and routing congestion.

**When Vivado does this automatically vs. not:**

Vivado automatically places FF into the IOB for simple registered input/output patterns. It does not do so when:
- The FF has additional fanout to other fabric logic (the IOB register output has limited fanout capability).
- There is combinational logic between the pad and the FF.
- The FF is part of a multi-bit shift register that Vivado wants to pack into an SRL.

`(* IOB = "true" *)` forces the placement even in cases where Vivado would otherwise back away from it.

```systemverilog
// Output register explicitly placed in IOB:
(* IOB = "true" *)
always_ff @(posedge clk)
    data_out <= data_internal;   // FF placed in OLOGIC block of IOB tile

// Input register explicitly placed in IOB:
(* IOB = "true" *)
always_ff @(posedge clk)
    data_reg <= data_in_pad;     // FF placed in ILOGIC block of IOB tile
```

---

### FSM and State Encoding Attributes

---

#### `(* FSM_ENCODING = "one_hot" | "sequential" | "gray" | "johnson" | "none" *)`

**How Vivado's FSM extractor works:**

The synthesis engine contains a pattern recognizer that identifies sequences of the form:
1. A register whose next-state assignment depends on the current value of that same register (self-referential combinational logic).
2. Outputs that are functions of the current state.

When this pattern is found, Vivado labels it as an FSM and applies encoding-specific optimization. The encoding choice affects:
- **Number of flip-flops consumed** (state register width).
- **Complexity of the next-state logic** (how many LUTs the decoder requires).
- **Critical path** (whether the state decode path or the output decode path is the bottleneck).

**Encoding comparison — formal analysis:**

For an FSM with N states:

| Encoding | FF Count | Next-state logic per LUT | Output logic | Notes |
|---|---|---|---|---|
| Binary | ⌈log₂(N)⌉ | Complex decoder required | Requires decode | Most compact |
| One-hot | N | Single-bit check: `state[i]` | Direct | Fastest; FFs cheap on FPGA |
| Gray | ⌈log₂(N)⌉ | Same as binary | Requires decode | 1-bit transition per cycle |
| Johnson | 2⌈log₂(N)⌉ | Simple shift pattern | Requires decode | Counter-like FSMs only |

On FPGAs, flip-flops are relatively abundant (65,200 on XC7S50). LUT depth (logic levels) is the primary speed constraint. One-hot encoding minimizes LUT depth because each state's decode is a single-bit check — no multi-input decoder is needed. Vivado defaults to one-hot for FSMs with more than 5 states for exactly this reason.

**The `"none"` escape hatch:**

`"none"` disables FSM extraction entirely. Vivado treats the state register as a plain register array with no special optimization. This is useful when:
- Vivado's FSM optimizer is misidentifying a counter or datapath register as an FSM and applying incorrect transformations.
- You need the state bits to remain exactly as written (e.g., the state value is output on a port for external decode).
- You are debugging and need the synthesized netlist to map 1:1 to your source.

```systemverilog
// Gray encoding for a FIFO pointer crossing clock domains:
// Only 1 bit changes per increment → safe for CDC synchronization
(* FSM_ENCODING = "gray" *)
reg [3:0] wr_ptr;   // 4-bit gray counter

// Standard one-hot for a fast protocol controller:
(* FSM_ENCODING = "one_hot" *)
typedef enum logic [5:0] {
    IDLE, ARBITRATE, REQUEST, GRANT, TRANSFER, COMPLETE
} bus_state_t;
```

---

#### `(* SHREG_EXTRACT = "no" *)`

**The SRL inference mechanism:**

When Vivado's synthesizer sees a shift register pattern — a chain of flip-flops where each FF's D input is the Q output of the preceding FF — it recognizes that this can be implemented more efficiently using an SRL (Shift Register LUT) primitive.

An SRL16E or SRLC32E repurposes a LUT6's SRAM array as a 16-bit or 32-bit shift register, with a programmable tap output. What would require 16 or 32 physical flip-flops consumes only one LUT site in a SliceM. This is a dramatic area saving.

The synthesis inference is aggressive — Vivado will extract SRLs from patterns as short as 4 elements.

**When SRL inference is wrong:**

- **Multi-tap access:** SRL primitives expose only one programmable output tap. If your pipeline requires `stage[3]`, `stage[7]`, and `stage[12]` simultaneously (as in a CPU forwarding network), SRL cannot satisfy this — you need individual FFs.
- **Reset semantics:** SRLs cannot be initialized to an arbitrary reset value. They have `INIT` parameter support but no synchronous or asynchronous reset input. If your shift register requires `if (rst) pipe <= '0`, the inferred SRL will silently drop the reset capability, which is a functional bug.
- **Debug visibility:** Individual pipeline stages inside an SRL are not accessible as named nets. `MARK_DEBUG` on an SRL-inferred chain will probe only the final output, not intermediate stages.
- **Timing differences:** SRL read-address inputs have different timing arcs than FF clock-to-Q paths. In a path where the shift register output connects to a DSP or CARRY4, the timing model for the SRL may produce unexpected slack changes.

```systemverilog
// Pipeline delay line — SRL is correct here (no tap access needed):
reg [7:0] delay_line [0:15];
// ... (Vivado will infer SRL16E, which is fine)

// CPU pipeline with forwarding — SRL is WRONG here:
(* SHREG_EXTRACT = "no" *)
reg [31:0] ex_stage, mem_stage, wb_stage;
always_ff @(posedge clk) begin
    ex_stage  <= id_result;    // need access to all three simultaneously
    mem_stage <= ex_stage;
    wb_stage  <= mem_stage;
end
// Forwarding mux accesses all three — SRL cannot provide this
```

---

### Placement and Physical Attributes

---

#### `(* ASYNC_REG = "true" *)`

This attribute is covered in detail in Section 12 (Clock Domain Crossing). The placement behavior is described here for completeness.

**Physical effect on placement:**

When `ASYNC_REG` is applied to two FFs in a synchronizer chain, Vivado's placer adds a constraint that the two FFs must be placed in the same **slice** — not merely the same clock region or nearby, but the exact same physical slice with shared routing. This maximizes the resolution time available to the second FF.

The timing constraint added by `ASYNC_REG` is a **false path** on the setup check for the first FF (the metastable stage) combined with a **maximum delay** constraint ensuring the second FF is placed within the same slice. Vivado also adds a `set_bus_skew` constraint to prevent the two bits of a multi-bit synchronizer from drifting apart in placement.

**Critical error pattern:**

```systemverilog
// WRONG — async_reg applied to the SOURCE FF (domain A):
always_ff @(posedge clk_a)
    (* ASYNC_REG = "true" *) src_ff <= data;  // ERROR: wrong domain

// CORRECT — apply only to CATCHING FFs in domain B:
(* ASYNC_REG = "true" *) reg sync_ff1, sync_ff2;
always_ff @(posedge clk_b) begin
    sync_ff1 <= src_ff;   // catches from domain A — may go metastable
    sync_ff2 <= sync_ff1; // resolves metastability
end
```

---

#### `(* PBLOCK = "pblock_name" *)`

**Pblock mechanics:**

A Pblock (Placement Block) is a rectangular region of the device die defined by a set of resource coordinates: `SLICE_X0Y0:SLICE_X15Y49` defines a 16×50 slice rectangle. Pblocks can include multiple resource types: slices, DSPs, BRAMs. An instance tagged with `(* PBLOCK = "name" *)` is constrained to place all its cells within the specified resource set.

**Interaction with routing:**

By default, a Pblock constrains placement only — routing wires can still enter and exit the region freely. The `CONTAIN_ROUTING true` property additionally constrains the router to keep routing for nets whose both endpoints are inside the Pblock within the Pblock's boundary. This reduces interference between the Pblock's logic and surrounding logic but may increase internal routing congestion.

**Use cases requiring Pblocks:**

Partial Reconfiguration is the most critical use case. A Reconfigurable Partition (RP) must have a Pblock that:
- Contains exactly the resources needed by the largest reconfigurable module variant.
- Does not overlap with the static region.
- Has `SNAPPING_MODE ON` to align to clock region boundaries (required by the PR implementation flow).
- Includes all resource types the RP may need: if any RP variant uses BRAM, the Pblock must include BRAM resources even if the current variant does not use them.

```tcl
// XDC:
create_pblock pblock_rp
add_cells_to_pblock [get_pblocks pblock_rp] [get_cells rp_inst]
resize_pblock [get_pblocks pblock_rp] \
    -add {SLICE_X0Y0:SLICE_X15Y49 DSP48_X0Y0:DSP48_X0Y9 RAMB36_X0Y0:RAMB36_X0Y4}
set_property SNAPPING_MODE ON [get_pblocks pblock_rp]
set_property CONTAIN_ROUTING true [get_pblocks pblock_rp]
```

---

#### `(* CLOCK_BUFFER_TYPE = "none" | "BUFG" | "BUFR" | "BUFH" *)`

**Default clock buffer insertion:**

When Vivado sees a port declared with the `CLK` or `clock` naming convention — or identified as a clock by a `create_clock` XDC constraint — it automatically inserts a `BUFG` on the net at synthesis time. This is almost always the correct behavior.

The attribute is needed when:
- A clock enters through a non-standard port name that Vivado correctly does not auto-buffer — you want to force `BUFG` insertion.
- A clock is distributed only within a single clock region — use `"BUFR"` to avoid consuming a global BUFG resource.
- You are implementing a deliberate ungated clock path (e.g., directly connecting an MMCM output to a test register) — use `"none"` to prevent the automatic buffer.

```systemverilog
// Port name does not signal "clock" to Vivado — force BUFG insertion:
(* CLOCK_BUFFER_TYPE = "BUFG" *)
input wire ref_clk_25mhz;

// Regional clock — only drives logic in one bank:
(* CLOCK_BUFFER_TYPE = "BUFR" *)
input wire sensor_clk;
```

## Quick Reference Decision Trees

### Synthesis Attribute Decision Tree

```
I need to preserve a signal:
  → Just keep in schematic/reports?      → (* KEEP = "true" *)
  → Probe on physical board with ILA?    → (* MARK_DEBUG = "true" *)
  → Freeze a module against all changes? → (* DONT_TOUCH = "true" *)

I need to prevent register merging:
  → TMR, fanout copies, or isolation?    → (* EQUIVALENT_REGISTER_REMOVAL = "no" *)

I need to control memory mapping:
  → Large, registered read (≥256 deep)   → (* RAM_STYLE = "block" *)
  → Small, async read (<64 deep)         → (* RAM_STYLE = "distributed" *)
  → Tiny, fully predictable timing       → (* RAM_STYLE = "registers" *)

I need to control DSP usage:
  → Force to DSP48E1 (critical path)     → (* USE_DSP = "yes" *)
  → Keep in fabric (save DSPs)           → (* USE_DSP = "no" *)
  → Two narrow operations, one DSP       → (* USE_DSP = "simd" *)

I need to control FSM encoding:
  → Fast, few states (<32)               → (* FSM_ENCODING = "one_hot" *)
  → States cross clock domain            → (* FSM_ENCODING = "gray" *)
  → Many states (>32), FF-limited        → (* FSM_ENCODING = "sequential" *)
  → Optimizer is mangling my FSM         → (* FSM_ENCODING = "none" *)

I am crossing clock domains:
  → Apply to catching FFs in dest domain → (* ASYNC_REG = "true" *)

I have a high-fanout signal:
  → Replicate to cap load per driver     → (* MAX_FANOUT = N *)

I have a pipeline shift register:
  → Need per-stage tap access?
    → Yes                                → (* SHREG_EXTRACT = "no" *)
    → No (SRL is fine)                   → (leave inference enabled)

I need fast I/O timing:
  → Force FF into IOB tile               → (* IOB = "true" *)
```

Source material: [Vivado.Synthesis_and_Primitives.md](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs/blob/81b91d30532b7e93897256bc28fa3ecd8e535ea5/EDA/Vivado.Synthesis_and_Primitives.md) · [Architecture.md](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs/blob/81b91d30532b7e93897256bc28fa3ecd8e535ea5/Devices/FPGA.AMD.Spartan7.XC7S50/Architecture.md). Extracted from historical notes; numerical claims, device applicability and tool-version behavior require verification against the relevant manuals and pinned sources.
