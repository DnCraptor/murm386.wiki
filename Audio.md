# Audio

There are two independent choices: the sound hardware visible to DOS software and the physical audio backend used by the RP2350. Configure both in **Win+F11**.

## Emulated sound devices

| Settings item | Guest device |
| --- | --- |
| PC Speaker | PC timer-driven speaker |
| AdLib | OPL-compatible FM audio |
| SoundBlaster | Sound Blaster-compatible audio |
| Roland MPU-401 | MIDI interface |
| Tandy Sound | Tandy-compatible sound |
| Covox | Disabled, Speech Thing (LPT2), Sound Master (220h), or Sound Master (240h) |
| Disney Sound Source (LPT1) | Disney Sound Source-compatible output |

Enable the devices needed by the DOS application. Exact game-specific I/O, IRQ and DMA settings should match the emulated hardware rather than the physical audio connector. An enabled device is not a guarantee that every software title or operating mode is supported.

## Physical audio output

| Option | Purpose |
| --- | --- |
| Autodetect | Automatic PWM/I2S selection where both are available |
| PWM | Board PWM audio output |
| I2S | External I2S DAC |
| HW AY-3-8910 | External hardware AY backend on supported pinouts |
| HW AY8930 | External hardware AY8930 backend on supported pinouts |
| HDMI | Digital audio through the M2 HSTX path |

Availability is build- and board-dependent. The hardware AY output shares the corresponding audio connector pins; it is not an extra independent I2S output. EXT HOST currently reports no local audio output in its settings.

Select a backend matching the connected hardware and reboot. In the normal settings menu a backend change writes boot markers immediately; Safe Setup defers marker changes until Save and Reset.

The marker names in `.config/386/<board variant>/` are `force_pwm`, `force_i2s`, `force_hway`, `force_hway8930` and, for HSTX builds, `force_hdmi_audio`. Only the selected forced backend should have its marker present. For digital video without HDMI audio, select a supported non-HDMI audio backend instead of assuming the VGA/HDMI menu controls sound.

## General MIDI

The `MIDI_GM_DLS` CMake option enables the General MIDI wavetable bank path in the no-paging configuration. MPU-401 is the guest MIDI interface. The wavetable bank occupies PSRAM, so it competes with other memory users. This page does not prescribe a particular bank or claim MIDI compatibility for every title.

Implementation: [settingsui.c](https://github.com/DnCraptor/murm386/blob/main/src/settingsui.c), [board_config.h](https://github.com/DnCraptor/murm386/blob/main/src/board_config.h), [audio driver](https://github.com/DnCraptor/murm386/tree/main/drivers/audio), [CMakeLists.txt](https://github.com/DnCraptor/murm386/blob/main/CMakeLists.txt).

See [Board pinouts](Board-Pinouts) for I2S, PWM and hardware AY assignments.

For DOS game setup values (ports, IRQ and DMA) and mutually exclusive devices, see [Guest PC hardware reference](PC-Hardware-Reference).
