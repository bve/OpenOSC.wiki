Changes to the device hardware that OpenOSC supports or that are being tested.

> [!WARNING]
> Hardware mods mean opening the device and soldering. You do them entirely at your own risk: a mistake can damage the device for good.

| Mod | What it gives | Status |
| --- | --- | --- |
| [ESP32-C3 or ESP32-S3 Wireless Module](https://github.com/bve/OpenOSC/wiki/Mod-ESP32-C3-Wireless-Module) | Wi-Fi, Bluetooth LE SCPI and browser access to the instrument's files | Both modules support ZT703S and ZT706S |
| [Larger NOR Flash](https://github.com/bve/OpenOSC/wiki/Mod-Larger-NOR-Flash) | A larger chip for the file storage | Testing a 64 MB version |
| [4.2 V Charger](https://github.com/bve/OpenOSC/wiki/Mod-Battery-Charger) | A charger chip that stops at 4.2 V | Work in progress |
| [FPGA and Fast ADC](https://github.com/bve/OpenOSC/wiki/Mod-FPGA-and-Fast-ADC) | An add-on board with an FPGA and a fast LVDS ADC | Early stage |

If something does not work after a mod, please [open an issue](https://github.com/bve/OpenOSC/issues/new/choose).
