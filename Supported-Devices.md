OpenOSC supports two models. Each has its own build; an image for one model is rejected on the other.

| | ZT703S | ZT706S |
| --- | --- | --- |
| Status | Main development and test device | Runs on users' units; many features untested on this model |
| Oscilloscope | 2 channels | 2 channels; CH1 interleaving at 10 and 25 ns/div |
| Multimeter scale | 25,000 counts | 66,000 counts |
| Signal generator | Built-in DAC output; square also by PWM | External generator module, up to 10 MHz (sine) |
| Generator level | DAC level profiles (Low, High, Custom codes) | Amplitude in volts, 0.1 V steps |
| Files | `…-ZT703S.ZTK`, `…-ZT703S.OSC` | `…-ZT706S.ZTK`, `…-ZT706S.OSC` |

Screen, storage (16 MiB external Flash), keys and most of the hardware are the same. The model is chosen at build time, not detected at startup.

## Which file do I need?

Look at the label on your device and download the files with that model in the name. Recovery checks the model before installing, so a wrong file is refused rather than installed.

## Testing on ZT706S

If you own a ZT706S, reports are especially valuable, even "everything works". Back up the boot block first ([[Installation]]) and share your results in [Discussions](https://github.com/bve/OpenOSC/discussions) or an [issue](https://github.com/bve/OpenOSC/issues/new/choose).
