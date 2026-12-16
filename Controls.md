The same keys work the same way on every screen. Each screen gives F1–F4 its own meaning, and the labels above F1–F4 always show what each key does **right now**. For the full list of the active instrument's keys, hold **MENU** and open **Keys & tips → Key guide**. It lists each key tapped and held, including your own Scope shortcuts.

## Keys

| Key | Short press | Hold |
| --- | --- | --- |
| **MODE** | Switches between Oscilloscope and Multimeter. From Generator, returns to Oscilloscope. Closes an open panel | Hold for 1 s to open Generator from Oscilloscope or Multimeter. From Generator, opens Multimeter |
| **MENU** | Opens the menu of the current screen or card. In a menu, takes the selected row | 1 s opens **Settings** |
| **HOLD / SAVE** | Oscilloscope Run/Stop. Multimeter HOLD. Generator output on/off | 1 s saves a screenshot of the screen |
| **AUTO / RANGE** | Oscilloscope Quick starts Auto Setup or cancels it. Classic resets the pan or cancels Auto Setup. Multimeter steps the manual range | 2 s. Oscilloscope Quick opens Zoom & pan, Classic starts Auto Setup. Multimeter returns to auto range |
| **REL / Power** | Oscilloscope shows the next readouts page. Multimeter toggles relative measurement, or stops a running recording while **REC** is shown | The "Hold to power off" bar starts at 0.5 s. The device switches off and saves settings at the configured hold time (1, 1.5 or 2 s, default 2 s). Release earlier to cancel |
| **F1–F4** | Screen-specific, see each instrument page | In the oscilloscope F1 opens Probe, F2 resets the view, F3 sets pretrigger to 50 % and centres the trigger level on the signal, and F4 opens a configurable menu. [Oscilloscope keys](https://github.com/bve/OpenOSC/wiki/Oscilloscope#keys) |
| **Arrows** | Change the selected parameter. In menus, move between rows | Repeat after 0.4 s, every 80 ms |

A hold produces one hold action. Keys held while the device starts must be released first. A MODE tap in the Bode analyzer closes Bode and restores the oscilloscope. USB Remote locks MODE.

| Hold MENU for Settings | Open Keys & tips |
| --- | --- |
| <a href="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/instrument-guide/settings.png"><img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/instrument-guide/settings.png" width="320" alt="Hold MENU for Settings"></a> | <a href="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/instrument-guide/keys-and-tips.png"><img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/instrument-guide/keys-and-tips.png" width="320" alt="Open Keys & tips"></a> |

<a name="panels-and-menus"></a>

## Menus

The instrument menus (MENU on a screen) and **Settings** (hold MENU) work the same way. Each row is a list, a switch, a number, an action or a sub-page. In Settings the title line shows where you are, for example **Settings / Device / Power**.

| You are on | Keys |
| --- | --- |
| The rows | ↑/↓ select a row. **MENU** opens a list, flips a switch, starts editing a number, runs an action or opens a sub-page. → also opens a sub-page, selects the next choice or flips a switch. **F4** or ← goes back to the row you came from |
| An open list | ↑/↓ choose. The current value is marked with `<`. **MENU** takes the highlighted value. **F4** or ← closes without a change |
| A number being edited | ←/→ and ↑/↓ step the value. **MENU** keeps it. **F4** restores the value it had before you started |

The bottom bar always shows what each key does in the current menu. Some menus add shortcuts on the free keys.

| Open menu | F1 | F2 | F3 |
| --- | --- | --- | --- |
| Scope **Channel** | Measurements | Probe ratio | Settings |
| Scope **Trigger** | Measurements | Set trigger level to 50% | Settings |
| Scope **Analyze** | Measurements | Cursor settings | Settings |
| DMM **Measurement** | Logging | Reading digits size | Settings |
| **Settings**, top level | Previous page | Next page | Language |

**F3** opens Settings from the top level of Channel, Trigger, Analyze or Measurement. The [[Menu Map]] shows the shortcuts on each page.

In **Settings → Keys & tips → Left key in menus**, choose **Step** to use ← for the previous choice or to switch a setting off. In this mode ←/→ also move the selection within an open list without wrapping, and **F4** goes back or cancels. **Back** is the default.

### When a change takes effect

- **Oscilloscope and generator menus** apply field by field. A list choice or a switch applies at once, and a number applies when you press MENU. Stepping a number does not restart the capture or the generator.
- **Multimeter menu** changes apply at once.
- **Settings** choices apply when selected, and numbers are kept with MENU. **Brightness** previews as you step, and F4 restores the original value.
- Settings and the theme are written to the storage when you switch the device off, restart it or enter Recovery. A battery pull, a crash or a reset loses the changes made since then.
- If the device refuses a change, for example switching off the last enabled channel, the row shows the value actually in use and a message explains why.

MODE, entering USB Remote mode or powering off while a number is being edited works like F4. The unfinished edit is dropped.

### Pop-ups and notices

**Settings → Keys & tips → Adjustment pop-ups** shows a short pop-up with the new value after a Scope scale, position, trigger or cursor change, or after a DMM function change. Choose **Off**, **DMM**, **Scope** or **Both**. **Tooltips** on the same page selects which kinds of notices appear.

## Status bar

The top line shows the run state, trigger, the FPS or sample rate (**Settings → Display → Status bar → Top bar counter**), record memory, USB and battery. On the oscilloscope the run state reads **STOP** in HOLD, **TRIG'D** while frames trigger and **AUTO** while Auto mode runs free. The multimeter shows **LIVE**, **HOLD** and **REC** while a recording runs.

The scope's memory label follows the displayed record. For example, `<512K` means the record used fewer points than its 512K budget. **Analyze → Acquisition → Captured** shows its exact length per channel. [Record depth](https://github.com/bve/OpenOSC/wiki/Oscilloscope#roll-mode-and-record-depth)

When a menu continues on another page, **More ↓** appears under the rows. Settings shows `Up HH:MM:SS` in its header.
