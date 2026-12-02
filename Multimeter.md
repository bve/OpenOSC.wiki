> [!CAUTION]
> The USB port is not isolated from the measurement inputs. Be careful when you measure while the device is connected to a computer: see [[USB and Remote Mode]].

DC/AC voltage, millivolts, thermocouple temperature, DC/AC current, milliamps, resistance, continuity, diode and capacitance, with auto and manual ranges, HOLD modes, REL, statistics, trend and logging.

## Keys

| Key | Action |
| --- | --- |
| **F1** | Voltage group (each press: next function of the group) |
| **F2** | Resistance / continuity / diode / capacitance group |
| **F3** | Current group |
| **F4** | V/Ω jack cycles DC mV → AC mV → thermocouple temperature. mA jack cycles DC mA → AC mA |
| **AUTO / RANGE** | Short press: manual range, then the next range. Hold 2 s: auto range |
| **↑ / ↓** | Change the manual range. On the Trend screen, ↑ lengthens the window and ↓ shortens it |
| **← / →** | Primary / statistics / trend / analog dial view |
| **HOLD** | Hold, according to the HOLD mode below |
| **REL** | Use the current reading as the reference; press again to clear |
| **MODE** | Tap to go to the oscilloscope. Hold for 1 s to open the generator |
| **MENU** | Panel: range, display, statistics, HOLD, relative, CSV logging, serial output, layout and colors |

The function shown is the one the meter reports. Diode and continuity have no manual ranges. The multimeter chip controls whether diode mode beeps.

### Remembering functions

From 0.22.11, enable **Settings → Display → DMM: remember function** to return to the last function used in each key's group. For example, cycle F2 to **Diode** and switch to voltage with F1. The next F2 returns to **Diode**. Once the display confirms the function, pressing F2 again advances within the group.

