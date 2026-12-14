# Video mode matrix

This is a source-level reference for the native BIOS in main, firmware 1.38. A listed mode is not necessarily hardware-qualified on every physical output. External BIOS ROMs can advertise a different set of modes.

## Legacy INT 10h modes

| Mode (hex) | Guest geometry | MCGA | EGA128/256 | VGA128 | VGA256 / EXT HOST |
| --- | --- | --- | --- | --- | --- |
| 00–01 | 40×25 text | Yes | Yes | Yes | Yes |
| 02–03 | 80×25 text | Yes | Yes | Yes | Yes |
| 04–05 | 320×200, 4 colors | Yes | Yes | Yes | Yes |
| 06 | 640×200, 2 colors | Yes | Yes | Yes | Yes |
| 07 | 80×25 monochrome text | Yes | Yes | Yes | Yes |
| 0D | 320×200, 16 colors | No | Yes | Yes | Yes |
| 0E | 640×200, 16 colors | No | Yes | Yes | Yes |
| 0F | 640×350 monochrome | No | Yes | Yes | Yes |
| 10 | 640×350 EGA | No | Yes | Yes | Yes |
| 11 | 640×480, 2 colors | Yes | No | Yes | Yes |
| 12 | 640×480, 16 colors | No | No | No | Yes |
| 13 | 320×200, 256 colors | Yes | No | Yes | Yes |

These are the profile checks in `video_profile_supports_mode()` and the native BIOS mode table. EGA256 is a runtime profile, not a separate `VIDEO_MODE=EGA256` CMake target. Mode X is programmed through VGA registers rather than a separate standard BIOS mode number. The table does not imply complete compatibility with arbitrary CRTC programming, split screens, scrolling or palette effects.

## Banked VBE 1.2

The native BIOS exposes VBE only for the VGA256 profile (including EXT HOST's logical SVGA profile). Query `INT 10h AX=4F00h` for the mode list and `AX=4F01h` for individual mode information.

| VBE mode | Logical geometry | Standalone PIO VGA | Standalone PIO digital | M2 HSTX VGA | M2 HSTX digital | EXT HOST |
| --- | --- | --- | --- | --- | --- | --- |
| 100h | 640×400×8 | Listed | Listed¹ | Listed | Listed | Listed |
| 101h | 640×480×8 | — | — | — | — | Listed |
| 102h | 800×600×4 planar | Listed | Listed | — | Listed | Conditional² |
| 103h | 800×600×8 | — | — | — | — | Conditional² |
| 10Dh | 320×200×15 RGB555 | Listed³ | Listed³ | Listed³ | Listed³ | — |
| 10Eh | 320×200×16 RGB565 | Listed³ | Listed³ | Listed³ | Listed³ | — |
| 10Fh | 320×200×24 RGB888 | Listed³ | Listed³ | Listed³ | Listed³ | — |

`Listed` means the BIOS includes the mode in its list, not that its scanout has been independently verified. `—` means the mode is not advertised by that build/output. The native BIOS mode selection explicitly excludes 102h on standalone HSTX analog output.

1. PIO HDMI's 100h renderer samples every second horizontal source pixel and repeats it in the physical output. Palette indices 252–255 are reserved for TMDS control in that renderer; this path is not pixel/color-exact 640×400 output.
2. EXT requires the SLAVE to advertise `EXT_CAP_800X600`. A digital-capable SLAVE can report it; an analog-only output cannot. The optional PSRAM VRAM tail is a separate capability.
3. These packed true-color entries exist in the standalone BIOS table. Do not infer complete scanout support for each driver from that table. Test actual pixels and colors; the EXT SLAVE explicitly excludes these modes.

The 256 KiB standalone backing store fits 640×400×8 (256,000 bytes) or 800×600×4 (240,000 bytes), but not 640×480×8 (307,200 bytes). The 512 KiB logical remote store also fits 800×600×8 (480,000 bytes). Capacity alone does not establish a mode's availability.

VBE uses bank switching (`4F05h`), with no advertised linear framebuffer. The implementation handles controller info, mode info, set/get mode and window control (`4F00h`, `4F01h`, `4F02h`, `4F03h`, `4F05h`); it is not a complete VBE 2/3 implementation.

## Physical timing and tests

Ordinary modes use a 640×480 physical raster; many 200-line modes double vertically into a centered 400-line area. The 350-line stretch setting changes the presentation, not guest VRAM geometry. For PIO 800×600 the 60/72 Hz selector chooses different timing; at 504 MHz the nominal 72 Hz path uses a 50.4 MHz pixel clock. HSTX uses its own integer-divider timing tables, so the setting's nominal refresh is not an exact measured monitor refresh.

To qualify a mode, record the BIOS mode and returned status, output backend, actual monitor timing, test image (including borders, palette extremes and bank crossings), and behavior after opening/closing the OSD. Test both digital output with audio and without audio where applicable. A successful mode-set return is not enough.

Sources: [native BIOS mode tables](https://github.com/DnCraptor/murm386/blob/main/src/bios/bios_10h.c), [video profiles](https://github.com/DnCraptor/murm386/blob/main/src/video_profile.c), [PIO VGA](https://github.com/DnCraptor/murm386/blob/main/drivers/vga/vga_hw.c), [PIO HDMI](https://github.com/DnCraptor/murm386/blob/main/drivers/hdmi/hdmi.c), [HSTX timings](https://github.com/DnCraptor/murm386/blob/main/drivers/hdmi-hstx/hstx_video.c), [EXT RPC](https://github.com/DnCraptor/murm386/blob/main/coprocessor/EXT_RPC.md).

See [Video modes](Video-Modes), [Board pinouts](Board-Pinouts), [UAT guide](UAT-Guide).
