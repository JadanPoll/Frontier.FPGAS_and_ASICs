# SERV — from RTL to software to physical realization

- [Architecture and Zephyr](Architecture_and_Zephyr.md): historical simulation stack, memory, bus, interrupt and RTOS integration.
- [Hardware quirks](Hardware_Quirks.md): observed behavior and cycle budgets for the tested SERV/CXXRTL configuration. Do not generalize these to every SERV revision or physical memory system.
- [Zephyr studio](Standalone_SERV_ZEPHYR.html) · [test suite](Standalone_SERV_TESTSUITE1.html) · [full test harness](Standalone_SERV_FULL_TESTS%2890%25%20verified%29.html). Firmware binaries and historical build guides are retained here.
- [FPGA design](../../PRODUCTION_GRADE/DEFAULTS/serv_blinky/) · [RTL testbench](../../tests/serv_soc_tb.sv) · [primitive coverage](../../PRODUCTION_GRADE/DEFAULTS/SERV_PRIMITIVES.md).
- [CXXRTL tools](../../Tools/Yosys.CXXRTL/) and [Makerchip visualization](../../Tools/Makerchip.VizInteract/).

The simulation examples retain their original dependencies, including unpinned upstream SERV RTL and the historical CXXRTL CDN path. Imported files are a byte-preserved snapshot, not a newly validated runtime. New work should pin inputs and link simulation observations to the FPGA and eventual ASIC realization.

Source snapshot: [Makerchip repository at ffade48](https://github.com/JadanPoll/Research.makerchip_vizinteract/tree/ffade4814becc04764efb544b86c76f01e844c76).
