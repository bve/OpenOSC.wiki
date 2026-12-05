> [!CAUTION]
> The USB port is not isolated from the measurement inputs. Be careful when you measure while the device is connected to a computer: see [[USB and Remote Mode]].

Two channels, 20 mV/div to 10 V/div, 10 ns/div to 20 s/div, with Auto, Normal and Single trigger, measurements, cursors, FFT, XY, MATH and [[Protocol Decoders]].

## Keys

| Key | Short press | Hold |
| --- | --- | --- |
| **F1 Scale** | Select Scale. ↑/↓ change V/div, ←/→ change time/div. Press F1 again to switch between enabled channels | Open **Probe** for the selected Scale channel |
| **F2 Position** | Select Position. ↑/↓ move the selected channel's zero, ←/→ pan. Press F2 again to switch between enabled channels | **Home view** by default: center both channel zero levels and reset zoom and pan. Can be set to **Reset zoom & pan** to keep the channel zero positions |
| **F3 Trigger** | Select Trigger. Press F3 again to cycle **Auto → Normal → Single**. ↑/↓ adjust the level and ←/→ adjust pretrigger | Set pretrigger to 50% and set the level to the signal midpoint when a completed capture is available |
| **F4 Analyze / Cursor** | Open **Analyze** when cursors are off. With cursors enabled, select a cursor or step to the next one | Open the configured panel, **Cursor settings** by default |
| **MENU** | Open the panel for the selected control: Channel from Scale or Position, Trigger from Trigger, Analyze from Cursor | Settings |
| **HOLD** | Run / Stop | Save a screenshot |
| **AUTO** | **Quick** (default): start Auto Setup. **Classic:** reset pan. In either mode a tap cancels Auto Setup while it is running | **Quick:** open Zoom & Pan. **Classic:** start Auto Setup. Hold until the 2 s progress bar completes |
| **REL** | Cycle the available footer pages | Power off |

Tap **MODE** to open the multimeter or hold it for 1 s to open the generator. From the generator, tap **MODE** for the scope or hold it for the multimeter. See [[Controls]].

