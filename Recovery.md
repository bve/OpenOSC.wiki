Recovery is OpenOSC's small second-stage bootloader. It installs firmware from the USB drive, gives access to the device's files and can repair the storage. It is independent of the main firmware, so it keeps working even when the firmware is missing or damaged.

## Opening Recovery

- It opens **automatically** when no valid firmware is installed.
- **Hold F2** while the device starts.
- From the firmware: **Settings → Files & USB → Recovery / USB files**, or `SYST:REC` over USB.

While Recovery runs, the storage is shown as a **USB drive** on a connected computer.

Recovery and the application start with the standard dark Signal theme. The application can then load a [custom startup image](https://github.com/bve/OpenOSC/wiki/Files-on-the-Device#custom-startup-image).

## Keys

**MENU** takes the highlighted choice, **F4** goes back, and the arrows move the selection. **F2** takes the left choice and **F3** takes the right choice in a confirmation.

## Menu

<img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/recovery/menu.png" width="400" alt="Recovery main menu">

The bottom lines show the size of the device storage, whether the USB drive is available and where Recovery looks for firmware files.

| Item | What it does |
| --- | --- |
| **UPDATE FIRMWARE** | Installs a `.OSC` (or a raw firmware `.bin`) from `/openosc/UPDATE/`. Model, CRC and image structure are checked **before** anything is erased |
| **VIEW CALIBRATION** | Shows the device's calibration data (read only), per channel, in decimal or hex, and its format |
| **BACKUP FACTORY BOOT** | Copies the protected boot block (first 128 KiB of internal Flash) to `/openosc/BACKUP/` and verifies the copy. See [[Installation]] |
| **CHECK / REPAIR FAT** | Checks the file system (read only) and offers a repair if needed |
| **START APPLICATION** | Starts the installed firmware |
| **POWER OFF** | Switches the device off |
| **FORMAT EXTERNAL DISK** | Creates a new empty file system. **All files are lost**, including settings and calibration files |

If the computer still has the drive mounted when you start an operation, Recovery asks **DISCONNECT USB DISK?** and detaches the drive itself; the cable can stay connected. Wait for all transfers to finish and safely eject the drive on the computer before confirming. The drive reconnects when you return to the Recovery menu.

<img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/recovery/disconnect-usb.png" width="400" alt="DISCONNECT USB DISK? confirmation">

## Installing firmware step by step

1. Copy the `.OSC` file into `/openosc/UPDATE/` on the USB drive, safely eject the drive, then select **UPDATE FIRMWARE**. Recovery lists the files it found; ←/→ turn the pages when there are many.

   <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/recovery/select-firmware.png" width="400" alt="SELECT FIRMWARE file list">

2. Choose the file with ↑/↓ and press **MENU**. Recovery checks the file and shows its version, size and CRC32. Select **CONFIRM** with →, then press **MENU**.

   <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/recovery/install-confirm.png" width="400" alt="INSTALL FIRMWARE? confirmation with version, size and CRC32">

3. Recovery writes and verifies the firmware. At **DELETE UPDATE FILE?**, press **F2** to keep the file or **F3** to delete it. **MENU** takes the highlighted choice, initially **KEEP**.

   <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/recovery/delete-update-file.png" width="400" alt="DELETE UPDATE FILE? prompt with KEEP selected">

4. At **UPDATE COMPLETE. START APPLICATION?**, press **MENU** or **F3** to start the installed version. A deletion failure appears here as **CANNOT DELETE UPDATE FILE** with its FAT error code. Press **F2** to return to the menu.

An update started through USB SCPI keeps the file and launches the application automatically. See [[Updating]].

## Backing up the boot block

**BACKUP FACTORY BOOT** writes `/openosc/BACKUP/FACTORY_BOOT_08000000.bin` and a `.txt` file with its address, size and CRC32, then reads the copy back to verify it ([[Installation]]). After **BACKUP COMPLETE**, press **MENU** to return to the menu, where the USB drive appears again, and copy both files from `openosc/BACKUP/`. If a backup is already there, Recovery asks **REPLACE EXISTING FACTORY BACKUP?** first.

| Message | What to do |
| --- | --- |
| **FAT ERROR** (*FAT VOLUME OR DIRECTORIES NOT READY*) | Run **CHECK / REPAIR FAT**, apply the repair it offers, then select **BACKUP FACTORY BOOT** again |
| *NOT ENOUGH SPACE FOR BACKUP* | Free about 130 KiB on the USB drive and try again |
| *BACKUP WRITE FAILED*, *BACKUP READBACK FAILED* | Run **CHECK / REPAIR FAT** and try again; if it repeats, format the storage after saving your files |

## Checking and formatting the storage

**CHECK / REPAIR FAT** only reads the disk and shows a report. When it finds problems that it can fix, the bottom line offers **MENU = REPAIR OPTIONS**. Press **MENU**, choose the repair and confirm **REPAIR FAT?**. Use it whenever another Recovery action reports **FAT ERROR**, then repeat that action.

Recovery prepares `/openosc/UPDATE/` when the volume is usable. If the menu shows **UPDATE FOLDER ERROR**, run **CHECK / REPAIR FAT** before copying a package. The checker can restore a FAT copy when the intact copy passes validation and the differences are confined to erased pages at the ends of sectors.

<img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/recovery/fat-check.png" width="400" alt="FAT CHECK REPORT">

**REPAIR ON PC REQUIRED** means that the damage is ambiguous and needs a computer. In Recovery newer than v0.24.4, press **MENU** and confirm **ALLOW REPAIR ON PC?** to let the computer write to the drive. Copy your files first, then run `chkdsk X: /F` on Windows (with the letter of the drive) or `fsck.fat` on Linux. Eject the drive and select **CHECK / REPAIR FAT** again. Recovery checks the result and unlocks the drive when the file system is clean. Up to v0.24.4 the drive stays read-only for the computer: copy your files and use **FORMAT EXTERNAL DISK**.

**FORMAT EXTERNAL DISK** asks first. Every file on the storage is lost; the firmware and Recovery stay installed.

<img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/recovery/format-confirm.png" width="400" alt="FORMAT EXTERNAL DISK? confirmation">

### Storage journal

On a 16 MiB SPI NOR, **FORMAT EXTERNAL DISK** in current Recovery creates a 14 MiB FAT volume. The space outside FAT holds a rotating journal. OpenOSC can recover an interrupted 4 KiB block rewrite before mounting the volume. The factory updater still writes directly to FAT. Always eject the drive safely.

Installing an update preserves the existing volume. If you choose to reformat, update both the application and Recovery first and save your files, including user calibration. Format a protected volume in Recovery. Recovered duplicate directories can appear as `OSCRxxxx.DIR` when the factory bootloader has already recreated them.

## Safety

- Recovery never writes to the protected boot block.
- A file for the other model is rejected with **IMAGE REJECTED**.
- If an update is interrupted (for example by a flat battery), Recovery still starts and the update can simply be repeated.
- A hardware watchdog restarts the device if Recovery itself hangs.
