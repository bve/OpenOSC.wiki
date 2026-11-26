**Analyze → Decoder** decodes the captured record of CH1 and CH2. The decoders are new and still experimental; reports from real buses are welcome.

| Protocol | Lines | Main options |
| --- | --- | --- |
| **UART (TTL)** | RX on CH1 or CH2 | Baud (with **Detect baud**), data bits, parity, stop bits, idle level, bit order |
| **RS-232** | RX on CH1 or CH2, DC coupled | UART framing, negative idle and a separate threshold (0 V by default) |
| **RS-485** | Data+ on CH1, Data− on CH2, or receiver RO on one channel | UART framing, **Detect baud**, polarity and the CH1−CH2 threshold |
| **DMX512** | Same inputs as RS-485 | 250 kbaud, 8N2, LSB first, with selectable polarity |
| **I²C** | SDA / SCL on CH1 / CH2 | — |
| **SPI** | SCLK / data on CH1 / CH2 | SPI mode 0–3, word bits, bit order, word start (pause) |
| **LIN** | One channel | Bit rate, checksum type, ID and data length |
| **CAN / ISO CAN FD** | CANH−CANL difference (CH1−CH2), or RXD on CH1 or CH2 | Bit rate, sample point, FD data rate and data sample point |

Adjust the threshold for the selected input, **Auto** or **Manual** hysteresis, and the minimum pulse width in the decoder menu.

Since 0.21.19, **F1 (Protocol)** opens the protocol picker in the decoder panel. RS-232 **Auto** hysteresis reduces noise at the default 0 V threshold during decoding and baud detection.

## RS-485 and DMX512

Select a protocol under **Analyze → Decoder → Protocol**. In differential mode, connect Data+ to the physical CH1 input and Data− to CH2. Put both ground clips on the same verified signal common and set both channels to **DC**. The default CH1−CH2 threshold is 0 V. If the difference is negative during idle, select **Polarity → Inverted**.

If a shared scope ground would be unsafe, use an isolated RS-485 receiver and select **Source → Receiver RO on CH1/CH2**. Follow the connection guide before attaching the probes. [Wiring, electrical limits and settings](https://github.com/bve/OpenOSC/blob/v0.21.18/docs/DECODER_RS485_DMX512.md#safe-connection)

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
- Each record is decoded on its own, and the gap between records is always shown.
- The record's sample rate limits the bit rate: each bit needs at least a few samples. Use a faster timebase or a faster [[profile|Performance Profiles]] for fast buses.

## Saving

**Save CSV** in the decoder panel writes the decoded events to `/openosc/DECODE/DECnnnnn.CSV`. If there is no completed decode, the device shows the reason, such as a disabled source channel. Over USB the same data is available with the `DECode:` commands ([[SCPI Reference]]). DMX512 uses CSV v3 to include slot numbers, BREAK and MAB duration. Other protocols use CSV v2. [CSV fields](https://github.com/bve/OpenOSC/blob/v0.21.18/docs/DECODER_RS485_DMX512.md#csv-and-scpi)
