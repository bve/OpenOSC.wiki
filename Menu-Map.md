Every menu and panel of OpenOSC on one page. Each branch shows how you get there; values in `[ ]` are the choices of a row. How to move through panels is described in [[Controls]].

- `→` marks a sub-page.
- `(703)` and `(706)` mark rows that exist on one model only.
- Rows marked *action* run when you press **MENU**.
- Version labels show the release that first added an option. The 0.22.21 stable release includes every option on this page.

## Settings (hold MENU for 1 s)

```
Settings
├── Display
│   ├── Brightness ........................ 10–100 %
│   ├── Top bar counter ................... [Off | FPS | Sample rate]
│   ├── Battery ........................... [Icon | Volts | Percent]
│   ├── Clock indicator ................... [Off | On]  L/M/H profile letter in the scope top bar
│   ├── Pan direction ..................... [Move view | Move waveform]
│   ├── Left key in menus ................. [Back | Step]
│   ├── Swap CH1/CH2 ...................... [Off | On]
│   ├── Scope shortcuts →
│   │   ├── AUTO key ...................... [Quick | Classic]
│   │   ├── F2 hold ....................... [Home view | Reset zoom & pan]
│   │   └── F4 hold ....................... [Cursor settings | Measurements | Acquisition |
│   │                                        Record memory | Interleave CH1 (where available)]
│   ├── Generator layout .................. order of the generator screen's blocks
│   ├── Tooltips →
│   │   ├── Usage tips .................... [Off | On]
│   │   ├── Action unavailable ............ [Off | On]
│   │   ├── Progress ...................... [Off | On]
│   │   ├── Completions ................... [Off | On]
│   │   ├── Advisory warnings ............. [Off | On]
│   │   └── Critical alerts ............... always on
│   ├── Menu contrast ..................... [Theme | High contrast]
│   ├── Appearance →
│   │   ├── Reload theme JSON ............. action
│   │   └── Use built-in theme ............ action
│   ├── Reading digits size ............... [Normal | Large]
│   └── DMM: remember function ............ [Off | On]  (0.22.11)
├── Files & USB
│   ├── Reload settings JSON .............. action
│   ├── Recovery / USB files .............. action: restart into Recovery
│   ├── USB controller .................... [Disabled | Enabled | Auto (0.22.0)]  (200/100 only)
│   ├── USB Remote ........................ action
│   ├── Screenshots ....................... screenshot viewer
│   ├── Clear screenshots ................. action (asks first)
│   ├── Waveforms ......................... file list with Delete (0.22.2)
│   └── Clear waveforms ................... action (asks first, 0.22.2)
└── Device
    ├── About ............................. version, model, libraries
    ├── Storage ........................... storage size, file system, free space
    ├── Performance →
    │   ├── Run mode ...................... [200/100 | 280/140 | 360/90]
    │   ├── Interleave CH1 ................ [Off | On: CH1 alone]  (703, experimental)
    │   │                                   [Off | On: CH1 alone | Auto: factory rules]  (706)
    │   ├── Record memory ................. total points of the enabled channels
    │   └── Restart device ................ action
    ├── Power →
    │   ├── Backlight timeout ............. [Off | 30 s | 60 s | 120 s]
    │   ├── Idle backlight ................ [Off | 5 | 10 | 15 | 20 | 25 %]
    │   ├── Auto power off ................ [Off | 15 | 30 | 60 min]
    │   ├── Wake on measurement ........... [Off | DMM | Scope | Both]  (0.22.0)
    │   ├── Power-off hold ................ [1 s | 1.5 s | 2 s]
    │   ├── Generator at startup .......... [Off | Restore last]
    │   ├── Battery gain .................. −10.0 to +10.0 %, in 0.1 % steps
    │   └── Battery offset ................ −250 to +250 mV, in 5 mV steps
    ├── Restore settings .................. action (asks first)
    └── Scope calibration →
        ├── Hardware zero (PWM) ........... action
        ├── Software zero ................. action
        ├── Gain →
        │   ├── Channel ................... [CH1 | CH2]
        │   ├── V/div ..................... 20 mV … 10 V
        │   ├── Reference at tip .......... number, 1 mV resolution
        │   ├── Reference step ............ [1 mV | 10 mV | 100 mV | 1 V | 10 V]
        │   ├── Probe ..................... shown: the channel's probe
        │   ├── Expected span ............. shown
        │   ├── Gain in force ............. shown
        │   ├── Start measurement ......... action
        │   ├── Factory gain .............. shown: CH1 / CH2
        │   ├── Match to other channel .... wizard: both channels on one square wave
        │   └── Use factory gain .......... action
        ├── Interleave offset (703) ....... action: measure with CH1 grounded
        ├── Interleave gain & timing (703)  wizard: sine tones on CH1, Save profile
        ├── Interleave offset → (706)
        │   ├── Offset .................... ±16 codes, 0.1 steps
        │   ├── In force / Saved .......... shown
        │   ├── Save ...................... action
        │   ├── Cancel .................... action
        │   └── Reset to factory .......... action
        ├── Reload calibration JSON ....... action
        └── Use factory zero .............. action
```

