## Connecting

In the running firmware the device appears on the computer as a USB instrument with two interfaces:

| Interface | Use |
| --- | --- |
| **USBTMC** | SCPI commands and binary waveforms (VISA-based software) |
| **CDC** (virtual serial port) | The same SCPI commands as text |

Current operating systems need no driver for the serial port; USBTMC uses your VISA library. See the [[SCPI Reference]].

- USB data works only in the **200/100** [[profile|Performance Profiles]].
- Connect directly to a computer port. Disconnects are known, especially through USB hubs.
- The device storage is **not** shown as a USB drive in the running firmware; use [[Recovery]] for files.

## Two command profiles

The instrument identity follows the active screen:

- **Oscilloscope** profile while the oscilloscope is in use;
- **Multimeter** profile while the multimeter is in use.

Both profiles use command sets compatible with common PC software for bench oscilloscopes and multimeters. Generator commands work in both. Switching between oscilloscope and multimeter re-connects USB (about 0.3 s): reopen the connection and check `*IDN?`. Switching to the generator screen does not change the profile.

## Remote mode

**Settings → Files & USB → USB Remote** or `SYST:REM ON`.

- The computer has control; the local keys are locked.
- The screen stays on and keeps showing live data.
- Entering Remote switches to the 200/100 profile if needed.
- **To leave:** hold **MENU** (opens Settings), or send `SYST:REM OFF`. Holding REL/Power still switches the device off.
- After power-on the device is always in local (standalone) mode.

## Entering Recovery from the computer

`SYST:REC` closes all files, stops USB and restarts into [[Recovery]], which then shows the storage as a USB drive.
