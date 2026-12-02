The steps below use **Recovery 0.22.21**. Install the matching `.ZTK` first for the startup and storage fixes and the new post-update prompts. See step 1 of [[Installation]].

1. Download the `.OSC` file for your model and check its SHA-256 against the stable release. [Downloads](https://github.com/bve/OpenOSC/releases/latest)
2. Hold **F2** while the device starts to open [[Recovery]].

   <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/recovery/menu.png" width="320" alt="Recovery main menu">

3. Connect USB and copy the file into `/openosc/UPDATE/`.
4. Select **UPDATE FIRMWARE** and choose the file.

   <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/recovery/select-firmware.png" width="320" alt="SELECT FIRMWARE file list">

5. Check the version on the confirmation screen, select **CONFIRM** with → and press **MENU**.

   <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/recovery/install-confirm.png" width="320" alt="INSTALL FIRMWARE? confirmation">

6. Wait for **FIRMWARE INSTALLED**. Press **F2** to keep the update file or **F3** to delete it. **MENU** takes the highlighted choice, initially **KEEP**.
7. At **UPDATE COMPLETE. START APPLICATION?**, press **MENU** or **F3** to start the application. Press **F2** to return to the Recovery menu.

You can also enter Recovery from the running firmware: **Settings → Files & USB → Recovery / USB files**, or the SCPI command `SYST:REC`.

For a release with bundled language fonts, use a Recovery version that can install `.OSC` packages. Recovery installs the fonts with the firmware. If your Recovery cannot read the package, install the matching `.ZTK` first.

## Updating over USB SCPI

With USB CDC active in the 200/100 profile, run `python3 scripts/scpi_flash.py <CDC port> <file.OSC>` on the computer. The script transfers and checks the file, then waits for the same device to return with the new firmware. Recovery keeps the update file on the drive. [USB update commands](https://github.com/bve/OpenOSC/blob/v0.22.21/docs/SCPI_DESKTOP.md)

## Settings are kept

Settings, themes and calibration files live on the device storage, and an update keeps them. New options start with their defaults. A file that the new version cannot read is renamed to `.bad` and replaced with defaults.

**Before downgrading to a version earlier than 0.22.0 with USB Auto enabled**, open **Settings → Files & USB → USB controller**, select **Enabled** or **Disabled** and use **Settings → Device → Performance → Restart device** to save the change. Older firmware may reject a settings file containing Auto.

## Recovery updates

Release notes give the Recovery requirements for each update. Install a new Recovery (`.ZTK`) using step 1 of [[Installation]].
