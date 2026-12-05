# Frontier.FPGAs_and_ASICs

An engineering laboratory for FPGAs and ASICs, from digital architecture and RTL through EDA internals, physical design, silicon configuration or fabrication, and hardware validation.

Owning only one layer is insufficient: architecture informs implementation, the synthesis and physical design tools determine the realized circuit, and physical measurements and failures feed back into both design and tooling. The objective is to accumulate transferable engineering capability across these layers and across vendors, architectures, boards, and fabrication processes.

## Explore

| Area | Contents |
| --- | --- |
| [Devices](Devices/) | Chip architecture, resources, clock topology, physical behavior and interactive explorers |
| [EDA](EDA/) | Tool operation and internals: Vivado, Vitis and nextpnr |
| [Research](Research/) | Bitstream reverse engineering, browser-native compilation, experimental build history and tool failures |
| [Browser-native FPGA IDE](FINAL/index.html) | ZeroLabs web IDE |
| [FPGA compilation runtime](PRODUCTION_GRADE/) | Synthesis, placement and routing, bitstream assembly, programming, device data and demonstrations |
| [Frontier toolchain](frontier/) | Pinned source builds, packaging, experimental orchestration and evidence ledger |
| [Design corpus](PRODUCTION_GRADE/DEFAULTS/) / [advanced designs](PRODUCTION_GRADE/TESTS/) | Primitive demonstrations, SERV RISC-V, HDMI, UART, DSP, FIFO and other RTL |
| [Golden reference artifacts](gold/) | Vivado-generated comparison evidence, including the HDMI serializer |
| [Verification](tests/) / [CI](.github/workflows/) | Browser and headless P&R, RTL integration, bitstream and system-behavior checks |

## Devices and physical architecture

### FPGA · AMD/Xilinx Spartan-7 · XC7S50

- [Architecture and resources](Devices/FPGA.AMD.Spartan7.XC7S50/Architecture.md)
- [Clock distribution topology](Devices/FPGA.AMD.Spartan7.XC7S50/Clock_Topology.txt)
- Interactive TL-Verilog explorers: [Clock tree](Devices/FPGA.AMD.Spartan7.XC7S50/Explorer.Clock.tlv), [LUT6 and CARRY4](Devices/FPGA.AMD.Spartan7.XC7S50/Explorer.LUT6_CARRY4.tlv), [metastability and CDC](Devices/FPGA.AMD.Spartan7.XC7S50/Explorer.Metastability_CDC.tlv), [SRL and FDRE](Devices/FPGA.AMD.Spartan7.XC7S50/Explorer.SRL_FDRE.tlv). The [earlier clock explorer](Devices/FPGA.AMD.Spartan7.XC7S50/Explorer.Clock.Earlier.tlv) is retained rather than assumed redundant.
- The current pinned compilation target is XC7S50CSGA324-1; Urbana-specific XDC, BLE and programming files reside in the runtime and example directories.

## EDA and physical design

| Tool or subject | References |
| --- | --- |
| Vivado | [Synthesis and primitives](EDA/Vivado.Synthesis_and_Primitives.md) · [Tcl reference](EDA/Vivado.Tcl.md) · [command tree](EDA/Vivado.Tcl.tree.txt) |
| Vitis / XSCT / XSDB | [Command reference](EDA/Vitis.XSCT_XSDB.md) · [command tree](EDA/Vitis.XSCT_XSDB.tree.txt) |
| nextpnr | [Xilinx architecture backend internals](EDA/nextpnr.Xilinx_Internals.md) |
| Browser EDA | [Architecture and research](Research/EDA.Browser_Toolchain.md) · [build history](Research/EDA.Browser_Build_History.md) · [WASM build recipe](Research/EDA.Browser_WASM_Build_Recipe.md) |
| Reverse engineering | [ZeroLabs fuzzing suite](Research/Bitstream.ZeroLabs_Fuzzer.md) · [DSP48E1 property coercion investigation](Research/Bitstream.DSP48E1_Property_Coercion.md) |

Historical notes and reference documents are preserved as research material, not assertions that every claim has been independently verified. For reproducible builds and current investigation status prefer the pinned [source lock](frontier/source-lock.json), [build script](frontier/build-from-source.sh), and [evidence ledger](frontier/knowledge.json).

## Engineering across layers

| Layer | FPGA | ASIC |
| --- | --- | --- |
| Architecture and design | RTL, reusable IP, configurable primitives | RTL, microarchitecture, IP and macros |
| Functional verification | Simulation, formal, assertions, testbenches | Same, plus implementation equivalence and design-for-test as appropriate |
| Synthesis | LUT/FF/DSP/BRAM mapping | Standard-cell and macro mapping |
| Physical design | Packing, placement, routing, clock resources | Floorplanning, power distribution, placement, clock tree synthesis, routing |
| Physical verification | Static timing, design rule checks, device constraints | Timing, extraction, DRC/LVS and signoff |
| Realization | Bitstream generation and device programming | GDSII/OASIS, tapeout, fabrication and packaging |
| Characterization | On-board measurement, readback, hardware debug | Silicon bring-up, measurement, yield and failure analysis |

The ASIC column describes intended future scope, not implemented support. New targets should reuse representative designs and compare actual functionality, timing, area/resource use, power where measurable, and tool limitations under recorded constraints.

## Organization conventions

- Use shallow directories for distinct responsibilities; use dot-separated names for meaningful lexical families, not another directory level by default.
- `Devices/FPGA.<vendor>.<family>.<device>/` holds device-specific material. Add family-wide references as `Devices/FPGA.<vendor>.<family>.*` when needed; do not duplicate shared facts for every part.
- Distinguish board/package/speed-grade constraints from silicon architecture. Add board material with `Board.<vendor>.<board>` names and ASIC process material with `PDK.<foundry>.<process>` names when actual content exists.
- `EDA/<tool>.<subject>.md` is for tool-specific references; `Research/<domain>.<subject>.md` is for questions, experiments, outcomes and implementation investigations. Keep a single canonical source, with links rather than copied content.
- Shared RTL belongs with designs, and target-specific constraints, adapters and measured outcomes belong beside the implementation that uses them. Introduce a top-level `Designs/` directory when portable source is actually extracted from the existing runtime corpus.
- No empty future-device folders or placeholder taxonomies. Grow structure in response to real material.
- Existing executable paths (`FINAL/`, `PRODUCTION_GRADE/`, `frontier/`, `gold/`, `tests/`) are retained for compatibility with builds, browser asset URLs, pinned historical dependencies and CI. Treat them as functional project boundaries rather than as documentation categories. Change them only with their consumers and reproducibility checks.

## Reproduce and investigate

See [source lock](frontier/source-lock.json), [build from source](frontier/build-from-source.sh), [system behavior audit](tests/system_behavior_audit.md) and [verification workflows](.github/workflows/).

```sh
python frontier/investigate.py
```

The investigation interface reports evidence, unresolved questions and the next consequential experiment. Preserve that continuity as additional FPGA and ASIC flows enter the repository.
