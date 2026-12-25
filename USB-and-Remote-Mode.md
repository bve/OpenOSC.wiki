> [!CAUTION]
> **The USB port is not isolated from the measurement inputs.** While the device is connected to a computer, the probe ground and the inputs are tied to the computer's USB ground. Measuring a circuit with another ground potential, such as mains-powered equipment, a car or anything not floating, can short that potential through the device and the computer: it can damage both and is dangerous. For such measurements, unplug the USB cable and run on battery, or use a USB isolator. Never measure mains voltages with the USB cable connected.

## Connecting

In the running firmware the device appears on the computer as a USB instrument with two interfaces:

| Interface | Use |
| --- | --- |
| **USBTMC** | SCPI commands and binary waveforms (VISA-based software) |
| **CDC** (virtual serial port) | The same SCPI commands as text |

Current operating systems need no driver for the serial port; USBTMC uses your VISA library. See the [[SCPI Reference]].

- USB data works in every [[profile|Performance Profiles]]. Firmware v0.24.4 and earlier needs **200/100**.
- A profile change reconnects USB once. Reopen the connection after it.
- Connect directly to a computer port. Disconnects are known, especially through USB hubs.
- USBTMC accepts large read limits from host software such as ngscopeclient on Linux. It returns the available reply and ends the transfer when the reply is complete.
- The SCPI `MMEM` commands can list, download and delete finished data files from the running application. [SCPI file commands](https://github.com/bve/OpenOSC/wiki/SCPI-Reference#files-and-idle-settings)
- For access to the whole drive, including settings and update files, open [[Recovery]].

## USB controller

Choose **Settings → Files & USB → USB → USB controller**.

| Choice | Behavior |
| --- | --- |
| **Enabled** (default) | USB data is available in every profile. |
| **Disabled** | Turns off the application's USB data controller. The cable still connects power and ground. |
| **Auto** | Tries to connect at startup and when USB power appears. If no host appears within 5 s after the controller joins the bus, it turns the controller off. |

When USB power remains present after an unsuccessful Auto attempt, the controller retries after 30 s, then 60 s, then every 2 min. An active host or USB Remote session keeps the link on. After detecting a host, Auto also keeps the link on while USB power remains present, including host suspend. When both host activity and USB power are gone for 5 s, the controller turns off.

If a host cannot see the device on Auto, select **Enabled** to keep USB data available. Save this setting before downgrading to an earlier version. [Downgrade instructions](https://github.com/bve/OpenOSC/wiki/Updating#settings-are-kept)

## Web control panel

[Fyfar](https://github.com/Fyfar) built OpenOSC Panel to control the oscilloscope, multimeter, signal
generator and Bode analyzer from a browser over USB using Web Serial.
From 0.22.8, the Wireless Module also serves Panel over Wi-Fi and offers a download for Web Bluetooth. [Built-in OpenOSC Panel](https://github.com/bve/OpenOSC/wiki/Mod-ESP32-C3-Wireless-Module#built-in-openosc-panel)
[Open the web app](https://fyfar.github.io/openosc-panel/) ·
[OpenOSC Panel repository](https://github.com/Fyfar/openosc-panel)

## Wireless Module

The optional ESP32-C3 or ESP32-S3 add-on for ZT703S and ZT706S provides SCPI over Wi-Fi or Bluetooth LE and a browser file manager. [Installation and connection instructions](https://github.com/bve/OpenOSC/wiki/Mod-ESP32-C3-Wireless-Module)

SCPI over Wi-Fi works in every profile, as USB does. Close the USB serial session before switching to wireless. Enable **Wireless Module → Wi-Fi options → Wi-Fi SCPI** and use TCP port `5025` at the displayed address.

## Desktop app

[Flavio Morsoletto (fletto2)](https://github.com/fletto2) built zoyi_gui, a desktop app for Windows,
macOS and Linux. It shows a live oscilloscope view with multimeter and signal generator panels and
uses OpenOSC's desktop SCPI extensions over USB.
[zoyi_gui repository](https://github.com/fletto2/zoyi_gui)

## Two command profiles

The instrument identity follows the active screen:

- **Oscilloscope** profile while the oscilloscope is in use;
- **Multimeter** profile while the multimeter is in use.

Both profiles use command sets compatible with common PC software for bench oscilloscopes and multimeters. Generator commands work in both. Switching between oscilloscope and multimeter re-connects USB (about 0.3 s): reopen the connection and check `*IDN?`. Switching to the generator screen does not change the profile.

`SYST:PAR ON` keeps the current profile and serves the scope, multimeter and generator together. `SYST:MODE` then changes only the screen and keeps the USB session. [Parallel mode](https://github.com/bve/OpenOSC/wiki/SCPI-Reference#scope-multimeter-and-generator-together)

To align an oscilloscope capture with a separate logic analyzer, record the same timing edge on both devices. [Synchronizing with a logic analyzer](https://github.com/bve/OpenOSC/wiki/Oscilloscope#synchronizing-with-a-logic-analyzer)

## Remote mode

**Settings → Files & USB → USB → USB Remote** or `SYST:REM ON`.

- The computer has control; the local keys are locked.
- The screen stays on and keeps showing live data.
- Remote keeps the running [[profile|Performance Profiles]], and the computer can change it with `SYST:CLOC:MODE`. Firmware v0.24.4 and earlier switches to 200/100 for Remote.
- With the USB controller on **Auto**, open Remote once the USB link is active.
- **To leave:** hold **MENU** (the notice reads *USB Remote off*), or send `SYST:REM OFF`. Holding REL/Power still switches the device off.
- After power-on the device is always in local (standalone) mode.

## Entering Recovery from the computer

`SYST:REC` closes all files, stops USB and restarts into [[Recovery]], which then shows the storage as a USB drive.
