Hold **MENU** for 1 s to open Settings. Choices apply when selected. Press **MENU** to keep a numeric edit or **F4** to cancel it. Settings are saved when you switch the device off, restart it or enter Recovery. While changes wait to be saved, the status line shows *Saved at power-off* or explains a storage problem. [[Controls]]

## Uptime

The header shows `Up HH:MM:SS` from 0.21.10. It counts the time since the firmware started and updates every second while you read the menu. A restart starts the count again.

![Settings header showing the time since startup](https://raw.githubusercontent.com/bve/OpenOSC/main/.github/images/settings-uptime.png)

## Display

| Row | |
| --- | --- |
| Brightness | 10–100 % |
| Top bar counter | Off, FPS (default) or the sample rate in the status bar |
| Battery | Icon, estimated voltage (**Volts**) or estimated charge (**Percent**). See [Battery display](#battery-display) |
| Clock indicator | Off (default) or On: the letter of the running profile in the oscilloscope top bar, **L** 200/100, **M** 280/140, **H** 360/90 |
| Pan direction | What ←/→ move on the oscilloscope: **Move view** (default) or **Move waveform** |
| Left key in menus | **Back** (default) or **Step** |
| Swap CH1/CH2 | Swap how the two channels appear on the scope screen. Defaults to Off |
| Scope shortcuts | AUTO mapping and the panels or actions opened by holding F2 or F4 |
| Generator layout | Order of the generator screen's blocks |
| Tooltips | Choose which types of pop-up notices to show |
| Menu contrast | **Theme** (default) or **High contrast** |
| Appearance → Reload theme JSON | Re-read `/openosc/UI/theme.json` after editing it on a computer |
| Appearance → Use built-in theme | Back to the built-in look |

### Scope shortcuts

These choices work with either soft-key layout and are saved in the device settings.

| Row | Default | Other choices |
| --- | --- | --- |
| AUTO key | **Quick**: tap for Auto Setup, hold 2 s for Zoom & Pan | **Classic**: tap to reset pan, hold 2 s for Auto Setup. A tap in either mode cancels a running Auto Setup |
| F2 hold | **Home view**: center both channels and reset zoom and pan | **Reset zoom & pan**: keep the channel zero positions |
| F4 hold | **Cursor settings** | **Measurements**, **Acquisition**, **Record memory** or **Interleave CH1** where available |

**Acquisition** opens the timebase and sample rate controls. With **Cursor settings**, pressing **Back** returns to the oscilloscope with the first enabled cursor selected. [Oscilloscope keys](https://github.com/bve/OpenOSC/wiki/Oscilloscope#keys)

### Menu contrast

Choose **Settings → Display → Menu contrast → High contrast** for black menus, white text and an outlined selection. **Theme** uses the theme colors. This option applies to instrument menus, choice lists and the screenshot browser.

<img src="https://raw.githubusercontent.com/bve/OpenOSC/v0.21.18/.github/images/menu-high-contrast.png" width="320" alt="High-contrast menu with a black background, white text and a cyan selection outline">

### Tooltips

In **Settings → Display → Tooltips**, switch **Usage tips**, **Action unavailable**, **Progress**, **Completions** and **Advisory warnings** on or off individually. All five are on by default. **Critical alerts** are always on.

## Files & USB

| Row | |
| --- | --- |
| Reload settings JSON | Re-read `settings.json` after editing it on a computer |
| Recovery / USB files | Restart into [[Recovery]], which shows the storage as a USB drive |
| USB controller | Enabled or Disabled; USB works only in the 200/100 profile |
| USB Remote | Let a computer control the device ([[USB and Remote Mode]]) |
| Screenshots | Built-in screenshot viewer ([[Screenshots and Captures]]) |
| Clear screenshots | Delete all screenshots (asks first) |

## Device

| Row | |
| --- | --- |
| About | Firmware version, model, library versions |
| Storage | External Flash size, file system state, free space |
| Performance → Run mode | [[Performance Profiles]]: 200/100, 280/140, 360/90 |
| Performance → Interleave CH1 | Off, On or Auto. Doubles the CH1 sample rate when active. See [[Performance Profiles]] for the automatic rules on each model |
| Performance → Record memory | Budget in total points across the enabled channels. [Actual captured length](https://github.com/bve/OpenOSC/wiki/Oscilloscope#roll-mode-and-record-depth) |
| Performance → Restart device | Restart |
| Power → Backlight timeout, Idle backlight | Dim the screen when idle |
| Power → Auto power off | Switch off after 15, 30 or 60 min of inactivity. An active USB host, generator output or recording keeps the device on. Charging from a supply without a data host allows the timer to run |
| Power → Power-off hold | How long to hold REL/Power to switch off: 1 s, 1.5 s or 2 s (default) |
| Power → Generator at startup | Off, or restore the last output state |
| Power → Battery gain | Correct the slope of the displayed battery voltage by −10.0 to +10.0 %, in 0.1 % steps |
| Power → Battery offset | Add −250 to +250 mV to the displayed battery voltage, in 5 mV steps |
| Restore settings | Back to default settings (asks first) |
| Scope calibration | [[Calibration]] |

### Battery display

**Percent** estimates charge from battery voltage, with 4.20 V mapped to 100 %. During charging, **Icon** shows `+` and the text modes normally show `CHG`. **Percent** shows `100%` if the voltage estimate reaches that point. [Charging FAQ](https://github.com/bve/OpenOSC/wiki/FAQ#battery-charging)

Use **Settings → Device → Power → Battery gain** and **Battery offset** to match the display to a reference voltage measurement. The correction changes Volts, Percent and the icon's bars. Automatic low-battery shutdown uses the factory scale.

Settings are stored in `/openosc/SETTINGS/settings.json`, with a copy in `/openosc/SETCOPY/` ([[Files on the Device]]).
