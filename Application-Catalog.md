# Application catalog

The repository's [apps/compiled](https://github.com/DnCraptor/murm386/tree/main/apps/compiled) directory stages programs and companion files. It is not a bootable DOS distribution. This inventory describes the main branch reviewed for firmware v1.38; presence of a binary is not a hardware compatibility certification.

## Native tools and applications

| File | Role | Source or documentation |
| --- | --- | --- |
| `gcc.com`, `CC1.EXE` | GCC 2.95 driver and compiler | [GCC](https://github.com/DnCraptor/murm386/tree/main/apps/gcc) |
| `tcc.com` | TinyCC toolchain | [TCC](https://github.com/DnCraptor/murm386/tree/main/apps/tcc) |
| `fkas.com` | FRANK assembler | [FKAS](https://github.com/DnCraptor/murm386/tree/main/apps/fkas) |
| `elf2ez.com` | ELF-to-EZ converter | [elf2ez](https://github.com/DnCraptor/murm386/tree/main/apps/elf2ez) |
| `INCLUDE/` | FRANK development headers | [Development tools](Development-Tools) |
| `JITMEM.COM` | Runtime JIT arena control (guest utility) | [JITMEM](https://github.com/DnCraptor/murm386/tree/main/tools/jitmem) |
| `fdc.com`, `fdlua.com`, `fdmedia.com` | Frank DEV Commander, Lua and media helper | [FDC](https://github.com/DnCraptor/murm386/tree/main/apps/fc) |
| `doom.exe` | Native Doom port; game data required separately | [Doom](https://github.com/DnCraptor/murm386/tree/main/apps/doom) |
| `GEOSCAPE.EXE` | Native X-COM: UFO Defense geoscape; replaces the game's `UFOEXE\GEOSCAPE.EXE`, game data required | [Geoscape](https://github.com/DnCraptor/murm386/tree/main/apps/geoscape), [Native X-COM](Native-XCOM) |
| `TACTICAL.EXE` | Native X-COM: UFO Defense ground battle; replaces the game's `UFO2EXE\TACTICAL.EXE`, game data required | [Tactical](https://github.com/DnCraptor/murm386/tree/main/apps/tactical), [Native X-COM](Native-XCOM) |
| `tiny.exe`, `TINY.BIN` | TINY 2.1 native program and model data | [TINY](https://github.com/DnCraptor/murm386/tree/main/apps/tiny) |
| `TEST.EXE` | Native test application | [Test project](https://github.com/DnCraptor/murm386/tree/main/apps/test) |

Use the files from matching builds. In particular, `TINY.BIN` is data, not an executable. Keep it beside `tiny.exe` and start `TINY` in that working directory. The TINY README explicitly does not claim device performance measurements.

## Frank DEV Commander

Copy `FDC.COM`, `FDLUA.COM` and `FDMEDIA.COM` together and update them as a set. Put compiler tools on DOS PATH and configure the FRANK headers as described in [Development tools](Development-Tools). The helpers are separate native processes.

| Key | Action |
| --- | --- |
| Tab, arrows | Select panel/item |
| Enter | Open directory, execute or view selection |
| F3 | View file or open media |
| F4 | Open IDE |
| F5/F6/F7/F8 | Copy, rename/move, mkdir, delete |
| F10 | Confirm exit to DOS |
| Ctrl+O / Ctrl+R | User screen / refresh |
| Alt+F1/F2 | Select panel drive |

In the IDE, F2 saves, F9 builds an ELF, Alt+F9 compiles an object, Ctrl+F9 saves and runs, and Alt+X returns to the panels. The source folder must be writable for builds. The built-in `lang` command shows language associations; optional interpreter resources are separate from the three core commands.

See [FDC upstream-adaptation README](https://github.com/DnCraptor/murm386/blob/main/apps/fc/README.md) for the full keyboard map, language configuration and file-format limits.

## WINN and Windows-compatible programs

`WIN.COM` and `WINN.EXE` form the launcher and native Windows 3.x API implementation. Install them together with the matching configuration, applications and drivers in the Windows directory. WINN is not an installation of Microsoft Windows itself; it implements a subset of its API and has a preliminary guest Win16 NE execution path.

| Group | Files staged in apps/compiled |
| --- | --- |
| Launcher/core | `win.com`, `winn.exe` |
| Desktop and utilities | `PROGMAN.exe`, `TASKMAN.exe`, `WINFILE.exe`, `CONTROL.exe`, `WINHELP.exe` |
| Applications | `CALC.exe`, `CLOCK.exe`, `NOTEPAD.exe`, `WINMINE.exe`, `DEMO.exe`, `FGEN.exe`, `RUSLAT.exe` |
| Native libraries | `COMMDLG.DLL`, `DDEML.DLL`, `LZEXPAND.DLL`, `MMSYSTEM.DLL`, `OLECLI.DLL`, `OLESVR.DLL`, `SOUND.DLL`, `SYSTEM.DLL`, `VER.DLL` |
| Drivers | `VGA320.DRV`, `VGA800.DRV`, `MOUSE.DLL`, `SBWAVE.DLL`, `MPUMIDI.DLL`, `OPLMIDI.DLL`, `EPSON9.DLL` |
| Configuration/resources | `SYSTEM.INI`, `WIN.INI`, `PROGMAN.INI`, `WINLOGO.BMP`, `WINLOG16.BMP` |

Run `WIN` from the installation directory. Retain a backup of the INI files when updating. The active display driver and shell are configured in `SYSTEM.INI`. Do not mix arbitrary external Windows DLLs with the staged native libraries or assume every Win16 program works.

For configuration, individual components, compatibility limitations and build instructions see the [WINN README](https://github.com/DnCraptor/murm386/blob/main/apps/win/README.md).

See also the [WINN guide](WINN-Guide) and [Frank DEV Commander guide](Frank-DEV-Commander).

See [Running native Doom](Native-Doom) for the required IWAD files, working directory and startup troubleshooting, and [Native X-COM](Native-XCOM) for installing and starting the native geoscape and battle.
