# Diagnostic messages and codes

This reference describes main v1.38. Report the exact firmware filename and preserve the matching ELF/MAP; codes and source addresses can differ between builds. See [Troubleshooting](Troubleshooting) for the recovery workflow.

## Boot and configuration errors

| Screen or message | Meaning |
| --- | --- |
| Safe Setup / Could not read configuration | Configuration directory creation or safe loading failed |
| PSRAM Error / QSPI PSRAM not detected | Direct-memory build cannot start without detected PSRAM; use a suitable paging build or diagnose the memory |
| SD Card Error / SD card not found or not ready | FatFS returned FR_NOT_READY; firmware waits for card and restarts |
| SD Card Error / SD card has no supported filesystem | FR_NO_FILESYSTEM; back up data before preparing a supported FAT filesystem |
| SD Card Error / Failed to mount SD card | Other FatFS failure; record the displayed numeric code |
| Directory Error | Firmware could not create its data/configuration directories |
| Missing BIOS | Selected external BIOS file could not be loaded |

The PSRAM screen mentions a 4 MB requirement; this is not a precise capacity test. `init_hardware()` initially treats a probe below 1 MiB as missing and includes retry and fallback paths. Record detected size, frequency, board and exact error rather than inferring a defective chip from the screen alone. See [src/main.c](https://github.com/DnCraptor/murm386/blob/main/src/main.c).

## Native fault / hang screen

Build with `DIAG_ENABLED=ON` for the core0 diagnostic catcher. It can report a fault, stack-limit event or a foreground loop that stops reaching `pc_step()` while the alarm interrupt still runs. This does not guarantee that every lockup produces a screen.

| Field | Interpretation |
| --- | --- |
| PC / LR / xPSR | Saved ARM instruction address, return address and program status |
| R0–R3 / R12 | Saved argument/scratch registers |
| CFSR / HFSR | Configurable and HardFault status |
| MMFAR / BFAR | Fault address registers; interpret only with corresponding validity bits |
| STACK OVERFLOW – MSPLIM hit | CFSR STKOF bit 20 set |
| stack unused | Stack watermark, not the current free heap |
| last_int_call / heartbeat | Last recorded interrupt call and progress counter |

Resolve firmware PC/LR using the *matching* ELF, for example:

```sh
arm-none-eabi-addr2line -a -f -C -i -e firmware.elf 0x10012345
```

The address is illustrative. A native child or generated JIT code address may not resolve to a static firmware function. For those cases include the child ELF, JIT logs and memory map as applicable. A fault address identifies the execution location, not necessarily the root cause. Source: [diag.c](https://github.com/DnCraptor/murm386/blob/main/src/diag.c).

## EXT VGA errors

The HOST displays `RPC XX, reason N, wire N`. RPC is hexadecimal; reason and wire are decimal. They are separate namespaces.

| Reason | Meaning |
| --- | --- |
| 1 | Timeout |
| 2 | Session failure |
| 3 | Local OSD backup restore failure |

| RPC | Operation |
| --- | --- |
| 00 | GET_INFO |
| 10 / 11 | VGA I/O byte read / write |
| 12 / 13 | VBE word read / write |
| 14 / 15 | VGA aperture read / write |
| 16 / 17 | VGA aperture 16/32-bit write |
| 18 / 19 | Physical VRAM read / write |
| 1A | OSD scanout selection |

The HOST transport error is reported separately from RPC response status.

| Wire error | Stage in `ext_wire_host_tx()` |
| --- | --- |
| 0 | Success |
| 1 | Invalid request or transmission failure |
| 2 | Response sync missing or wrong |
| 3 | Response status/length reception or invalid length |
| 4 | Response body/CRC reception or RX completion failure |
| 5 | Response CRC mismatch |
| 6 | Non-OK wire status from SLAVE (e.g. BAD_CRC or REJECT) |
| 7 | Response RPC envelope/correlation or unexpected payload failure |

Wire status values inside a response (OK=0, BAD_CRC=1, REJECT=2) are not the HOST diagnostic stage numbers.

Logical RPC status (not the wire diagnostic field): 0 OK, 1 BAD_FRAME, 2 NO_FUNCTION, 3 BAD_LENGTH, 4 BAD_ARGUMENT, 5 REPLY_REQUIRED, 6 NO_SPACE. A lost response does not establish whether an operation executed; do not blindly replay it.

Example: `RPC 11, reason 2, wire 6` identifies a VGA I/O byte write and session failure, with a non-OK wire status returned by SLAVE. It does not identify a bad GPIO by itself.

Sources: [ext_host_client.h](https://github.com/DnCraptor/murm386/blob/main/coprocessor/ext_host_client.h), [ext_wire.c](https://github.com/DnCraptor/murm386/blob/main/coprocessor/ext_wire.c), [EXT RPC](https://github.com/DnCraptor/murm386/blob/main/coprocessor/EXT_RPC.md).

## SLAVE startup LED

With `SLAVE_PSRAM=ON`, the PSRAM POST signals once: six rapid blinks indicate a usable VRAM tail; a three-second light indicates the optional tail is unavailable. Startup can continue using SRAM only. C0 additionally retries at a 33 MHz cap and may emit a second group of slower blinks after a pause:

| C0 result | Additional blinks | Meaning |
| --- | --- | --- |
| Success | 1 | Full PSRAM test passed after reduced-clock retry |
| Failure | 1 | No usable size detected and KGD not 5Dh |
| Failure | 2 | KGD 5Dh but no usable size detected |
| Failure | 3 | Size detected but full-device POST failed |
| Failure | 4 | PSRAM POST passed but VRAM-tail integration failed |

KGD 5Dh is an APS6404-compatible indication, not a universal PSRAM ID. An initial six-blink success without an extra group indicates the ordinary path passed. The one-time POST signal must not be confused with continuously repeated fatal blink groups:

| Repeated count | Fatal check |
| --- | --- |
| 1 | System clock setup |
| 2 | SRAM VRAM size or memory test |
| 3 | HSTX initialization/start |
| 4 | VGA state self-test |
| 5 | Demo/text mode or scanout setup |
| 6 | Demo VRAM assertions |
| 7 | SVGA RPC self-test |
| 8 | EXT transport initialization |

Source: [svga_main.c](https://github.com/DnCraptor/murm386/blob/main/coprocessor/svga_main.c). Normal link/activity LED signaling is separate.

## Reporting reproducible failures

Include board profile, chip package, actual memory size, firmware filename, build flags, clocks, output backend, application version, precise reproduction steps, and last known working revision. Include a photo of the complete diagnostic screen and logs, not just the final code. For JIT regressions compare the interpreter and JIT configurations with identical workloads; see [Benchmarks](Benchmarks) and [JIT cache](JIT-Cache). For WINN-specific traces see [WINN guide](WINN-Guide).
