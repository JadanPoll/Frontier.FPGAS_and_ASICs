# Frontier.FPGAs_and_ASICs

A cumulative FPGA and ASIC engineering laboratory. Own the whole stack: digital architecture, RTL, simulation, EDA internals, physical implementation, timing and power, bitstream or fabrication, and silicon characterization. Each device, tool, design and failure should contribute transferable engineering knowledge.

## Navigate

| Area | Start here |
| --- | --- |
| [Devices](Devices/) | [XC7S50 architecture](Devices/FPGA.AMD.Spartan7.XC7S50/Architecture.md) · [7-series logic](Devices/FPGA.AMD.Series7/Logic.md) · [memory and DSP](Devices/FPGA.AMD.Series7/Memory_and_DSP.md) · [clocking and I/O](Devices/FPGA.AMD.Series7/Clocking_and_IO.md) · [configuration](Devices/FPGA.AMD.Series7/Configuration.md) |
| [Engineering](Engineering/) | [CDC](Engineering/Timing.CDC.md) · [STA](Engineering/Timing.STA.md) · [placement and routing](Engineering/PhysicalDesign.Placement_and_Routing.md) · [power](Engineering/Power.Dynamic_and_Clock_Gating.md) · interface explorers |
| [EDA](EDA/) | [Vivado synthesis](EDA/Vivado.Synthesis.md) · [XDC](EDA/Vivado.XDC.md) · [Tcl](EDA/Vivado.Tcl.md) · [Vitis](EDA/Vitis.XSCT_XSDB.md) · [nextpnr internals](EDA/nextpnr.Xilinx_Internals.md) · [Makerchip VizJS](EDA/Makerchip.VizJS.md) · [TLV/M5](EDA/Makerchip.TLV_M5.md) |
| [Designs](Designs/) | [SERV processor](Designs/Processor.SERV/) · [display/HDMI](Designs/Graphics.Display/) · [FPGA examples](PRODUCTION_GRADE/DEFAULTS/) · [advanced examples](PRODUCTION_GRADE/TESTS/) |
| [Tools](Tools/) | [VizInteract](Tools/Makerchip.VizInteract/) · [Yosys CXXRTL browser simulation](Tools/Yosys.CXXRTL/) |
| [Research](Research/) | [FPGA research](Research/FPGA.Research.md) · [ASIC research](Research/ASIC.Research.md) · [browser build findings](Research/EDA.Browser_Build_Findings.md) · [IDE findings](Research/EDA.Browser_IDE_Findings.md) · [research hypotheses](Research/EDA.Browser_Toolchain.md) · [bitstream fuzzing](Research/Bitstream.ZeroLabs_Fuzzer.md) · [DSP48E1 failure](Research/Bitstream.DSP48E1_Property_Coercion.md) |
| Implementations and evidence | [ZeroLabs IDE](FINAL/index.html) · [FPGA runtime](PRODUCTION_GRADE/) · [Frontier toolchain](frontier/) · [golden artifacts](gold/) · [tests](tests/) · [CI](.github/workflows/) |

## Engineering stack

| Layer | FPGA | ASIC |
| --- | --- | --- |
| Architecture / RTL | Reusable logic, configurable primitives | Standard-cell and macro-based design |
| Functional verification | Simulation, formal and hardware tests | Simulation, formal, equivalence, DFT |
| Synthesis | LUT/FF/BRAM/DSP mapping | Technology and macro mapping |
| Physical design | Packing, placement, routing, clock resources | Floorplan, power grid, placement, CTS, routing |
| Physical verification | Timing, design rules, constraints | Timing, extraction, DRC/LVS, signoff |
| Realization | Bitstream and programming | GDSII/OASIS, tapeout, fabrication |
| Characterization | Board measurements, readback, debug | Bring-up, measurement, yield and failure analysis |

ASIC is intended future scope, not an implemented flow. Use common representative designs (e.g. SERV) to compare realizations under recorded constraints. New devices contribute knowledge without duplicating invariant mechanisms.

## Organize by what determines the truth

- `Devices/FPGA.<vendor>.<family>.<device>/` for physical parts and family folders for shared primitives; package, speed grade and board details are separate. Add `PDK.<foundry>.<process>/` when actual ASIC process material exists.
- `Engineering/<domain>.<mechanism>.md` for general engineering, with explicitly scoped vendor examples.
- `EDA/<tool>.<subject>.md` for tool semantics and internals; `Tools/<tool>.<project>/` for runnable tooling.
- `Designs/<domain>.<design>/` for RTL, simulation, software and physical realizations of a design.
- `Research/<domain>.<investigation>.md` for observations, mechanisms, hypotheses, evidence and discriminating tests.
- Use dot syntax for meaningful lexical families and shallow folders; don't create empty taxonomies. Prefer concise operational references, tables and actual code over transcripts. Preserve valuable deep source indexes and empirical gotchas. Use one canonical location and links rather than copies of prose. Superseded material remains in pinned history.
- Existing `FINAL/`, `PRODUCTION_GRADE/`, `frontier/`, `gold/`, `tests/` retain executable paths for compatibility. The imported Makerchip repository remains a legacy distribution endpoint until CDN and external consumers are migrated.

## Reproduce and investigate

[Source lock](frontier/source-lock.json) · [Linux build script](frontier/build-from-source.sh) · [evidence ledger](frontier/knowledge.json) · [system behavior audit](tests/system_behavior_audit.md)

```sh
python frontier/investigate.py
```

Historical documents are research notes, not automatically verified facts. Check device manuals, actual source revision, and representative tests. A successful synthesis or simulation is not evidence of physical implementation correctness.

## Provenance

- [Pre-factorization FPGA repository](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs/tree/81b91d30532b7e93897256bc28fa3ecd8e535ea5) — all original reference prose and debugging history, including prior command trees.
- [Makerchip VizInteract source snapshot](https://github.com/JadanPoll/Research.makerchip_vizinteract/tree/ffade4814becc04764efb544b86c76f01e844c76) — original paths and complete history; all 41 source files imported byte-for-byte.
