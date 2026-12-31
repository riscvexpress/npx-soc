# chipGauge: Measuring PPA <span class="beta-badge">BETA</span>

## Preparing the Platform

```text
cd #(platform directory)
make syn
make nangate45
cd imp_nangate45_#(date)
```

- `make #(pdk)` creates the directory 'imp_#(pdk)_#(date)'. All the following steps run in this directory.
- `nangate45` can be used as #(pdk) as it is. To use another open library, add its description to 'imp_class/#(pdk)' and its technology cells to 'hwlib_pdk/#(pdk)' in the chipGauge repository.

## Installing the Process Library

```text
make install_pdk
```

- Downloads the process library of the imp directory (e.g., `nangate45`) from [OpenROAD-flow-scripts](https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts) into the 'pdk' directory of chipGauge.
- Run it once for each library. A library that is already installed is shared by all platforms.

## PPA Settings

A JSON file describes how to synthesize the platform, which application to measure, and how to report the result. The same file is used for the synthesis and the power measurement. The imp directory may have several of them (e.g., one per application or period).

```text
make ppa_config JSON=boot.json
```

- Opens a window to write or change the JSON file (default: 'ppa_config.json'). `make install_gui` of RVX is required.
- The file can also be written by hand. Items that are omitted have their default values.

| Item | Default | Description |
|---|---|---|
| `app` | (required) | Application to measure |
| `flatten` | `false` | Synthesizes without the hierarchy. Closer to a real chip, but only `top` can be measured separately. |
| `period_percent` | 100 | Clock period for synthesis, in % of the real one. Below 100 leaves margin for the wires. The timing is still checked at the real period. |
| `max_fanout` | 16 | A net with more inputs than this is driven through a balanced tree of buffers. 0: no buffers |
| `buffer_cell` | `""` | Buffer cell of the trees. Empty: the smallest buffer of the library that can drive `max_fanout` inputs |
| `build_mode` | `release` | `release` or `debug` |
| `start` | `app_start` | `app_start`, `time_0` (including the reset), or a signal that becomes 1 |
| `start_delay_ns` | 0 | Time to skip after the start |
| `end` | `app_end` | `app_end`, or a signal that becomes 1 |
| `duration_ns` | `null` | Maximum time to record (`null`: no limit) |
| `top` | `""` | RTL module to measure (e.g., `RVC_ORCA_PLUS`); all its instances are reported. Empty: the whole netlist |
| `depth` | 1 | Levels of the hierarchy to report: 0 (total only), 1, 2, ... or `"all"` |
| `min_percent` | 0 | Modules below this percentage of the total are hidden. |
| `sta_command` | `[]` | Commands of the analysis tool run before the analysis (e.g., `["set_load 0.05 [all_outputs]"]`) |

After a change of the settings, the following steps are required again.

| Changed item | Required step |
|---|---|
| `flatten`, `period_percent`, `max_fanout`, `buffer_cell`, or `top` if `flatten` is `true` | `make syn_gate`, then `make power` |
| `app`, `build_mode`, `start`, `start_delay_ns`, `end`, `duration_ns` | `make power` |
| Others | `make analyze_power` |

## Gate-Level Synthesis

```text
make copy_rtl
make syn_gate JSON=boot.json
```

- `make copy_rtl` copies the RTL used by the platform to 'imp_result/syn/rtl', generates the clock constraints (SDC) from the platform, and generates the testbench in 'imp_result/sim'.
- `make syn_gate` synthesizes the copied RTL, then analyzes the timing. Results (netlist, area, timing) are saved in 'imp_result/syn'.
    - Without `JSON`, the default values of the settings are used.
    - If no copy exists, `make syn_gate` runs `make copy_rtl` first.
    - Later changes to the RTL are not applied until `make copy_rtl` is run again.
    - 'area.rpt' has the area of the logic. 'memory.rpt' has the area of each memory estimated by CACTI, and the sum of the logic and the memories.
    - 'fanout.rpt' lists the nets that are driven through buffers because of `max_fanout`.
- `make timing` analyzes the timing again, and `make report` prints the area report, including the memories.

## Measuring Power

```text
make power JSON=boot.json
```

| Command | Description |
|---|---|
| `make power` | Gate-level simulation and power analysis. Results are saved in 'power_result/#(JSON file name)'. |
| `make analyze_power` | Power analysis only, with the recorded switching activity |
| `make clean_power` | Removes the result of the JSON file |
| `make all` | `clean_power`, `syn_gate` and `power` in order |

