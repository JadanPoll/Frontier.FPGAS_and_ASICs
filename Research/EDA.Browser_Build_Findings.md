# Browser FPGA toolchain — reproducibility and findings

## Current entry points

- [Pinned source lock](../frontier/source-lock.json) — exact source revisions, metadata reconstruction and host tools.
- [Build script](../frontier/build-from-source.sh) — Linux source-to-runtime build; run `bash frontier/build-from-source.sh` from the repository root with prerequisites installed and no existing output directory.
- [Packaging](../frontier/package-frontier.mjs) · [CI](../.github/workflows/frontier-grade-source.yml) · [investigation ledger](../frontier/knowledge.json).
- [Browser runtime](../PRODUCTION_GRADE/) · [research hypotheses](EDA.Browser_Toolchain.md).

## Durable findings from the historical build

| Boundary | Observation / consequence |
| --- | --- |
| Native vs WASM | Establish native compilation and P&R first; WASM errors otherwise conflate architecture and runtime issues. |
| Spartan-7 metadata | Historical Artix-7 reuse left device-specific sites unrepresented. The current lock describes reconstruction from a published base and overlays; this is not proof of full primitive coverage. |
| Chip database | BBA export/assembly and FASM data are separate from the executable. Measure actual transfer, decompression, cache and memory costs before redesigning the representation. |
| Emscripten / Boost | ABI and archive formats must match the WASM toolchain. The current script pins and patches build dependencies; don't repeat old ad hoc recipes. |
| WASM validation | Use the compatible SDK optimizer, declare required features, validate the optimized output and execute the representative worker path; no-validation bypass is not evidence. |
| FASM I/O | Historical input-only IOB DRIVE/SLEW entries caused a conversion issue; only 3 IOBs of 69 reportedly had explicit affected constraints (6 removed lines). Check current backend behavior rather than applying an unconditional filter. |
| Frames | Historical implementation uses 101 words per 7-series configuration frame. Derive and validate device geometry when porting. |
| Worker reuse | Historical P&R worker instances were one-shot because of C++ state leakage. Verify lifecycle with consecutive builds. |
| JTAG | Byte/bit order, TAP state, IDCODE, INIT_B/DONE and readback matter. Browser execution and bitstream generation do not establish successful physical configuration. |

The historical record reports successful native/WASM validation and a SERV round trip; those observations apply to the recorded environment, not all devices or current builds. Current evidence and unresolved experiments belong in the ledger.

## Historical source material

- [Full build and diagnostic transcript](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs/blob/81b91d30532b7e93897256bc28fa3ecd8e535ea5/Research/EDA.Browser_Build_History.md)
- [Earlier manual WASM recipe](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs/blob/81b91d30532b7e93897256bc28fa3ecd8e535ea5/Research/EDA.Browser_WASM_Build_Recipe.md)
- [IDE experimental transcript](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs/blob/81b91d30532b7e93897256bc28fa3ecd8e535ea5/Research/EDA.Browser_IDE_Experiments.txt)

Use the original snapshots for exact commands, traces, and earlier alternatives, not as competing current instructions.
