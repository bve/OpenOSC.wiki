The Bode analyzer measures the frequency response of a circuit on the device. It plots gain and phase against frequency without a computer. It drives the circuit with the built-in generator and compares CH2 (the circuit output) with CH1 (its input). It works on the ZT703S and the ZT706S. On the ZT706S it has not been tested on a device yet.

<img src="https://raw.githubusercontent.com/bve/OpenOSC/main/.github/images/bode.png" width="400" alt="Bode plot of a twin-T notch with f1 and f2 cutoffs and an f0 marker beneath the notch and on the phase plot">

Recorded twin-T sweep replayed in the current interface.

## Connecting

1. Connect the generator output to the circuit input **and** to CH1.
2. Connect the circuit output to CH2.
3. On the oscilloscope, in RUN, enable both channels. Turn **Interleave CH1** off if it is active.
4. Open **Analyze → Bode (FRA)**.

CH1 is the live reference, so any change of the generator level with frequency divides out. The setup menu reminds you with *CH1: DUT input, CH2: DUT output*.

Bode opens only from the oscilloscope in RUN, outside USB Remote, with both channels on and no recording, zero calibration or Auto Setup running. A message names the missing condition.

> [!CAUTION]
> The USB port is not isolated from the measurement inputs. Be careful when you measure while the device is connected to a computer. See [[USB and Remote Mode]].

## Setup

The setup menu opens on **Run sweep**. **Drive** and **Sampling** are sub-pages, and **F4** returns from them to the main page.

```
BODE (FRA)
├── Start frequency ....................... 1-2-5 steps from 1 Hz, default 100 Hz
├── Stop frequency ........................ 1-2-5 steps up to the generator limit, default 100 kHz
├── Points/decade ......................... [5 | 10 | 20 | 50], default 10, at most 256 points
├── Run sweep ............................. action, the value shows the drive that will play
├── Drive →
│   ├── Drive ............................. [GEN: current level | Dedicated | Low | High | Custom]  (703)
│   │                                       GEN: amplitude  (706)
│   ├── Custom low code ................... 0 to high − 1  (703, Custom)
│   └── Custom high code .................. low + 1 to 4095  (703, Custom)
├── Sampling →
│   ├── Settle ............................ [0 | 20 | 50 | 100 | 200 | 500 | 1000 | 2000 ms], default 50 ms
│   └── Averages .......................... [1 | 3 | 10], default 1
├── Show plot ............................. after a sweep
├── Results ............................... after a sweep
└── Save CSV .............................. after a sweep
```

| Row | |
| --- | --- |
| **Start frequency**, **Stop frequency** | The sweep range. When the sweep starts, the top is limited by the generator (see below) |
| **Points/decade** | Log-spaced points. A wide range with many points per decade is capped at 256 points |
| **Drive** | ZT703S uses the generator's own level (**GEN**), **Dedicated**, **Low**, **High** or **Custom** DAC codes. The ZT706S uses the GEN amplitude set on the generator screen |
| **Custom low code**, **Custom high code** | ZT703S with Custom. DAC codes 0–4095, low below high. ←/→ step by 1, ↑/↓ by 100 |
| **Settle** | Wait after each frequency change before measuring. Give slow circuits more time |
| **Averages** | Records averaged at each point |
| **Results** | Peak or notch, the available −3 dB crossings, bandwidth, gain and phase margins |
| **Save CSV** | Saves the sweep |

The sweep always plays a sine. At low frequencies one capture can take several seconds.

Confirmed setup values are saved with the device settings at an orderly power-off, restart or Recovery entry. You can set up the next sweep and switch off without running it first. If a drive or profile lowers the generator limit, frequencies above it are limited at run time. The saved choices are available again when the generator can reach them.

If the generator stops with a DAC underrun during a sweep, Bode discards the interrupted average and measures the same frequency again after the settle time. A second underrun at the same frequency ends the sweep. The points measured so far stay in the plot, the table and the CSV.

### Generator limits

