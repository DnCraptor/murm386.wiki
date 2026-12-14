# Game and application compatibility

This is a record of observed tests, not a promise of complete compatibility. Test results belong to the executable, firmware and configuration used for that run. A successful launch, a completed test session and a fully played game are different levels of evidence.

## Documented hardware observations

| Application | Observation | Scope |
| --- | --- | --- |
| Prince (Prince of Persia) | Run and exited | Historical hardware JIT test, log `085610`, 28 Nov 2026 |
| Wolf3D | Run and exited; loading-music dropout reported absent | Same historical run; causality not established |
| Doom | Run and exited | Same historical run; no complete-playthrough claim |
| DOS Navigator | Reported to start, print a few lines and hang | User report, 6 Dec 2026; exact firmware not recorded; retest needed |

The first three observations are recorded in the [JIT architecture notes](https://github.com/DnCraptor/murm386/blob/main/docs/FDOS-JIT-architecture.md) (search for `085610`). They are not new tests of 1.38. The DOS Navigator observation is a project UAT report; no specific cause or current status has been established here.

## Retest queue

The following are useful coverage targets, not published pass/fail claims: X-COM: UFO Defense, Duke Nukem 3D, FastDoom, Wolf8086, Lode Runner, Dungeon Keeper, King's Bounty and DOS Navigator. Test the exact original executable separately from native ARM ports, patches and enhanced editions.

## How to report a result

Use a consistent test record in a [GitHub issue](https://github.com/DnCraptor/murm386/issues):

```text
Application / exact version:
Executable / command line:
Firmware UF2 filename / commit:
Board / PSRAM size:
RP2350 / PSRAM / flash clocks and voltage:
Video profile / physical output:
Native or guest DOS:
JIT options / cold or warm cache:
Sound device / physical audio output:
Input device:
Steps / expected result / observed result:
Status: PASS / PARTIAL / FAIL / NOT TESTED
Evidence: screenshot, recording, log (if available)
```

Use PASS only for the explicitly described scenario. Check keyboard and mouse, graphics, music and digital audio, loading/saving and clean exit independently. For an intermittent problem record its frequency and whether a cold start changes it. Avoid posting copyrighted game binaries or complete proprietary disk images.

See [DOS compatibility](DOS-Compatibility), [Benchmarks](Benchmarks) and [Troubleshooting](Troubleshooting).

See [UAT guide](UAT-Guide) for regression coverage and [Guest PC hardware reference](PC-Hardware-Reference) for guest sound setup values.
