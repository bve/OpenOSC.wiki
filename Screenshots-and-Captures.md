## Screenshots

**Hold HOLD/SAVE for 1 s** on any screen. The screen is saved as a lossless 320×240 PNG in `/openosc/SCREENSHOTS/`. Names include a pixel checksum, for example `SCR00001-644DF03C.PNG`, so different screenshots get different names when a sequence number is reused after clearing. The viewer also opens earlier BMP files. The device confirms success with an **Image saved as** notice. When you take another screenshot, the previous confirmation is cleared before capture. Existing files are never overwritten. Screenshots from the keys are available in local mode.

Use `MMEM:CAT? "SCREENSHOTS"` and `MMEM:DATA?` to retrieve saved PNG files over SCPI. `DISP:DATA?` and `HCOP:DATA?` return the live screen as a BMP block.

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

Use `MMEM:CAT?` and `MMEM:DATA?` to list and copy finished data files over USB from the running application. [SCPI file commands](https://github.com/bve/OpenOSC/wiki/SCPI-Reference#files-and-idle-settings)

Open [[Recovery]] to access the whole storage drive.
