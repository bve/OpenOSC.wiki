Install the **Recovery** bootloader first, then install the **OpenOSC firmware** through Recovery. See [[Updating]] for the Recovery version to use on a device that already runs OpenOSC.

## What you need

- A ZT703S or ZT706S and a USB cable.
- The files for **your model** from a single [stable release](https://github.com/bve/OpenOSC/releases/latest) or [pre-release](https://github.com/bve/OpenOSC/releases). Get the manufacturer's stock update for your model in advance if you want the option of returning to it.

| Model | Step 1: Recovery | Step 2: firmware |
| --- | --- | --- |
| ZT703S | `OpenOSC-Recovery-ZT703S-vX.Y.Z.ZTK` | `OpenOSC-Firmware-ZT703S-vX.Y.Z.OSC` |
| ZT706S | `OpenOSC-Recovery-ZT706S-vX.Y.Z.ZTK` | `OpenOSC-Firmware-ZT706S-vX.Y.Z.OSC` |

Earlier releases and local builds use the same names without the version suffix. The standalone `.OSC` contains English. To use a second language, extract the matching `.OSC` from the [localized ZIP](https://github.com/bve/OpenOSC/wiki/Updating#choose-a-language) before copying it to the instrument. The ESP32 archives are for the optional Wireless Module.

## Step 1: install Recovery

1. Put the device into its built-in USB update mode: switch it off, hold **F1** and switch it on. Release **F1** when the screen shows **USB: Disk Driver**. These keys were checked on the ZT703S.
2. Connect the device to a computer. A USB drive appears (on the ZT703S it is named `FLASH`).
3. Copy the `.ZTK` file for your model into the `firmware` folder on that drive. The name may be changed, but the extension must stay upper-case `.ZTK`.
4. Wait until the file has been installed. It is deleted from the drive when done.
5. The device restarts into **OpenOSC Recovery**. Restart it manually if it does not.

> [!IMPORTANT]
> **ZT703S only.** If the file disappears from the drive but Recovery does not start, rename the ZT703S Recovery file to `ZOYI-703S-FW-V143.ZTK` and copy it again. Some ZT703S units with Boot v1.0.15 require this naming pattern ([#16](https://github.com/bve/OpenOSC/issues/16)).

## Optional: back up the boot block

**This step is optional.** You can skip it and go straight to step 2.

The first 128 KiB of the internal Flash hold the device's boot code and **this unit's own calibration**. OpenOSC never writes there: its only Flash write code accepts addresses from `0x08040000` upward, the firmware area. Installing, updating and running OpenOSC leave the boot block exactly as it was.

The backup is a precaution for rare events outside OpenOSC, such as a hardware fault. If you want one:

1. In Recovery, select **BACKUP FACTORY BOOT**, then confirm with **F3**.
2. Recovery writes and verifies two files on the USB drive:
   - `/openosc/BACKUP/FACTORY_BOOT_08000000.bin`: the backup;
   - `/openosc/BACKUP/FACTORY_BOOT_08000000.txt`: its address, size and CRC32.
3. Press **MENU** to return to the Recovery menu. The USB drive appears on the computer again in the menu.
4. Copy both files from the `openosc/BACKUP/` folder on the drive to your computer and keep them safe.

If Recovery shows **FAT ERROR** instead (for example *FAT VOLUME OR DIRECTORIES NOT READY*), the file system on the storage needs a repair first. Select **CHECK / REPAIR FAT**, choose the repair options it offers and confirm, then select **BACKUP FACTORY BOOT** again. See [[Recovery]] → *Checking and formatting the storage*.

Keep one backup per device and never write one unit's backup to another. Writing a backup back requires an SWD programmer.

## Step 2: install the firmware

1. Recovery opens automatically when no valid firmware is installed. Later you open it by holding **F2** while the device starts.
2. Connect the device to the computer. Recovery shows the device storage as a USB drive.
3. Copy the `.OSC` file for your model into `/openosc/UPDATE/`. Wait for copying to finish, then **safely eject the drive on the computer**. If Recovery reports an update folder error, run **CHECK / REPAIR FAT** before copying.
4. On the device, select **UPDATE FIRMWARE**, choose the file, confirm with **F3**.
5. Once Recovery verifies the installation, choose **F2** to keep the update file or **F3** to delete it.
6. Press **MENU** or **F3** at the separate **UPDATE COMPLETE. START APPLICATION?** prompt.

If Recovery asks **DISCONNECT USB DISK?**, confirm after safe ejection. The cable can stay connected.

Recovery checks the model, CRC and image structure **before** erasing anything. Each screen of the update is shown on the [[Recovery]] page.

<img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/recovery/menu.png" width="320" alt="Recovery main menu">

## Going back to the stock firmware

1. Obtain the official `.ZTK` for your exact model from the manufacturer.
2. Return to the **factory USB update mode** in [step 1](#step-1-install-recovery) with **F1**. Copy the official `.ZTK` into the `firmware` folder.
3. Let the factory bootloader complete the installation. The stock application replaces OpenOSC Recovery and the application.

OpenOSC leaves the factory bootloader and factory calibration in place. You do not need to restore the optional backup. The stock application does not need the OpenOSC files in `/openosc/`. Save any files you want to keep before removing them.

## Next

- [[Controls]]: how the keys, panels and menus work.
- **Settings → Device → About** shows the installed version (see [[Settings Menu]]).