The setting defaults to **Off**, which selects the first function when entering another group. When it is on, the instrument remembers functions used since power-on, including selections made over SCPI. On the ZT706S, recalling AC V.F.C. selects ordinary V AC. [Release notes](https://github.com/bve/OpenOSC/releases/tag/v0.22.11)

## HOLD modes

Set in **MENU → Measurement → Hold**:

| Mode | HOLD press | Shows |
| --- | --- | --- |
| **Manual** (default) | Freezes the reading; again: live | `HOLD` |
| **Delayed** | Counts down, then holds the next reading | `DELAY n`, then `HOLD` |
| **Stable** | Waits for a stable reading and holds it once | `WAIT`, then `HOLD` |
| **Auto** | Holds every new stable reading, again and again | `A-WAIT`, `A-HOLD` |

Options include delay (1–60 s), stable time (0.2–10 s), stable band and rearm threshold in **digits** of the last displayed position, and minimum number of readings. Pressing HOLD again cancels a countdown or releases the held value. Manual HOLD pauses the live trend and statistics. Delayed, Stable and Auto can hold the displayed value while readings continue to accumulate.

## Display

- Digital or analog dial view, rearrangeable (**MENU → Layout**), with custom colors.
- **MENU → Appearance → Preset**: **Custom** (your own look) or **Hybrid** (dark background, white scale, orange needle, amber digits). Choosing Hybrid keeps your Custom look, and choosing Custom brings it back; changing the look in Hybrid makes that your new Custom look. **Reset element** and **Reset all** confirm with a message.
- With **Bar graph** and **Statistics** off (**MENU**), the reading grows to 72 or 80 px and takes every free line.
- The function row shows the function's sign, and **REC** appears while CSV logging runs.
- From 0.22.0, resistance and capacitance use prefixes that preserve the measurement resolution in the reading, REL and statistics. A reading of 90 pF is valid on the 9.999 nF range. **Range** shows the upper limit of the active range, while the unit beside the digits belongs to the measured value.
- **Settings → Display → Reading digits size** offers **Normal**, with the unit to the right of the digits on the same line, and **Large** (default), with the unit above the digits at the right edge. The digital layouts in 0.22.11 also align the function and input-jack indicators and give the REL reference its own line. The analog view centers the number and unit together. Both views center `OL`.
- From 0.21.11, the digital bar graph labels follow the active measurement range and show its unit. For example, the 2.5 V range is labeled from 0 to 2.5 V in 0.5 V steps. The bar fill and the labels use the same scale.
- Analog dial labels use the reading's unit and sit clear of the arc and tick marks, including on wide Type K ranges.
- In diode test, the dial and bar use a 0–3.3 V scale on both models from 0.21.6. The scale appears on the first reading or `OL`.
- MIN, MAX and AVG can be reset from the panel. They share the unit beside the main reading when all three use it. With mixed prefixes, a hidden main unit or `OL`, each shows its own unit. The **Statistics** view is available when the **Statistics** setting is off. Turn the setting on to show these values on **Primary**.

![Digital multimeter bar graph with 0.5 V divisions on the 2.5 V range](https://raw.githubusercontent.com/bve/OpenOSC/main/.github/images/multimeter-range.png)

### Live trend

Select **MENU → Display → Trend**. From 0.22.11, ↑ lengthens the time window and ↓ shortens it, from 10 s to 1 h. The default is 1 min. The plot fills from the right, shows the window's minimum and maximum, and labels its time and value divisions. The chosen window is saved in the settings.

Manual HOLD pauses the plot and marks the break with two dashed lines when readings resume. `OL` interrupts the curve, and the break is kept when you change the window. The next valid reading in the same measurement context continues MIN, MAX and AVG. Resistance labels use Ω.

## DC charge counter

From 0.21.10, select **DC A** or **DC mA** to see the signed charge beside the range in the digital and analog layouts. Small totals are shown in **mAh**, and larger totals in **Ah**. A negative current subtracts charge.

- Switching DMM functions or entering the multimeter starts a new total. Range changes and repeated selections of the same function keep the total.
- Local HOLD and REL affect the displayed current. The counter still uses live readings before those display changes.
- Overload, invalid or missing readings, readings frozen or zeroed within the meter chip, and gaps longer than two seconds pause the calculation. The accumulated total is kept.

![DC milliamp screen with the mAh counter beside the range](https://raw.githubusercontent.com/bve/OpenOSC/main/.github/images/multimeter-charge.png)

## Thermocouple temperature

1. Connect the thermocouple to **COM** and **V/Ω**.
2. Set **MENU → Measurement → Thermocouple type** to B, E, J, K, N, R, S or T. The default is K.
3. Choose **Junction source** in the same menu and check the manual value if used.
4. Press **F4** until the thermometer appears. **Temp units** picks °C or °F.

| Junction source | Temperature used |
| --- | --- |
| **Manual** (default) | **Manual junction**, initially 25.0 °C. Enter the temperature where the thermocouple wires meet the copper leads. ←/→ step by 0.1 °C and ↑/↓ by 1 °C, from −50.0 to 100.0 °C |
| **MCU at startup** | The STM32 die temperature captured when the firmware starts |
| **MCU live** | The current STM32 die temperature, updated about once a second |

The die temperature can differ from the temperature at the terminals as the instrument warms up. The manual value and the chosen source are saved independently.

OpenOSC measures the thermocouple voltage in DC mV, adds the EMF of the cold junction and converts the sum with the NIST ITS-90 tables.

- HOLD, REL, the trend, MIN/MAX/AVG and CSV logging work in temperature. The CSV value column is in °C; the unit and text columns follow the chosen unit.
- The dial picks a scale segment that fits the reading: 0–100, 100–300, 300–600, 600–1000 and further, and −100–0, −300–−100 below zero.
- Changing the unit or the cold junction starts a new period: HOLD, REL and the statistics are reset.
- The range follows the DC mV range. To change it, go back to DC mV, select the range and reopen temperature mode.
- An open thermocouple is not detected in this mode.

## Link to the meter chip

If the meter chip stops answering, OpenOSC restarts its serial link up to 3 times, then power-cycles the chip with growing pauses and selects the function again. Readings taken before the function is active are dropped.

## Reading states

| Badge | Meaning |
| --- | --- |
| `LIVE` | Normal reading |
| `NO VALUE` | The meter shows dashes while it waits or changes range. Left out of statistics |
| `OVERLOAD` | `OL` on the display |
| `INVALID` | A reading that cannot be interpreted |
| `NO DATA` / `STALE` | No data from the meter, or old data |

## Logging

**CSV logging** in the Measurement panel writes live readings to `/openosc/LOGS/DMMnnnnn.CSV`. [[Screenshots and Captures]]

Since 0.21.19, **MENU → Measurement → Session log** can also record a timed session on the instrument. Choose **Interval** to record statistics for each time bucket or **Event** to log readings that leave a configurable band. Set a **Duration**, then select **Start session**. Sessions record elapsed time and save to `/openosc/LOGS/SESnnnnn.CSV`.

Open **Saved sessions** in the same menu to view a trend with a cursor, zoom and pan. Unfinished sessions remain viewable with the data written so far. [Session logging guide](https://github.com/bve/OpenOSC/blob/v0.22.21/docs/DMM_SESSION_LOGGING.md)
