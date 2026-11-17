New releases are installed through Recovery. You do not need to repeat step 1 of the [[Installation]] unless a release says so.

1. Download the `.OSC` file for your model from the [releases](https://github.com/bve/OpenOSC/releases). Each release lists SHA-256 checksums if you want to verify the download.
2. Hold **F2** while the device starts to open [[Recovery]].
3. Connect USB and copy the file into `/openosc/UPDATE/`.
4. Select **UPDATE FIRMWARE**, choose the file, **CONFIRM**, then **MENU**.
5. Select **START APPLICATION**.

You can also enter Recovery from the running firmware: **Settings → Files & USB → Recovery / USB files**, or the SCPI command `SYST:REC`.

## Settings are kept

Settings, themes and calibration files live on the device storage, not in the firmware. An update keeps them. New options start with their defaults, and a file that the new version cannot read is renamed (kept as `.bad`) and replaced with defaults, so nothing is lost silently.

## Recovery updates

Release notes say when a new Recovery (`.ZTK`) is available and whether installing it is required or optional. It is installed like step 1 of the [[Installation]].
