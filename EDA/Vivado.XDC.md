# Vivado XDC constraints

Define timing intent before attempting closure. Use exceptions only when their functional assumptions hold; a false path does not make a CDC safe. Multicycle setup/hold relationships depend on the actual launch and capture edges. Check the exact Vivado version and device.

## XDC Constraints — Complete Reference

XDC (Xilinx Design Constraints) is the mechanism for communicating all physical and timing requirements to Vivado. Constraints written in HDL attributes control individual primitives; XDC controls the global timing environment.

**A missing clock constraint is catastrophic:** Without `create_clock`, Vivado has no timing reference. All paths show `0.000` slack — not because timing is met, but because no check is being performed. The design may pass implementation and fail in hardware at any operating frequency.

### Clock Constraints

```tcl
# Primary clock on an input port:
create_clock -name clk_sys -period 10.000 -waveform {0.000 5.000} [get_ports CLK_IN]
#   period: clock period in ns (10.000 = 100 MHz)
#   waveform: {rise_time fall_time} — optional, defaults to 50% duty cycle

# Clock on a pin internal to the design (not a port):
create_clock -name clk_recovered -period 8.000 [get_pins cdr_inst/CLK_OUT]

# Generated clock — derived from a primary clock through MMCM:
create_generated_clock \
    -name       clk_200 \
    -source     [get_pins mmcm_inst/CLKIN1] \
    -multiply_by 50 \
    -divide_by   6 \
    [get_pins mmcm_inst/CLKOUT0]
# Note: Vivado auto-creates generated clocks for MMCM outputs when
# create_clock is on the MMCM input. Explicit create_generated_clock is
# needed only when auto-creation names are wrong or the clock is unusual.

# Virtual clock for I/O constraints (no physical source):
create_clock -name virt_clk -period 10.000
```

**Verify all clocks are constrained:**

```tcl
report_clock_networks   # Shows clock topology and which clocks are constrained
report_cdc              # Reports all clock domain crossings and their status
```

### I/O Timing Constraints

**Setup and hold requirements for source-synchronous interfaces:**

```tcl
# Input delay: data is launched by the same board-level clock as the FPGA capture
# max: worst-case data arrives this late after the clock edge
# min: best-case data arrives this early after the clock edge
set_input_delay -clock clk_sys -max 2.500 [get_ports DATA_IN[*]]
set_input_delay -clock clk_sys -min 0.800 [get_ports DATA_IN[*]]

# For DDR inputs (data valid on both clock edges):
set_input_delay -clock clk_sys -max  1.200  -rise          [get_ports DDR_DATA[*]]
set_input_delay -clock clk_sys -max  1.200  -fall          [get_ports DDR_DATA[*]]
set_input_delay -clock clk_sys -min  0.300  -rise          [get_ports DDR_DATA[*]]
set_input_delay -clock clk_sys -min  0.300  -fall          [get_ports DDR_DATA[*]]

# Output delay:
set_output_delay -clock clk_sys -max 1.500 [get_ports DATA_OUT[*]]
set_output_delay -clock clk_sys -min -0.500 [get_ports DATA_OUT[*]]
# Negative min output delay = hold requirement on the receiving device is negative
# (data can change before the clock edge at the receiver)
```

**Without I/O constraints:** Vivado cannot check PCB-level timing. Ports are `UNCONSTRAINED` in `report_timing_summary` — the design may work at room temperature on your specific board but fail across production units, temperature extremes, or after PCB respins.

### False Path and Multicycle Constraints

```tcl
# False path: CDC crossings with synchronizers
set_false_path -from [get_clocks clk_a] -to [get_clocks clk_b]

# False path: static control signals never change during operation
set_false_path -from [get_cells config_reg*]

# False path: asynchronous reset assertion timing is not critical
# (reset de-assertion MUST be synchronous — only asserting is false path)
set_false_path -to [get_pins {*/PRE */CLR}]

# Multicycle path: registered path that intentionally takes 2 cycles
set_multicycle_path -setup 2 -from [get_cells stage1*] -to [get_cells stage2*]
set_multicycle_path -hold  1 -from [get_cells stage1*] -to [get_cells stage2*]
# Hold must always be (setup_cycles - 1) to compensate for the relaxed setup check
```

**Warning on `set_false_path` misuse:** This constraint silences timing analysis entirely on the specified path. If applied to a path that is actually timing-critical (e.g., a CDC path without a proper synchronizer), Vivado will not warn about metastability. The design may work in simulation and fail unpredictably in hardware. Apply only after verifying the path is either irrelevant to function or properly handled.

### Physical Constraints — I/O Standards and Pin Assignment

```tcl
# Assign a signal to a specific physical pin:
set_property PACKAGE_PIN T10 [get_ports CLK_IN]

# Set I/O standard for a port:
set_property IOSTANDARD LVCMOS33 [get_ports CLK_IN]

# Drive strength and slew rate (output ports only):
set_property DRIVE     8    [get_ports DATA_OUT[*]]
set_property SLEW      SLOW [get_ports DATA_OUT[*]]

# Pull-up / pull-down resistors:
set_property PULLUP    true [get_ports SDA]
set_property PULLDOWN  true [get_ports nCS]

# Input hysteresis (Schmitt trigger — for noisy inputs):
set_property HYSTERESIS SCHMITT_TRIGGER [get_ports SENSOR_IN]
```

**VCCO matching requirement:** All pins in the same I/O bank must use the same VCCO voltage. Assigning LVCMOS33 (requires 3.3V VCCO) and LVCMOS18 (requires 1.8V VCCO) to ports in the same bank is a DRC error (`BIVC-1`) and will damage the device if the constraint is bypassed.

### Pblock Constraints

```tcl
# Create and populate a placement block:
create_pblock pb_fft
add_cells_to_pblock [get_pblocks pb_fft] [get_cells u_fft_inst]

# Size the Pblock — include all resource types the module uses:
resize_pblock [get_pblocks pb_fft] -add {SLICE_X0Y0:SLICE_X15Y49}
resize_pblock [get_pblocks pb_fft] -add {DSP48_X0Y0:DSP48_X0Y9}
resize_pblock [get_pblocks pb_fft] -add {RAMB36_X0Y0:RAMB36_X0Y4}

# Contain routing within the Pblock boundary:
set_property CONTAIN_ROUTING true [get_pblocks pb_fft]

# For Partial Reconfiguration — snap to clock region boundaries:
set_property SNAPPING_MODE ON [get_pblocks pb_fft]
```

Source material: [Vivado.Synthesis_and_Primitives.md](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs/blob/81b91d30532b7e93897256bc28fa3ecd8e535ea5/EDA/Vivado.Synthesis_and_Primitives.md) · [Architecture.md](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs/blob/81b91d30532b7e93897256bc28fa3ecd8e535ea5/Devices/FPGA.AMD.Spartan7.XC7S50/Architecture.md). Extracted from historical notes; numerical claims, device applicability and tool-version behavior require verification against the relevant manuals and pinned sources.
