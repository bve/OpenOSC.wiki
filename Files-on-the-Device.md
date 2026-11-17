OpenOSC keeps all its files on the device's 16 MiB external Flash, in a FAT file system, under `/openosc`. The microcontroller's internal Flash only holds the firmware, so settings never wear it out. Open [[Recovery]] to see the storage as a USB drive on a computer.

| Folder | Contents |
| --- | --- |
| `UPDATE/` | Firmware files (`.OSC`) waiting to be installed by [[Recovery]] |
| `SETTINGS/` | `settings.json`: all settings; `boot.json`: startup safety record |
| `UI/` | `theme.json` and its icons |
| `CALIBRATION/` | Your oscilloscope corrections ([[Calibration]]) |
| `SCREENSHOTS/` | `SCRnnnnn.BMP` |
| `CAPTURES/` | `CAPnnnnn.RAW` / `.CSV` waveforms |
| `LOGS/` | `DMMnnnnn.CSV` multimeter logs |
| `DECODE/` | `DECnnnnn.CSV` decoded events |
| `BACKUP/` | The boot block backup made in Recovery |

## Editing JSON files

`settings.json` and `theme.json` are plain JSON and can be edited on a computer. After copying them back, use **Settings → Files & USB → Reload settings JSON** or **Display → Appearance → Reload theme JSON**, or restart.

- Missing keys get their default values.
- A damaged file is not lost: it is renamed (kept as `.bad`) and replaced with defaults.
- Writes are atomic: the previous version is kept as `*.previous.json` until the new one is complete.

## If the file system is damaged

[[Recovery]] can check and repair FAT (**CHECK / REPAIR FAT**) and, as a last resort, format the storage (**FORMAT EXTERNAL DISK**, which deletes all files including your calibration files).
