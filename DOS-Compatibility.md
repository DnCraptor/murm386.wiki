# DOS compatibility

[На русском языке](DOS-Compatibility-ru)

Murm386 supports two distinct boot paths. Report which one you use when describing a compatibility problem.

| Boot path | Description |
| --- | --- |
| Native | Firmware-integrated FreeDOS kernel and native FCOM shell with x86 application execution through XRIP/JIT. Also provides the native ARM application loader. |
| Guest | Boot a guest operating system from configured media through the BIOS. The guest OS runs as x86 code. Native FDOS extensions must not be assumed to be available inside it. |

Select `BOOT OS` in [Disk Manager](Disk-Manager) and save/reboot. The default firmware configuration selects native DOS.

## Native FreeDOS and FCOM

The kernel is a port of FreeDOS in `src/fdos`; FCOM is the firmware command interpreter. The native DOS environment looks for `FDCONFIG.SYS` before `CONFIG.SYS`; the default permanent FCOM shell tries `FDAUTO.BAT` before `AUTOEXEC.BAT` on its current drive, unless configured otherwise. A boot floppy can supply these files even when its own DOS kernel is not executed. Prefer startup files intended for FreeDOS. For the integrated BIOS mouse driver, start without CTMOUSE; for raw SD exposure use SD-CARD in Disk Manager rather than a legacy MAPDRIVE line. Standard startup configuration, DOS drive letters, PATH and application execution are separate from the firmware INI. F5 skips startup processing and F8 enables tracing when prompted by the native DOS startup code.

Native ARM ELF/EZ programs are not ordinary x86 DOS executables. See [Native applications](Native-Applications) for their loader constraints and [Development tools](Development-Tools) for compiling them.

## Memory managers

The native environment provides host-side memory management. Its CONFIG.SYS loader recognizes conventional memory-manager filenames including HIMEM.SYS, HIMEMX.EXE, XMGR.SYS/EXE, QRAM.SYS, QEMM.SYS, 386MAX.SYS, QEMM386.SYS, BLUEMAX.SYS and NETROOM.SYS. Instead of running these drivers, it installs a guest-visible device-chain placeholder for the host XMS manager. The existence of the placeholder is not evidence that every option of the original driver is implemented.

### Expanded memory (EMS / LTEMM)

The `EMM=ON` CMake option adds emulation of an LTEMS expanded-memory card (`-emm` in the firmware filename). It is OFF by default. The firmware provides a 64 KiB page frame at guest physical `D0000h–DFFFFh` (four 16 KiB windows); it does not replace the DOS-side EMS driver. With at least 4 MiB of detected PSRAM, the current guest-memory setup reserves 2 MiB for EMS, reducing the remaining guest RAM budget by that amount. Do not assume the same EMS capacity on hardware without that backing memory.

For EMS-dependent DOS software, such as The Incredible Machine 2 (TIM2), use the `-emm` firmware and load LTEMM as recommended in the [project README](https://github.com/DnCraptor/murm386#emm-for--emmuf2-only):

1. Obtain `LTEMM.EXE` separately and place it at `C:\LTEMM.EXE` (or adjust the path below).
2. Add the following line to the active `FDCONFIG.SYS` or `CONFIG.SYS` on the DOS startup drive. Native FreeDOS prefers `FDCONFIG.SYS` when it exists.

```dos
DEVICEHIGH=C:\LTEMM.EXE /P:D000
```

3. Reboot, confirm that LTEMM initializes successfully and that the DOS memory report shows EMS, then launch the game. A POST indication of 2048 KiB EMS alone does not confirm that the driver has installed its DOS EMS services.

Keep the D000 page frame free of conflicting upper-memory allocations or other EMS managers. Use the ordinary non-EMM firmware for software that does not need EMS: emulating the card adds overhead and reserves memory. Historical community reports estimated a 10–15% performance cost in older builds; this is not a measured v1.38 result. An `-emm` build is not a substitute for XMS or a general compatibility/performance upgrade. Guest DOS startup files and memory managers must be configured independently.

See [Game compatibility](Game-Compatibility) for the TIM2 launch report; implementation: [CMakeLists.txt](https://github.com/DnCraptor/murm386/blob/main/CMakeLists.txt), [guest RAM setup](https://github.com/DnCraptor/murm386/blob/main/src/main.c), [EMS card emulation](https://github.com/DnCraptor/murm386/blob/main/src/pc.c).

The RP2350's physical SRAM/PSRAM capacity is not the same as free conventional DOS memory or available XMS. Native allocations, guest memory and JIT resources have different lifetimes. Record the actual reported DOS memory when investigating a failing application.

## Protected-mode software

XRIP provides x86 execution; eligible flat, unpaged 32-bit protected-mode code may use PM32 JIT in appropriate builds. Unsupported translation paths remain in the interpreter. That does not establish universal compatibility with DOS extenders, DPMI hosts, Windows or every 386/486 program. A successful loader banner is not a successful application test.

For a failure, record the exact extender/version, boot path, last visible message, FPU setting, memory information, JIT options and a reproducible command line. Compare interpreter-only and JIT builds of the same revision before attributing a failure to the translator.

See [Game compatibility](Game-Compatibility), [Troubleshooting](Troubleshooting), [CONFIG.SYS implementation](https://github.com/DnCraptor/murm386/blob/main/src/fdos/config.cpp), [FCOM source](https://github.com/DnCraptor/murm386/tree/main/src/fdos/fcom), and [PM32 design notes](https://github.com/DnCraptor/murm386/blob/main/docs/FDOS-PM32-architecture.md).

See [FCOM command reference](FCOM-Reference) for internal shell commands and [Application catalog](Application-Catalog) for staged tools.
