# 7-series configuration and debug

Bitstream, configuration frames, packet interface, readback and configuration/debug primitives. Device-dependent values in the original XC7S50 material are not universal. Check UG470 and the device database.

## Bitstream & Configuration Layer

### Configuration Memory Architecture

The XC7S50 is an **SRAM-based FPGA**. Its configuration is volatile — it is lost on power-down. The configuration defines:
- The truth tables of all LUT6 BELs (64 bits each)
- The routing PIP states (each PIP is 1 SRAM bit)
- The initialization values of all flip-flops and BRAMs
- The control registers of all hard IP blocks (MMCM multiply ratios, IOB standards, etc.)

**Configuration memory organization:**

The configuration memory is organized as a **frame-based array**:
- The fundamental unit of configuration is a **Configuration Frame**.
- Each frame is **101 32-bit words** = 3,232 bits wide.
- Frames are addressed by a **Frame Address Register (FAR)** with the following fields:

```
FAR[31:0]:
  Bits [31:23] = Reserved (0)
  Bits [22:20] = Block Type (0=CLB/IOB, 1=BRAM content, 2=BRAM config)
  Bits [19]    = Top/Bottom half (0=top, 1=bottom)
  Bits [18:15] = Row address
  Bits [14:7]  = Column address (major address)
  Bits [6:0]   = Frame offset (minor address, within the column)
```

**Column types and frame counts:**

Each tile column has a fixed number of configuration frames (minor addresses):

| Column Type | Frames per Column |
|---|---|
| CLB (SliceL/SliceM) | 36 |
| BRAM (config) | 28 |
| BRAM (data/init) | 128 |
| DSP | 28 |
| IOB | 42 |
| Clock (CMT) | 30 |
| INT | Part of adjacent functional tile |

**Total frame count for XC7S50:** Approximately 3,655 frames (varies by column composition). Each frame = 3,232 bits. Total configuration bits ≈ 11.8 Mb.

### Configuration Packets — The Bitstream Format

A Xilinx bitstream is not raw frame data. It is a **sequence of configuration packets** preceded by sync and header words. The packet protocol:

**Bitstream structure:**

```
1. Dummy word:          0xFFFFFFFF (×8, for bus width detection)
2. Sync word:           0xAA995566 (marks start of valid packet stream)
3. Bus width detect:    0x000000BB, 0x11220044 sequence
4. Packet sequence:     Series of Type 1 and Type 2 packets
5. Desync word:         0x0000000D (RCRC command, then DESYNC)
```

**Type 1 packet format:**

```
Bits [31:29] = 001 (Header type = 1)
Bits [28:27] = Opcode (00=NOP, 01=Read, 10=Write, 11=Reserved)
Bits [26:13] = Register address (which configuration register to access)
Bits [12:11] = Reserved
Bits [10:0]  = Word count (number of 32-bit words following this header)
```

**Type 2 packet format:**

```
Bits [31:29] = 010 (Header type = 2)
Bits [28:27] = Opcode
Bits [26:0]  = Word count (larger word count for bulk frame writes)
```

Type 2 packets always follow a Type 1 packet to the same register and extend the word count beyond what a Type 1 can specify (Type 1 max = 2047 words; Type 2 max = 2^27 words).

**Key configuration registers (selected):**

| Register | Address | Function |
|---|---|---|
| CRC | 0x00 | Cyclic Redundancy Check |
| FAR | 0x01 | Frame Address Register |
| FDRI | 0x02 | Frame Data Register Input (write frames) |
| FDRO | 0x03 | Frame Data Register Output (readback) |
| CMD | 0x04 | Command register (WCFG, RCFG, GCAPTURE, etc.) |
| CTRL0 | 0x05 | Control register (encryption enable, readback security) |
| MASK | 0x06 | Mask for CTRL0 writes |
| STAT | 0x07 | Status register (EOS, CRC error, DCI match, etc.) |
| IDCODE | 0x0C | Device IDCODE (must match target device) |

**IDCODE for XC7S50:** `0x362D093` (verify against UG470 Table 5-5 for speed grade variant).

### CRC Checking

Every bitstream write sequence includes CRC validation. The CRC polynomial used is **CRC-32 (IEEE 802.3)**:

```
G(x) = x^32 + x^26 + x^23 + x^22 + x^16 + x^12 + x^11 + x^10 + x^8 + x^7 + x^5 + x^4 + x^2 + x + 1
```

