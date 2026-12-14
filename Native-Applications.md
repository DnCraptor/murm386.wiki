# Native applications: ELF and EZ

The integrated FreeDOS environment can execute ordinary guest x86 DOS programs and supported native Arm applications. Native code runs on the RP2350 rather than being translated from x86 by XRIP/JIT.

## Executable formats

| Format | Execution |
| --- | --- |
| DOS COM and MZ EXE | Guest x86 execution, unless the file contains a supported native format |
| ARM ELF | Native relocatable ELF loader |
| EZ | Native EZ image loader, including flat and Flash XIP paths |

A filename extension alone is not proof of the underlying executable format. For example, the native compiler component can be distributed as `CC1.EXE`.

## ARM ELF requirements

The current loader requires 32-bit little-endian ARM ELF (`EM_ARM`), type `ET_REL`, ELF OS ABI zero, and a non-hard-float ABI. It rejects ordinary `ET_EXEC` files, unsupported relocations, and load-only/overlay execution modes. Use compatible Thumb code and the firmware's native application ABI; an arbitrary Linux ARM program is not a native Murm386 application.

The loader resolves supported imports, loads required sections, handles supported relocations and sets up the native process and arguments. Available DOS memory, contiguous PSRAM and native stack requirements can affect whether an image loads.

## EZ

EZ is a native application image format supported by the firmware. The loader checks the file structure, API requirements, memory requirements and relocation records. It can load flat images or an XIP image using the Flash arena. The XIP path still needs SRAM for writable data and stack. The loader can release JIT arena resources to make room for native applications.

The SDK includes a separate `elf2ez.com` conversion tool. Conversion is not automatically performed by GCC. See [Development tools](Development-Tools).

## Running a native application

Copy an application built for the appropriate ABI to an accessible DOS directory. For example, after building the example in the development-tools guide, run `TETRIS.ELF` from FCOM. Arguments follow the program name in the usual DOS command line.

For loader failures, retain the exact `ARM ELF:` or `ARM EZ:` diagnostic. An undefined symbol is an import-resolution issue; an unsupported ELF type or relocation is a format/toolchain issue; insufficient memory is a separate class of failure. Do not simply rename an incompatible executable to `.ELF` or `.EZ`.

Implementation: [task.c](https://github.com/DnCraptor/murm386/blob/main/src/fdos/task.c), [DOS API table](https://github.com/DnCraptor/murm386/blob/main/src/dos_api.c), [EZ Flash support](https://github.com/DnCraptor/murm386/blob/main/src/fdos/ez_flash.c).

## Further reading

- [Native DOS API](Native-DOS-API) — versioned services, callbacks and compatibility blocks.
- [Application catalog](Application-Catalog) — staged executables and companion files.
