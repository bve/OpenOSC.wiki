Recovery is OpenOSC's small second-stage bootloader. It installs firmware from the USB drive, gives access to the device's files and can repair the storage. It is independent of the main firmware, so it keeps working even when the firmware is missing or damaged.

## Opening Recovery

- It opens **automatically** when no valid firmware is installed.
- **Hold F2** while the device starts.
- From the firmware: **Settings → Files & USB → Recovery / USB files**, or `SYST:REC` over USB.

While Recovery runs, the storage is shown as a **USB drive** on a connected computer.

## Keys

**MENU** = OK, **F4** = back / cancel, arrows = navigation. Every confirmation starts on **CANCEL**: press ←/→ to select **CONFIRM**, then **MENU**.

## Menu

| Item | What it does |
| --- | --- |
| **UPDATE FIRMWARE** | Installs a `.OSC` (or a raw firmware `.bin`) from `/openosc/UPDATE/`. Model, CRC and image structure are checked **before** anything is erased |
| **VIEW CALIBRATION** | Shows the device's calibration data (read only), per channel, in decimal or hex, and its format |
| **BACKUP FACTORY BOOT** | Copies the protected boot block (first 128 KiB of internal Flash) to `/openosc/BACKUP/` and verifies the copy. See [[Installation]] |
| **CHECK / REPAIR FAT** | Checks the file system (read only) and offers a repair if needed |
| **START APPLICATION** | Starts the installed firmware |
| **POWER OFF** | Switches the device off |
| **FORMAT EXTERNAL DISK** | Creates a new empty file system. **All files are lost**, including settings and calibration files |

If the computer still has the drive mounted when you start an operation, Recovery asks **DISCONNECT USB DISK?** and detaches the drive itself; the cable can stay connected.

## Safety

- Recovery never writes to the protected boot block.
- A file for the other model is rejected with **IMAGE REJECTED**.
- If an update is interrupted (for example by a flat battery), Recovery still starts and the update can simply be repeated.
- A hardware watchdog restarts the device if Recovery itself hangs.