The CRC is computed over all packet data written since the last CRC reset. At the end of a frame write sequence, a `WCFG` followed by a `CRC` register write causes the FPGA to verify the computed CRC against the expected value embedded in the bitstream. A mismatch sets the `CRC_ERROR` bit in the STAT register and aborts configuration.

**Implication for bitstream patching:** Any modification to a bitstream (e.g., changing a LUT truth table for reverse engineering or weight injection) requires recalculating and rewriting the CRC fields throughout the bitstream. Tools like `xc3sprog` and the `prjxray` utilities handle this automatically. Manual patching without CRC recalculation will result in a configuration failure.

### Readback and Scrubbing

**Readback** allows the current configuration state to be read back through the JTAG interface or ICAP:

1. Issue `GCAPTURE` command: Latches the current state of all flip-flops and LUT RAM into the configuration memory shadow registers.
2. Set FAR to starting frame address.
3. Issue `RCFG` command.
4. Read FDRO register: Returns frame data word by word.

**Configuration scrubbing** is used in radiation-hardened designs (aerospace, high-altitude) to detect and correct **SEUs (Single Event Upsets)** — bit flips in configuration SRAM caused by cosmic ray particles.

Scrubbing procedure:
1. Periodically read back the configuration frames.
2. Compare against a known-good golden bitstream stored in external flash.
3. If a mismatch is detected (SEU), rewrite the corrupted frame.

This can be done externally (via JTAG, by a processor) or internally (via ICAP) for autonomous self-repair.

### Bitstream Security

The XC7S50 supports bitstream encryption and authentication:

**Encryption:** AES-256-CBC
- The bitstream is encrypted using a 256-bit key stored in the device's battery-backed BBRAM or eFUSE (one-time programmable) array.
- The FPGA's configuration engine decrypts the bitstream on-the-fly during loading.
- **BBRAM key:** Volatile. Lost on power-down or battery removal. Can be re-programmed.
- **eFUSE key:** Non-volatile, permanent. One-time write. Cannot be changed or erased.

**Authentication:** HMAC-SHA-256
- An HMAC is computed over the bitstream data using a secret key.
- Prevents bitstream tampering even by parties who cannot decrypt the content.

**Readback protection:**
- Setting `CTRL0[6:5]` (Security bits) in the bitstream disables readback via JTAG.
- Level 1: Disables configuration readback.
- Level 2: Disables all JTAG access (including boundary scan). **This is permanent if set via eFUSE.**

**Implication for reverse engineering:** An encrypted XC7S50 bitstream is not directly analyzable without the AES key. However, side-channel attacks (power analysis, EM analysis during decryption) have been demonstrated against 7-series devices in academic literature. Unencrypted bitstreams are fully analyzable using Project X-Ray's frame-to-tile mapping database.

### ICAP — Internal Configuration Access Port

The ICAP primitive exposes the full configuration packet interface to the internal logic fabric:

```verilog
ICAPE2 #(
  .DEVICE_ID(32'h362D093),  // XC7S50 IDCODE
  .ICAP_WIDTH("X32"),        // 32-bit interface
  .SIM_CFG_FILE_NAME("NONE")
) icap_inst (
  .CLK(clk),
  .CE(ce_n),      // Active low chip enable
  .CSIB(csib),    // Active low chip select
  .RDWRB(rdwrb),  // 1=Read, 0=Write
  .I(din[31:0]),  // Data input (write)
  .O(dout[31:0])  // Data output (read/status)
);
```

**Critical implementation note — byte swapping:**

The ICAP interface has a **byte-swap quirk** relative to the SelectMAP configuration interface. Each 32-bit word written to ICAP must have its bytes swapped relative to the bitstream byte order:

```
Bitstream word (big-endian): [B3][B2][B1][B0]
ICAP word (little-endian):   [B0][B1][B2][B3]
```

Failure to byte-swap is the single most common ICAP implementation error. The configuration engine will silently misinterpret commands, causing corrupt configuration or a CRC error.

**Partial Reconfiguration via ICAP:**

1. Vivado generates a **partial bitstream** (`.bit` file) covering only the Reconfigurable Partition.
2. The partial bitstream is stored in an accessible memory (BRAM, external flash via SPI/AXI).
3. The static logic (always-on) streams the partial bitstream word-by-word into ICAP.
4. The FPGA's configuration engine writes only the frames corresponding to the reconfigurable region, leaving all other frames untouched.
5. The reconfigurable partition's logic is atomically replaced. The static logic continues running throughout.

