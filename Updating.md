New releases are installed through Recovery. You do not need to repeat step 1 of the [[Installation]] unless a release says so.

1. Download the `.OSC` file for your model from the [stable release](https://github.com/bve/OpenOSC/releases/latest) or the [0.22.11 pre-release](https://github.com/bve/OpenOSC/releases/tag/v0.22.11). Each release lists SHA-256 checksums.
2. Hold **F2** while the device starts to open [[Recovery]].

   <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/recovery/menu.png" width="320" alt="Recovery main menu">

3. Connect USB and copy the file into `/openosc/UPDATE/`.
4. Select **UPDATE FIRMWARE** and choose the file.

   <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/recovery/select-firmware.png" width="320" alt="SELECT FIRMWARE file list">

5. Check the version on the confirmation screen, select **CONFIRM** with → and press **MENU**.

   <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/recovery/install-confirm.png" width="320" alt="INSTALL FIRMWARE? confirmation">

6. Wait for **UPDATE COMPLETE**, press **MENU** and select **START APPLICATION**. Recent Recovery versions show a **START APPLICATION?** confirmation after the update. Press **MENU** or **F3** to confirm, or **F2** to return to the menu.

   <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/recovery/update-complete.png" width="320" alt="UPDATE COMPLETE">

You can also enter Recovery from the running firmware: **Settings → Files & USB → Recovery / USB files**, or the SCPI command `SYST:REC`.

For a release with bundled language fonts, use a Recovery version that can install `.OSC` packages. Recovery installs the fonts with the firmware. If your Recovery cannot read the package, install the matching `.ZTK` first.

## Settings are kept

Settings, themes and calibration files live on the device storage, and an update keeps them. New options start with their defaults. A file that the new version cannot read is renamed to `.bad` and replaced with defaults.

**Before downgrading to a version earlier than 0.22.0 with USB Auto enabled**, open **Settings → Files & USB → USB controller**, select **Enabled** or **Disabled** and use **Settings → Device → Performance → Restart device** to save the change. Older firmware may reject a settings file containing Auto.

## Recovery updates

Release notes say when a new Recovery (`.ZTK`) is available and whether installing it is required or optional. It is installed like step 1 of the [[Installation]].
