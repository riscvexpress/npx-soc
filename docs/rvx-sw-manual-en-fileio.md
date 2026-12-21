# NPX Software Development Manual: File I/O

## Overview

- Standard file I/O is not supported in NPX. Instead, NPX provides two kinds of file systems:

    | | Fakefile | Flash File System |
    | :---: | :---: | :---: |
    | Header | `ervp_fakefile.h` | `ervp_flash_fs.h` |
    | Storage | Main memory | SPI flash on the FPGA board (littlefs) |
    | Input files | Predefined files, converted at compile time | Files written by apps or by `make flash_fs.write` |
    | Written files | Lost on reset | Kept after power-off |
    | Copying files to a PC | `make dump.fakefile` | `make dump.flash_fs` |
    | Size | Up to a few megabytes | File system region of the board's flash |
    | Setting in `rvx_each.mh` | `USE_FAKEFILE=true` | `USE_FLASH_FS=true` |

- Use the fakefile to port code that reads a few small input files.

- Use the flash file system to keep data on the board, or to use files larger than the main memory.

## Fakefile

- `Fakefile` is not a general-purpose file I/O mechanism. Instead, it converts input files into header files that can be accessed through the provided functions.

- Because this method relies on compile-time file conversion, only predefined files can be used.

- It is suitable for data sizes under a few megabytes. For larger files, use the flash file system.

- Output files are stored in the SoC's main memory and can be retrieved to a PC using `make dump.fakefile`.

### Converting Input Files to Headers

```text
cd #(platform dir)
make user
make util
cd #(platform dir)/util
make fakefile
cd #(platform dir)/util/fakefile
```

Copy the input files into the 'target' directory, which is created by `make fakefile`.

```text
make all
```

### Modifying C Code

| Original |  | Modified |  |
| :---: | :---: | :---: | :---: |
| Variable/Function | Header | Variable/Function | Header |
| SEEK_SET | stdio.h | - | ervp_fakefile.h |
| SEEK_CUR | stdio.h | - | ervp_fakefile.h |
| SEEK_END | stdio.h | - | ervp_fakefile.h |
| FILE | stdio.h | FAKEFILE | ervp_fakefile.h |
| fopen | stdio.h | ffopen | ervp_fakefile.h |
| fputc | stdio.h | ffputc | ervp_fakefile.h |
| fgetc | stdio.h | ffgetc | ervp_fakefile.h |
| feof | stdio.h | ffeof | ervp_fakefile.h |
| fclose | stdio.h | ffclose | ervp_fakefile.h |
| fgets | stdio.h | ffgets | ervp_fakefile.h |
| fread | stdio.h | ffread | ervp_fakefile.h |
| fwrite | stdio.h | ffwrite | ervp_fakefile.h |
| ftell | stdio.h | fftell | ervp_fakefile.h |
| fseek | stdio.h | ffseek | ervp_fakefile.h |

- `ffgetline` reads a whole line without a buffer size. It has no standard counterpart.

- `ffopen` supports the modes "r", "w", and "a".

### Setting Up Compilation Environment

```text
cd #(app dir)
make rvx_each
```

Uncomment 'USE_FAKEFILE=true' in rvx_each.mh

### Example

[Example: test_fakefile](examples/test_fakefile.md)

## Flash File System

