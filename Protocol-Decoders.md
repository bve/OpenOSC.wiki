Open **Analyze → Decoder → Protocol** on the oscilloscope, then **Protocol settings**. Enable the input channels before starting. Choose the input that carries each signal, set thresholds, and check that the record includes a complete message. The protocol list below covers **v0.23.31**. Earlier builds have fewer choices.

[SMBus and PEC](#smbus-and-pec) · [SWD](#swd) · [Serial and telemetry](#serial-and-telemetry) · [DCF77 and SDI-12](#dcf77-and-sdi-12) · [RS-485 and DMX512](#rs-485-and-dmx512) · [CSV export](#saving)

| Protocol | Lines | Main options |
| --- | --- | --- |
| **UART (TTL)** | RX on CH1 or CH2 | Baud (with **Detect baud**), data bits, parity, stop bits, idle level, bit order |
| **RS-232** | RX on CH1 or CH2, DC coupled | UART framing, negative idle and a separate threshold (0 V by default) |
| **RS-485** | Data+ on CH1, Data− on CH2, or receiver RO on one channel | UART framing, **Detect baud**, polarity and the CH1−CH2 threshold |
| **DMX512** | Same inputs as RS-485 | 250 kbaud, 8N2, LSB first, with selectable polarity |
| **I²C** | SDA and SCL, one channel each | Select the SDA channel |
| **SPI** | SCLK and data, one channel each | SPI mode 0–3, word bits, bit order, word start (pause) |
| **LIN** | One channel | Bit rate, checksum type, ID and data length |
| **CAN / ISO CAN FD** | CANH−CANL difference (CH1−CH2), or RXD on CH1 or CH2 | Bit rate, sample point, FD data rate and data sample point |
| **SMBus** | SDA and SCL | Command, message type, clock timeout and packet error code (PEC) |
| **SWD** | SWCLK and SWDIO | Turnaround, data phase after WAIT or FAULT, ACK and parity |
| **1-Wire** | One data channel | Reset, presence and data |
| **Modbus RTU** | One channel | UART settings and frame CRC |
| **WS2812** | One channel | Pulse-coded LED data |
| **IR** | One channel | NEC, RC-5, extended RC-5 and RC-6 |
| **MDIO** | MDC and MDIO | PHY address, direction and data |
| **MAVLink** | One channel | UART rate and polarity, 8N1 |
| **SBUS** | One channel | 100 kbaud, 8E2, selectable polarity |
| **CRSF** | One channel | 420 kbaud, 8N1 |
| **DShot** | One channel | Automatic rate detection, optional bidirectional telemetry |
| **DCF77** | One channel | Baseband pulses or AM carrier envelope |
| **SDI-12** | One channel | 1200 baud, 7E1, polarity and response CRC |

Adjust the threshold for the selected input, **Auto** or **Manual** hysteresis, and the minimum pulse width in the decoder menu.

**F1 (Protocol)** opens the protocol picker in the decoder panel. RS-232 **Auto** hysteresis reduces noise at the default 0 V threshold during decoding and baud detection.

## SMBus and PEC

Use the same two inputs as for I²C. Capture from START through STOP, including any repeated START (`Sr`). The write before `Sr` often supplies the command for a read. **Detail** identifies the message type, command and data. A clock held low for more than 25 ms within a transaction shows `TIM`.

| **Checksum** (PEC) | When to use it |
| --- | --- |
| **Auto** (default) | When the bus is unknown. Only a matching CRC-8 identifies the last byte as PEC. A data byte can match by chance. |
| **On** | When the device sends PEC. A mismatch is flagged `PEC`. Quick Command and Host Notify are exempt. |
| **Off** | When the device omits PEC. All bytes count as data. |

The checksum covers the message from START, including addresses on both sides of a repeated START. For transfers longer than 255 bytes, open **Detail** on the first row to see the full length, end condition and PEC result. A continuation row shows only its segment. A capture that ends before completion still shows **Incomplete**.

In [v0.23.31](https://github.com/bve/OpenOSC/releases/tag/v0.23.31), a Block Write with 255 data bytes to `0x08` is checked even when its final three bytes occupy a separate row. The CSV keeps the split and reports the PEC on the last row in `crc_model`, `crc_state` and `crc_received`.

[SMBus table and Detail screenshots](https://github.com/bve/OpenOSC/wiki/Screenshot-Gallery#protocol-decoders)

## SWD

Select the SWCLK channel. The other input carries SWDIO. Set the turnaround and whether the target sends a data phase after WAIT or FAULT. Include a line reset when possible so the decoder can align with the transfers.

Read the DP or AP request, register offset, direction, ACK, data word and parity. An AP read can return the result of an earlier request. This decoder passively observes the captured signals. The optional module's **Wireless SWD** programmer is a separate service.

## Serial and telemetry

For UART, RS-232 and RS-485, select **Data format** to switch between hex and ASCII in annotations and tables. If **Detect baud** reports too few samples per bit, increase the acquisition rate. If it reports too little activity, capture more transitions.

For DShot, select bidirectional mode to read ESC telemetry replies. SBUS and DShot have independent polarity and mode settings. For MDIO, select the channel carrying MDC and include the preamble where possible.

## DCF77 and SDI-12

- **DCF77** can decode the pulses from a receiver or the envelope of a 77.5 kHz carrier. In live Roll it assembles minutes across windows and retains up to 64 completed minutes. A `hist` row lies outside the current window. For AM, see [sample rate requirements](https://github.com/bve/OpenOSC/blob/main/docs/SCPI_DESKTOP.md#serial-decoder-results) if `RATE OUT` appears.
- **SDI-12** defaults to inverted polarity. A command ends in `!` and a reply in CR LF. Include the command to let the decoder determine whether a CRC is expected. `N/C` means the check was inconclusive.

## RS-485 and DMX512

Select a protocol under **Analyze → Decoder → Protocol**. In differential mode, connect Data+ to the physical CH1 input and Data− to CH2. Put both ground clips on the same verified signal common and set both channels to **DC**. The default CH1−CH2 threshold is 0 V. If the difference is negative during idle, select **Polarity → Inverted**.

If a shared scope ground would be unsafe, use an isolated RS-485 receiver and select **Source → Receiver RO on CH1/CH2**. Follow the connection guide before attaching the probes. [Wiring, electrical limits and settings](https://github.com/bve/OpenOSC/blob/main/docs/DECODER_RS485_DMX512.md#safe-connection)

For sparse RS-485 bursts, try **Auto Setup** in **Table** view. It uses the end of the idle interval to capture the first start bit. The live table keeps recent complete messages.

DMX512 **Detail** shows the START code, numbered data slots, BREAK and mark-after-break (MAB). Up to 512 data slots are decoded per packet. Use a capture of at least 23 ms to fit one full packet and check that the sample rate gives at least five points per bit.

<img src="https://raw.githubusercontent.com/bve/OpenOSC/v0.21.18/.github/images/decoder-dmx512-detail.png" width="320" alt="DMX512 packet detail with start code, numbered slots and BREAK and MAB timing">

## Views

| View | Shows |
| --- | --- |
| **Annotations** | The waveform with decoded values on a strip below it |
| **Split** | The waveform above, the event table below |
| **Table** | Only the event table (the capture keeps running) |

In a table, **Jump** moves the waveform to the selected event, and **Detail** shows everything about it: timing, flags, CRC and the full payload.

The status column shows `ok`, or why an event is doubtful: `?` (timing uncertain), `CUT` (event cut by the record's edge), parity, CRC or framing errors.

## How decoding works

- The record **on screen is decoded as a whole**. In RUN each new record is decoded again; in HOLD the held record stays decoded.
- Most protocols decode one record at a time. Gaps between captures can hide traffic. See the DCF77 Roll and RS-485 live table behavior above.
- The record's sample rate limits the bit rate: each bit needs at least a few samples. Use a faster timebase or a faster [[profile|Performance Profiles]] for fast buses.

## Saving

**Save CSV** in the decoder panel writes the decoded events to `/openosc/DECODE/DECnnnnn.CSV`. If there is no completed decode, the device shows the reason, such as a disabled source channel. Use `DEC:RES?` for the current result and `DEC:DATA?` to read its CSV. See [[SCPI Reference]]. DMX512 uses CSV v3 to include slot numbers, BREAK and MAB duration. Other protocols use CSV v2. [CSV fields](https://github.com/bve/OpenOSC/blob/main/docs/DECODER_RS485_DMX512.md#csv-and-scpi)
