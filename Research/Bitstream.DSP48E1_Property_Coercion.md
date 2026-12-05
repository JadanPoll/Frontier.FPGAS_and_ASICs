# DSP48E1: numeric MASK/PATTERN property coercion

Reported environment: nextpnr-xilinx WASM commit `793ec9cf`, YoWASP Yosys 0.63. Historical diagnosis; not reverified on the current pinned toolchain.

## Trigger and symptom

```verilog
DSP48E1 #(.MASK(48'h3FFFFFFFFFFF), .PATTERN(48'h0)) u_dsp (...);
```

`ERROR: Expecting string value but got integer 0`

## Reported mechanism

Yosys emits numeric literals as binary-valued JSON strings. `Property::from_string` in `common/kernel/property.cc:63` interprets strings made entirely of 0, 1, x, z as bit-vector properties (`is_string=false`). The Xilinx FASM backend's `write_dsp_cell` in `xilinx/fasm.cc` reads MASK/PATTERN through `str_or_default`, which expects a string property. String literals take a different path because Yosys appends a trailing space.

## Fix and discriminating regression

Prefer adapting the DSP reader to the correct property representation, preserving width and unknown-bit semantics. Changing the generic parser risks unrelated property consumers; compare both approaches against the source contract. Test numeric and string parameter representations through synthesis, packing/routing and FASM emission, including nonzero and zero masks, width, and reference behavior. A successful parse alone is insufficient.

Original diagnosis: [historical report](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs/blob/81b91d30532b7e93897256bc28fa3ecd8e535ea5/Research/Bitstream.DSP48E1_Property_Coercion.md).
