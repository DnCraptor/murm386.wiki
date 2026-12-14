# Benchmarks

Murm386 performance depends on the executed x86 instruction mix, JIT eligibility, memory layout, cache state and device activity. A single number cannot describe all DOS software.

## Recommended measurement suite

| Test | What to record |
| --- | --- |
| CheckIt 1.x | CPU DhS and reported CPS; exact program version |
| CheckIt 3.x | CPU DhS, BIOS and direct CPS; exact version |
| CPUTEST | Reported MIPS and XT rating |
| Norton SI | Stable score and peak score separately |
| XBENCH | Individual instruction/memory/control-flow subtests and their units |
| Real applications | Reproducible workload time or FPS, plus correct output and sound |

Do not compare DhS from CheckIt v1 directly with DhS from v3. These are benchmark-specific scores. Timer quantization and emulated PIT behavior can influence reported results. The JIT's internally counted instructions per microsecond are not equivalent to CPUTEST's displayed MIPS.

## Historical hardware measurements

The following values are transcribed from the project's [JIT architecture notes](https://github.com/DnCraptor/murm386/blob/main/docs/FDOS-JIT-architecture.md). They establish historical control points, not current release guarantees or a new hardware test.

| Hardware log ID | CheckIt v1 DhS | CheckIt v3 DhS | CPUTEST MIPS | Norton SI |
| --- | ---: | ---: | ---: | --- |
| `085610` (28 Nov 2026) | 1751 | 1637 | 15.10 | 11.4; spike to 71 |
| `114434` (29 Nov 2026) | 2396 | 2821 | 23.99 | peak 90.1 |
| `193706` (accepted HLE revision `42e3d43`) | 2396 | 2857 | 18.53 | peak 91.0 |

The first run used M2P2, VGA256/HSTX, 504 MHz, 1.6 V, P66 and NO_PAGING. The later records are 504 MHz hardware runs documented in sections 68–70; do not infer identical settings beyond the documented controls. The apparent change in CPUTEST was not attributed entirely to the HLE changes. Rejected experiments are documented in the source notes, not presented here as achieved release performance.

## Reproducible A/B protocol

1. Record the exact firmware name, commit, board, memory size, physical output, runtime settings and actual clocks. Keep `mips_limit=-` for maximum-throughput tests.
2. Hold the workload and DOS configuration fixed. For a JIT comparison change only the intended option (for example `XLAT` or `XLAT_PM32`); do not inadvertently change `XLAT_TRACES` as well.
3. Keep cold runs and warm resident JIT runs separate. Preserve original program files and record the reset/warm-up procedure. Persistent SD caching is not an established feature in this source revision.
4. For production speed measurements use `XLAT_LOG=OFF` and `PC_SAMPLE=OFF`; diagnostic builds may change timing and SRAM placement.
5. Repeat measurements and report the range or median as well as any peak. Keep screenshots and original logs.
6. Validate real workloads and output correctness. A faster score with a compatibility regression is not automatically a successful optimization.

`PIN_CLOCKS=ON` is available for controlled clock-scaling experiments where saved settings would otherwise override build clocks. This is a build option, not a general requirement.

For diagnostics see [Troubleshooting](Troubleshooting), [CPU and JIT](CPU-and-JIT) and the [build configuration](https://github.com/DnCraptor/murm386/blob/main/CMakeLists.txt).

See [Performance tuning](Performance-Tuning) and [UAT guide](UAT-Guide) for a practical test protocol.
