# User acceptance testing (UAT)

Use this checklist when testing a new build or regression fix. It is a proposed reporting procedure, not a statement that the listed scenarios pass on current hardware. Apply only the tests relevant to the build's board, features and changed code.

## Identify the target

Record the complete UF2 filename and source revision (when known), board/profile, MCU package, PSRAM size, actual runtime clocks and voltage, firmware settings, video cable/output and audio backend. Distinguish native FreeDOS from an external BIOS/guest DOS. Record whether settings were retained or reset.

## Regression checklist

| Area | Test | Evidence / acceptance criterion |
| --- | --- | --- |
| Boot | Cold power-on, reset, SD present/missing | Stable boot or expected diagnostic; no reset loop |
| Settings | Win+F11, Save & Reset, Safe Setup via Delete | Correct persisted settings and usable boot output |
| Storage | FDD swap; ATA image attach; CD change; reboot | Correct media, expected reboot behavior, read/write verification on disposable data |
| USB | HOST HID; DEVICE export; eject/disconnect; no-host timeout | Correct media exposed; return to HOST without corrupting test data |
| Video | Text, CGA/EGA/VGA, advertised VBE modes | Expected geometry, color, borders, OSD restore, no sync loss |
| Input | Keyboard, mouse, joystick when supported | Correct keys, release, motion, buttons; no stuck input |
| Audio | PC speaker, FM, SB16 PCM, MIDI and configured alternatives | Correct resource setup, clean sustained playback, no unexplained interruptions |
| DOS | Shell PATH, batch files, child execution, exit | Expected result and return status; no shell corruption |
| JIT | RM16 and PM32 workloads; JITMEM changes | Correct output and repeatable timing; no stale execution or hang |
| Native apps | ELF/EZ or supplied COM/EXE native tools; exit/relaunch | Imports resolve, return to shell, resources reclaimed |
| FDC / WINN | Relevant actions with matching component versions | Correct file operations, display, input, child return |
| EXT | Matching HOST/SLAVE boot, text/graphics, OSD, reconnect | Document negotiated link and output; no silent stale state |

USB export and disk-write testing should use expendable media or a backup. Do not use an irreplaceable original image for a destructive test. Test advertised modes only for the target; use the [video mode matrix](Video-Mode-Matrix) and report unexpected advertised or rejected modes separately.

For EXT, record both firmware filenames, wiring and detected capabilities. A successful link reconnect is not proof that remote guest VRAM has been restored. Follow the documented reset/recovery policy rather than assuming the previous screen is recoverable.

## Status vocabulary

- PASS: the stated scenario completed with the expected result.
- PARTIAL: some steps worked; describe the unsupported or failing behavior.
- FAIL: the expected result was not achieved, or a regression occurred.
- NOT TESTED: no evidence for that scenario in this run.

Record launch, sustained gameplay/use, save/load and clean exit separately. A successful startup does not establish a full-game pass. A host-side unit test is not an on-device UAT result.

## Copyable issue template

```text
Title: [board / version] short symptom
Firmware UF2 / commit:
Previous known-working build:
Board / MCU / PSRAM:
Actual CPU / PSRAM / flash clocks / voltage:
Native or guest DOS / BIOS:
Video profile / physical output / monitor:
Guest sound device / port / IRQ / DMA / audio output:
JIT settings / JITMEM / cold or warm resident cache:
Program version / executable / command line:
Media / input devices:
Steps to reproduce:
Expected:
Observed:
Reproducibility (failures / attempts):
OSD or cursor still responsive? Audio or video still running?
Reset or power cycle required?
Status: PASS / PARTIAL / FAIL / NOT TESTED
Evidence: screenshot / video / log / matching ELF-MAP-DIS
```

Attach the smallest legal reproducer and relevant logs. Do not upload proprietary disk images, copyrighted game executables, credentials or unrelated personal files. When reporting a native crash, preserve the exact firmware ELF for address resolution. For EXT faults record the full RPC/reason/wire line, not just one number.

Submit a [GitHub issue](https://github.com/DnCraptor/murm386/issues) or the project's established UAT channel. See [Diagnostics reference](Diagnostics-Reference), [Troubleshooting](Troubleshooting), [Game compatibility](Game-Compatibility), [Benchmarks](Benchmarks).

The [community test reports](Community-Test-Reports) provide dated reproduction cases for a focused regression pass, including DVI, USB recovery, raw SD ordering, Lode Runner and ROM diagnostics.
