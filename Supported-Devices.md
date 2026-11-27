OpenOSC supports two models. Each has its own build; an image for one model is rejected on the other.

| | ZT703S | ZT706S |
| --- | --- | --- |
| Status | Main development and test device | Runs on users' units; many features untested on this model |
| Oscilloscope | 2 channels; CH1 interleave Off/On (experimental) | 2 channels; CH1 interleave Off/On/Auto |
| Multimeter scale | 25,000 counts | 66,000 counts |
| Signal generator | Built-in DAC output; square also by PWM | External generator module, up to 10 MHz (sine) |
| Generator level | DAC level profiles (Low, High, Custom codes) | Amplitude in volts, 0.1 V steps |
| Files | `ZT703S` in the file name | `ZT706S` in the file name |
| [ESP32-C3 Wireless Module](https://github.com/bve/OpenOSC/wiki/Mod-ESP32-C3-Wireless-Module) | Hardware tested | Build checked |

Screen, storage (16 MiB external Flash), keys and most of the hardware are the same. The model is chosen at build time.

## Which file do I need?

Look at the label on your device and download the files with that model in the name. Recovery checks the model before installing and refuses a file for the other model.

## Clones

Clones of the ZT703S and ZT706S should work too. Install the files for the model the clone is based on; Recovery checks the board model and refuses a file for the other one.

If something does not work on a clone, please [open an issue](https://github.com/bve/OpenOSC/issues/new/choose) and name the device model from its label.

## Testing on ZT706S

If you own a ZT706S, reports are especially valuable, even "everything works". Share your results in [Discussions](https://github.com/bve/OpenOSC/discussions) or an [issue](https://github.com/bve/OpenOSC/issues/new/choose).
