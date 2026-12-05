These screenshots show how the horizontal trigger line and the right-edge level marker move with **↑** and **↓** on the **Trigger** card.

## Bench setup

| Setting | Value |
| --- | --- |
| Instrument | ZT703S with OpenOSC v0.23.17 |
| Performance profile | 200/100 MHz |
| Input | Internal 1 kHz square wave connected to CH1 |
| Channel | CH1 AC, ×1, 500 mV/div |
| Timebase | 200 µs/div |
| Trigger | CH1 rising edge, Auto sweep |

Each key press started at −37.5 mV. Up set +18.75 mV and Down set −93.75 mV. The dashed line and marker moved in the expected direction in all 24 configurations, and the acquisition remained triggered. The recorded waveforms measured 999.99–1000.02 Hz.

### Baseline at 0 mV

<img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/baseline-zero.png" width="320" height="240" alt="ZT703S live screen, 1 kHz square wave on CH1, trigger level 0 mV">

## Interpolation and Noise reject

These configurations use the Vectors trace style and Average ×1. At 200 µs/div, the trace is drawn using sample aggregation. The interpolation column names the selected setting.

[Peak](#peak) · [HD mean](#hd-mean) · [Auto (HD/Peak)](#auto-hdpeak) · [Other display options](#other-display-options)

### Peak

| Mode | After Up (+18.75 mV) | After Down (−93.75 mV) |
| --- | --- | --- |
| Linear, Noise reject off | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/peak-linear-reject-off-up.png" width="320" height="240" alt="Peak · Linear, Noise reject off · After Up"> | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/peak-linear-reject-off-down.png" width="320" height="240" alt="Peak · Linear, Noise reject off · After Down"> |
| Linear, Noise reject on | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/peak-linear-reject-on-up.png" width="320" height="240" alt="Peak · Linear, Noise reject on · After Up"> | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/peak-linear-reject-on-down.png" width="320" height="240" alt="Peak · Linear, Noise reject on · After Down"> |
| Sinc, Noise reject off | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/peak-sinc-reject-off-up.png" width="320" height="240" alt="Peak · Sinc, Noise reject off · After Up"> | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/peak-sinc-reject-off-down.png" width="320" height="240" alt="Peak · Sinc, Noise reject off · After Down"> |
| Sinc, Noise reject on | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/peak-sinc-reject-on-up.png" width="320" height="240" alt="Peak · Sinc, Noise reject on · After Up"> | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/peak-sinc-reject-on-down.png" width="320" height="240" alt="Peak · Sinc, Noise reject on · After Down"> |
| Spline, Noise reject off | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/peak-spline-reject-off-up.png" width="320" height="240" alt="Peak · Spline, Noise reject off · After Up"> | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/peak-spline-reject-off-down.png" width="320" height="240" alt="Peak · Spline, Noise reject off · After Down"> |
| Spline, Noise reject on | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/peak-spline-reject-on-up.png" width="320" height="240" alt="Peak · Spline, Noise reject on · After Up"> | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/peak-spline-reject-on-down.png" width="320" height="240" alt="Peak · Spline, Noise reject on · After Down"> |

### HD mean

| Mode | After Up (+18.75 mV) | After Down (−93.75 mV) |
| --- | --- | --- |
| Linear, Noise reject off | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/hd-mean-linear-reject-off-up.png" width="320" height="240" alt="HD mean · Linear, Noise reject off · After Up"> | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/hd-mean-linear-reject-off-down.png" width="320" height="240" alt="HD mean · Linear, Noise reject off · After Down"> |
| Linear, Noise reject on | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/hd-mean-linear-reject-on-up.png" width="320" height="240" alt="HD mean · Linear, Noise reject on · After Up"> | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/hd-mean-linear-reject-on-down.png" width="320" height="240" alt="HD mean · Linear, Noise reject on · After Down"> |
| Sinc, Noise reject off | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/hd-mean-sinc-reject-off-up.png" width="320" height="240" alt="HD mean · Sinc, Noise reject off · After Up"> | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/hd-mean-sinc-reject-off-down.png" width="320" height="240" alt="HD mean · Sinc, Noise reject off · After Down"> |
| Sinc, Noise reject on | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/hd-mean-sinc-reject-on-up.png" width="320" height="240" alt="HD mean · Sinc, Noise reject on · After Up"> | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/hd-mean-sinc-reject-on-down.png" width="320" height="240" alt="HD mean · Sinc, Noise reject on · After Down"> |
| Spline, Noise reject off | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/hd-mean-spline-reject-off-up.png" width="320" height="240" alt="HD mean · Spline, Noise reject off · After Up"> | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/hd-mean-spline-reject-off-down.png" width="320" height="240" alt="HD mean · Spline, Noise reject off · After Down"> |
| Spline, Noise reject on | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/hd-mean-spline-reject-on-up.png" width="320" height="240" alt="HD mean · Spline, Noise reject on · After Up"> | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/hd-mean-spline-reject-on-down.png" width="320" height="240" alt="HD mean · Spline, Noise reject on · After Down"> |

### Auto (HD/Peak)

| Mode | After Up (+18.75 mV) | After Down (−93.75 mV) |
| --- | --- | --- |
| Linear, Noise reject off | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/auto-linear-reject-off-up.png" width="320" height="240" alt="Auto (HD/Peak) · Linear, Noise reject off · After Up"> | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/auto-linear-reject-off-down.png" width="320" height="240" alt="Auto (HD/Peak) · Linear, Noise reject off · After Down"> |
| Linear, Noise reject on | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/auto-linear-reject-on-up.png" width="320" height="240" alt="Auto (HD/Peak) · Linear, Noise reject on · After Up"> | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/auto-linear-reject-on-down.png" width="320" height="240" alt="Auto (HD/Peak) · Linear, Noise reject on · After Down"> |
| Sinc, Noise reject off | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/auto-sinc-reject-off-up.png" width="320" height="240" alt="Auto (HD/Peak) · Sinc, Noise reject off · After Up"> | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/auto-sinc-reject-off-down.png" width="320" height="240" alt="Auto (HD/Peak) · Sinc, Noise reject off · After Down"> |
| Sinc, Noise reject on | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/auto-sinc-reject-on-up.png" width="320" height="240" alt="Auto (HD/Peak) · Sinc, Noise reject on · After Up"> | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/auto-sinc-reject-on-down.png" width="320" height="240" alt="Auto (HD/Peak) · Sinc, Noise reject on · After Down"> |
| Spline, Noise reject off | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/auto-spline-reject-off-up.png" width="320" height="240" alt="Auto (HD/Peak) · Spline, Noise reject off · After Up"> | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/auto-spline-reject-off-down.png" width="320" height="240" alt="Auto (HD/Peak) · Spline, Noise reject off · After Down"> |
| Spline, Noise reject on | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/auto-spline-reject-on-up.png" width="320" height="240" alt="Auto (HD/Peak) · Spline, Noise reject on · After Up"> | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/auto-spline-reject-on-down.png" width="320" height="240" alt="Auto (HD/Peak) · Spline, Noise reject on · After Down"> |

## Other display options

These configurations use Peak sample reduction, Linear interpolation and Noise reject off. Each row changes one display option.

| Mode | After Up (+18.75 mV) | After Down (−93.75 mV) |
| --- | --- | --- |
| Points | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/trace-points-up.png" width="320" height="240" alt="Other display options · Points · After Up"> | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/trace-points-down.png" width="320" height="240" alt="Other display options · Points · After Down"> |
| Envelope | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/trace-envelope-up.png" width="320" height="240" alt="Other display options · Envelope · After Up"> | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/trace-envelope-down.png" width="320" height="240" alt="Other display options · Envelope · After Down"> |
| Average ×4 | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/average-4-up.png" width="320" height="240" alt="Other display options · Average ×4 · After Up"> | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/average-4-down.png" width="320" height="240" alt="Other display options · Average ×4 · After Down"> |
| Average ×16 | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/average-16-up.png" width="320" height="240" alt="Other display options · Average ×16 · After Up"> | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/average-16-down.png" width="320" height="240" alt="Other display options · Average ×16 · After Down"> |
| Average ×64 | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/average-64-up.png" width="320" height="240" alt="Other display options · Average ×64 · After Up"> | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/average-64-down.png" width="320" height="240" alt="Other display options · Average ×64 · After Down"> |
| Peak Hold | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/peak-hold-up.png" width="320" height="240" alt="Other display options · Peak Hold · After Up"> | <img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/trigger-level-200-100/peak-hold-down.png" width="320" height="240" alt="Other display options · Peak Hold · After Down"> |

See [Oscilloscope trigger controls](Oscilloscope#trigger) and [Performance Profiles](Performance-Profiles).
