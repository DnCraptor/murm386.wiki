# Community test reports

Selected dated observations from the public project topic, August–December 2026. These are not new v1.38 hardware tests. The links identify the original reports, not redistributable game downloads. A maintainer's fix announcement is distinguished from an independent successful retest. Earlier experimental builds may no longer be distributed.

| Date | Scenario | Reported result / follow-up | Evidence |
| --- | --- | --- | --- |
| 16 Aug | Native Doom / Doom II | Maintainer reports Doom II runs with its WAD; no complete playthrough established. | [Report](https://t.me/ZX_MURMULATOR/285125/285141) |
| 6–11 Sep | USB Wi-Fi modem, DOSPPP/mTCP and ESP32 flasher | Maintainer reported Internet access and SNTP, PPP at 9600 baud, and later the built-in flasher on the tested ESP32 modem. No ESP8266 flasher test established. | [PPP](https://t.me/ZX_MURMULATOR/285125/288862), [SNTP](https://t.me/ZX_MURMULATOR/285125/288865), [flasher](https://t.me/ZX_MURMULATOR/285125/289967), [speed](https://t.me/ZX_MURMULATOR/285125/289973); [guide](WiFi-Modem) |
| 12–14 Sep | USB gamepads / Wolf3D | Partial button detection and calibration on some devices; one controller `FEED:2320` did not work in the reported setup. | [Buttons](https://t.me/ZX_MURMULATOR/285125/290201), [Wolf3D](https://t.me/ZX_MURMULATOR/285125/290333), [remaining issue](https://t.me/ZX_MURMULATOR/285125/290980) |
| 26 Nov | Raw SD with four ATA images, v1.27-2 | Card visible as C: with First but fourth HDD missing; with Last all four HDDs visible but card missing. Three HDD images suggested as workaround. | [Report](https://t.me/ZX_MURMULATOR/285125/305203), [reply](https://t.me/ZX_MURMULATOR/285125/305205) |
| 26 Nov | USB mouse on M1 | Maintainer reports USB mouse worked; powered OTG hub discussed for boards without peripheral VBUS. | [Mouse](https://t.me/ZX_MURMULATOR/285125/305048), [hub](https://t.me/ZX_MURMULATOR/285125/305053) |
| 1–2 Dec | DVI display with M2 HSTX v1.31 | Two DVI monitors blank while HDMI TV worked; old PIO driver reported successful on DVI. | [Failure](https://t.me/ZX_MURMULATOR/285125/306617), [PIO result](https://t.me/ZX_MURMULATOR/285125/307106) |
| 5 Dec | Lode Runner `LODE.COM`, v1.31-np-jit32-3 | Hang shortly after startup reproduced by maintainer. Fix announced in HSTX `-4`, XT speed advised; status-line fix announced in Z2 `-6`. Independent completion not established. | [Reproduction](https://t.me/ZX_MURMULATOR/285125/308182), [hang fix](https://t.me/ZX_MURMULATOR/285125/308198), [status line](https://t.me/ZX_MURMULATOR/285125/308224) |
| 5 Dec | ROM diagnostics | XT 0.330 MIPS requested for diagnostic run; IRQ test reported intermittent even when throttled. | [Test notes](https://t.me/ZX_MURMULATOR/285125/308222), [IRQ report](https://t.me/ZX_MURMULATOR/285125/308223) |
| 5 Dec | USB keyboard / Win+F10 | DEVICE role leaves USB keyboard unavailable; separate keyboard disconnect during ordinary HOST operation also reported. Do not conflate the two. | [HOST failure](https://t.me/ZX_MURMULATOR/285125/308201), [DEVICE behavior](https://t.me/ZX_MURMULATOR/285125/308245) |
| 9 Dec | WINN files added after live SD removal | New folder not visible after reinsertion/refresh; unsupported hot-removal workflow. | [Report](https://t.me/ZX_MURMULATOR/285125/309063), [reply](https://t.me/ZX_MURMULATOR/285125/309070) |
| 11 Dec | HSTX digital output, v1.32 | DVI success reported with audio selectable in setup; concern about losing picture after enabling audio led to Safe Setup feature. | [Success](https://t.me/ZX_MURMULATOR/285125/309646), [request](https://t.me/ZX_MURMULATOR/285125/309652) |
| 11 Dec | Safe Setup, v1.33 | PS/2 Delete confirmed by user; USB initialization timeout increased in subsequent build. | [PS/2](https://t.me/ZX_MURMULATOR/285125/309665), [USB change](https://t.me/ZX_MURMULATOR/285125/309676) |
| 11 Dec | X-COM: UFO adapted version | Early alpha announced, intro audio question and further GEOSCAPE update; not a completed compatibility test of the original x86 title. | [Alpha](https://t.me/ZX_MURMULATOR/285125/309664), [intro audio](https://t.me/ZX_MURMULATOR/285125/309685), [update](https://t.me/ZX_MURMULATOR/285125/309905) |

## What to retest

Prioritize real recurring support cases: raw SD plus three/four HDDs (First and Last), USB keyboard recovery with no host PC, physical DVI monitors with audio off/on and Safe Setup, Lode Runner at XT speed including its status line, and gamepad axes/buttons plus in-game calibration. Record results against an exact UF2 and board. For ROM diagnostics distinguish an individual test pass from a complete successful suite. For UFO distinguish original x86, adapted game and native components.

The discussion export contains text and attachment descriptions; missing videos, photos and binaries cannot establish additional test outcomes. For new reports, use [UAT guide](UAT-Guide) and [Game compatibility](Game-Compatibility).
