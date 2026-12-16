These applications can connect to a scopemeter running OpenOSC or work with its waveform, theme and image files.

## Live control and logging

| Application | What it does | Connection and requirements | Project links |
| --- | --- | --- | --- |
| **OpenOSC** for iPhone and iPad | Live waveforms, oscilloscope, multimeter and generator controls, and measurement export | iOS or iPadOS 17 or later. Live use requires an instrument running OpenOSC with the Wireless Module on the same local Wi-Fi network. Demo mode works without an instrument. | [App Store](https://apps.apple.com/app/openosc/id6844329996) |
| **OpenOSC Panel** by Fyfar | Browser controls for the oscilloscope, multimeter and generator, plus Bode sweeps and multimeter logging | USB via Web Serial in a supported desktop browser. The project specifies OpenOSC 0.21.4 or later. | [Open the app](https://fyfar.github.io/openosc-panel/) · [Project and firmware compatibility](https://github.com/Fyfar/openosc-panel#what-you-need) |
| **zoyi_gui** by fletto2 | Live oscilloscope view, measurements, cursors, CSV export and panels for the multimeter and generator | USB serial on Windows, macOS and Linux. The project specifies OpenOSC 0.21.9 or later. | [Project](https://github.com/fletto2/zoyi_gui) · [Downloads](https://github.com/fletto2/zoyi_gui/releases) |
| **OpenOSC Panel Desktop** by HakDavid | Desktop wrapper for Fyfar's panel. It downloads the panel on first launch and uses the saved copy offline. | USB serial. Test builds are available for Windows, Linux and macOS. The project describes device communication as awaiting hardware tests. | [Project and test builds](https://github.com/HakDavid/openosc-panel-desktop#install-and-use) |
| **QtDMM** | Plots and logs ZT703S multimeter readings | USB CDC in Multimeter mode. OpenOSC support is documented in the 27.1 development changelog. | [Development changelog](https://github.com/qtdmm/QtDMM/blob/master/CHANGELOG.md#meters) · [OpenOSC support](https://github.com/qtdmm/QtDMM/issues/603) |
| **ngscopeclient** | Oscilloscope acquisition, waveform analysis and protocol decoding | USBTMC on Linux using OpenOSC's Rigol-compatible oscilloscope profile. | [Project](https://github.com/ngscopeclient/scopehal-apps) · [OpenOSC USB setup](https://github.com/bve/OpenOSC/wiki/USB-and-Remote-Mode#connecting) |
| **OpenOSC skill for Claude Code** by randomodbuild | Lets Claude log multimeter readings, capture waveforms, read FFT spectra, decode protocols and control the generator | SCPI over Wi-Fi through the ESP32 Wireless Module or via USB. Experimental. The author has tested only a ZT706S over Wi-Fi. | [Project and setup](https://github.com/randomodbuild/openosc-claude-skill) · [Discussion #605](https://github.com/bve/OpenOSC/discussions/605) |

See [[USB and Remote Mode]] for the instrument's USB settings. The **ESP32-C3 or ESP32-S3 Wireless Module** also provides a built-in version of OpenOSC Panel for Wi-Fi and a downloadable version for Bluetooth LE. [Wireless Panel setup](https://github.com/bve/OpenOSC/wiki/Mod-ESP32-C3-Wireless-Module#built-in-openosc-panel)

## Waveform files

| Application | What it does | File format | Project link |
| --- | --- | --- | --- |
| **OpenOSC RAW Viewer** by Nikonist | Windows viewer for saved oscilloscope captures, with cursors, measurements and CSV or PNG export | Opens `.RAW`. Extract `.RAW.GZ` captures before opening them. | [Project](https://github.com/Nikonist/OpenOSC_RAW_Viewer) · [Downloads](https://github.com/Nikonist/OpenOSC_RAW_Viewer/releases) |
| **Wave Sketch** by Nikonist | Draws or generates arbitrary waveforms from formulas and calculates sample rates for ZT703S and ZT706S. Windows builds and Python source are available. | Opens and saves OpenOSC AWG `.CSV` files. | [Project](https://github.com/Nikonist/OpenOSC_Wave_Sketch) · [Downloads](https://github.com/Nikonist/OpenOSC_Wave_Sketch/releases) |

See the OpenOSC guides for [exporting captures](https://github.com/bve/OpenOSC/wiki/Screenshots-and-Captures#waveforms) and [loading arbitrary waveforms](https://github.com/bve/OpenOSC/wiki/Signal-Generator#arbitrary-waveforms).

## Themes and images

| Application | What it does | File format and requirements | Project links |
| --- | --- | --- | --- |
| **OpenOSC Theme Studio** by Nikonist | Previews preset themes on the oscilloscope, multimeter, generator and menus, and lets you fine-tune their colors | Exports `theme.json` for ZT703S and ZT706S. The Windows release includes a theme pack. | [Project](https://github.com/Nikonist/OpenOSC-Theme-Studio) · [Downloads](https://github.com/Nikonist/OpenOSC-Theme-Studio/releases) |
| **OpenOSC Theme Maker** by Nikonist | Creates and edits instrument themes with a palette editor, layout presets and live screen previews | Opens and exports `theme.json` for ZT703S and ZT706S. Available as a Windows executable and Python source. | [Project](https://github.com/Nikonist/OpenOSC-Theme-Maker) · [Downloads](https://github.com/Nikonist/OpenOSC-Theme-Maker/releases) |
| **OpenOSC Image Converter** by Nikonist | Converts photos, reference diagrams and other images for the instrument's screenshot viewer | Exports 320 × 240 PNGs for `openosc/SCREENSHOTS/`. Available as a Windows executable and Python source. | [Project](https://github.com/Nikonist/OpenOSC-Image-Converter) · [Downloads](https://github.com/Nikonist/OpenOSC-Image-Converter/releases) |

To apply a theme, save it as `openosc/UI/theme.json` and select **Settings → Display → Appearance → Reload theme JSON**. Open converted images under **Settings → Files & USB → Screenshots**.

## Community documentation

**OpenOSC User Manual** by exabit-io is an independent guide for the ZT703S and ZT706S. It covers firmware installation and recovery, instrument controls, SCPI commands, and hands-on electronics exercises. [Read online](https://exabit-io.github.io/openosc-manual/) · [Download PDFs](https://github.com/exabit-io/openosc-manual/releases)
