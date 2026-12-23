# chipGauge: Measuring PPA <span class="beta-badge">BETA</span>

## Overview

chipGauge runs only on Linux (x86-64).

`make #(pdk)` in an RVX platform creates the directory 'imp_#(pdk)_#(date)'. All steps of chipGauge run in this directory.

- `nangate45` can be used as #(pdk) as it is.
- To use another open library, add its description to 'imp_class/#(pdk)' and its technology cells to 'hwlib_pdk/#(pdk)' in the chipGauge repository.

## Preparing the Platform

```text
cd #(platform directory)
make syn
make nangate45
cd imp_nangate45_#(date)
```

> 'sim_rtl' of the platform is not needed: the testbench is generated in the imp directory.

## Installing the Process Library

```text
make install_pdk
```

- Downloads the process library of the imp directory (e.g., `nangate45`) from [OpenROAD-flow-scripts](https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts) into the 'pdk' directory of chipGauge.
- Run it once for each library. A library that is already installed is shared by all platforms.

## Synthesis

```text
make copy_rtl
make syn_gate
```

- `make copy_rtl` copies the RTL used by the platform to 'imp_result/syn/rtl', generates the clock constraints (SDC) from the platform, and generates the testbench in 'imp_result/sim'.
- `make syn_gate` synthesizes the copied RTL, then analyzes the timing. Results (netlist, area, timing) are saved in 'imp_result/syn'.
    - If no copy exists, `make syn_gate` runs `make copy_rtl` first.
    - Later changes to the RTL are not applied until `make copy_rtl` is run again.
- `make timing` analyzes the timing again, and `make report` prints the area report.

## Measuring Power

A JSON file describes which application to measure and how. The imp directory may have several of them (e.g., one per application or period).

```text
make power_config JSON=boot.json
make power JSON=boot.json
```

| Command | Description |
|---|---|
| `make power_config` | Opens a window to write or change the JSON file (default: 'power_config.json'). 'make install_gui' of RVX is required. The file can also be written by hand. |
| `make power` | Gate-level simulation and power analysis. Results are saved in 'power_result/#(JSON file name)'. |
| `make analyze_power` | Power analysis only, with the recorded switching activity |
| `make clean_power` | Removes the result of the JSON file |
| `make all` | `clean_power`, `syn_gate` and `power` in order |

- `JSON` may be omitted from `power`, `analyze_power`, `clean_power` and `all` if the imp directory has only one JSON file.
- The switching activity is recorded with Xcelium, so `make power` requires Xcelium.
- `make gui` provides buttons for all of these commands.

### JSON Items

| Item | Default | Description |
|---|---|---|
| `app` | (required) | Application to measure |
| `flatten` | `false` | Synthesizes without the hierarchy. Closer to a real chip, but only `top` can be measured separately. |
| `period_percent` | 100 | Clock period for synthesis, in % of the real one. Below 100 leaves margin for the wires. The timing is still checked at the real period. |
| `build_mode` | `release` | `release` or `debug` |
| `start` | `app_start` | `app_start`, `time_0` (including the reset), or a signal that becomes 1 |
| `start_delay_ns` | 0 | Time to skip after the start |
| `end` | `app_end` | `app_end`, or a signal that becomes 1 |
| `duration_ns` | `null` | Maximum time to record (`null`: no limit) |
| `top` | `""` | RTL module to measure (e.g., `RVC_ORCA_PLUS`); all its instances are reported. Empty: the whole netlist |
| `depth` | 1 | Levels of the hierarchy to report: 0 (total only), 1, 2, ... or `"all"` |
| `min_percent` | 0 | Modules below this percentage of the total are hidden. |
| `sta_command` | `[]` | Commands of the analysis tool run before the analysis (e.g., `["set_load 0.05 [all_outputs]"]`) |

- Changing an item from `app` to `duration_ns` requires a new simulation (`make power`). `make analyze_power` stops if one of them was changed.
- Changing `flatten` or `period_percent` requires `make syn_gate JSON=#(JSON file)` again. `make power` stops if the netlist does not match the JSON file.

### Results

| 'power_result/#(JSON file name)/' | Contents |
|---|---|
| 'saif/' | Recorded switching activity ('activity.saif') and the simulation log |
| 'report/' | 'power.rpt', 'activity.rpt', and the log and script of the analysis tool |
| 'config.json' | The JSON file that was used |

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
- There is no layout: wire loads, the clock tree and reset buffers are not included.
- The timing is a setup check with ideal clocks, less an uncertainty of 3% of the period. Resets and the paths from and to the ports are not checked.
- Memories (e.g., caches) are kept as macros with no area, power or delay, so the results cover the logic only. 'memory.rpt' lists them.
- Cells are simulated without combinational delay, so glitch power is not included.
- The corner is the one defined for each library (typical where available).
