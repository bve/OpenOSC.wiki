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

## Beep in diode mode

Many users have asked for a beep in diode mode. The diode test and the beeper run inside the multimeter chip, which has its own firmware and settings. OpenOSC only selects the function and shows the result, and no command is known that turns the beep on in diode mode ([#49](https://github.com/bve/OpenOSC/issues/49), [#74](https://github.com/bve/OpenOSC/issues/74)). Changing the firmware of the multimeter chip itself can enable it.

> [!NOTE]
> **Work in progress.** The steps for this mod will be added here.

### What OpenOSC supports

- When the multimeter chip reports diode mode with the beeper, OpenOSC shows the diode and the speaker signs together.
- It is the same diode function as before: REL, statistics, HOLD, CSV logging and SCPI (`FUNC?` answers `DIOD`) work as usual.

Changing the multimeter chip's firmware can also change its calibration. Save the readings of a few known references before the mod to compare them afterwards. If something does not work after this mod, please [open an issue](https://github.com/bve/OpenOSC/issues/new/choose).

## Faster multimeter: 8 MHz crystal for the multimeter chip

The multimeter chip runs from a 4 MHz crystal, and its own firmware sets how fast it measures. Readings, especially in resistance mode, therefore come slowly, and OpenOSC can only show each reading as it arrives ([#74](https://github.com/bve/OpenOSC/issues/74)). This mod replaces the crystal with an 8 MHz one and adapts the firmware of the multimeter chip to the new clock, to get readings faster.

> [!NOTE]
> **Work in progress.** The steps and the results will be added here.

The crystal change alone is not enough: the firmware of the multimeter chip has to be changed to match the new clock. As with the diode beep mod, check the readings against known references before and after the mod. If something does not work after this mod, please [open an issue](https://github.com/bve/OpenOSC/issues/new/choose).

## Charger chip for 4.2 V

The battery charger chip in the device charges the battery to 4.35 V. That end voltage suits high-voltage Li-ion cells; a standard Li-ion cell is made for 4.2 V. Charging a standard cell to 4.35 V shortens its life and is less safe. This mod replaces the charger chip with one that ends the charge at 4.2 V.

> [!NOTE]
> **Work in progress.** The replacement chip and the steps will be added here.

- The firmware needs no change for this mod. The battery indicator already counts 4.20 V as 100 % (**Settings → Display → Battery**).
- Until the mod is done, avoid leaving the device on the charger for long after it is full.

## FPGA and fast LVDS ADC on an add-on board

The most complex mod. The oscilloscope samples with one dual-channel 8-bit ADC, the MXT2088, on a parallel bus that the microcontroller reads by DMA: up to 100, 140 or 90 MS/s per channel depending on the [[performance profile|Performance Profiles]], and up to 280 MS/s on CH1 with interleave. This mod replaces the MXT2088 with a fast ADC with an LVDS interface and an FPGA on an add-on board. The FPGA takes the samples from the ADC, can buffer and trigger on them at full speed, and passes the records to the microcontroller.

> [!NOTE]
> **Early stage.** This mod is being designed. The board, the firmware changes and the results will be described here.

It needs changes to the device hardware, a new board and its FPGA design, and a new capture path in OpenOSC.