**Partial bitstream generation in Vivado:**
- Requires defining `RECONFIGURABLE_MODULE` properties in the XDC.
- The `PR_VERIFY` tool checks that the partial bitstream is compatible with the static design's partition pins.
- Partition pins must be registered (FF-based) — combinational logic crossing a PR boundary is illegal.

## Configuration and Debug Primitives

### ICAPE2 — Internal Configuration Access Port

**Architecture:**

ICAPE2 exposes the full configuration packet interface (described in UG470) to the internal logic fabric. Any operation that can be performed from JTAG or the SelectMAP external configuration interface can also be performed from user logic via ICAPE2: reading device status, loading partial bitstreams, triggering warm boot/multiboot, reading the device DNA, and scrubbing configuration frames.

**The byte-swap requirement:**

ICAPE2 has a byte-ordering quirk relative to the bitstream format. Each 32-bit word written to ICAPE2 must have its bytes swapped compared to the bitstream byte order:

```
Bitstream word (big-endian):  [Byte3][Byte2][Byte1][Byte0]
ICAPE2 word (must provide):   [Byte0][Byte1][Byte2][Byte3]

// Byte-swap function:
function automatic [31:0] bswap32(input [31:0] x);
    return {x[7:0], x[15:8], x[23:16], x[31:24]};
endfunction
```

Failing to byte-swap is the single most common ICAPE2 implementation error. The configuration engine silently misinterprets the command, resulting in CRC errors, failed reconfiguration, or corrupted state without a clear error message.

**IPROG / multiboot sequence:**

To trigger a warm reboot to a different bitstream stored at a different SPI flash offset:

```systemverilog
// Sequence: write WBSTAR (warm boot start address), then write IPROG command
// All words must be byte-swapped relative to UG470 listing

localparam [31:0] SYNC_WORD    = bswap32(32'hAA995566);
localparam [31:0] NOP          = bswap32(32'h20000000);
localparam [31:0] WBSTAR_WRITE = bswap32(32'h30020001); // Type 1 write to WBSTAR reg
localparam [31:0] WBSTAR_ADDR  = bswap32(32'h00400000); // Target bitstream address in flash
localparam [31:0] CMD_WRITE    = bswap32(32'h30008001); // Type 1 write to CMD reg
localparam [31:0] IPROG        = bswap32(32'h0000000F); // IPROG command value
localparam [31:0] DESYNC       = bswap32(32'h0000000D);
```

**Device DNA readback:**

```systemverilog
// The device DNA is a unique 57-bit identifier burned into each device at manufacture
// Read via the DNA_PORT primitive (simpler than ICAPE2 for this specific use):
DNA_PORT #(.SIM_DNA_VALUE(57'h0)) dna_inst (
    .CLK   (clk),
    .DIN   (1'b0),
    .READ  (dna_read),   // pulse high to load
    .SHIFT (dna_shift),  // shift out bits
    .DOUT  (dna_bit)     // serial output
);
```

### BSCANE2 — Boundary Scan / JTAG Access

`BSCANE2` allows user logic to tap into the JTAG TAP (Test Access Port) controller. It exposes a user-defined JTAG instruction register that can be accessed from external JTAG equipment.

**Use cases:**
- Custom debug infrastructure — your own logic analyzer accessible over JTAG without consuming ILA resources.
- Manufacturing test — inject test vectors through JTAG into fabric logic.
- Secure communication channel — communicate between an external controller and FPGA logic without using user I/O pins.

**Available user JTAG registers:**

Xilinx reserves USER1 through USER4 JTAG instructions on 7-Series. `BSCANE2` with `JTAG_CHAIN = 1, 2, 3, or 4` maps to USER1–USER4.

```systemverilog
BSCANE2 #(.JTAG_CHAIN(1)) jtag_tap (
    .TCK    (jtag_tck),     // JTAG test clock
    .TDI    (jtag_tdi),     // Data shifting in from JTAG TDI
    .TDO    (jtag_tdo),     // Data shifting out to JTAG TDO
    .TMS    (),
    .SEL    (user1_sel),    // High when USER1 instruction is active
    .DRCK   (user_tck),     // Gated TCK — only toggles during shift
    .SHIFT  (shift_en),     // High during Shift-DR state
    .UPDATE (update_en),    // High during Update-DR state
    .CAPTURE(capture_en),   // High during Capture-DR state
    .RESET  (reset)
);
```

### STARTUPE2 — Startup Sequence Control

`STARTUPE2` provides fabric access to the FPGA startup sequencer and several special-purpose pins:

