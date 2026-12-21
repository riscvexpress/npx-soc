# test_flash

## Overview

Platform for testing the **rvx flash** (SPI flash for app binaries and the file
system) and the flash file system (littlefs, `rvx_ssw/driver/flash_fs`).
Use it to bring up the flash on a new board.

- Core `rvc_orca`, 128 kB SRAM, system clock 100 MHz
- SPI controller: TRVP_SPI (OpenTitan `spi_host`)
- RTL simulation includes a flash model (MT25QL512ABA1E0)

Flash device, layout, SPI clock and QSPI come from the board's
`rvx_imp_class.xml`.

## Board settings

| Board | Flash | QSPI | SPI clock | File system (base, size) |
|---|---|---|---|---|
| `genesys2-eb` | S25FL256S 32 MB, shared with bitstream | yes | 25 MHz | 0xEF0000, 0x1110000 |
| `arty-plus` | S25FL256S 32 MB, separate | yes | 25 MHz | 0x400000, 0x1C00000 |
| `arty-100t` | S25FL128S 16 MB, shared with bitstream | no | 1 MHz | 0x7B0000, 0x850000 |
| `edge`, `edge-19p`, `edge-19pm` | S25FL512S 64 MB | yes | 25 MHz | 0x400000, 0x3C00000 |

To use QSPI on a board, add `<qspi/>` to `<flash>` in `rvx_imp_class.xml`
and map `spi_flash_sdq[2]`, `spi_flash_sdq[3]` with `PULLUP TRUE` in
`pinmap/spi_flash.xdc`. Set the SPI clock with `<spi_freq_hz>`
(default 1 MHz). QSPI currently supports Spansion/Infineon flash only.

## Using the file system

See [File I/O: Flash File System](../rvx-sw-manual-en-fileio.md#flash-file-system) for:

- the API and how to enable it in an app
- adding a file from a PC (`make flash_fs.write`)
- reading files to a PC (`make dump.flash_fs`, `make dump.flash_fs_raw`)
- giving the file system region to the app binary (`make flash_fs.disable`, `make flash_fs.enable`)

## Reading the whole flash

For boards that share the flash with the bitstream, in the FPGA directory:

```text
make #(app).flash
make dump.unified_flash_image
make program
```

- `dump/unified_flash_image/*.mcs` is the whole flash image.
- `make dump.unified_flash_image` reconfigures the FPGA, so run `make program` after it.
- To copy the image to another board of the same type:

    ```text
    cd dump/unified_flash_image
    vivado -mode batch -source program_flash_image_wo_rvx.#(date).tcl
    ```

## Apps

| App | Description |
|---|---|
| `verify_flash_fs` | basic file write/read and remount (RTL sim and FPGA, `make verify`) |
| `verify_flash_fs_fpga` | 128 kB file, file API checks, boot counter |
| `flash_server` | serves the host's flash commands (`make #(app).flash`, `dump.flash_fs`, `dump.flash_fs_raw`, `flash_fs.write`), which build it automatically |
| `test_flash_id` | read flash ID and status/config registers (read-only) |
| `test_flash_speed_fpga` | find the maximum SPI clock (**overwrites the last FS sector**) |
| `hello` | prints `Hello World!` |
| `sieve` | prints the prime numbers up to 256 |

## Run

RTL simulation:

```text
make syn
make sim_rtl
cd sim_rtl
make verify_flash_fs.sim
```

FPGA:

```text
make #(fpga name)
cd imp_#(fpga name)_#(date)
make imp
make program
make printf                      # in another shell
make verify_flash_fs_fpga.run    # expect "PASS" at the end
```

Run `verify_flash_fs_fpga` again: the boot count must go up by one.
