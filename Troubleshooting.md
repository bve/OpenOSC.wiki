## The device does not start the firmware

Hold **F2** while switching on to open [[Recovery]], then install the firmware again ([[Updating]]). If Recovery opens by itself, no valid firmware is installed.

## The Recovery file disappears from the drive, but nothing is installed

Rename the file to `ZOYI-703S-FW-V143.ZTK` and copy it again. Some ZT703S units (Boot v1.0.15) install only files with this kind of name ([[Installation]]).

## "IMAGE REJECTED" in Recovery

The file is for the other model or damaged. Check the model in the file name and the SHA-256 from the release page.

## The computer does not see a USB drive

The storage appears as a USB drive in [[Recovery]]. The running firmware appears as a USB instrument ([[USB and Remote Mode]]).

## USB disconnects or is not detected

- Use the **200/100** [[profile|Performance Profiles]]; USB data does not work in the others.
- Connect directly to a computer port.
- After switching between oscilloscope and multimeter, reopen the connection.

## AUTO and F3 behave differently after updating to 0.21.0

A tap of AUTO starts Auto Setup by default. To return to the previous tap-to-reset and hold-to-auto behavior, choose **Classic** under **Settings → Display → Scope shortcuts**. The first F3 press selects the Trigger card; press it again to cycle the trigger mode. See [Oscilloscope keys](https://github.com/bve/OpenOSC/wiki/Oscilloscope#keys) for the full controls.

## Settings were lost after a reset

Settings are saved at an orderly power-off, restart or Recovery entry (*Saved at power-off* in Settings). Switch the device off with REL/Power before you remove the battery or reset it.

## Settings look wrong after editing a file

A file that cannot be read is renamed to `.bad`; settings then come from the previous version or the copy in `/openosc/SETCOPY/`. Compare it with the new file, fix it and use **Reload settings JSON** ([[Files on the Device]]). **Settings → Device → Restore settings** returns to defaults.

## "Factory calibration unavailable"

The unit's built-in calibration record could not be read. The oscilloscope then uses built-in zero and scale values, and its readings are approximate. Please report the unit in an issue, with the output of `SYST:CAL:FACT:FORM?` if you can.

## CH1 and CH2 read the same signal differently

The zero calibrations do not change the gain. Use [[Calibration]] → *Matching the two channels*.

## The oscilloscope zero is off

Run **Hardware zero** with both inputs grounded ([[Calibration]]). **Use factory zero** switches your corrections off.

## The multimeter shows NO VALUE, OVERLOAD or INVALID

See the reading states on the [[Multimeter]] page. `NO VALUE` during range changes is normal.

## The file system is damaged

[[Recovery]] → **CHECK / REPAIR FAT**. Format only as a last resort.

## FAT ERROR in Recovery, for example during BACKUP FACTORY BOOT

The file system on the storage needs a repair. In [[Recovery]], select **CHECK / REPAIR FAT**, choose the repair options it offers and confirm. Then select the action that failed, for example **BACKUP FACTORY BOOT**, again.

## Reporting a bug

Open a [bug report](https://github.com/bve/OpenOSC/issues/new/choose) with:

- the model and the version (**Settings → Device → About**);
- the [[profile|Performance Profiles]];
- what you did, what you expected and what happened;
- a screenshot (hold HOLD/SAVE), if the problem is on screen;
- for USB problems: operating system, PC software, hub or not.

Please do **not** attach your boot block backup; it contains your unit's calibration and is not needed.