- The flash file system stores files in the SPI flash on the FPGA board, using [littlefs](https://github.com/littlefs-project/littlefs).

- Files are kept after reset and power-off.

- It is available only on boards with a flash file system region. See the [board settings](examples/test_flash.md#board-settings) for the supported boards.

### Setting Up Compilation Environment

```text
cd #(app dir)
make rvx_each
```

Uncomment or add 'USE_FLASH_FS=true' in rvx_each.mh

### Modifying C Code

| Original |  | Modified |  |
| :---: | :---: | :---: | :---: |
| Variable/Function | Header | Variable/Function | Header |
| FILE | stdio.h | FLASHFS_FILE | ervp_flash_fs.h |
| fopen | stdio.h | flashfs_fopen | ervp_flash_fs.h |
| fclose | stdio.h | flashfs_fclose | ervp_flash_fs.h |
| fread | stdio.h | flashfs_fread | ervp_flash_fs.h |
| fwrite | stdio.h | flashfs_fwrite | ervp_flash_fs.h |
| fgetc | stdio.h | flashfs_fgetc | ervp_flash_fs.h |
| fputc | stdio.h | flashfs_fputc | ervp_flash_fs.h |
| fgets | stdio.h | flashfs_fgets | ervp_flash_fs.h |
| feof | stdio.h | flashfs_feof | ervp_flash_fs.h |
| ferror | stdio.h | flashfs_ferror | ervp_flash_fs.h |
| fseek | stdio.h | flashfs_fseek | ervp_flash_fs.h |
| ftell | stdio.h | flashfs_ftell | ervp_flash_fs.h |
| rewind | stdio.h | flashfs_frewind | ervp_flash_fs.h |
| fflush | stdio.h | flashfs_fflush | ervp_flash_fs.h |
| remove | stdio.h | flashfs_remove | ervp_flash_fs.h |
| rename | stdio.h | flashfs_rename | ervp_flash_fs.h |

- Directories are handled with `flashfs_mkdir` and `flashfs_dir_open`, `flashfs_dir_read`, `flashfs_dir_close`.

- Up to 4 files can be open at the same time (`FLASHFS_MAX_OPEN_FILES`).

- Mount the file system before using files, and unmount it when done.
    If the flash has no file system yet, format it first. Formatting erases all files.

```c
#include "ervp_flash_fs.h"

int main()
{
  int result = flashfs_mount();
  if(result == LFS_ERR_CORRUPT)        // no file system yet
  {
    flashfs_format();
    result = flashfs_mount();
  }

  FLASHFS_FILE* fp = flashfs_fopen("/log.txt", "a");
  flashfs_fwrite("hello\n", 1, 6, fp);
  flashfs_fclose(fp);

  flashfs_unmount();
  return 0;
}
```

### Adding a File from a PC

In the FPGA directory:

```text
make flash_fs.write FILE=#(file on PC) [FS_PATH=#(path in flash)]
```

- `FS_PATH` defaults to `/#(file name)`. Missing parent directories are created.

- The file system must be formatted first. `flash_fs.write` does not format the flash.
    On a new board, run an app that calls `flashfs_format`, such as `verify_flash_fs_fpga` in [test_flash](examples/test_flash.md), once.

- The file is written through littlefs, so existing files stay as they are.

- It fails if `FS_PATH` already exists or the file system has no room for the file.

- The file is written as `FS_PATH.tmp` and renamed at the end, so an interrupted write leaves no partial file under `FS_PATH`.

- A 4 MB file takes about 100 s (about 40 KB/s), measured on `edge-19pm` and `edge`.

### Reading Files to a PC

In the FPGA directory. Each command clears and recreates its own `dump/` subdirectory.

| Command | Output |
|---|---|
| `make dump.flash_fs` | `dump/flash_fs/files/`: the files in the file system<br>`dump/flash_fs/flash_fs.bin`: the image (only blocks in use are transferred, the rest is 0xFF) |
| `make dump.flash_fs_raw` | `dump/flash_fs_raw/flash_fs.bin`: the raw file system region (chunks that are all 0x00 or all 0xFF are not transferred) |

- `make dump.flash_fs` needs the Python package `littlefs-python` (installed by `rvx_install`).

- To extract files from an image on another PC:

    ```text
    python rvx_devkit/util/extract_flash_fs.py -i flash_fs.bin -b #(sector size) -o files
    ```

- `make dump.flash_fs_raw DUMP_OFFSET=0x0 DUMP_SIZE=0x10000` reads part of the file system.

### Giving the File System Region to the App Binary

If an app does not use the flash file system, its region can be used for a larger app binary.
In the FPGA directory:

| Command | Function |
|---|---|
| `make flash_fs.disable` | Adds the file system region to the app binary region |
| `make flash_fs.enable` | Takes it back for the file system (default) |

- Run `make #(app).flash` again after either command to apply it to flash boot.

- While it is disabled, `dump.flash_fs`, `dump.flash_fs_raw` and `flash_fs.write` do not run.

### Example

[Example: test_flash](examples/test_flash.md)
