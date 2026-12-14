# Board GPIO assignments

These are **RP2350 GPIO numbers**, not Pico header pin numbers or connector positions. They describe firmware assignments in main v1.38, not a schematic or an electrical specification. Before wiring, use the actual PCB schematic and confirm the hardware revision. Signals that share pins are alternative functions, not simultaneous interfaces.

## Core profiles and storage

| Profile | Video GPIO block | SD SCK / MOSI / MISO / CS | QMI PSRAM CS (RP2350A / B) |
| --- | --- | --- | --- |
| M1 | 6–13 | 2 / 3 / 4 / 5 | 19 / 47 |
| M2 | 12–19 | 6 / 7 / 4 / 5 | 8 / 47 |
| PC (PICO-PC carrier, A) | 12–19 | 6 / 7 / 4 / 22 | 8 / — |
| PC (Olimex RP2350pc, B) | 12–19 | 10 / 11 / 24 / 9 | — / 8 (47 fallback) |
| Z2 (RP2350-PiZero) | 32–39 | 30 / 31 / 40 / 43 | — / 47 |
| C2 (FRANK Core 2) | 12–19 | 6 / 7 / 4 / 5 | — / 47 |
| C0 (WeAct SLAVE only) | 12–19 | Not a standalone DOS storage profile | — / 0 |

QMI CS is the external memory chip select, not a general SPI pinout. The older M1 SPI-PSRAM macros (CS/SCK/MOSI/MISO = 18/19/20/21) are distinct from QMI. Do not infer a memory-package pin orientation from the GPIO table. C0 inherits M2 SLAVE transport definitions with explicit exceptions; it is an experimental board, not a production standalone M2 replacement.

## Input

| Profile | PS/2 keyboard CLK / DATA | PS/2 mouse CLK / DATA | NES CLK / DATA / LATCH |
| --- | --- | --- | --- |
| M1 | 0 / 1 | 14 / 15 (shared with pad) | 14 / 16 / 15 |
| M2 | 2 / 3 | 0 / 1 | 20 / 26 / 21 |
| PC carrier | 0 / 1 | 2 / 3 | 5 / 20 / 9 |
| PC RP2350pc | Disabled | Disabled | Disabled |
| Z2 | 2 / 3 | 0 / 1 | 4 / 6 / 7 |
| C2 | USB HID input | USB HID input | Not assigned |

The RP2350pc uses runtime package detection; the PS/2, NES and PWM paths are disabled on that variant. The M1 EXT HOST repurposes pins and does not retain normal audio/NES functions. GPIO assignments alone do not establish which physical ports or connectors are populated.

## Audio

| Profile | I2S DATA / BCLK / LRCLK | PWM right / left / beeper | Hardware AY latch / clock / data |
| --- | --- | --- | --- |
| M1 | 26 / 27 / 28 | 26 / 27 / 28 | 26 / 27 / 28 |
| M2 | 9 / 10 / 11 | 10 / 11 / 9 | 9 / 10 / 11 |
| PC carrier | — | 27 / 28 / — | 26 / 27 / 28 |
| PC RP2350pc | Not established | Disabled | Board wiring not established |
| Z2 | 10 / 11 / 12 | 10 / 11 / 12 | 10 / 11 / 12 |
| C2 | 9 / 10 / 11 | — | 9 / 10 / 11 (firmware assignment, not a separate populated port) |

I2S uses consecutive BCLK and LRCLK pins (see [audio_i2s.pio](https://github.com/DnCraptor/murm386/blob/main/drivers/audio/audio_i2s.pio)). The hardware AY path reuses the three-pin audio connection for its shift-register interface. Select one compatible output; see [Audio](Audio).

## Video output mapping

M1/M2/C2 define clock-first TMDS pairs. The M1/M2 board macros label them clock, D0, D1, D2 with negative GPIO first in each pair; M2 HSTX uses the same clock-first GPIO block. The PC PIO serializer explicitly exchanges red and green; Z2 uses data-first routing and different pair polarity. Do not wire PC or Z2 using an M2 pinout.

| Profile | Clock pair GPIOs | Data pair GPIOs, in increasing GPIO order |
| --- | --- | --- |
| M1 | 6/7 | 8/9, 10/11, 12/13 |
| M2 / C2 / C0 (SLAVE) | 12/13 | 14/15, 16/17, 18/19 |
| PC | 12/13 | 14/15, 16/17, 18/19 (red/green swap) |
| Z2 | 38/39 | 32/33, 34/35, 36/37 (different polarity/order) |

For the VGA renderer, where the hardware routes an analog resistor DAC, the eight GPIO offsets are blue bits 0/1, green bits 0/1, red bits 0/1, HSYNC, VSYNC. For example M2 uses 12–13 blue, 14–15 green, 16–17 red, 18 HSYNC, 19 VSYNC. This is not an HDMI connector pin-number mapping. C2 has no ordinary analog VGA DAC; forced VGA is a bench path.

## FRANK Core 2 master link (not EXT)

| GPIO | Function |
| --- | --- |
| 20–27 | Master to slave data |
| 28 / 29 | Forward clock / valid |
| 30–37 | Slave to master data |
| 38 / 39 | Return clock / valid |
| 40 / 41 / 42 | Frame sync / DB out / DB in |
| 46 | WS2812 LED |

These pins belong to the C2 interprocessor bus, not the experimental M1/M2 EXT service.

Source: [board_config.h](https://github.com/DnCraptor/murm386/blob/main/src/board_config.h), [HDMI definitions](https://github.com/DnCraptor/murm386/blob/main/drivers/hdmi/hdmi.h), [PIO HDMI serializer](https://github.com/DnCraptor/murm386/blob/main/drivers/hdmi/hdmi.c), [VGA driver](https://github.com/DnCraptor/murm386/blob/main/drivers/vga/vga_hw.c), [SLAVE build](https://github.com/DnCraptor/murm386/blob/main/coprocessor/slave.cmake).
