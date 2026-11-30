# NPX CLI Manual for Linux/Windows: FPGA Prototyping

## Overview

- This manual is intended for validating applications on an FPGA platform.

- This process requires an FPGA board compatible with NPX ([Supported Boards](rvx-fpga-manual-en.md)).

- This process also requires a license for AMD Vivado, which must be obtained separately.

## Prototyping Functionality

### Creating a Prototyping Directory

- Prerequisite: `Synthesizing a Platform`

- Command:

    ```text
    cd #(platform dir)
    make #(FPGA name) // i.e., make arty-100t
    ```

- Result:  
    `#(platform dir)/imp_#(fpga name)_#(date)` is created,  
    which we refer to as `#(fpga dir)`.

- Note: `#(fpga dir)` is automatically managed by the NPX tool.

### Creating a Vivado Project

- Command:

    ```text
    cd #(fpga dir)
    make project
    ```

### Generating an FPGA Bitstream

- Included Process: `Creating a Vivado Project`

- Command:

    ```text
    cd #(fpga dir)
    make imp
    ```

- Result:  
    A bitstream and reports are generated in the `#(fpga dir)/imp_result` directory.

### Retrying with More Effort When Timing Fails

- Prerequisite: `Generating an FPGA Bitstream`

- Use this when `make imp` fails due to timing problems.  
    It retries the implementation with more optimization effort, which takes longer.

- Command:

    ```text
    cd #(fpga dir)
    make imp_route_opt
    ```

### Cleaning All Vivado Results

```text
cd #(fpga dir)
make clean
```

## Validating Functionality

For the following functionalities, you must power on the FPGA board and connect it to your computer.

### Programming the FPGA with the Generated Bitstream

- Prerequisite:

    - `Generating an FPGA Bitstream`

    - An FPGA board connected to your computer - [Manual](rvx-fpga-manual-en.md)

- Command:

    ```text
    cd #(fpga dir)
    make program
    ```

### Opening the Terminal to View `printf` Output

- Prerequisite: `Programming the FPGA with the Generated Bitstream`

#### Command

```text
cd #(fpga dir)
make printf
```

> The serial terminal is opened automatically on both Linux and Windows.  
> To connect to the board manually, see [FAQ](faq.md#how-do-i-connect-to-the-serial-terminal-manually-on-windows).

### Running an Application on the FPGA Prototype

#### Common

- Prerequisite:

    - `Developing an Application`

    - `Programming the FPGA with the Generated Bitstream`

    - `Opening the Terminal to View printf Output`

- Note:

    - `Build` compiles only the parts that have changed.

    - Make sure all the sliding switches of the FPGA board are set to the down position.

#### Running an Application

- Included Process:

    - `Building an Application` with `BUILD_MODE=debug`

```text
cd #(fpga dir)
make #(app name).run
```

#### Running an Application with a Rebuild

- Included Process:

    - `Cleaning Build Results`

    - `Building an Application` with `BUILD_MODE=debug`

```text
cd #(fpga dir)
make #(app name).rerun
```

#### Running an Application with Optimization

- Included Process:

    - `Building an Application` with `BUILD_MODE=release`

```text
cd #(fpga dir)
make #(app name).opt
```

#### Running an Optimized Application with a Rebuild

- Included Process:

    - `Cleaning Build Results`

    - `Building an Application` with `BUILD_MODE=release`

```text
cd #(fpga dir)
make #(app name).reopt
```

#### Running an Application with Profiling

- Included Process:

    - `Cleaning Build Results`

    - `Building an Application` with `BUILD_MODE=profile`

```text
cd #(fpga dir)
make #(app name).profile
```

## Auxiliary Functionality

### When `#(fpga dir)` changes from bitstream generation.

```text
cd #(fpga dir)
make path
```

### Open a Vivado Project

- Prerequisite: `Creating a Vivado Project`

- Command:

    ```text
    cd #(fpga dir)
    make open_project
    ```

### Displaying Available FPGA List

```text
cd #(platform dir)
make fpga_list
```

### Displaying Applications List

```text
cd #(fpga dir)
make app_list
```

### Deleting All Prototyping Directories

```text
cd #(platform dir)
make clean_imp
```
