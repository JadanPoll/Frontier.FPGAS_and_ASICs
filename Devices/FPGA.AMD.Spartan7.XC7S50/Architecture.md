# XC7S50 — Device Architecture

Device-specific topology and inventory. Shared 7-series primitive behavior is documented in [Logic](../FPGA.AMD.Series7/Logic.md), [Memory and DSP](../FPGA.AMD.Series7/Memory_and_DSP.md), [Clocking and I/O](../FPGA.AMD.Series7/Clocking_and_IO.md), and [Configuration](../FPGA.AMD.Series7/Configuration.md).

The inventory below is inherited research, not a validated device database. In particular the previous reference contains inconsistent carry-direction and resource-count descriptions. Check the device/package data and tool queries before using numbers for implementation. The pinned target is `xc7s50csga324-1`.

## Complete Resource Summary

| Resource | Count | Key Notes |
|---|---|---|
| **Logic** | | |
| CLB Tiles | 4,075 | 2 Slices per tile |
| SliceL | 5,750 | Combinational, ROM, CARRY4 |
| SliceM | 2,400 | + Distributed RAM + SRL |
| LUT6 | 32,600 | Fracturable to dual LUT5 |
| Flip-Flops | 65,200 | CE gating supported |
| CARRY4 | 8,150 | N→S chain only |
| F7MUX | 16,300 | Within-slice mux |
| F8MUX | 8,150 | Within-slice mux |
| **Memory** | | |
| BRAM36 | 75 | TDP/SDP, hardened FIFO |
| BRAM18 | 150 | From splitting BRAM36 |
| Total BRAM | 2,700 Kb | = 337.5 KB |
| Distributed RAM | 614,400 bits | SliceM only |
| **Math** | | |
| DSP48E1 | 120 | Pre-adder + 25×18 mult + 48-bit accum |
| **Clock** | | |
| Clock Regions | 6 | 2×3 grid |
| BUFG | 32 | Global clock buffers (12 active/region max) |
| BUFR | 12 | Regional clock buffers |
| MMCM | 5 | Fractional divide, dynamic phase shift |
| PLL | 5 | Lower jitter, simpler |
| HROW | 3 | Horizontal clock rows (one per row of regions) |
| **I/O** | | |
| HR I/O Banks | 5 | VCCO: 1.2–3.3V |
| User I/O | 250 | 50 per bank |
| IOB Tiles | 250 | ILOGIC/OLOGIC/IDELAY/ODELAY |
| IDELAY taps | 32 | ~78 ps/tap at 200 MHz REFCLK |
| ISERDES width | Up to 8 | DDR mode |
| **Routing** | | |
| INT Tiles | ~4,075+ | 1:1 with functional tiles |
| PIP types | Direct/Quad/Long | Hierarchy by distance |
| **Configuration** | | |
| Config frames | ~3,655 | 101 words × 32 bits each |
| Total config bits | ~11.8 Mb | SRAM-based, volatile |
| ICAP | 1 | Full 32-bit configuration interface |
| AES-256 encryption | Supported | BBRAM or eFUSE key storage |
| HMAC-SHA-256 auth | Supported | Tamper detection |
| **Debug** | | |
| ILA | Soft IP | BRAM-backed, up to 1024 probe bits |
| VIO | Soft IP | JTAG-driven, real-time probe/drive |
| JTAG TAP | 1 | IEEE 1149.1, USER1–USER4 for debug |
| **Process** | | |
| Technology node | 28nm HPL | TSMC |
| VCCINT | 1.0V | Core logic |
| VCCAUX | 1.8V | Analog, config |
| VCCO | 1.2–3.3V | Per-bank I/O |

### Clock Region Topology

The 6 clock regions are arranged in a 2×3 grid (2 columns of CLB tiles wide, 3 rows tall). Each clock region:
- Spans exactly one HROW (Horizontal Clock Row) boundary at its vertical midpoint.
- Contains its own set of BUFR, BUFIO, and BUFMR primitives for regional clock distribution.
- Is fed from the global clock H-Tree via a Clock Spine that runs vertically through the region.
- Can support up to 12 global clocks simultaneously (from the global BUFG pool).

**Implication:** Logic that must share a fast, low-skew clock must reside within the same clock region, or be driven by a global BUFG. Crossing clock regions with a regional clock (BUFR) is illegal and will cause a DRC error in Vivado.

## The Routing Fabric — INT and IOB Tiles

### INT Tile (Interconnect)

Every functional tile (CLB, BRAM, DSP, IOB) is paired 1:1 with an adjacent INT tile. The INT tile is the switch matrix — it contains **PIPs (Programmable Interconnect Points)**, which are SRAM-controlled pass transistors that connect wire segments.

**INT tile wire segment hierarchy:**

| Segment Type | Reach | Direction | Typical Use |
|---|---|---|---|
| Direct | 1 tile (neighbor) | N, S, E, W | Local feedback, FF→LUT |
| Double | 2 tiles | N, S, E, W | Short connections |
| Quad | 4 tiles | N, S, E, W | Medium-distance routing |
| Long | 12+ tiles | H, V | Cross-chip signals |
| Global | Full chip | H-Tree | Clock distribution only |

**PIP types:**
- **Single-driver PIPs:** A wire segment is driven by exactly one source. This is the standard case.
- **Bidirectional PIPs:** Some older 7-series wire segments are bidirectional — enabling them connects two wire segments, and either can drive. Vivado's router avoids bidirectional PIPs when possible due to contention risk.

**Routing congestion mechanics:**

