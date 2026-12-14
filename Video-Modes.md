# Video modes and physical output

Murm386 distinguishes between the **guest-visible adapter** (what DOS software sees) and the **physical video output** (what the monitor receives). A VGA-compatible guest program can run with HDMI output.

## Guest adapter profiles

| Profile | Guest VRAM | Paging cache in the paging memory model |
| --- | ---: | ---: |
| MCGA | 64 KiB | 192 KiB |
| EGA128 | 128 KiB | 128 KiB |
| EGA256 | 256 KiB | 40 KiB |
| VGA128 | 128 KiB | 128 KiB |
| VGA256 | 256 KiB | 40 KiB |

The runtime paging build allows these profiles to be selected in Win+F11. VGA256 is the standalone no-paging profile; the adapter setter fixes it in that build. VGA256 includes VBE 1.2 capabilities. The EXT HOST configuration has a separate 512 KiB SVGA adapter backed by the SLAVE.

A profile's VRAM size is not the physical output resolution. The available guest graphics modes depend on the adapter and driver.

## Choosing VGA or HDMI

- Hold **V** at startup to request VGA; hold **H** to request HDMI.
- In Settings, the VGA/HDMI row selects Autodetect, VGA or HDMI for the next boot. The choice is stored using `force_vga` or `force_dvi` in the per-board configuration directory. Autodetect removes these markers.
- A build with forced output may restrict runtime choices. The C2 profile defaults to HDMI unless forced to VGA in the build configuration.

In the normal settings menu the boot-output marker changes immediately, even though the physical output changes on reboot. Safe Setup saves the marker only when the changes are confirmed.

## HSTX versus PIO

The M2 HSTX configuration (`M2P2_HSTX_AUDIO`) requires the RP2350 Arm platform and a 504 MHz build clock. Other standalone video configurations use the PIO video drivers. HSTX HDMI audio is selected separately in the Audio output setting; choosing a digital video output does not by itself select HDMI audio.

The Stretch 350-line modes option controls stretching of the corresponding guest modes. The 800x600 refresh item offers 60 and 72 Hz where supported. EXT HOST has fixed SLAVE output settings and must not be treated as a standalone VGA256 build.

## Troubleshooting

For a monitor that loses sync, try the matching physical connector and boot override. Use Delete at startup to enter [Safe Setup](BIOS-Setup) and undo unsuitable saved settings. Do not infer an unsupported guest mode merely from the monitor's physical resolution.

Implementation: [video_profile.c](https://github.com/DnCraptor/murm386/blob/main/src/video_profile.c), [settingsui.c](https://github.com/DnCraptor/murm386/blob/main/src/settingsui.c), [VGA driver](https://github.com/DnCraptor/murm386/tree/main/drivers/vga), [HSTX driver](https://github.com/DnCraptor/murm386/tree/main/drivers/hdmi-hstx).

See [Board pinouts](Board-Pinouts) for GPIO blocks and board-specific routing differences.

For exact native BIOS availability by adapter and output (including VBE limitations), see [Video mode matrix](Video-Mode-Matrix).
