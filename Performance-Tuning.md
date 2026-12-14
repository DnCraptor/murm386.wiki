# Performance tuning

Optimize for the actual workload: responsiveness, frame time, sound continuity and correctness matter more than a single synthetic rating.

## Establish a repeatable baseline

1. Start with a firmware/board/clock combination already tested on that physical board. Back up the SD card before experiments. Higher clocks and voltage may cause instability or data corruption; a selectable menu value is not a safety guarantee.
2. Record actual CPU, PSRAM and flash clocks, voltage, detected RAM size, DOS boot mode, video and audio configuration. The filename describes the build, not necessarily all active runtime settings.
3. Use Unlimited guest speed (`mips_limit=-`) for throughput measurements; the XT/AT/386/486 presets are approximate guest instruction-rate targets, not cycle-accurate processor models.
4. Run the same executable, input data and test scene multiple times. Report medians and ranges. Keep the first run after reset separate from repeated runs with resident translations.

## Choose the correct lever

| Symptom or goal | Controlled experiment | Evidence to collect |
| --- | --- | --- |
| Low real-mode CPU throughput | XLAT on/off; traces on/off as a separate comparison | CheckIt version-specific DhS, XBENCH, workload time |
| Slow protected-mode application | XLAT_PM32 on/off with RM16 options fixed | Scene FPS or task time; PM32 diagnostic data |
| Insufficient XMS/native memory | Reduce JITMEM total/cap, then try OFF | JITMEM before/after, exact allocation failure, test result |
| CPU/cache-sensitive performance | Compare one SRAM arena size at a time | MAP/ELF sizes, repeatable workload, evictions in diagnostic build |
| Slow storage | Same disk image and medium; compare storage path | Read/write time, data integrity, free memory |
| Slow remote graphics | Compare local and HOST/SLAVE with equivalent modes and workload | FPS, RPC statistics, output correctness |
| Audio clicks or timing errors | Same PCM scene, sample path and guest resource setup | Recording and matching diagnostic log, not just average FPS |

JITMEM can release the PSRAM arena to the shared native pool/XMS. For an application with an allocation failure, a temporary smaller arena can be preferable to disabling translation permanently. Example:

```bat
JITMEM 256 128
GAME.EXE
JITMEM DEFAULT
```

Use the game's actual executable. This is a valid command sequence, not a universal optimum. The PM32 cap is part of the total arena, not extra PSRAM. The next allocation can be smaller than the configured amount due to available contiguous memory. See [JIT cache and memory control](JIT-Cache).

For ordinary workloads keep `EMM=OFF`; the optional EMS card is intended for EMS-dependent software such as TIM2. It adds memory-access overhead and reserves 2 MiB when at least 4 MiB PSRAM is detected. Compare otherwise identical builds before quantifying its cost on a current release. See [EMS / LTEMM setup](DOS-Compatibility#expanded-memory-ems--ltemm).

## Separate performance from diagnostics

For comparable production-speed runs keep logging, PC sampling and workload tracing off. Build a separate diagnostic image when investigating a regression. Keep its exact ELF and map: SRAM placement and timing can differ from the control build. Use `XLAT_LOG` for translator records; `AUDIO_TRACE` requires it, and cannot be combined with PC_SAMPLE. Stream tracing is intentionally slow and must not be used as a performance baseline.

A warm resident JIT cache is not a persistent on-disk cache. Reboot or follow a defined arena reset procedure when comparing cold runs. The current source documentation describes SD persistence as planned work.

## Interpret the results

A change that improves CPUTEST but worsens CheckIt or actual gameplay is a tradeoff, not an unqualified improvement. A code-cache hit, lower compile time or faster hot chain does not prove end-to-end acceleration. Timing resolution and guest IRQ delivery can affect synthetic scores; keep the benchmark version unchanged. For real-time tests report audio glitches, dropped frames, hangs and input behavior alongside speed.

Sources: [JIT design and experiments](https://github.com/DnCraptor/murm386/blob/main/docs/FDOS-JIT-architecture.md), [PM32 architecture](https://github.com/DnCraptor/murm386/blob/main/docs/FDOS-PM32-architecture.md), [JITMEM documentation](https://github.com/DnCraptor/murm386/blob/main/tools/jitmem/README.md), [build switches](https://github.com/DnCraptor/murm386/blob/main/CMakeLists.txt). See [Benchmarks](Benchmarks), [CMake reference](CMake-Reference), [UAT guide](UAT-Guide).
