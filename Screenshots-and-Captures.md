## Screenshots

**Hold HOLD/SAVE for 1 s** on any screen. The screen is saved as a 320×240 BMP in `/openosc/SCREENSHOTS/SCRnnnnn.BMP`. The device confirms success with a notice such as **Image saved as SCR00001.BMP**. When you take another screenshot, the previous confirmation is cleared before capture. Existing files are never overwritten. Screenshots from the keys are available in local mode.

**Viewer:** **Settings → Files & USB → Screenshots**.

| Key | List | Open screenshot |
| --- | --- | --- |
| ↑/← and ↓/→ | Previous / next file | Previous / next screenshot |
| MENU | Open | Back to the list |
| F2 | — | Fit (256×192) / Full (320×240) |
| F3 | Delete (asks first) | Delete (asks first) |
| F4 | Back | Back to the list |

## Waveforms

**Analyze → Save RAW** or **Save CSV** saves the record on screen to `/openosc/CAPTURES/CAPnnnnn.RAW` or `.CSV`.

## Multimeter log

**CSV logging** in the multimeter panel writes readings to `/openosc/LOGS/DMMnnnnn.CSV`.

## Decoded data

**Save CSV** in the decoder panel writes decoded events to `/openosc/DECODE/DECnnnnn.CSV` ([[Protocol Decoders]]).

A file appears under its final name only when it is complete, so an interrupted save never leaves a half-written file with a real name.

To copy files to a computer, open [[Recovery]] (it shows the storage as a USB drive).