| Port | Description |
|---|---|
| `CFGCLK` | Configuration clock output (frequency = bitstream load clock) |
| `CFGMCLK` | Internal oscillator (~65 MHz, available before user clock) |
| `DONE` | The DONE pin state — asserted after configuration completes |
| `EOS` | End of Startup — asserted when all startup sequence stages complete |
| `PREQ` | Program request from external |
| `USRCCLKO` | Drive the CCLK pin as a user output clock (for SPI flash communication) |

The most important use of `STARTUPE2` on Spartan-7 is driving `USRCCLKO`. The SPI flash clock pin (CCLK) is not accessible as a standard IOB after configuration. To clock an SPI flash at runtime (e.g., for XIP — execute-in-place), `STARTUPE2` must be used to drive CCLK from fabric logic.

```systemverilog
STARTUPE2 #(
    .PROG_USR    ("FALSE"),
    .SIM_CCLK_FREQ(0.0)
) startup_inst (
    .CFGCLK    (),
    .CFGMCLK   (cfgmclk_out),   // ~65 MHz free-running clock
    .EOS       (end_of_startup),
    .PREQ      (),
    .CLK       (1'b0),
    .GSR       (1'b0),
    .GTS       (1'b0),
    .KEYCLEARB (1'b1),
    .PACK      (1'b0),
    .USRCCLKO  (spi_clk),        // drives CCLK pin for SPI flash access
    .USRCCLKTS (1'b0),           // enable USRCCLKO
    .USRDONEO  (1'b1),
    .USRDONETS (1'b1)
);
```

### XADC — Dual 12-Bit ADC

The XC7S50 contains a hardened analog-to-digital converter: the XADC (Xilinx Analog-to-Digital Converter). It provides two simultaneous 12-bit, 1 MSPS ADC channels and can connect to up to 17 external analog input pins (on supported packages).

**Built-in measurements (no external pin required):**

| Channel | Measurement |
|---|---|
| Temperature | Die junction temperature (±4°C accuracy) |
| VCCINT | Core supply voltage |
| VCCAUX | Auxiliary supply voltage |
| VCCBRAM | BRAM supply voltage |
| VCCPINT/VCCPAUX | (not applicable to Spartan-7) |

**Use cases:**

- Thermal monitoring — trigger a shutdown or throttle the design clock if junction temperature exceeds a threshold.
- Power supply health monitoring — detect voltage droops during high-activity periods.
- Analog sensor acquisition — connect external sensors (temperature sensors, pressure transducers, current sense amplifiers) directly to FPGA analog pins.

```systemverilog
XADC #(
    .INIT_40(16'h9000),  // Channel sequencer: enable temperature + VCCINT
    .INIT_41(16'h2ef0),  // Enable averaging (256 samples)
    .INIT_42(16'h0400),  // ADCCLK divider: DCLK/4
    .INIT_48(16'h4701),  // Sequencer channel selection
    .INIT_49(16'h000f),  // Sequencer channel enables
    .SIM_DEVICE("7SERIES"),
    .SIM_MONITOR_FILE("design.txt")
) xadc_inst (
    .DI     (16'b0),
    .DO     (xadc_data),
    .DRDY   (xadc_drdy),
    .DCLK   (clk),
    .DADDR  (xadc_addr),
    .DEN    (xadc_den),
    .DWE    (1'b0),
    .RESET  (rst),
    .CONVST (1'b0),
    .CONVSTCLK(1'b0),
    .VP     (vp_pin),    // dedicated VP/VN analog input pair
    .VN     (vn_pin),
    .VAUXP  (vauxp),     // auxiliary analog input pairs
    .VAUXN  (vauxn),
    .ALM    (xadc_alarm),   // alarm outputs: [6]=OT, [5]=VCCAUX, etc.
    .OT     (over_temp),    // over-temperature alarm
    .EOC    (end_of_conv),
    .EOS    (end_of_seq),
    .BUSY   (xadc_busy),
    .CHANNEL(xadc_channel),
    .MUXADDR()
);
```

**Temperature conversion:**

```
Temperature (°C) = (ADC_CODE × 503.975 / 4096) - 273.15

Where ADC_CODE is the 12-bit value read from XADC status register 0x00.
```

## Debugging Primitives

### ILA — Integrated Logic Analyzer

The `ILA` (Integrated Logic Analyzer) is a Xilinx debug core that acts as an oscilloscope inside the FPGA fabric. It uses BRAM to capture a window of signal states triggered by a user-defined condition.

