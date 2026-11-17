**Can I damage my device?**
OpenOSC never writes to the protected boot block that holds the boot code and the calibration, and Recovery checks every image before erasing anything. Still, this is experimental firmware and you install it at your own risk. Make the boot block backup described in [[Installation]].

**Do I lose my calibration?**
No. The device's calibration data is only read. Your own oscilloscope corrections are separate files ([[Calibration]]).

**Which model do I have, and does it matter?**
It matters: each model has its own files. See [[Supported Devices]].

**Do updates keep my settings?**
Yes. Settings and calibration files are on the storage, not in the firmware ([[Updating]]).

**Why is USB not working at 280/140 or 360/90?**
USB data is only supported in the 200/100 profile ([[Performance Profiles]]).

**Why does USB disconnect when I switch between oscilloscope and multimeter?**
The device changes its instrument profile and reconnects ([[USB and Remote Mode]]).

**Can I edit settings on a computer?**
Yes, they are JSON files in `/openosc/SETTINGS` and `/openosc/UI` ([[Files on the Device]]).

**Is there live protocol decoding?**
The decoder works on each captured record as a whole; records are not stitched into a stream ([[Protocol Decoders]]).

**Is the generator output calibrated?**
No. On ZT703S the level is set in DAC codes and profiles; on ZT706S the amplitude is nominal ([[Signal Generator]]).

**Is there a language other than English?**
Not at the moment.

**Where do I ask questions?**
In [Discussions](https://github.com/bve/OpenOSC/discussions).
