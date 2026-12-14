# Native development tools on Murm386

The native GCC 2.95 driver combines the existing compiler, preprocessor and assembler/linker tools to produce native ARM relocatable ELF applications inside DOS. It does not generate x86 DOS applications.

## Installing the tools

The GCC driver build stages `gcc.com` and the Frank `INCLUDE/` directory in `apps/compiled`. `tcc.com`, `fkas.com`, `elf2ez.com` and `CC1.EXE` are built or updated independently in the same directory. Copy the required tools and headers to an accessible DOS directory, for example `C:\GCC`.

```bat
SET PATH=C:\GCC;%PATH%
SET GCC_INCLUDE=C:\GCC\INCLUDE
SET TEMP=C:\TEMP
```

The driver searches the current directory and PATH for TCC, CC1 and FKAS, including `.COM`, `.EXE` and `.ELF` variants. The header override is optional; the default search includes `\GCC\INCLUDE` on the executable drive and the adjacent INCLUDE directory.

## Build examples

```bat
GCC -O2 TETRIS.C -o TETRIS.ELF
TETRIS.ELF
```

To inspect intermediate output or build multiple files:

```bat
GCC -E MAIN.C -o MAIN.I
GCC -S MAIN.C -o MAIN.S
GCC -c UTIL.C -o UTIL.O
GCC MAIN.C UTIL.O -o DEMO.ELF
```

| Option | Meaning |
| --- | --- |
| `-E` | Preprocess one C file |
| `-S` | Compile one C file to assembly |
| `-c` | Produce a linkable ELF object from one C or assembly file |
| Default | Produce a standalone Frank ET_REL ELF |
| `-v` | Display actual child commands |
| `-O0` | Useful for isolating optimizer-related failures |

For multiple inputs, GCC uses TinyCC's relocatable linker. This requires a matching updated TCC and firmware. Unresolved Frank imports are left for the loader; no ordinary FDOS startup code or implicit libc linkage is added.

## Libraries and response files

```bat
TCC -ar rcs LIBUTIL.A UTIL.O
GCC MAIN.C -L. -lutil -o DEMO.ELF
GCC @BUILD.RSP
```

A response file contains whitespace-separated options and paths, with double quotes around paths containing spaces. The driver supports one response file (up to 16 KiB, 255 arguments including program name, and 64 link items); nested response files are not supported. Libraries must be compatible ARM Thumb objects and indexed archives, not x86 or hosted ARM libraries. Archive link order matters.

## Limits and diagnostics

CC1 has a 126-byte DOS command-tail limit. Keep the TEMP path short. The driver makes a private temporary subdirectory under TEMP, TMP or the fallback `\TEMP`, removes its files on normal completion, and does not delete orphan directories left by a reset or hard lock. It does not change the caller's working directory.

Automatic EZ conversion is not included. Use the separate `elf2ez` utility for that format. The Frank API and compiler-helper coverage is still evolving; see [FRANK ABI](FRANK-ABI) and [Native applications](Native-Applications).

For driver flags, optimizer controls, build dependencies and component licensing, use the [GCC driver README](https://github.com/DnCraptor/murm386/blob/main/apps/gcc/README.md). The compiled SDK staging directory does not duplicate license texts; separately distributed binary packages must comply with each component's applicable license.

## ELF2EZ command

The converter accepts `elf2ez [/y] [--thumb2] [--xip] [-o output] <input-file>`. For example, `ELF2EZ -o DEMO.EXE DEMO.ELF` selects an explicit output filename. `/y` permits overwriting; `--xip` requires compatible input built with the appropriate XIP runtime. Conversion does not resolve missing firmware imports or turn an arbitrary hosted ARM executable into an FDOS application. See [Native applications](Native-Applications) and [converter source](https://github.com/DnCraptor/murm386/blob/main/apps/elf2ez/elf2ez.c).

For the integrated file manager and editor workflow, see [Frank DEV Commander](Frank-DEV-Commander).
