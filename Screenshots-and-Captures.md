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

The **Analyze** menu saves the current waveform record under `/openosc/CAPTURES/`.

| Menu action | File |
| --- | --- |
| Save waveform RAW | `CAPnnnnn.RAW` |
| Save waveform CSV | `CAPnnnnn.CSV` |
| Save waveform CSV.gz (0.22.0 pre-release) | `CAPnnnnn.CSV.GZ` |
| Save waveform RAW.gz (0.22.0 pre-release) | `CAPnnnnn.RAW.GZ` |

Since 0.21.19, a plain CSV save counts the exact size when its initial estimate exceeds free space. The device reports the required and free space if the file will not fit.

The gzip actions stream through a shared 16 KiB workspace. An action may be temporarily unavailable while another task, such as PNG encoding, uses that memory. If storage fills, the device removes the temporary archive and reports the space error. Decompress the finished archive on a computer to recover the original export bytes.

List captures with `MMEM:CAT? "CAPTURES"` and download the file using its listed name, for example `MMEM:DATA? "CAPTURES/CAP00001.CSV.GZ"`. [SCPI file commands](https://github.com/bve/OpenOSC/wiki/SCPI-Reference#files-and-idle-settings)

## Multimeter log

**CSV logging** in the multimeter panel writes readings to `/openosc/LOGS/DMMnnnnn.CSV`. **Session log** saves interval statistics or events in `/openosc/LOGS/SESnnnnn.CSV` and can open them as trends on the device. [Multimeter logging](https://github.com/bve/OpenOSC/wiki/Multimeter#logging)

## Decoded data

**Save CSV** in the decoder panel writes decoded events to `/openosc/DECODE/DECnnnnn.CSV` ([[Protocol Decoders]]).

A file appears under its final name only when it is complete, so an interrupted save never leaves a half-written file with a real name.

Use `MMEM:CAT?` and `MMEM:DATA?` to list and copy finished data files over USB from the running application. [SCPI file commands](https://github.com/bve/OpenOSC/wiki/SCPI-Reference#files-and-idle-settings)

Open [[Recovery]] to access the whole storage drive.
