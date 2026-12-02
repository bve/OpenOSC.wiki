OpenOSC keeps all its files on the device's 16 MiB external Flash (larger chips: [[Larger NOR Flash|Mod-Larger-NOR-Flash]]), in a FAT file system, under `/openosc`. The microcontroller's internal Flash holds only the firmware. Open [[Recovery]] to see the storage as a USB drive on a computer.

| Folder | Contents |
| --- | --- |
| `UPDATE/` | Firmware files (`.OSC`) waiting to be installed by [[Recovery]] |
| `SETTINGS/` | `settings.json`: all settings; `boot.json`: startup safety record |
| `SETCOPY/` | A copy of `settings.json`, written when the settings are saved |
| `UI/` | `theme.json` and its icons |
| `CALIBRATION/` | Your oscilloscope corrections ([[Calibration]]) |
| `SCREENSHOTS/` | `SCRnnnnn-XXXXXXXX.PNG` screenshots. The viewer also opens earlier BMP files |
| `CAPTURES/` | Waveforms as `CAPnnnnn.CSV.GZ` and `CAPnnnnn.RAW.GZ` in the 0.22.2 pre-release. **Files & USB → Waveforms** also lists and deletes earlier `.CSV` and `.RAW` exports. [[Screenshots and Captures]] |
| `LOGS/` | `DMMnnnnn.CSV` live logs and `SESnnnnn.CSV` session logs |
| `DECODE/` | `DECnnnnn.CSV` decoded events |
| `FRA/` | `FRAnnnnn.CSV` Bode sweeps |
| `AWG/` | Single-column CSV tables for arbitrary waveform generation on both models (0.22.1 pre-release onward). [[Signal Generator]] |
| `BACKUP/` | The boot block backup made in Recovery |

## Editing JSON files

`settings.json` and `theme.json` are plain JSON and can be edited on a computer. After copying them back, use **Settings → Files & USB → Reload settings JSON** or **Display → Appearance → Reload theme JSON**, or restart.

- Missing keys get their default values.
- Settings and the theme are saved when you switch the device off, restart it or enter Recovery.
- A damaged `settings.json` is renamed to `.bad`. OpenOSC then loads its previous version, the copy in `SETCOPY/` or that copy's previous version, and uses defaults only when none of them is valid. A storage error stops the load, and the file stays as it is.
- A damaged `theme.json` is renamed to `.bad` and replaced with defaults.
- OpenOSC keeps recent writes in a 4 KiB RAM cache and writes them out on an orderly power-off, when a file is closed and after a quiet period. Plain waveform captures and multimeter logs can keep their `.TMP` name after a write error. Compressed waveform saves remove the temporary archive if they run out of space. Multimeter logs sync every 60 s.
- Writes are atomic: the previous version is kept as `*.previous.json` until the new one is complete.

The oscilloscope shortcuts are in `settings.json` under `scope.keys`:

| Key | Values |
| --- | --- |
| `auto` | `quick`, `classic` |
| `f2_hold` | `home_view`, `reset_zoom_pan` |
| `f4_hold` | `cursor_settings`, `measurements`, `acquisition`, `record_memory`, `interleave_ch1` where available |

For a 10000:1 probe, the selected channel under `scope.channels` has `probe_numerator: 10000` and `probe_denominator: 1`. The working zoom in `theme.json` is stored as the ratio of `plot.zoom` to `plot.zoom_out`, and the horizontal position as `plot.pan_ppb`. View changes made only to a held record are temporary.

From 0.21.7, a customized Bode setup is stored under `scope.bode` in `settings.json`. Frequency choices are in Hz, with `"limit"` for the generator's current limit. With no Bode section, OpenOSC uses the default sweep setup. [[Bode Analyzer]]

The battery display correction is stored in `settings.json` as `power.battery_gain_permille` (−100 to 100) and `power.battery_offset_mv` (−250 to 250). Both default to 0. `display.tooltips_off` is a mask of the hidden tooltip categories. A value of 0, the default, shows all categories. The category switches are available in [[Settings Menu]].

### Settings added in the 0.22.0 pre-release

| File | Key | Values |
| --- | --- | --- |
| `settings.json` | `scope.measure_short_window_counter` | Boolean. Default `false` |
| `settings.json` | `power.wake` | `"off"` (default), `"dmm"`, `"scope"`, `"both"` |
| `settings.json` | `usb.controller` | `"disabled"`, `"enabled"` (default), `"auto"` |
| `theme.json` | `plot.counter.estimate` | `0` for No signal (default), `1` for Trace f (~) |
| `theme.json` | `plot.counter.timed` | `0` for Gate (default), `1` for Timed edges |

Before loading older firmware, save an **Enabled** or **Disabled** USB controller choice if you have been using **Auto**. [Downgrade instructions](https://github.com/bve/OpenOSC/wiki/Updating#settings-are-kept)

### Theme key added in the 0.22.10 pre-release

| File | Key | Values |
| --- | --- | --- |
| `theme.json` | `plot.square_grid` | `true` for the 10 × 5 [square grid](https://github.com/bve/OpenOSC/wiki/Oscilloscope#square-grid). Written only while the option is on. A theme without the key uses the default 10 × 8 grid |

### Settings added in the 0.22.11 pre-release

| File | Key | Values |
| --- | --- | --- |
| `settings.json` | `scope.trigger.type` | Adds `"video"` |
| `settings.json` | `scope.trigger.video_standard` | `"pal"` (default, also used for SECAM) or `"ntsc"` |
| `settings.json` | `scope.trigger.video_event` | `"any_field"` (default), `"field_1"`, `"field_2"`, `"any_line"` or `"line"` |
| `settings.json` | `scope.trigger.video_line` | 1–625 for PAL/SECAM or 1–525 for NTSC. Default 1 |
| `settings.json` | `meter.remember_function` | Boolean. Default `false`. Written only while on |
| `settings.json` | `meter.trend_span_s` | 10, 30, 60, 120, 300, 600, 1800 or 3600 seconds. Default 60 |
| `theme.json` | `plot.counter.decimals` | 2–6 decimal places. A theme without the key uses Auto |

### Density duration

| File | Key | Values |
| --- | --- | --- |
| `theme.json` | `plot.channels[].density_duration_ms` | 100, 200, 300, 1000 or 3000 for the channel's color density. An omitted key uses Auto |

## If the file system is damaged

[[Recovery]] can check and repair FAT (**CHECK / REPAIR FAT**) and, as a last resort, format the storage (**FORMAT EXTERNAL DISK**, which deletes all files including your calibration files).