| | ZT703S | ZT706S |
| --- | --- | --- |
| Source | Built-in DAC sine | Generator module sine at the GEN amplitude |
| Top frequency | Set by the DAC rate at the running clock and the drive level, at most 344 kHz | Set by the amplitude, for example 10 MHz at 3.0 V and about 995 kHz at 5.0 V. 0 V is refused |
| Per point | Settle time, then the capture | The module confirms each frequency first (about 0.5 s), then the settle time and the capture |

## Keys

| Key | Action |
| --- | --- |
| **F1** | Start or stop the sweep |
| **F2** | Open Setup once the sweep ends or stops. **Back** returns to the result |
| **F3** | Cycle the views, both plots, gain at full height, phase at full height, the table. From Results, back to the plot |
| **F4** or **MODE** | Close the Bode analyzer and restore the oscilloscope |
| **MENU** | Switch the active cursor, A or B |
| **← / →** | Move the active cursor from point to point |
| **↑ / ↓** | Jump between markers on the plot, or page through the table |
| **HOLD/SAVE**, long press | Screenshot of the current Bode screen ([[Screenshots and Captures]]). The sweep keeps running |

When a sweep starts, cursor A stays on the first point and B follows the last measured point. The top line shows the frequency, gain and phase at the active cursor, and the **Δ B−A** line the difference from A to B. Missing values show as `--`. The header shows the progress, for example **Sweep 12/31**, and the result when it ends.

The gain and phase scales each fit the measured values, so the curves use the full height of their plots.

## Table and results

- The table lists each point by number with its frequency, gain and phase, and below it the signal level and input range of each channel at the active point.
- *part avg* marks a point with fewer good frames than **Averages** asked for.
- *low CH2* marks a point where the response was too small to report phase. The gain is an estimate and the phase cell shows `--`.
- **fc** labels the single −3 dB corner of a low-pass or high-pass response when the other side has a continuous passband through the end of the sweep. A gap or a falling second flank can leave a single bound labeled **f1** or **f2**.
- For band-pass and notch responses, **f1** is the lower cutoff and **f2** the upper cutoff. Band-pass cutoffs are 3 dB below the peak. Notch cutoffs are 3 dB below the passband on each side. When both bounds are available, **f0** marks the measured peak or minimum.
- The notch's **f0** label sits below its minimum. A dotted **f0** guide on the phase pane marks the frequency of a notch when the response is too small there and reliable phase samples show a jump on either side. The trace and the table leave the unavailable phase blank. The table can show **f0 low CH2** together.
- **Results** lists the available cutoffs and shows bandwidth, or notch width, when both are in the sweep. Cutoff frequencies are interpolated on a log frequency scale between valid points. Below them it lists the run's parameters, the drive and the rules used.
- Gain margin uses the −180° phase crossing. Phase margin uses the 0 dB gain crossing. With several crossings, the smallest margin is shown.

<img src="https://raw.githubusercontent.com/bve/OpenOSC/main/.github/images/bode-notch-table.png" width="400" alt="Bode table with f0 low CH2 and a missing phase value at the notch">

## CSV files

**Setup → Save CSV** writes a finished or stopped sweep to `/openosc/FRA/FRAnnnnn.CSV` ([[Files on the Device]]). The file starts with `# key=value` lines that describe the sweep, including the drive level (on the ZT706S the module amplitude in volts) and averaging. One row per point follows with the index, frequency, gain, phase, signal level, input ranges and quality flags.

## During a sweep

- Both channels are switched to AC coupling, with an Auto trigger on CH1 and no Roll.
- The capture uses 64K points, 32K per channel. V/div is adjusted at each point.
- The generator and capture commands over SCPI wait until the sweep ends.
- When the sweep ends, or you stop it or leave, the couplings, the capture settings and the generator settings come back as they were.

## Remote control

SCPI clients can drive the analyzer with `BODE:CONT`, `BODE:ACT`, `BODE:STAT?` and `BODE:DATA?`. For a sweep controlled by the computer, `WAV:TONE? <Hz>` measures gain and phase at one frequency from a paired CH1 and CH2 record and returns one CSV line. It leaves the generator as it is. [SCPI guide](https://github.com/bve/OpenOSC/blob/main/docs/SCPI_DESKTOP.md#single-frequency-measurements)
