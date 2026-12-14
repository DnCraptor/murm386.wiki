# WINN — Windows-compatible environment

WINN implements Windows APIs on native ARM, with guest x86 NE (Win16) and PE (Win32) execution paths. It is not Microsoft Windows and is not a general Windows compatibility guarantee. This guide describes the implementation in main v1.38; consult the [WINN source README](https://github.com/DnCraptor/murm386/blob/main/apps/win/README.md) for application-specific results and limitations.

## Installation and launch

Copy the matching `WIN.COM`, `WINN.EXE`, native applications, DLLs, drivers and INI files from [apps/compiled](https://github.com/DnCraptor/murm386/tree/main/apps/compiled) to the DOS Windows directory. See [Application catalog](Application-Catalog) for the inventory. Back up an existing Windows installation before replacing its launcher or configuration. Use matching firmware so WINN, native DOS children and XMS share the same PSRAM allocation map.

```bat
C:
CD \WINDOWS
WIN
```

`WIN PROGRAM.EXE` launches a specified program; `WIN :` skips the startup logo. `LH WIN` can load the launcher into an available UMB. The configured shell is started first; ending it ends the Windows session. The default shell is `PROGMAN.EXE` when present. An explicitly empty `shell=` starts only the command-line program.

## Configuration

`SYSTEM.INI` and `WIN.INI` belong beside `WINN.EXE`, not in the firmware's `.config` directory. The former selects drivers, shell and memory settings; the latter holds desktop, mouse, file associations and other application settings. `PROGMAN.INI` stores program groups as text.

| Section and key in SYSTEM.INI | Purpose |
| --- | --- |
| `[boot] shell=progman.exe` | Desktop shell |
| `[boot] display.drv=VGA800.DRV` | Load the native 800x600 driver |
| `[boot] logo.time=2000` | Minimum startup-logo duration in milliseconds; 0 disables |
| `[display] width`, `height` | Display mode hints (0 or absent uses defaults) |
| `[memory] ext=4096` | Example cap on extended memory for guest segments, in KiB; 0 uses DOS memory only |
| `[drivers] wave=SBWAVE.DLL` | Emulated Sound Blaster wave output |
| `[drivers] midi=MPUMIDI.DLL`, `midi1=OPLMIDI.DLL` | MPU-401 and OPL MIDI drivers |
| `[mci] sequencer`, `waveaudio`, `AVIVideo` | MCI service modules, normally `MMSYSTEM.DLL` |

The staged [SYSTEM.INI](https://github.com/DnCraptor/murm386/blob/main/apps/compiled/SYSTEM.INI) already selects VGA800.DRV. To use the built-in display instead, remove or comment the `display.drv` line. The built-in VGA driver uses mode 12h (640x480, 16 colours). The alternate built-in VBE8 uses mode 100h (640x400, 256 colours), with mode 13h fallback. The firmware and physical output must support the chosen mode; see [Video modes](Video-Modes). The PIO HDMI 8-bit path has palette and horizontal-resolution limitations documented in the source README; do not generalize them to every output backend.

## Desktop and input

| Shortcut | Action |
| --- | --- |
| Alt+Tab / Alt+Esc | Switch applications |
| Ctrl+Esc | Task List |
| Double-click desktop | Task List |
| Ctrl+Shift | Switch US/Russian keyboard layouts |

Native desktop tools include Program Manager, File Manager, Task List, Notepad, Calculator, Clock, Control Panel, Minesweeper and Windows Help. File associations in `[Extensions]` of WIN.INI refer to programs that must actually be installed. The presence of an association is not evidence that the associated program is bundled or compatible.

## Guest and native applications

Native applications use the WINN SDK and EZ modules; guest NE and PE applications execute via the emulated x86 CPU and API bridges. DOS MZ/COM and native FDOS applications can also launch through WinExec. Full-screen DOS children return to the Windows display after a keypress. Native modules and arbitrary original Windows binaries are not interchangeable.

WINN manages guest segments using its shared extended-memory heap, with DOS-memory fallback. Non-preloaded Win16 code segments can be loaded on demand and discardable code evicted under pressure. This is not disk paging. Win32 threads, Unicode W APIs, VxDs and various other APIs are not implemented; guest execution is not a security sandbox.

## Diagnosing a guest program

Enable `[debug] trace=1` in SYSTEM.INI. The current README documents Ctrl+Alt+Shift+Esc writing `WINNTRAC.LOG` (recent calls, caller CS:IP, task and memory information). Set `trace.call=MODULE.Export` or a Win16 API name to record `WINNCALL.LOG` after that call; `trace.call.before` writes `WINNENTR.LOG` before entering it, useful when it does not return. The shipped INI comment also mentions Ctrl+Esc; use the dedicated trace shortcut documented by the current README.

Report the exact application version, display driver, firmware filename, whether a native or x86 program was launched, and the trace files. See [Diagnostics reference](Diagnostics-Reference).

## Developer entry points

| Directory | Responsibility |
| --- | --- |
| `apps/win/include`, `sdk` | Public headers, API stubs, native app CMake integration and export generation |
| `apps/win/core`, `user` | KERNEL/GDI/USER implementation, task and module management |
| `apps/win/core/ne*.c`, `pe*.c` | Guest executable loaders and x86 execution bridges |
| `apps/win/ddi`, `drivers/dos` | Driver ABI and built-in DOS-backed drivers |
| `apps/winapps`, `windrv`, `windll` | Applications, driver modules and DLL projects |
| `apps/win/host` | Host tests and scripted display snapshots |

Build the complete set from the repository root using `apps/win/build_win.sh` or `apps\win\build_win.bat`. The build scripts stage binaries in `apps/compiled`; see the source README for the pinned toolchain and host-test requirements. Individual projects can be built with CMake, for example:

```sh
cmake -S apps/winapps/notepad -B build-np
cmake --build build-np
```

Related: [Native DOS API](Native-DOS-API), [Building from source](Building-from-Source).

Consult the [Video mode matrix](Video-Mode-Matrix) before selecting a display driver, especially for HSTX analog output or EXT HOST.

Do not remove the physical SD card to add applications while WINN is running. Close WINN and use the controlled [USB and storage](USB-and-Storage) procedure, or power off before removing the card. Refreshing a panel does not remount DOS storage. See [Community test reports](Community-Test-Reports).