The main Settings menu also offers **Language** and **Wireless Module**. See [[Settings Menu]], [[Performance Profiles]], [[Calibration]] and [[USB and Remote Mode]].

## Oscilloscope

### Channel panel (F1 or F2, then MENU)

Hold F1 to open the **Probe** picker directly.

```
Channel panel
├── Channel ............................... [CH1 | CH2]
├── Enabled ............................... [Off | On]
├── Coupling .............................. [DC | AC]
├── Probe ................................. [1:1 | 10:1 | 50:1 | 100:1 | 500:1 | 1000:1 | 10000:1]
├── Scale / div ........................... 20 mV … 10 V
├── Analog zero ........................... position, 0–160
├── Invert ................................ [Off | On]
├── Trace brightness ...................... [10–100%]
├── Density ............................... [Off | Colors | Mono]
├── Density duration ...................... [Auto | 0.1 s | 0.2 s | 0.3 s | 1 s | 3 s]  (Colors, 0.22.20)
│                                            Auto follows Persistence, or 1 s with Persistence off
└── Density color ......................... [Channel | color swatches]  (Mono)
```

### Trigger panel (F3, then MENU)

The first F3 press selects Trigger. Further presses cycle Auto, Normal and Single. On the Trigger card, ↑/↓ adjust the level and ←/→ adjust pretrigger. Holding F3 sets pretrigger to 50% and sets the level to the signal midpoint if a completed capture is available.

```
Trigger panel
├── Type .................................. [Edge | Pulse width | Runt | Rise/fall time | Video]
├── Source ................................ [CH1 | CH2]
├── Edge / Polarity / Slope ................ depends on Type
├── Level or High level ................... number
├── Low level ............................. number (Runt or Rise/fall time)
├── Time .................................. [Less than | More than | Between | Outside | Any (Runt)]  (pulse and transition types)
├── Lower limit / Upper limit ............. number (when required by Time)
├── Standard, Sync on ..................... Video (0.22.11): [PAL/SECAM | NTSC],
│                                            [Any field | Field 1 | Field 2 | Any line | Line]
├── Line .................................. line number (Video with Sync on set to Line)
├── Mode .................................. [Auto | Normal | Single]
├── Pretrigger ............................ number, %
├── Center trigger ........................ action: mark to the centre, Pretrigger 50 %
├── Noise reject .......................... [Off | On]
└── Set level to 50% ...................... action
```

### Zoom & Pan (hold AUTO in Quick mode)

In Y-T or Y-T+FFT with a captured record, ↑/↓ zoom the visible window and ←/→ pan. Zoom-out requires the full requested span to fit in the record. F4 returns to the previous control and keeps the adjusted view, with `ZOOM` or `PAN` shown on the plot. Hold F2 to reset the view.

