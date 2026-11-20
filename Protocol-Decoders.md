**Analyze → Decoder** decodes the captured record of CH1 and CH2. The decoders are new and still experimental; reports from real buses are welcome.

| Protocol | Lines | Main options |
| --- | --- | --- |
| **UART** | RX on CH1 or CH2 | Baud (with **Detect baud**; ←/→ step through three-digit rates that include the standard ones, ↑/↓ jump between standard rates), data bits, parity, stop bits, idle level, bit order |
| **I²C** | SDA / SCL on CH1 / CH2 | — |
| **SPI** | SCLK / data on CH1 / CH2 | SPI mode 0–3, word bits, bit order, word start (pause) |
| **LIN** | One channel | Bit rate, checksum type, ID and data length |
| **CAN / ISO CAN FD** | CANH−CANL difference (CH1−CH2), or RXD on CH1 or CH2 | Bit rate, sample point, FD data rate and data sample point |

For every protocol: threshold per channel (Auto or manual in mV), hysteresis and minimum pulse width.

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

**Save CSV** in the decoder panel writes the decoded events to `/openosc/DECODE/DECnnnnn.CSV`. Over USB the same data is available with the `DECode:` commands ([[SCPI Reference]]).
