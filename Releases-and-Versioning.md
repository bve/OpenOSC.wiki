## Current versions

[Latest stable release](https://github.com/bve/OpenOSC/releases/latest) · [All releases and pre-releases](https://github.com/bve/OpenOSC/releases) · [[Updating]]

| Feature | [Stable v0.23.18](https://github.com/bve/OpenOSC/releases/tag/v0.23.18) | [Pre-release v0.23.31](https://github.com/bve/OpenOSC/releases/tag/v0.23.31) |
| --- | --- | --- |
| Interface | Earlier menus | Reorganized menus with a key guide and contextual shortcuts |
| Language choices | English and six bilingual variants per model | English and twelve bilingual variants per model |
| Wireless Module | ESP32-C3 ZIP | Separate ESP32-C3 and ESP32-S3 ZIPs |
| Scope | FFT, persistence and color density | Also FFT waterfall, Phosphor and Phosphor soft |
| Decoders | Includes CAN FD, Modbus RTU, IR and MDIO | Also MAVLink, SBUS, CRSF, DShot, DCF77, SDI-12, SWD and SMBus |
| Multimeter | CSV logs and session trends | Also current-loop scaling, a CSV viewer and on-device log management |

The wiki follows v0.23.31. For details of the changes since stable, see the [full comparison](https://github.com/bve/OpenOSC/compare/v0.23.18...v0.23.31). You can skip intermediate versions. Check the target release notes for Recovery requirements and hardware test coverage.

## Version numbers

The [VERSION file](https://github.com/bve/OpenOSC/blob/main/VERSION) contains `MAJOR.MINOR.PATCH`. Git tags add a leading `v`. Look for the **Pre-release** label on GitHub to distinguish test builds. A patch version can include new functions.

## What a release contains

For v0.23.31, pick the file for your instrument or module from the seven downloads below. GitHub also offers source archives.

| File | Purpose |
| --- | --- |
| `OpenOSC-Recovery-ZT703S-vX.Y.Z.ZTK` | ZT703S Recovery |
| `OpenOSC-Firmware-ZT703S-vX.Y.Z.OSC` | ZT703S application in English |
| `OpenOSC-Recovery-ZT706S-vX.Y.Z.ZTK` | ZT706S Recovery |
| `OpenOSC-Firmware-ZT706S-vX.Y.Z.OSC` | ZT706S application in English |
| `OpenOSC-Localized-Firmware-vX.Y.Z.zip` | Both models. Extract one [bilingual application](https://github.com/bve/OpenOSC/wiki/Updating#choose-a-language). |
| `OpenOSC-ESP32-C3-vX.Y.Z.zip` | ESP32-C3 SuperMini Wireless Module |
| `OpenOSC-ESP32-S3-vX.Y.Z.zip` | ESP32-S3 SuperMini Wireless Module |

Each module ZIP contains a USB installer and two separate images for updating its application and Recovery over Wi-Fi. [Wireless Module instructions](https://github.com/bve/OpenOSC/wiki/Mod-ESP32-C3-Wireless-Module#update-the-module-over-wi-fi)

## Compatibility

A normal application update preserves your files. A localized package may require a newer Recovery. See [[Installation]] for the factory updater and [[Updating]] for fonts, downgrade considerations and USB SCPI updates.

## Making a release (maintainers)

1. Set `VERSION`, commit the release sources and run the checks in [[Building]].
2. Run `python3 scripts/build_firmware.py --panel`. Verify the files against `SHA256SUMS`. Check that both modules include the Panel bundle in the USB and application images.
3. Tag the tested commit, attach the versioned assets and record the actual test coverage and SHA-256 values. Mark experimental builds as pre-releases.
