# CMake configuration reference

Defaults below are declarations in root `CMakeLists.txt` at main / firmware 1.38, unless specified otherwise. An existing CMake cache, a wrapper script or a role-specific include may override them. They are not recommended operating points or hardware qualification results.

## Target, clocks and output

| Variable | Fresh default | Meaning / constraints |
| --- | --- | --- |
| `HOST` | OFF | EXT HOST; BOARD=M1 |
| `SLAVE` | OFF | EXT SLAVE; BOARD=M2 or C0 |
| `EXT_LINK_TEST` | OFF | Requires HOST or SLAVE; transport test |
| `EXT_HOST_BENCH` | OFF | Declared HOST benchmark switch; see role selection and host_test.cmake |
| `BOARD` | M2 standalone; M1 HOST; C0 SLAVE | M1, M2, PC, Z2, C0, C2; C0 SLAVE-only |
| `PICO_BOARD` | pico2 | Z2 and C2 override to their RP2350B headers |
| `NO_PAGING` | ON | Direct QSPI PSRAM guest memory |
| `VIDEO_MODE` | VGA256 with NO_PAGING; RUNTIME otherwise | RUNTIME, MCGA, EGA128, VGA128, VGA256; HOST forces logical VGA256 |
| `CPU_SPEED` | 504 | MHz; EXT emulator HOST requires 504 and RP2350 Arm |
| `PSRAM_SPEED` | 66 | Maximum PSRAM MHz |
| `PIN_CLOCKS` | OFF | Ignore saved clock settings for controlled builds |
| `FORCE_HDMI` | OFF | Force digital output; C2 normally sets ON |
| `FORCE_VGA` | OFF | Force analog output; takes precedence |
| `M2P2_HSTX_AUDIO` | ON for M2 | M2, pico2, 504 MHz, RP2350 Arm; C0 SLAVE uses its own driver |
| `EMM` | OFF | Emulated LTEMS card, `-emm` suffix; 2 MiB reserved when at least 4 MiB PSRAM is detected; requires [DOS-side LTEMM setup](DOS-Compatibility#expanded-memory-ems--ltemm) |
| `MIDI_GM_DLS` | OFF | Optional wavetable bank; declared in NO_PAGING branch |
| `AUTOTYPE` | empty | Keys to type after boot |

HOST and SLAVE are mutually exclusive. Use separate build directories for different boards and memory models. `RUNTIME` requires paging. The intended direct-memory standalone profile is VGA256: selecting a smaller compile-time video profile alongside NO_PAGING is not a documented runtime profile combination. `EGA256` exists in the runtime menu but is not accepted as a CMake VIDEO_MODE value. `CPU_TARGET` is set internally to 386: it cannot select the removed CPU implementations.

## Translation options

These are declared in the NO_PAGING branch. ON/OFF entries are Boolean; sizes use KiB.

| Variable | Default | Purpose |
| --- | --- | --- |
| `XLAT` | ON | RM16 dynamic translation |
| `XLAT_PM32` | ON | PM32 translation, direct-memory builds |
| `XLAT_MPU` | ON | Experimental validation bypass using MPU; also RM16 HLE |
| `XLAT_PM32_ARENA_KB` | 384 | PM32 cap borrowed from total; build range 32–1024 |
| `XLAT_PM32_COMPACT_KB` | 64 | Compaction move budget; 0–64, 0 disables |
| `XLAT_ARENA_KB` | 512 | Native PSRAM ring budget |
| `XLAT_SRAM_ARENA_KB` | 8 | Standalone SRAM mirror; CMake bounds 0–40, linker may constrain further |
| `XLAT_HOST_SRAM_ARENA_KB` | 112 | HOST upper SRAM; CMake bounds 0–160, actual transport/link budget also required |
| `XLAT_PRECOMPILE` | ON | Prepare RM16 regions at EXEC |
| `XLAT_HLE` | ON | Audited guest library routines |
| `XLAT_LINK_STAMPS_SRAM` | ON | Keep last-entry stamps in SRAM |
| `XLAT_LINK_PRIMARY_SRAM` | ON | Primary link bank in SRAM |
| `XRIP_IRQ_BRIDGE` | ON | NVIC-to-guest IRQ bridge |
| `XLAT_IRQ_EVENT_GATE` | ON | Integrate interrupt polling with translation guards |
| `XLAT_HW_PREEMPT` | ON | Hardware-preemptible compiler |
| `XLAT_TRACES` | ON | Hot non-loop traces |
| `XLAT_SLICE_US` | 400 | Translator burst length in microseconds |

The CMake bounds are not an assurance that the final firmware fits. Review the linker's RAM, scratch and stack allocations. The runtime JITMEM interface has different ranges and permits disabling PM32 with a zero cap. See [JIT cache](JIT-Cache).

## Diagnostic and experimental options

| Variable | Default | Purpose / dependency |
| --- | --- | --- |
| `DEBUG_ENABLED` | OFF | Verbose debug output |
| `EZ_LOAD_DIAG` | OFF | EZ loader startup diagnostics |
| `DIAG_ENABLED` | OFF | Core0 fault/hang capture |
| `CONTROL_STACK` | ON | Guard deep EXEC and OSD entry |
| `PROFILE_ENABLED` | OFF | Instruction profiling |
| `SUBSYS_PROFILE` | OFF | Core0 subsystem timing |
| `CODE_PROFILE` | OFF | Guest code working set |
| `BB_PROFILE` | OFF | Guest basic block profile |
| `XLAT_LOG` | OFF | SD `xlat.log` |
| `PC_SAMPLE` | OFF | ARM PC sampling |
| `AUDIO_TRACE` | OFF | Audio timing log; requires XLAT_LOG; incompatible with PC_SAMPLE |
| `XLAT_MPU_TIMING` | OFF | Requires XLAT_MPU and XLAT_LOG |
| `XLAT_WORKLOAD_PROFILE` | OFF | Reference workload capture; requires XLAT_LOG, XLAT_PM32, NO_PAGING |
| `XLAT_STREAM_TRACE` | OFF | Slow dispatch trace; same dependencies; incompatible with WORKLOAD_PROFILE |
| `XRIP_CLICK_PROFILE` | OFF | Mouse/PM click diagnostics, declared under XLAT_LOG |
| `CORE0_DIRECT_PERIODIC` | ON | Dedicated alarm for periodic TSR0/audio deadlines |
| `FAST_FETCH` | Conditional | Instruction fetch fast path; inspect the configured target |
| `DISK_CACHE` | OFF | C2 slave PSRAM disk cache |

For SLAVE, `coprocessor/slave.cmake` declares `SLAVE_PSRAM=ON` (optional tail). The HOST transport benchmark has a separate `RPC_HOST_DMA_TX` switch, default OFF. These roles return from the root CMake flow before the standalone target is created.

## Reproducible configure examples

Use an installed Pico SDK/toolchain and separate build directories:

```sh
cmake -S . -B build-m2-hstx -DBOARD=M2 -DCPU_SPEED=504 -DNO_PAGING=ON -DVIDEO_MODE=VGA256 -DM2P2_HSTX_AUDIO=ON
cmake --build build-m2-hstx
cmake -S . -B build-m2-pio -DBOARD=M2 -DCPU_SPEED=504 -DNO_PAGING=ON -DM2P2_HSTX_AUDIO=OFF
cmake --build build-m2-pio
```

These examples select known configuration paths, not tested binaries. Use `cmake -LAH -N <build-directory>` to list cached values, and preserve `CMakeCache.txt` plus the ELF/MAP/DIS for reproducibility. Changing the CPU clock at build time may not change the actual boot clock when saved settings remain in effect; use PIN_CLOCKS for controlled scaling tests.

Sources: [root CMakeLists.txt](https://github.com/DnCraptor/murm386/blob/main/CMakeLists.txt), [SLAVE CMake](https://github.com/DnCraptor/murm386/blob/main/coprocessor/slave.cmake), [HOST test CMake](https://github.com/DnCraptor/murm386/blob/main/coprocessor/host_test.cmake). See [Building from source](Building-from-Source), [Memory architecture](Memory-Architecture), [Performance tuning](Performance-Tuning).
