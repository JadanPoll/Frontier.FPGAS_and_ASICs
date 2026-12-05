# Browser IDE — historical experiments

The [earlier Game of Life harness](../Tools/Yosys.CXXRTL/Experiment.Game_of_Life_Earlier.html) is extracted from the original transcript. It is historical, not retested or the current IDE. The Makerchip migration also supplies a standalone Game of Life simulator.

- **Visualize what was synthesized and placed:** distinguish RTL/netlist visualization (NetlistSVG/ELK) from physical placement and routing overlays derived from actual BEL, tile, wire and PIP data.
- **Primitive completeness:** the historical Artix-7 metadata reuse was not sufficient evidence of Spartan-7 site coverage. Validate device data and characterize actual primitives with reference artifacts.
- **Observability:** expose configuration status, INIT_B/DONE/CRC error, and the difference between successful software assembly and physical programming.
- **Supply chain and WASM:** use pinned inputs and validate compiled artifacts rather than assuming CDN availability or correctness.

See [build findings](EDA.Browser_Build_Findings.md), [investigation ledger](../frontier/knowledge.json) and [original transcript](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs/blob/81b91d30532b7e93897256bc28fa3ecd8e535ea5/Research/EDA.Browser_IDE_Experiments.txt). The historical claims of complete coverage and production readiness were not independently established.
