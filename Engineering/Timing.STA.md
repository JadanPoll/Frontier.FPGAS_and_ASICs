# Static timing analysis and timing closure

Path model, delays and diagnostics. The examples use Vivado. Treat rules of thumb about logic depth, routing delay and placement as investigation leads, not universal thresholds.

## Timing Model Internals

### Static Timing Analysis — The Path Model

Vivado's STA engine models every timing path as:

```
Data Arrival Time  = launch_clock_edge
                   + clock_source_latency    (MMCM/PLL propagation)
                   + clock_network_latency   (H-Tree to FF clock pin)
                   + cell_delay_sum          (LUT + FF clock-to-Q)
                   + net_delay_sum           (wire RC × routing hops)

Data Required Time = capture_clock_edge
                   + clock_destination_latency
                   + clock_network_latency
                   - setup_time
                   - clock_uncertainty       (jitter + skew margin)

Setup Slack = Data Required Time - Data Arrival Time
  ✓ Positive: timing met
  ✗ Negative: timing violation (hold your design in reset until fixed)

Hold Slack  = Data Arrival Time - (capture_clock_edge + hold_time + clock_uncertainty)
  ✓ Positive: hold met
  ✗ Negative: hold violation (potentially unfixable in hardware — requires design change)
```

### Delay Components

**Cell delay (logic delay):**

Each primitive has a characterized delay from each input to each output, at each corner (worst-case slow, best-case fast, nominal). For the XC7S50 -1 speed grade:

| Cell | Input→Output | Typical Delay |
|---|---|---|
| LUT6 | I→O6 | 0.52 ns |
| LUT6 | I→O5 (fract) | 0.53 ns |
| FDRE | C→Q | 0.45 ns |
| FDRE | D setup | 0.07 ns |
| FDRE | D hold | 0.04 ns |
| CARRY4 | CI→CO | 0.10 ns |
| CARRY4 | S→O | 0.26 ns |
| MUXF7 | I→O | 0.24 ns |
| DSP48E1 | A→P (full pipe) | 3× clock periods |
| RAMB36E1 | CLK→DOB | 2.00 ns |

**Net delay (routing delay):**

Net delay is the RC delay of the physical wire route, computed using a lumped RC model (Elmore delay):

```
t_net = 0.69 × R_driver × C_total + Σᵢ (R_segmentᵢ × C_downstreamᵢ)

Where:
  R_driver    = output resistance of the driving cell (~100–500 Ω)
  C_total     = total net capacitance (load pins + wire capacitance)
  R_segmentᵢ  = resistance of each routing segment (~50–200 Ω)
  C_downstreamᵢ = capacitance seen from each branch point to all sinks
```

A critical path with `net_delay >> cell_delay` in `report_timing` indicates a routing congestion problem — the signal is being routed through long segments or many PIP hops because shorter routes are occupied by other nets.

### Identifying Timing Violations

**Reading `report_timing_summary`:**

```
WNS (Worst Negative Slack):   Most critical setup violation. Must be ≥ 0.
TNS (Total Negative Slack):   Sum of all negative slacks. Indicates total timing work needed.
WHS (Worst Hold Slack):       Most critical hold violation. Must be ≥ 0.
THS (Total Hold Slack):       Sum of all negative hold slacks.
WPWS (Worst Pulse Width Slack): Clock pulse width vs. min pulse width. Usually not an issue.
```

**Diagnosing the violation source:**

```tcl
# Get the 10 worst setup paths:
report_timing -max_paths 10 -sort_by slack -path_type full_clock_expanded

# For each path, examine the delay breakdown:
#   Logic delay: time in cells (LUTs, FFs, CARRY4)
#   Net delay:   time in routing wires
#
# If (net_delay / total_delay) > 0.7: routing congestion is the issue
# If (logic_levels > 6): too many LUT stages — pipeline or restructure the logic
```

**Common fixes by violation type:**

| Violation | Root Cause | Fix |
|---|---|---|
| Setup — high logic delay | Too many LUT levels | Add pipeline register, recode logic |
| Setup — high net delay | Routing congestion | `(* MAX_FANOUT *)`, Pblock, phys_opt |
| Setup — placement spread | Related cells too far apart | Pblock, `phys_opt_design -directive AggressiveExplore` |
| Hold — short path | Hold path too fast (common after pipelining) | `phys_opt_design` hold fix, or add LUT1 buffer |
| Hold — CDC path | No false path constraint on CDC crossing | `set_false_path` on the crossing |

Source material: [Vivado.Synthesis_and_Primitives.md](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs/blob/81b91d30532b7e93897256bc28fa3ecd8e535ea5/EDA/Vivado.Synthesis_and_Primitives.md) · [Architecture.md](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs/blob/81b91d30532b7e93897256bc28fa3ecd8e535ea5/Devices/FPGA.AMD.Spartan7.XC7S50/Architecture.md). Extracted from historical notes; numerical claims, device applicability and tool-version behavior require verification against the relevant manuals and pinned sources.
