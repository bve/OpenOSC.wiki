**Settings → Device → Performance → Run mode** selects the core clock and the oscilloscope sample rate. The switch is instant; no restart is needed.

| Profile | Core clock | Sample rate per channel | USB data |
| --- | --- | --- | --- |
| **200/100** (default) | 200 MHz | 100 MS/s | Yes |
| **280/140** | 280 MHz | 140 MS/s | No |
| **360/90** | 360 MHz | 90 MS/s | No |

- **USB** (SCPI, Remote mode) works only in **200/100**.
- **360/90** runs the microcontroller beyond its rated clock. It is offered for experiments; use it at your own risk.
- If a start at 360/90 is not confirmed, the next start uses 200/100 automatically and shows a message.
- While the generator streams from the DAC, the maximum sample rate is halved.
