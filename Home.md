**OpenOSC** is open-source firmware for the **ZT703S** and **ZT706S** handheld oscilloscope multimeters: an oscilloscope with protocol decoders, a multimeter, a signal generator, USB remote control and a small Recovery bootloader for safe updates.

> **OpenOSC is in active development.** The 0.22.11 preview was checked on a ZT703S and an ESP32-C3 SuperMini. The ZT706S release images were build-tested. The release notes list the checks.

> [!CAUTION]
> **The USB port is not isolated from the measurement inputs.** While the device is connected to a computer, the probe ground and the inputs are tied to the computer's USB ground. Measuring a circuit with another ground potential, such as mains-powered equipment, a car or anything not floating, can short that potential through the device and the computer: it can damage both and is dangerous. For such measurements, unplug the USB cable and run on battery, or use a USB isolator. Never measure mains voltages with the USB cable connected.

## Current versions

- **Stable** [0.21.19](https://github.com/bve/OpenOSC/releases/tag/v0.21.19) adds pulse width, runt and rise/fall triggers, on-device DMM session logging and exact free-space checks for waveform CSV. [Scope triggers](https://github.com/bve/OpenOSC/wiki/Oscilloscope#trigger) · [DMM logging](https://github.com/bve/OpenOSC/wiki/Multimeter#logging)
- **Preview** 0.22.11 adds composite video triggering, a decimal setting for the frequency counter, and multimeter function memory. It also improves the DMM display and live trend. [0.22.11 pre-release](https://github.com/bve/OpenOSC/releases/tag/v0.22.11) · [Update instructions](https://github.com/bve/OpenOSC/wiki/Updating)
- The 0.22 series also includes an optional [square grid](https://github.com/bve/OpenOSC/wiki/Oscilloscope#square-grid), [parallel SCPI control](https://github.com/bve/OpenOSC/wiki/SCPI-Reference#scope-multimeter-and-generator-together), gzip waveform exports, arbitrary waveform generation on both models and the [Wireless Module](https://github.com/bve/OpenOSC/wiki/Mod-ESP32-C3-Wireless-Module) with a built-in OpenOSC Panel.

## Getting started

New here? Read these in order.

1. [[Supported Devices]]: which models are supported and how they differ
2. [[Installation]]: Recovery, the boot block backup, the firmware
3. [[Controls]]: keys, panels and menus (used everywhere)
4. [[Updating]]: installing a new release later

OpenOSC 0.21.0 redesigns the [oscilloscope controls](https://github.com/bve/OpenOSC/wiki/Oscilloscope#keys). See [Scope shortcuts](https://github.com/bve/OpenOSC/wiki/Settings-Menu#scope-shortcuts) to choose how AUTO and the F2/F4 holds work.

In 0.21.7, the Trigger card's left and right arrows adjust pretrigger, and Back from the F4 cursor shortcut selects the first enabled cursor. [Trigger controls](https://github.com/bve/OpenOSC/wiki/Oscilloscope#trigger) · [Cursor controls](https://github.com/bve/OpenOSC/wiki/Oscilloscope#cursors)

[OpenOSC 0.21.10](https://github.com/bve/OpenOSC/releases/tag/v0.21.10) adds a [DC charge counter](https://github.com/bve/OpenOSC/wiki/Multimeter#dc-charge-counter), [uptime in Settings](https://github.com/bve/OpenOSC/wiki/Settings-Menu#uptime), and a [scope memory label](https://github.com/bve/OpenOSC/wiki/Oscilloscope#roll-mode-and-record-depth) that marks captures shorter than their budget. See the [desktop SCPI reference](https://github.com/bve/OpenOSC/wiki/SCPI-Reference#desktop-waveforms-and-measurements) for waveform, measurement, and file commands added in 0.21.9.

[OpenOSC 0.21.11](https://github.com/bve/OpenOSC/releases/tag/v0.21.11) adds range labels to the [multimeter bar graph](https://github.com/bve/OpenOSC/wiki/Multimeter), keeps the [record memory label](https://github.com/bve/OpenOSC/wiki/Oscilloscope#roll-mode-and-record-depth) at a fixed font size, and clarifies [Bode cutoff and notch markers](https://github.com/bve/OpenOSC/wiki/Bode-Analyzer#table-and-results).

[OpenOSC 0.21.18](https://github.com/bve/OpenOSC/releases/tag/v0.21.18) adds [RS-485 and DMX512 decoding](https://github.com/bve/OpenOSC/wiki/Protocol-Decoders#rs-485-and-dmx512) and [high-contrast menus](https://github.com/bve/OpenOSC/wiki/Settings-Menu#menu-contrast).

## Instruments

- [[Oscilloscope]]: channels, timebase, trigger, measurements, cursors, FFT, XY
- [[Protocol Decoders]] covers UART (TTL), RS-232, RS-485, DMX512, I²C, SPI, LIN, CAN and CAN FD
- [[Bode Analyzer]]: gain and phase of a circuit against frequency
- [[Multimeter]]: functions, Type K temperature, ranges, HOLD modes, REL, statistics
- [[Signal Generator]]: waveforms, frequency, output

## Device

- [[Menu Map]]: every menu and panel on one page, as a tree
- [[Settings Menu]]: every page of the Settings menu
- [[Calibration]]: oscilloscope zero and gain
- [[Screenshots and Captures]]: PNG screenshots, RAW/CSV waveforms, meter logs
- [[Files on the Device]]: the `/openosc` folder
- [[Performance Profiles]]: 200/100, 280/140 and 360/90
- [[Hardware Mods]]: a larger NOR flash, a 4.2 V charger, an FPGA with a fast ADC

## PC connection

- [[USB and Remote Mode]]: connecting to a computer
- [[Third-Party Applications]] for live control, logging and waveform files
- [[SCPI Reference]]: commands for scripts and PC software

## Help

- [[Recovery]]: the Recovery bootloader menu
- [[Troubleshooting]]: common problems and how to report a bug
- [[FAQ]]

## Contributors

- [[Contributing]] · [[Building]] · [[Architecture Overview]] · [[Source Layout]] · [[Memory and Flash Layout]] · [[Adding a Protocol Decoder]] · [[Releases and Versioning]]

## Support the project

See [[Support the project]] for donation links and ways to help with testing.

## Links

[Releases](https://github.com/bve/OpenOSC/releases) · [Discussions](https://github.com/bve/OpenOSC/discussions) · [Issues](https://github.com/bve/OpenOSC/issues/new/choose)