### Analyze (F4, or MENU from the Cursor card)

```
Analyze
├── Display →
│   └── Section ........................... [View | Capture rendering | Cursors | History | FFT |
│       │                                    Frequency counter]
│       ├── View
│       │   ├── View ...................... [Y-T | X-Y | FFT | Y-T+FFT]
│       │   ├── Channel ................... [CH1 | CH2]
│       │   ├── Zoom ...................... [1x | 2x | 4x … 256x]; Zoom & Pan can also show factors below 1x
│       │   ├── Horizontal position ....... −1000 to +1000 thousandths of the record (←/→ 1, ↑/↓ 25)
│       │   ├── Center trigger ............ action
│       │   ├── CHn visible ............... [Off | On]
│       │   ├── CHn invert ................ [Off | On]
│       │   ├── CHn digital gain .......... [1% | 25% | 50% | 75% | 100% … 6400%]
│       │   ├── CHn digital offset ........ number
│       │   ├── Grid ...................... [Full | Major | Axes | None]
│       │   ├── Grid brightness ........... [0–100%]
│       │   ├── Square grid ............... [Off | On]  10 × 5 divisions (0.22.10), every view (0.22.17),
│       │   │                               centred on a horizontal axis line (0.22.21)
│       │   └── MATH ...................... [Off | CH1+CH2 | CH1-CH2]
│       ├── Capture rendering
│       │   ├── Samples ................... [Peak | HD mean | Auto (HD/Peak)]
│       │   ├── Interpolation ............. [Linear | Sinc | Spline]
│       │   ├── Trace ..................... [Vectors | Points | Envelope]
│       │   ├── Average ................... [1 | 4 | 16 | 64]
│       │   ├── Peak hold ................. [Off | On]
│       │   └── Glow ...................... [Off | On]
│       ├── Cursors
│       │   ├── Channel ................... [CH1 | CH2]
│       │   ├── Time cursors .............. [Off | On]   (Frequency cursors in FFT)
│       │   ├── Voltage cursors ........... [Off | On]   (Level cursors in FFT)
│       │   ├── Cursor A time, Cursor B time
│       │   └── Cursor a level, Cursor b level
│       ├── History
│       │   ├── Persistence ............... [0 | 250 | 500 | 1000 | 5000 | 10000 ms | Infinite]
│       │   ├── Capture CHn reference ..... action
│       │   └── Clear history and reference  action
│       ├── FFT
│       │   ├── FFT source ................ [Off | CH1 | CH2]  (available channels, from 0.22.17)
│       │   ├── FFT window ................ [Rectangular | Hann | Hamming | Blackman]
│       │   ├── FFT scale ................. [Linear | dBFS]
│       │   └── FFT remove DC ............. [Off | On]
│       └── Frequency counter
│           ├── Counter ................... [Off | CH1 | CH2]
│           ├── Readings averaged ......... [1 | 3 | 10]
│           ├── Decimals .................. [Auto | 2 | 3 | 4 | 5 | 6]  (0.22.11)
│           ├── Clock correction .......... ±1000 ppm
│           ├── No edges counted ........... [No signal | Trace f (~)]  (0.22.0)
│           └── CH1 below 5 kHz ............ [Gate | Timed edges]  (0.22.0)
├── Measurements →
│   ├── CH1 readout 1–4, CH2 readout 1–4 .. [Frequency | Peak to peak | RMS | Period | Mean |
│                                            Minimum | Maximum | AC RMS | Duty | Pulses (rising edges) |
│                                            Hardware frequency / FCNT | Amplitude (Top - Bottom) |
│                                            Top (robust high) | Bottom (robust low) | Off]
│   ├── Measure over ...................... [Screen (visible window, fast) | Full record (every point)]
│   └── Short window f/T .................. [Off | From the counter]  (0.22.0)
├── Cursors ............................... [Off | Time | Level | Time+Level]  (Frequency in FFT)
├── Layout → .............................. Position 1, 2 …: order of the waveform, the readouts and the soft keys
├── Colors →
│   ├── Scheme ............................ built-in schemes or custom
│   ├── Element ........................... the screen element to change
│   ├── Source / Red / Green / Blue ....... the element's color
│   ├── Reset element ..................... action
│   └── Reset all ......................... action
├── Acquisition →
│   ├── Time / div ........................ 10 ns … 20 s
│   ├── Record memory ..................... total points
│   ├── Captured .......................... exact sample count per channel
│   ├── Sample rate ....................... shown
│   ├── Rolling ........................... [Auto | Off]
│   └── Deep memory ....................... [Longer record | Higher sample rate]
├── Decoder → ............................. see below
├── Rearm Single .......................... action
├── Save waveform CSV.gz .................. action (0.22.0)
├── Save waveform RAW.gz .................. action (0.22.0)
├── FFT spectrum .......................... action  (FFT settings in an FFT view)
├── Center channels ....................... action
├── Reset pan ............................. action
├── Trigger 50% ........................... action
└── Bode (FRA) → .......................... see [[Bode Analyzer]]
```