- `make power` stops if the netlist does not match the JSON file.
- `JSON` may be omitted from `power`, `analyze_power`, `clean_power` and `all` if the imp directory has only one JSON file.
- The gate-level simulation uses the RTL simulator set in RVX ([FAQ](../faq.md#the-rtl-simulator-is-not-detected-or-i-want-to-use-a-different-one)).
- `make gui` provides buttons for all of these commands.

### Results

| 'power_result/#(JSON file name)/' | Contents |
|---|---|
| 'saif/' | Recorded switching activity ('activity.saif') and the simulation log |
| 'report/' | 'power.rpt', 'activity.rpt', and the log and script of the analysis tool |
| 'config.json' | The JSON file that was used |

'power.rpt' reports the power in up to three parts:

| Part | Description |
|---|---|
| Logic | Power of each module, by the analysis tool |
| Memories | Reads, writes and power of each memory, by CACTI, and the sum of the logic and the memories |
| SDRAM | Power of the SDRAM chips on the board. Reported only if the platform simulates the SDRAM behavior and `top` is empty. |

`make clean` keeps the JSON files and the results.

### Measuring Without a JSON File

The commands with an application name do not read a JSON file.

| Command | Description |
|---|---|
| `make #(app) BUILD_MODE=release` | Gate-level simulation |
| `make #(app).power BUILD_MODE=release` | Gate-level simulation and power analysis, after the application is loaded. Results are saved in 'power_result/app.#(app)'. |
| `make #(app).power_init BUILD_MODE=release` | The same, from time 0, including the reset and the application load. Results are saved in 'power_result/app.#(app).init'. |
| `make #(app).analyze_power` | Power analysis only, with the recorded switching activity |

The settings are given as variables instead: `POWER_START_SIGNAL` (empty: from time 0), `POWER_START_DELAY`, `POWER_END_SIGNAL`, `POWER_DURATION`, `POWER_TOP`, `POWER_DEPTH`, `POWER_MIN_PERCENT` and `POWER_STA_TCL` (a Tcl file). For example:

```text
make #(app).analyze_power POWER_DEPTH=3
```

## Commercial Tools

Synopsys Design Compiler can be used for synthesis instead of Yosys, and PrimeTime/PrimePower for timing and power analysis instead of OpenSTA. They are installed separately, with their licenses.

The tools are selected in '.chip_gauge_tool_config' of the chipGauge directory. It is created with the default values when missing.

```text
<chip_gauge_tool_config>
  <syn_tool>yosys</syn_tool>      <!-- or dc -->
  <sta_tool>opensta</sta_tool>    <!-- or pt -->
  <dc_path></dc_path>             <!-- path to dc_shell, for dc -->
  <pt_path></pt_path>             <!-- path to pt_shell, for pt -->
</chip_gauge_tool_config>
```

- `dc_path` and `pt_path` are filled in automatically when `dc_shell` and `pt_shell` are found in `PATH`.
- Run `make tool_config` in the chipGauge directory to print the current settings.
- The reports are written in the same files with either tool. Results of different tools should not be mixed in one comparison.

## Interpreting the Results

- Only `#(PLATFORM)_RTL` is measured. System RAMs, PLLs and pads are not included in the area or the power.
- There is no layout: wire loads, the clock tree and the sizing of the drivers are not included.
- Nets with a large fanout (e.g., resets and enables) are driven through buffers according to `max_fanout`, and the buffers are included in the area and the power. Clocks are not buffered.
- The timing is a setup check with ideal clocks, less an uncertainty of 3% of the period. Resets and the paths from and to the ports are not checked.
- Memories (e.g., caches) are macros with no area, power or delay in the synthesis and the analysis. Their area and power are estimated separately by CACTI and added in 'memory.rpt' and 'power.rpt'.
    - The power is calculated from the number of reads and writes in the simulation, the energy of each access, and the leakage.
    - These are estimates of CACTI, not the values of a memory compiler.
    - Memories below 64 bytes are synthesized into flip-flops, and included in the logic.
- The SDRAM is off-chip, so its power is reported separately from that of the chip. It is calculated from the commands in the simulation and the maximum currents in the datasheet of the SDRAM (ISSI IS42VM16160K-6), without the I/O power on the board.
- The power is the average over the recorded period.
- Cells are simulated without combinational delay, so glitch power is not included.
- The corner is the one defined for each library (typical where available).
