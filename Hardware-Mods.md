Changes to the device hardware that OpenOSC supports or that are being tested.

> [!WARNING]
> Hardware mods mean opening the device and soldering. You do them entirely at your own risk: a mistake can damage the device for good.

## Larger external NOR flash

The device keeps its files (settings, screenshots, captures, logs, calibration files) on a 16 MiB SPI NOR flash chip ([[Files on the Device]]). This chip can be replaced with a larger one.

> [!NOTE]
> **Work in progress.** I am testing a 64 MB version now. This section will be updated with the results.

### What OpenOSC supports

- At start-up, the firmware and Recovery read the chip's JEDEC ID and its SFDP table and take the size from them.
- Chips larger than 16 MiB are switched to 4-byte addressing.
- The chip needs 4 KiB sector erase. Without an SFDP table, the size is taken from the JEDEC ID, from 4 MiB up to 256 MiB.
- Supported manufacturers by JEDEC ID: `EF`, `C8`, `C2`, `20`, `1C` and `85`. A chip with another ID is refused with *UNSUPPORTED NOR ID OR GEOMETRY*.

### Before you replace the chip

- Copy everything you want to keep from the USB drive in [[Recovery]]: settings, your calibration files in `/openosc/CALIBRATION/`, the boot block backup in `/openosc/BACKUP/`, screenshots and captures. The new chip starts empty.
- The firmware, Recovery and the built-in calibration stay in the microcontroller's internal Flash, so the device still starts with a blank chip.

### After the replacement

1. Hold **F2** while switching on to open [[Recovery]].
2. Select **FORMAT EXTERNAL DISK** and confirm. The new FAT file system uses the whole chip.
3. Copy your files back over USB.
4. **Settings → Device → Storage** shows the new size.

If something does not work with a larger chip, please [open an issue](https://github.com/bve/OpenOSC/issues/new/choose) and name the chip and its JEDEC ID.