See [Scope shortcuts](https://github.com/bve/OpenOSC/wiki/Settings-Menu#scope-shortcuts) for the AUTO, F2 and F4 settings. The trigger source is selected in the Trigger panel. If you change trigger mode while stopped, it takes effect on the next RUN and the held record stays on screen.

**Pan direction** in **Settings → Display** chooses whether ←/→ move the view or the waveform in time views. In Position and Zoom & Pan, a tap moves the visible window by one division. A held key doubles the step every eight repeats, up to 8×. Panning back from either end can return to the original trigger position. The **PAN** label clears when the view returns to that position.

In **HOLD**, use Scale to set the next V/div and time/div. A calibrated held trace is redrawn at the chosen scale with the same samples. If Normal or Single is in WAIT and still showing the previous trace, the Scale card shows the next settings in the title and the displayed scale below it.

In RUN, if acquisition reuses the only record slot (for example, at 512K points on the ZT703S), panning applies to the next frame. In WAIT, panning a previous trace requires its record to still be available.

### Auto Setup

In **Quick**, tap AUTO and release to start. In **Classic**, hold AUTO until the 2 s progress bar completes. Releasing during the progress bar cancels the hold action. Successful Auto Setup resets zoom and pan. While Auto Setup is running, a tap cancels it and restores the previous acquisition settings, view and any held record. Changing V/div or time/div from Scale also cancels Auto Setup, then applies the requested step.

### Zoom & Pan

With a captured record in **Y-T** or **Y-T+FFT**, hold AUTO in **Quick** mode to open **Zoom & Pan**. ↑/↓ change the size of the visible window around the reference point, and ←/→ move it according to **Pan direction**. The zoom factor can be below 1× (for example, `1/2x`). The acquisition timebase stays at its selected value.

- **F4** returns to the previous control and keeps your work on the current view. **F1**, **F2** and **F3** select their respective controls. MENU opens the previous control's panel.
- The plot continues to show `ZOOM` or `PAN` after you leave the Zoom & Pan controls while the view is adjusted.
- A zoom-out step requires the full requested span to fit in the record. If a later capture is shorter than the active zoomed-out view, `ZOOM all` indicates that the whole record is visible.
- **Hold F2** to apply your configured reset. The view returns to 1× at the selected time/div and the horizontal position returns to the trigger reference.
- Zoom and pan changes made while stopped apply to the held record. RUN restores the working view from before HOLD. An explicit F2 reset also updates the working view.
- X-Y, standalone FFT, Roll and the decoder table have their own controls.

## Channel panel (MENU)

Select Scale or Position, then press MENU to open the channel panel. Each channel has enable, DC/AC coupling, V/div, analog zero, inversion, trace brightness, probe and density settings. **Hold F1** to open the probe picker directly.

**Settings → Display → Swap CH1/CH2** exchanges the on-screen channel labels, colors and measurement columns. The Channel and Trigger menus show both the display and physical input numbers while swapped. Captures, SCPI, calibration and decoder wiring use the physical input numbers.

The probe ratios are **1:1, 10:1, 50:1, 100:1, 500:1, 1000:1 and 10000:1**. The Position card abbreviates the last one as **X10K**. The factor scales V/div, trigger levels, measurements and cursors. The hardware input limits still apply.

**Trace brightness** is adjustable from 10–100% for each channel. Use **Analyze → Display → View → Grid brightness** to adjust the grid from 0–100%. Both controls step by 10% and default to 100%. Trace brightness also applies to Density, Glow, Persistence, Peak Hold and the XY trace (CH1). Channel labels and trigger markers keep their contrast.

## Trigger

With Trigger selected, press **MENU** to choose the type, source, level and mode (**Auto / Normal / Single**) or change **Noise reject** (on by default). **Analyze → Rearm Single** arms the next single shot. The trigger level keeps its voltage when you change V/div or the channel position. If a smaller V/div puts that voltage off the grid, the level waits at the edge and returns when you widen the range again. **Set level to 50%** on a signal centred on zero gives exactly 0 V. Hold ↑ or ↓ on the Trigger card to accelerate the level step up to 8×. An explicitly selected 0 V stays aligned as you change the channel position or V/div. SCPI reports the calibrated comparator threshold.

Since 0.21.19, **Type** offers Edge, Pulse width, Runt and Rise/fall time. The pulse and transition types let you set polarity or slope, voltage levels and a time condition. A complete pulse or transition must be present in the capture. Normal and Single rearm after a rejected candidate. [Trigger setup and SCPI](https://github.com/bve/OpenOSC/blob/v0.22.11/docs/SCOPE_TRIGGERS.md)

**Pretrigger** is the percentage of the record captured before the trigger. With the Trigger card selected, ←/→ change it by one percentage point per press and five per held repeat, within 0–100%. Right reserves more samples before the trigger in either **Pan direction** setting. In HOLD or after a completed Single, the new value applies to the next acquisition. Roll has its own continuous capture.

From 0.21.4, reaching either trigger level limit pulses the level arrow at the right edge for 0.5 s. A small warning triangle stays next to it until you move away from the limit. A fresh press against the limit repeats the pulse. The Trigger panel's **Level** row shows `(min)` or `(max)` at the corresponding limit.

**Center trigger** (trigger panel, or **Analyze → Display → View**) puts the trigger mark in the middle of the grid, clears the pan and sets Pretrigger to 50%. In HOLD it centres the displayed record and prepares the next capture. To adjust the pan numerically, use **Horizontal position** in View. The value is in thousandths of the record, from −1000 to +1000. ←/→ step by 1, ↑/↓ by 25, and holding ←/→ speeds up to 25.

- **Between samples.** When the trace is drawn between samples (Y-T or Y-T+FFT, zoomed in), it is placed where the drawn curve crosses the trigger level, between two samples. Fast signals such as 20 MHz at 100 MS/s then stay still from frame to frame. The samples and the exported data are unchanged.
- **Auto on a flat signal.** Auto accepts an edge only close to the real trigger event. A noise crossing far from it leaves the frame free-running, so a flat trace stays still.

See the [trigger level screenshot comparison](Trigger-Level-Screenshot-Comparison) for the 1 kHz square wave across interpolation and noise rejection settings.

### Video trigger

Choose **Trigger → Type → Video** for composite video sync. Select **PAL/SECAM** or **NTSC** under **Standard**. The **Sync on** choices are **Any field**, **Field 1**, **Field 2**, **Any line** and **Line**. Set **Line** to the line number when using the last choice.

Use negative polarity for standard composite sync and set the trigger level between the sync tips and blanking. Video triggering needs at least 1 MS/s. At fast timebases, a field or numbered-line trigger can lower the sample rate to fit the sync search window in the record. [Video trigger guide](https://github.com/bve/OpenOSC/blob/v0.22.21/docs/SCOPE_TRIGGERS.md#video)

### Synchronizing with a logic analyzer

For a low-voltage circuit with a common ground, you can use an edge on an analog signal as a timing marker. In a digitally controlled amplifier, keep CH1 on the analog input and CH2 on the output. Tap the CH1 signal in parallel with a high-impedance comparator. Set the comparator threshold to the scope's edge-trigger level and connect its logic output to a spare input on the logic analyzer. Use a logic level the analyzer accepts.

Arm both devices on the same edge. Give the analyzer enough pretrigger history to capture any digital activity that precedes it. On the PC, align the scope's trigger point with the comparator edge in the logic capture. The comparator delay and each device's sample interval limit the accuracy. USB and Wi-Fi arrival times are suitable for coarse coordination. A dedicated trigger input or output requires a hardware connection and firmware support. [Discussion #235](https://github.com/bve/OpenOSC/discussions/235)

## Cursors

1. Hold **F4** with the default **Cursor settings** shortcut. Select the channel and enable **Time cursors**, **Voltage cursors** or both.
2. Press **F4** for **Back**. The Cursor card opens on **Time A**, or **Level a** when only voltage cursors are on.
3. Use ←/→ to move time or frequency cursors and ↑/↓ to move level cursors. Tap **F4** to select the next enabled line. **MENU** opens Analyze.

Standalone FFT labels the first frequency cursor **Freq A**.

## Analyze (F4)

When F4 shows **Cursor**, press MENU from the Cursor card to open Analyze.

| Row | What it does |
| --- | --- |
| Measurements | Up to four measurements **per channel**: frequency, period, Vpp, RMS, AC RMS, mean, min, max, duty, pulses per frame and the hardware frequency counter |
| Cursors | Off, Time, Level or Time+Level (Frequency in FFT). Shows Δt, 1/Δt or ΔV |
| Display | Sections as sub-pages, **Back** returns to the parent menu. View (Y-T, X-Y, FFT or Y-T+FFT), samples (Peak / HD mean / Auto), interpolation (linear, sin(x)/x, spline; Sinc by default for a new or reset theme), averaging, persistence (including infinite), grid style and square grid, MATH, a reference waveform and the frequency counter overlay |
| Layout | Order of the waveform, the measurements and the soft-keys |
| Colors | Color schemes: Current, High contrast, Daylight, Amber, or custom RGB per element |
| Acquisition | Record depth and sample rate |
| Decoder | [[Protocol Decoders]] |
| Rearm Single | Arm the trigger for a new single capture |
| Save waveform CSV.gz, Save waveform RAW.gz | Stream the current record to `/openosc/CAPTURES` as gzip. See [[Screenshots and Captures]] for the file browser and formats |
| FFT spectrum | Up to 2048 points; Rectangular, Hann, Hamming or Blackman window; dBFS or linear |
| Center channels, Reset pan, Trigger 50% | Quick actions |
| Bode (FRA) | Gain and phase of a circuit against frequency ([[Bode Analyzer]]) |

From 0.22.0, **Analyze → Display → View → MATH** identifies its trace on the plot, for example **MATH 1+2** or **MATH 1-2**. The label uses the displayed channel numbers and sits below the frequency counter overlay when visible. **MATH N/A** means the trace is unavailable, for example when an input is off. From 0.22.1, the default palette uses green for the MATH trace and label.

From 0.22.17, choose an available channel in **Analyze → Display → FFT → FFT source** to show its spectrum. Choose **Off** to return to Y-T. To overlay the spectrum on the time trace, choose **Y-T+FFT** under **Analyze → Display → View**.

## Square grid

The default grid has 10 × 8 divisions. **Analyze → Display → View → Square grid** fits a plot spanning 10 × 5 square divisions. Major lines and vertical tick marks are spaced from the horizontal center axis. The top and bottom edges cut through the outer half divisions. This grid also applies to standalone FFT. **Grid** and **Grid brightness** apply to both layouts.

<img src="https://raw.githubusercontent.com/wiki/bve/OpenOSC/images/scope/square-grid-centered.png" width="320" alt="Centered square grid in Full mode with half divisions at the top and bottom">

- Y-T keeps ten time divisions. The plot height covers five times the selected V/div, compared with eight on the default grid.
- X-Y uses ten CH1 divisions across and five CH2 divisions up, each at its channel's V/div.
- On the built-in screen layout the grid lines are 29 pixels apart. The grid is centred in the plot area, which leaves a few unused pixels at the edges.
- Trigger level limits and Auto Setup use the five-division height. Auto Setup chooses V/div so the signal fills a similar share of the plot as on the default grid.
- Both grids use the same sample window for Screen measurements. Switching grids clears persistence, peak hold and the reference trace.
- The choice is saved in the theme on orderly power-off, restart or Recovery entry. [Theme key](https://github.com/bve/OpenOSC/wiki/Files-on-the-Device#theme-key-added-in-the-02210-pre-release)

## Persistence, Density, Glow and History

- **Persistence** (**Analyze → Display → History**): earlier frames fade in three brightness steps by age and disappear after the chosen time, in Y-T and X-Y. The trail keeps fading while no new frames arrive. HOLD freezes the accumulated view; **Infinite** keeps the trail until **Clear history and reference**.
- **Density** in the per-channel **Channel** panel works in Y-T and Y-T+FFT. **Colors** grades the trace by hit frequency. Set **Density duration** to 0.1, 0.2, 0.3, 1 or 3 s to fade older traces even while waiting for a trigger. **Auto** follows Persistence, with a 1 s default when Persistence is off. **Mono** varies the brightness of the channel color or a swatch selected under **Density color**. HOLD freezes the density. Use **Clear history and reference** to clear it manually.
- **Glow** (**Analyze → Display → Capture rendering**): a soft halo around the trace in Y-T and X-Y. It costs some speed, for example 39 instead of 46 frames per second.
- **Capture CHn reference** and **Clear history and reference** confirm the action with a message. A reference that cannot be taken says why, for example *Reference needs a visible Y-T channel*.

**Digital gain** in **Analyze → Display → View** sets per-channel trace gain, with presets of 1%, 25%, 50%, 75%, then 25% steps from 100% to 6400%. 100% is unity. If a custom theme has an in-between value, stepping snaps to the next preset in the direction you pressed.

## Readouts

The footer shows two measurements per channel by default, frequency and Vpp. With two channels on, tap **REL** to reach readouts 3–4 if configured. With one channel on, it can show all four readouts on one page. Each value keeps its place, and the unit prefix changes only after a clear change of the value.

- **FC** is the live hardware frequency counter. It keeps updating in HOLD. `FCf` means the count was filtered (bounce or narrow pulses removed); `FC?` means the count is not confirmed.
- **f~ / T~** are estimated from the spectrum of the record when there are fewer than eight points per period.
- A value that cannot be measured is shown as missing.

In the 0.22.0 pre-release, **Analyze → Measurements → Short window f/T → From the counter** can fill in frequency and period when a window contains fewer than four periods and cannot measure its own frequency. It needs a settled hardware count close to the time of the record. A less certain count is marked with `~`. Duty and pulse count still come from the waveform. The default is **Off**. [SCPI measurement fields](https://github.com/bve/OpenOSC/blob/v0.22.0/docs/SCPI_DESKTOP.md#measurements)

## Frequency counter overlay

**Analyze → Display → Frequency counter** shows the hardware counter over the waveform:

| Row | |
| --- | --- |
| **Counter** | Off (default), CH1 or CH2 |
| **Readings averaged** | 1, 3 or 10 settled readings |
| **Decimals** | Auto (default) or 2–6 decimal places for settled readings |
| **Clock correction** | ±1000 ppm, to match the counter to a reference |

In **Auto**, the displayed precision follows the count and averaging. A fixed choice applies to the overlay and **FC** readout. The footer can show fewer places if space is tight. The counting mode determines the measurement resolution.

The 0.22.0 pre-release adds two options in this section.

| Row | Behavior |
| --- | --- |
| **No edges counted** | **No signal** (default) or **Trace f (~)**. If a clean hardware count reports zero edges, a recent waveform sampled at 80 MS/s or more can supply its edge-derived frequency to the overlay and the FC readout. The estimate is marked `~` and uses the waveform's timebase. SCPI counter commands still return the hardware reading. |
| **CH1 below 5 kHz** | **Gate** (default) or **Timed edges**. Timed edges measures the interval between edges for slow signals on the physical CH1 input, improving resolution. It returns to gated counting for fast, missing or noisy edges. CH2 uses gated counting. With **Swap CH1/CH2** on, the menu shows the label assigned to the physical CH1 input. |

## Roll mode and record depth

With **Rolling → Auto** in Acquisition and **Auto** trigger selected, timebases of 200 ms/div and slower run in continuous **Roll** mode. The newest samples fill the rightmost part of the plot. Completed columns keep their samples as the trace scrolls.

Set the budget with **Analyze → Acquisition → Record memory** or **Settings → Device → Performance → Record memory**. The choices are 64K, 128K, 256K and 512K points across all enabled channels. Two enabled channels share the budget equally.

**Analyze → Acquisition → Deep memory** controls how extra memory beyond 64K is used:

- **Longer record** (default) captures a longer time span at the selected time/div so you can pan farther. A longer capture takes more time to complete.
- **Higher sample rate** uses the extra memory to increase sample rate where possible, up to the hardware limit.

The status bar shows the displayed capture's budget. A label such as `<512K` means the record used fewer points than the 512K budget. From 0.21.11, the label keeps the same font size when the prefix appears or disappears. At fast timebases, the capture plan can reserve some memory for DMA. **Analyze → Acquisition → Captured** shows the exact sample count per channel and the number of channels. **Sample rate** shows the rate of that capture. Roll and imported records show their stored length in the status bar.

The strip beside the label shows the portion of the record on screen and the trigger position. In HOLD, the label and strip follow the held record even if you change the budget for the next acquisition.

![Scope record overview showing a capture shorter than its 512K budget](https://raw.githubusercontent.com/bve/OpenOSC/main/.github/images/scope.png)

## Performance profile

The sample rate depends on the [[profile|Performance Profiles]]: 100, 140 or 90 MS/s per channel.

**Interleave CH1** doubles the CH1 sample rate when CH1 is the only channel: up to 200, 280 or 180 MS/s. It is experimental on the ZT703S; on the ZT706S **Auto** keeps the built-in rules ([[Performance Profiles]]).