With the default shortcut, hold **F4** to open the Cursors section directly. Press **Back** to return to the Cursor card with Time A selected, or Level a if only voltage cursors are on. [Cursor controls](https://github.com/bve/OpenOSC/wiki/Oscilloscope#cursors)

Releases up to 0.21.19 offer **Save waveform CSV** and **Save waveform RAW** in place of the two gzip save actions shown above.

### Decoder (Analyze → Decoder)

The rows after **Update** depend on the protocol.

```
Decoder
├── Protocol .............................. [Off | UART (TTL) | I2C | SPI | LIN | CAN | RS-232 | RS-485 | DMX512]
├── View .................................. [Wave + annotations | Split | Decoder only]
├── Update ................................ [Complete | Live (unavailable)]
├── UART: RX line, Baud, Detect baud, Data bits [5–9], Parity [None | Even | Odd | Mark | Space],
│         Stop bits [1 | 1.5 | 2], Bit order [LSB first | MSB first], Idle level [High | Low (inverted)]
├── I2C:  SDA / SCL
├── SPI:  SCLK / data, SPI mode [0–3, CPOL/CPHA], Word bits, Bit order, Word start [After a pause | Manual start],
│         Pause or Start point
├── LIN:  LIN line, Baud, Checksum [Classic | Enhanced], Length of ID, ID 0xNN bytes
├── CAN:  Source [RXD on CH1 | RXD on CH2 | CANH CH1 - CANL CH2], Bit rate, Sample point,
│         FD data rate, FD data SP
├── RS-232: RX line, Baud, Detect baud, Data bits, Parity, Stop bits, Bit order, RS-232 threshold
├── RS-485: Source [Data+ CH1 - Data- CH2 | Receiver RO on CH1/CH2], RO line (receiver only),
│           Baud, Detect baud, Data bits, Parity, Stop bits, Bit order, Polarity
├── DMX512: same source and polarity choices as RS-485, with fixed 250 kbaud 8N2 timing
├── Threshold of each line ................ (CANH-CANL thr / CH1-CH2 thr in differential modes)
├── Hysteresis ............................ [Auto | Manual (mV)], then Hysteresis mV
├── Min pulse ............................. number
└── Save CSV .............................. action (when a decoder is on)
```

Details: [[Oscilloscope]], [[Protocol Decoders]].

## Multimeter (MENU)

```
Measurement panel
├── Range ................................. [Auto | Manual]  (None or Unknown where the function has no range)
├── Display ............................... [Primary | Statistics | Trend | Analog]
│                                            Statistics view appears when the Statistics setting is Off
├── Base colors ........................... color palette
├── Base digits ........................... digit typeface
├── Appearance →
│   ├── Preset ............................ [Custom | Hybrid]
│   ├── Base colors
│   ├── Element ........................... the screen element to change
│   ├── Color / Red / Green / Blue
│   ├── Font, Style
│   ├── Reset element ..................... action
│   └── Reset all ......................... action
├── Layout → .............................. order of the screen's blocks
├── Statistics ............................ [Off | On]
├── Bar graph ............................. [Off | On]
├── Relative .............................. [Off | On]
├── Hold →
│   ├── Mode .............................. [Manual | Delayed | Stable | Auto]
│   ├── Delay ............................. Delayed: the countdown
│   ├── Stable time, Stable band .......... Stable and Auto: what counts as stable
│   ├── Rearm threshold ................... Auto: change needed before the next hold
│   └── Min readings ...................... Stable and Auto
├── Reset statistics ...................... action
├── CSV logging ........................... [Off | On]
├── Session log →
│   ├── Start session / Stop session ....... action
│   ├── Mode .............................. [Interval | Event]
│   ├── Interval .......................... 1 s … 10 min (Interval mode)
│   ├── Duration .......................... 1 min … 7 days
│   ├── Event band ......................... 0.1 … 50 % (Event mode)
│   ├── Estimate .......................... projected file size
│   └── Saved sessions → ................... browse and view recorded sessions
├── Thermocouple type ..................... [B | E | J | K | N | R | S | T]
├── Junction source ....................... [Manual | MCU at startup | MCU live]
├── Manual junction ....................... −50.0 … 100.0 °C, 25.0 by default
├── Temp units ............................ [°C | °F]
└── Serial 115200 ......................... [Off | On]  (GEN on while the generator uses the jack)
```

Details: [[Multimeter]].

## Signal generator

F1 opens **WAVEFORM**, F3 opens **PARAMETERS** and F2 opens the frequency or sample-rate editor.

```
WAVEFORM (F1)
├── Wave .................................. [Sine | Square | Triangle | Half sine | Positive sine | Sawtooth]
│                                            Arbitrary (0.22.1)
├── AWG file ............................... load a CSV table (0.22.1)
├── Duty .................................. square waves
├── Level (703) / Amplitude (706)
└── Frequency or Sample rate .............. Sample rate with Arbitrary selected

PARAMETERS (F3)
├── Duty
├── Level (703) / Amplitude (706)
├── Square out (703) ...................... [Factory: DAC <1kHz | PWM always]
├── DAC min, DAC max (703)
├── Preset ................................ ready-made settings, Reference 1kHz (703)
├── Frequency
└── Layout ................................ order of the screen's blocks
```

Details: [[Signal Generator]].

## Recovery (hold F2 while the device starts)

```
OPENOSC RECOVERY
├── UPDATE FIRMWARE ....................... choose a file in /openosc/UPDATE/, CONFIRM
│   ├── DELETE UPDATE FILE? ............... [KEEP | DELETE]  KEEP is selected (0.22.21 Recovery)
│   └── START APPLICATION? ................ CONFIRM is selected
├── VIEW CALIBRATION ...................... built-in calibration data, read only
├── BACKUP FACTORY BOOT ................... copy of the boot block to /openosc/BACKUP/
├── CHECK / REPAIR FAT .................... report, then repair options
├── START APPLICATION ..................... CONFIRM
├── POWER OFF
└── FORMAT EXTERNAL DISK .................. CONFIRM; all files are lost
```

From the 0.22.21 Recovery, a successful installation asks whether to delete the update file. **MENU** keeps it because **KEEP** is selected. **F3** deletes the file, and **F2** or **F4** keeps it. The start prompt follows with **CONFIRM** selected. If the file cannot be deleted, the start prompt shows **CANNOT DELETE UPDATE FILE**. An update with `scripts/scpi_flash.py` keeps the file and starts the firmware without a prompt.

Details and screenshots: [[Recovery]].
