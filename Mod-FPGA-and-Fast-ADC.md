> [!WARNING]
> Hardware mods mean opening the device and soldering. You do them entirely at your own risk: a mistake can damage the device for good. See [[Hardware Mods]].

The most complex mod. The oscilloscope samples with one dual-channel 8-bit ADC, the MXT2088, on a parallel bus that the microcontroller reads by DMA: up to 100, 125, 140 or 90 MS/s per channel depending on the [[performance profile|Performance Profiles]], and up to 280 MS/s on CH1 with interleave. This mod replaces the MXT2088 with a fast ADC with an LVDS interface and an FPGA on an add-on board. The FPGA takes the samples from the ADC, can buffer and trigger on them at full speed, and passes the records to the microcontroller.

> [!NOTE]
> **Early stage.** This mod is being designed. The board, the firmware changes and the results will be described here.

It needs changes to the device hardware, a new board and its FPGA design, and a new capture path in OpenOSC.
