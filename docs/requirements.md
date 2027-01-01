# Requirements

- License Tools

    - Mixed-language RTL Simulator

        - Modelsim/QuestaSim

        - Xcelium/NCSim/Incisive

        - XSim (included with AMD Vivado)

    - AMD Vivado FPGA Tool

        - Vivado 2023.2 or later is required. Depending on the FPGA chip used, a newer version may be required.

        - The required license may differ depending on the FPGA board used ([FPGA Manual](rvx-fpga-manual-en.md)).

- A High-Performance Computer

    - A capable machine is required to run license tools efficiently.

    - The actual performance needed depends on the specific license tools being used.

    - Note: the NPX engine itself does not require a high-performance machine.

- Recommended OS Version

    - Must be compatible with license tools, not just NPX.

    - NPX-compatible OS

        - RHEL 8 / 9 (or compatible, e.g., Rocky Linux)

        - CentOS 7.9\* (\*[What are the restrictions on CentOS 7.9?](faq.md#what-are-the-restrictions-on-centos-79))

        - Ubuntu 20 / 22 / 24

        - Windows 10 Home / Enterprise

        - Windows 11 Home

    - Virtualization environments are NOT recommended.

        - WSL and VirtualBox

        - USB-connected FPGA devices are not accessible.

- For Windows 11 systems, Smart App Control must be turned off.

    - RVX uses unsigned binaries, which Smart App Control blocks.

    - On some versions of Windows 11, once it is turned off, it cannot be turned back on without reinstalling Windows.

    - Open **Windows Security** → **App & browser control** → **Smart App Control settings**, and select **Off**.


- User Account

    - Linux: Requires `sudo` privileges

    - Windows: Requires administrator rights

- NPX Design Git Repository

    - Build your own design repository (See [Repository Setup Manual](rvx-repository-manual-en.md))

    - Or, use the repository provided by the instructor for the lecture
