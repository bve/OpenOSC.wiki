## Current versions

- [0.21.19](https://github.com/bve/OpenOSC/releases/tag/v0.21.19) is the latest stable release.
- [0.22.10 pre-release](https://github.com/bve/OpenOSC/releases/tag/v0.22.10) is available for testing and is listed separately on the Releases page. See the version labels in the [menu map](https://github.com/bve/OpenOSC/wiki/Menu-Map).

## Version numbers

`MAJOR.MINOR.PATCH`, stored in `VERSION`.

- **MINOR** for new features (for example protocol decoders in 0.10.0).
- **PATCH** for fixes and small improvements.
- The project is pre-1.0: settings stay compatible, but behavior may still change between minor versions.

## What a release contains

GitHub releases are tagged `vX.Y.Z`. Releases that include the Wireless Module use versioned STM32 Recovery and firmware file names and ship three ESP32-C3 images.

| File | For |
| --- | --- |
| `OpenOSC-Recovery-ZT703S-vX.Y.Z.ZTK` | Recovery, ZT703S |
| `OpenOSC-Firmware-ZT703S-vX.Y.Z.OSC` | Firmware, ZT703S |
| `OpenOSC-Recovery-ZT706S-vX.Y.Z.ZTK` | Recovery, ZT706S |
| `OpenOSC-Firmware-ZT706S-vX.Y.Z.OSC` | Firmware, ZT706S |
| `esp32c3-addon-vX.Y.Z.bin` | ESP32-C3 full USB installer |
| `esp32c3-addon-app-vX.Y.Z.bin` | ESP32-C3 application update over Wi-Fi |
| `esp32c3-addon-recovery-vX.Y.Z.bin` | ESP32-C3 Recovery update over Wi-Fi |

Earlier releases use the four STM32 names without a version suffix. See the [Wireless Module guide](https://github.com/bve/OpenOSC/wiki/Mod-ESP32-C3-Wireless-Module) for the ESP32-C3 installation steps.

The release notes list what is new, whether Recovery changed (and whether updating it is required), known issues and the SHA-256 of every file.

## Compatibility

- New firmware reads settings files from earlier versions and uses defaults for missing options. Before downgrading to a version earlier than 0.22.0, save the USB controller setting as **Enabled** or **Disabled**. [Downgrade instructions](https://github.com/bve/OpenOSC/wiki/Updating#settings-are-kept)
- Recovery and firmware are versioned together, but a firmware release usually works with the previous Recovery; the release notes say when it does not.

## Making a release (maintainers)

1. Update `VERSION` and commit `Release X.Y.Z`.
2. Run `python3 scripts/build_firmware.py --panel` to build both instruments and the add-on with OpenOSC Panel. Put a compatible Panel checkout in `private/openosc-panel` and use Node.js 22.18 or later. [Panel build instructions](https://github.com/bve/OpenOSC/blob/v0.22.10/src/esp32c3/README.md#built-in-openosc-panel)
3. Check the seven files in `build/releases/vX.Y.Z/assets/` against the generated `SHA256SUMS`.
4. Push, then create the pre-release `vX.Y.Z` with the seven images, `SHA256SUMS` and the notes.
