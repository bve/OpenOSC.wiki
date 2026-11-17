## Version numbers

`MAJOR.MINOR.PATCH`, stored in `VERSION`.

- **MINOR** for new features (for example protocol decoders in 0.10.0).
- **PATCH** for fixes and small improvements.
- The project is pre-1.0: settings stay compatible, but behavior may still change between minor versions.

## What a release contains

Every release is a GitHub **pre-release** `vX.Y.Z` with exactly four files:

| File | For |
| --- | --- |
| `OpenOSC-Recovery-ZT703S.ZTK` | Recovery, ZT703S |
| `OpenOSC-Firmware-ZT703S.OSC` | Firmware, ZT703S |
| `OpenOSC-Recovery-ZT706S.ZTK` | Recovery, ZT706S |
| `OpenOSC-Firmware-ZT706S.OSC` | Firmware, ZT706S |

The release notes list what is new, whether Recovery changed (and whether updating it is required), known issues and the SHA-256 of every file.

## Compatibility

- Settings files from earlier versions are read; new options get defaults.
- Recovery and firmware are versioned together, but a firmware release usually works with the previous Recovery; the release notes say when it does not.

## Making a release (maintainers)

1. Update `VERSION` and commit `Release X.Y.Z`.
2. Clean build of all four environments: `pio run -t clean && pio run`.
3. Check the four files and compute SHA-256.
4. Push, then create the pre-release `vX.Y.Z` with the four files and the notes.
