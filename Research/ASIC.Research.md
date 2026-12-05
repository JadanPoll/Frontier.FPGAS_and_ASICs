# ASIC design, EDA and physical implementation — research landscape

Initial survey, 2026-12-04. Consolidated from the former standalone ASIC research repository on 2026-12-04. Focus: ASIC-specific mechanisms and reproducible silicon design experiments. Share the RTL, verification, architecture and engineering material in this repository; keep FPGA-specific experiments in [FPGA.Research.md](FPGA.Research.md). This is the canonical ASIC research landscape. No completed ASIC flow is claimed.

## 1. Research, working implementations and knowledge ecosystems

| Source | What to investigate |
|---|---|
| [OpenROAD](https://github.com/The-OpenROAD-Project/OpenROAD) | Physical design flow and optimization. |
| [OpenLane](https://github.com/efabless/openlane2) | Reproducible RTL-to-GDS integration. |
| [Yosys](https://github.com/YosysHQ/yosys) | Logic synthesis. |
| [SkyWater SKY130 PDK](https://github.com/google/skywater-pdk) | Open process design kit. |
| [KLayout](https://www.klayout.de/) | Layout inspection and physical verification. |
| [Tiny Tapeout](https://tinytapeout.com/) | Small silicon designs and fabrication ecosystem. |
| [ISPD contests](https://www.ispd.cc/) | Placement and routing benchmark ecosystem. |
| [OpenSTA](https://github.com/parallaxsw/OpenSTA) | Static timing analysis. |

These are research entry points, not claims that every implementation has been inspected or reproduced. Pin versions and read primary sources before relying on specific results.

## 2. Investigation possibility landscape

| Territory | Generative question |
|---|---|
| Physical design | Why can two netlists with identical logic produce radically different timing and area after placement and routing? |
| Timing | How can inserting buffers make a long on-chip wire faster despite adding gates? |
| Power | Why can a chip pass functional simulation yet fail when many gates switch together? |
| Clocking | What makes a clock tree difficult to design when every register must see nearly the same edge? |
| Verification | How can an electrically correct schematic fail DRC or LVS after layout? |
| Architecture | When does a custom accelerator's memory traffic overwhelm its advantage in arithmetic throughput? |
| Manufacturing | What evidence is needed before a routed GDS can reasonably be called tapeout-ready? |

## 3. First discriminating experiment

Take a small arithmetic datapath through a pinned open PDK flow. Compare two architectures under identical constraints and retain timing paths, area, congestion, DRC/LVS results and assumptions. A completed flow is not fabrication or silicon validation.

## 4. How to extend this research

Start from existing functioning implementations and concrete phenomena. Follow [Operational2](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operational2.md), [Operational2B](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operational2B.md) and [Operation2Bminor](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operation2Bminor.md). Record evidence, assumptions, failed alternatives and reproducible artifacts. Questions should be recognizable as belonging to this project, non-obvious and curiosity-generating; do not turn the survey into a generic topic inventory. No experiments have been executed as part of this initial survey.
