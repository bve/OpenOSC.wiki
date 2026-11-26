## Current versions

- [0.21.19](https://github.com/bve/OpenOSC/releases/tag/v0.21.19) is the latest stable release.
- [0.22.2 pre-release](https://github.com/bve/OpenOSC/releases/tag/v0.22.2) is available for testing and is listed separately on the Releases page. See the version labels in the [menu map](https://github.com/bve/OpenOSC/wiki/Menu-Map).

## Version numbers

`MAJOR.MINOR.PATCH`, stored in `VERSION`.

- **MINOR** for new features (for example protocol decoders in 0.10.0).
- **PATCH** for fixes and small improvements.
- The project is pre-1.0: settings stay compatible, but behavior may still change between minor versions.

## What a release contains

Every release is a GitHub release `vX.Y.Z` with exactly four files:

| File | For |
| --- | --- |
| `OpenOSC-Recovery-ZT703S.ZTK` | Recovery, ZT703S |
| `OpenOSC-Firmware-ZT703S.OSC` | Firmware, ZT703S |
| `OpenOSC-Recovery-ZT706S.ZTK` | Recovery, ZT706S |
| `OpenOSC-Firmware-ZT706S.OSC` | Firmware, ZT706S |

The release notes list what is new, whether Recovery changed (and whether updating it is required), known issues and the SHA-256 of every file.

## Compatibility

- New firmware reads settings files from earlier versions and uses defaults for missing options. Before downgrading to a version earlier than 0.22.0, save the USB controller setting as **Enabled** or **Disabled**. [Downgrade instructions](https://github.com/bve/OpenOSC/wiki/Updating#settings-are-kept)
- Recovery and firmware are versioned together, but a firmware release usually works with the previous Recovery; the release notes say when it does not.

## Making a release (maintainers)

1. Update `VERSION` and commit `Release X.Y.Z`.
2. Clean build of all four environments: `pio run -t clean && pio run`.
3. Check the four files and compute SHA-256.
4. Push, then create the pre-release `vX.Y.Z` with the four files and the notes.
