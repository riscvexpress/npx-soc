# FAQ

## Installation

### `make install` fails with `No rule to make target 'install'`.

The submodules are missing. Run the following in the cloned directory and try again.

```text
git submodule update --init
make install
```

### PyTorch installation fails on Windows.

PyTorch installs files with long paths, and the installation fails if the full path exceeds 260 characters.  
Clone the repository into a short path (e.g., `D:\work`) and install it again.

### The RTL simulator is not detected, or I want to use a different one.

The RTL simulator is selected automatically from the executables found in the `PATH` environment variable.

- If it is not detected, add the simulator's installation path to `PATH`
  ([Linux](conventions.md#adding-a-directory-to-the-path-variable) / [Windows](conventions.md#setting-environment-variables)).
- If multiple simulators are installed, set `rtl_simulator` in `${RVX_RELEASE_HOME}/.rvx_tool_config` to one of `xcelium`, `ncsim`, `questasim`, `modelsim`, `xsim`, or `verilator`.
- If no simulator is detected, `xsim` is used.

### NPX stopped working after I moved the repository.

The absolute paths of the NPX modules are stored in `rvx_config_path.mh`. Regenerate it.

```text
cd ${RVX_RELEASE_HOME}
make path
```

> The path of each module is printed in the form of 'RVX_XXX_HOME = #(absolute path) (#(source))'.  
> If a module is NOT found, a message is printed and its path is left empty in the file.

### What are the restrictions on CentOS 7.9?

CentOS 7.9 must be up to date, with the latest updates installed.  
CentOS 7.0 to 7.8 are not supported.

The following restrictions apply.

- Only the ORCA cores (`rvc_orca`, `rvc_orca_plus`) and the Rocket cores (`rvc_rocket_big`, `rvc_rocket_opt`) can be used.
- snnForge can train on the CPU only.
- None of the GUI features can be used.
- `make snapshot` cannot be used.

## FPGA

### The FPGA board is not detected on Windows without Vivado.

If you use only Telnet on Windows without installing Vivado, install the FTDI VCP drivers from <https://ftdichip.com/drivers>.

### How do I connect to the serial terminal manually on Windows?

`make printf` opens the serial terminal automatically.  
If it does not work, you can connect to the FPGA board manually with Device Manager and PuTTY.

![](figures/printf-en.png)

*Device Manager and PuTTY.*

1. Power on the FPGA board, connect it to your computer, and program it (`make program`).

2. Open **Device Manager** and expand **Ports (COM & LPT)**.  
    Check the port number of the USB Serial Port.

    > In the figure above, the port number is COM8.

3. Open **PuTTY** and configure the settings as highlighted by the three red boxes in the figure above.

    - Connection type: **Serial**
    - Serial line: the port number from step 2 (e.g., `COM8`)
    - Speed: `115200`

    > If you save the session, you can reuse these settings later.

4. Click **Open**.

### Why can't I type in the serial terminal on Linux?

`make printf` uses Minicom on Linux.  
If keyboard input does not work, disable flow control in Minicom.

![](figures/minicom-setup.png)

*Minicom Setup.*

1. Run Minicom setup.

    ```text
    sudo minicom -s
    ```

2. Select **Serial port setup**.

3. Set both **Hardware Flow Control** and **Software Flow Control** to **No**, as shown in the figure above.
