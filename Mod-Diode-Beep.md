> [!WARNING]
> Hardware mods mean opening the device and soldering. You do them entirely at your own risk: a mistake can damage the device for good. See [[Hardware Mods]].

Many users have asked for a beep in diode mode. The diode test and the beeper run inside the multimeter chip, which has its own firmware and settings. OpenOSC only selects the function and shows the result, and no command is known that turns the beep on in diode mode ([#49](https://github.com/bve/OpenOSC/issues/49), [#74](https://github.com/bve/OpenOSC/issues/74)). Changing the firmware of the multimeter chip itself can enable it.

> [!NOTE]
> **Work in progress.** The steps for this mod will be added here.

## What OpenOSC supports

- When the multimeter chip reports diode mode with the beeper, OpenOSC shows the diode and the speaker signs together.
- It is the same diode function as before: REL, statistics, HOLD, CSV logging and SCPI (`FUNC?` answers `DIOD`) work as usual.

Changing the multimeter chip's firmware can also change its calibration. Save the readings of a few known references before the mod to compare them afterwards. If something does not work after this mod, please [open an issue](https://github.com/bve/OpenOSC/issues/new/choose).
