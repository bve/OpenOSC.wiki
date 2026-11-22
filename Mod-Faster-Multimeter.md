> [!WARNING]
> Hardware mods mean opening the device and soldering. You do them entirely at your own risk: a mistake can damage the device for good. See [[Hardware Mods]].

The multimeter chip runs from a 4 MHz crystal, and its own firmware sets how fast it measures. Readings, especially in resistance mode, therefore come slowly, and OpenOSC can only show each reading as it arrives ([#74](https://github.com/bve/OpenOSC/issues/74)). This mod replaces the crystal with an 8 MHz one and adapts the firmware of the multimeter chip to the new clock, to get readings faster.

> [!NOTE]
> **Work in progress.** The steps and the results will be added here.

The crystal change alone is not enough: the firmware of the multimeter chip has to be changed to match the new clock. As with the diode beep mod, check the readings against known references before and after the mod. If something does not work after this mod, please [open an issue](https://github.com/bve/OpenOSC/issues/new/choose).