**Architecture:**

```
Probe signals (up to 1024 bits wide)
    │
    ▼
Comparator Logic (trigger condition evaluation)
    │
    ├─→ Trigger: starts capture
    │
    ▼
BRAM Capture Buffer (depth: 1K–131K samples, power of 2)
    │
    ▼
AXI-Lite Debug Hub (DBGMCU)
    │
    ▼
JTAG interface → Vivado Hardware Manager
```

**Resource consumption:**

For an ILA with 64 probe bits and 1024-sample depth:
- BRAM: `ceil(64/36) × ceil(1024/depth_per_bram)` ≈ 2 BRAM36 tiles
- LUT/FF: ~100–300 LUTs for trigger logic (depends on trigger complexity)

**Trigger conditions:**

Vivado Hardware Manager supports:
- Value comparison: `signal == 8'hAB`
- Range comparison: `signal > 8'h10 && signal < 8'h80`
- Edge detection: `signal'event` (rising/falling/any edge)
- Counter-based: trigger after N events
- Boolean combinations of the above

**Trigger position:** The capture buffer can be configured to capture N samples before the trigger event (pre-trigger) and M samples after. This allows observing the state of the system leading up to a failure condition.

**Advanced trigger:** For multi-stage triggers (e.g., "trigger state A, then state B, then capture"), ILA supports a **trigger state machine** with up to 16 states.

### VIO — Virtual I/O

The `VIO` core allows driving and probing internal fabric signals from Vivado Hardware Manager over JTAG, without needing physical I/O pins:

- **Output probes:** Drive internal signals (like a function generator). Can force a register to a specific value.
- **Input probes:** Read internal signal values. Updates at the JTAG scan rate (~1 kHz, not real-time).

**Resource consumption:** Minimal — a few LUTs and FFs. No BRAM required (VIO does not capture waveforms, only reads/writes current values).

**Typical use cases:**
- Drive a stimulus into a DSP to test computation results.
- Override a configuration register without recompiling.
- Toggle a reset signal interactively.
- Monitor counters, state machine state, error flags.

### JTAG TAP Controller

The **JTAG TAP (Test Access Port) Controller** is a standard IEEE 1149.1 state machine that governs all JTAG communication:

```
JTAG State Machine (abbreviated):
  Test-Logic-Reset
    └── Run-Test/Idle
          ├── Select-DR-Scan → Capture-DR → Shift-DR → Update-DR
          └── Select-IR-Scan → Capture-IR → Shift-IR → Update-IR
```

**JTAG interface pins:**
- `TCK` — Test Clock
- `TMS` — Test Mode Select (navigates state machine)
- `TDI` — Test Data In (serial input)
- `TDO` — Test Data Out (serial output)

**Xilinx-specific JTAG instructions:**

| Instruction | IR Value | Function |
|---|---|---|
| BYPASS | 0xFF | Connects TDI→TDO through a 1-bit shift register |
| IDCODE | 0x09 | Reads the 32-bit device IDCODE |
| CFG_IN | 0x05 | Writes configuration data (bitstream loading) |
| CFG_OUT | 0x04 | Reads configuration data (readback) |
| USER1–USER4 | 0x02–0x23 | User-defined JTAG access (for ILA/VIO debug hub) |

**Debug hub communication:**

The ILA and VIO cores communicate with Vivado Hardware Manager through the `JTAG_AXI` or `debug_hub` infrastructure:
1. Vivado Hardware Manager connects to the FPGA via JTAG (using a JTAG cable like the Digilent HS2 or embedded in the Xilinx Platform Cable).
2. It issues a USER1 or USER2 JTAG instruction to access the debug hub's custom DR (data register).
3. The debug hub is an AXI-Lite master that communicates with ILA and VIO cores over an internal AXI fabric.
4. Vivado Hardware Manager reads/writes ILA control registers (trigger configuration, capture depth, arm state) and VIO probe values over this path.

Source material: [Architecture.md](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs/blob/81b91d30532b7e93897256bc28fa3ecd8e535ea5/Devices/FPGA.AMD.Spartan7.XC7S50/Architecture.md) · [Vivado.Synthesis_and_Primitives.md](https://github.com/JadanPoll/Frontier.FPGAS_and_ASICs/blob/81b91d30532b7e93897256bc28fa3ecd8e535ea5/EDA/Vivado.Synthesis_and_Primitives.md). Extracted from historical notes; numerical claims, device applicability and tool-version behavior require verification against the relevant manuals and pinned sources.