Wire segments are a finite resource. Each INT tile has a fixed number of wire tracks per direction. When more signals need to cross a tile than there are wire segments, the router must detour — using Quad or Long segments instead of Direct or Double. Each hop through a higher-level segment adds:
- **Additional routing delay** (RC delay of the longer wire)
- **Additional PIP delay** (each pass transistor adds ~50–100 ps)

A timing violation caused by routing congestion manifests as a path where the **net delay** (time in wires) far exceeds the **logic delay** (time in LUTs/FFs). In Vivado's timing report, this appears as `net delay >> cell delay`.

### IOB Tile

250 IOB tiles (one per pin). Each IOB contains:

| Primitive | Function |
|---|---|
| ILOGIC | Input path: captures incoming data, synchronizes it to fabric clock |
| OLOGIC | Output path: registers outgoing data, drives the pad |
| IDELAY | Programmable input delay: 32 taps × ~78 ps/tap = ~2.5 ns max delay |
| ODELAY | Programmable output delay (requires IDELAYCTRL) |
| IBUF / OBUF | Input/output buffers — required on all I/O paths |
| IOBUF | Bidirectional buffer for tristate I/O |

## Topological Layout & Design Implications

### Carry Chain Direction

Hardwired South-to-North (bottom-to-top, increasing Y coordinate).

- A 64-bit adder = 16 CARRY4 = 16 CLB rows in a single column.
- Placement constraints must allow vertical stacking. Horizontal Pblock constraints that prevent this will fail routing.

### Fractured LUTs

Single LUT6 → dual LUT5 via O5/O6 outputs. Vivado enables this automatically during mapping. In congested designs, fracturing unrelated logic into the same LUT can hurt timing by forcing unrelated signals to share placement.

### BRAM and DSP Cascade

Dedicated vertical cascade paths bypass the INT matrix entirely. BRAM stacking (for wide or deep memories) and DSP chaining (for FIR filters, matrix multiply) should always exploit these paths. The cascade delay is specified in the device speed files as a fixed cell delay — typically 0.1–0.3 ns — independent of routing.

### INT Routing Hierarchy

Direct → Quad → Long, with increasing delay per hop. Timing violations caused by routing detours are distinguishable from logic-delay violations by inspecting the `ROUTE_THRU` and net delay components in Vivado's timing report (`report_timing -path_type full_clock_expanded`).

### Clock H-Tree

The H-Tree is a balanced binary tree of copper wires, physically laid out so that every leaf node (the input of a BUFG or Clock Spine) has equal path length from the root. This ensures **clock skew** (the variation in clock arrival time between different flip-flops) remains below ~50 ps across the entire die.

**Clock distribution hierarchy on XC7S50:**
1. External clock pin → IBUF → BUFG (or MMCM → BUFG)
2. BUFG drives the H-Tree root
3. H-Tree branches to HROW (Horizontal Clock Row) at the center of each clock region
4. HROW feeds vertical Clock Spines running N and S through each column
5. Clock Spines feed individual flip-flop clock inputs via hardwired clock connections (not PIPs)

**Maximum global clocks:** 32 BUFG primitives available on XC7S50, but only 12 can be active within any single clock region simultaneously. Exceeding 12 active clocks in one region is a Vivado DRC error (`CLOCK-012`).

### HR vs HP Banks

The XC7S50 has **only HR (High Range) I/O banks** — it does not have HP (High Performance) banks.

| Feature | HR Banks (XC7S50) | HP Banks (Artix-7/Kintex-7) |
|---|---|---|
| VCCO range | 1.2V – 3.3V | 1.2V – 1.8V |
| Max toggle frequency | ~250 MHz (LVCMOS) | ~600 MHz |
| IDELAY resolution | ~78 ps/tap | ~10 ps/tap |
| LVDS termination | External (no internal Vtt) | Internal (on-chip termination) |
| DDR3 support | No (no DCI termination) | Yes |
| Designed for | General purpose, sensor I/F | High-speed SerDes, memory I/F |

**Implication:** The XC7S50 cannot directly interface with DDR3 memory without external termination resistors and is limited in very high-speed serial interfaces. For designs requiring DDR3, Artix-7 or Kintex-7 (with HP banks) should be used.

### Voltage Rails

The XC7S50 requires three separate supply voltages:

| Rail | Voltage | Powers |
|---|---|---|
| VCCINT | 1.0V | Core logic fabric (LUTs, FFs, routing PIPs, DSP, BRAM) |
| VCCO | 1.2V – 3.3V | I/O bank output drivers (per-bank, must match I/O standard) |
| VCCAUX | 1.8V | Auxiliary circuits (MMCM, PLL, configuration logic, XADC) |
| VCCBRAM | 1.0V | BRAM array power (can be shared with VCCINT) |

**VCCO per I/O standard:**

| I/O Standard | VCCO Required |
|---|---|
| LVCMOS33 | 3.3V |
| LVCMOS25 | 2.5V |
| LVCMOS18 | 1.8V |
| LVCMOS15 | 1.5V |
| LVCMOS12 | 1.2V |
| LVDS (HR bank) | 2.5V (recommended) |
| SSTL135 | 1.35V |

**All pins within a single I/O bank must use the same VCCO voltage.** Mixing standards that require different VCCO in the same bank is a DRC error and will damage the device if forced.

[Clock network diagram](Clock_Topology.txt) · [Clock explorer](Explorer.Clock.tlv) · [source lock](../../frontier/source-lock.json)


Source material: [Architecture.md](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs/blob/81b91d30532b7e93897256bc28fa3ecd8e535ea5/Devices/FPGA.AMD.Spartan7.XC7S50/Architecture.md). Extracted from historical notes; numerical claims, device applicability and tool-version behavior require verification against the relevant manuals and pinned sources.
