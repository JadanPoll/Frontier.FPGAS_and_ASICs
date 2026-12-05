# FPGA — research landscape

The existing repository already includes a working browser-toolchain research program, device-specific studies and verification evidence. This is the orienting research index, not a second copy of those notes. For ASIC work see [ASIC.Research.md](ASIC.Research.md).

## Working implementations and evidence

| Entry point | Investigation |
|---|---|
| [Source lock](../frontier/source-lock.json) · [build](../frontier/build-from-source.sh) · [evidence ledger](../frontier/knowledge.json) | Reproducible FPGA toolchain builds and unresolved behavior. |
| [Browser toolchain](EDA.Browser_Toolchain.md) · [build findings](EDA.Browser_Build_Findings.md) · [IDE findings](EDA.Browser_IDE_Findings.md) | Client-side RTL-to-bitstream and simulation pipeline, assets, ABI, lifecycle and memory. |
| [Mapping/reconfiguration](Architecture.Mapping_and_Reconfiguration.md) | LUT architecture, packing, partial reconfiguration; check historical claims against primary sources. |
| [ZeroLabs bitstream fuzzing](Bitstream.ZeroLabs_Fuzzer.md) · [DSP48E1 failure](Bitstream.DSP48E1_Property_Coercion.md) | Physical configuration, primitive coverage and concrete failure cases. |
| [SERV](../Designs/Processor.SERV/) · [production runtime](../PRODUCTION_GRADE/) · [tests](../tests/) | Representative integrated designs and executable evidence. |
| [Spartan-7 XC7S50](../Devices/FPGA.AMD.Spartan7.XC7S50/Architecture.md) · [7-series logic](../Devices/FPGA.AMD.Series7/Logic.md) | Actual device capabilities and configuration architecture. |

## Research landscape

| Territory | Generative question |
|---|---|
| Architecture | Why can a LUT-rich design still exhaust FPGA routing or packing resources before its LUTs are used? |
| Mapping | When does inferring a DSP or BRAM improve area but create a timing or placement bottleneck? |
| Physical design | Why can moving an identical RTL design to a different device or clock region change its critical paths? |
| Configuration | Can we establish which configuration frames change when a single physical primitive or route is modified? |
| Toolchain | How can a browser synthesize, place, route and configure a real FPGA without a compilation server, and which asset or stage dominates latency? |
| Reconfiguration | How can part of an FPGA change function while the surrounding design continues operating? |
| Verification | How can a design pass RTL simulation and produce a bitstream yet fail on the actual board? |
| Comparative realization | How does the same processor or datapath map into LUTs and programmable routing versus ASIC cells and wires? |

## Next discriminating experiments

1. Select the existing SERV design and a smaller arithmetic datapath. Use fixed constraints and source revisions; compare mapping, area, timing and failure boundaries across representative builds.
2. Recover a concrete failing primitive or route from existing regression evidence; isolate a minimal reproducer, then retest the integration rather than certifying only the isolated cell.
3. Share a representative RTL benchmark with the ASIC investigation; compare architectural tradeoffs while keeping process, constraints and clock assumptions explicit. Do not equate FPGA LUT count to ASIC cell area.

External entry points: [Yosys](https://github.com/YosysHQ/yosys), [nextpnr](https://github.com/YosysHQ/nextpnr), [Project X-Ray](https://github.com/f4pga/prjxray), [AMD architecture documentation](https://docs.amd.com/), [VTR](https://verilogtorouting.org/). These are research directions, not newly validated builds.
