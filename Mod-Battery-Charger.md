> [!WARNING]
> Hardware mods mean opening the device and soldering. You do them entirely at your own risk: a mistake can damage the device for good. See [[Hardware Mods]].

This modification applies to boards with a charger set to 4.35 V. A Li-ion cell specified for 4.20 V requires a charger with a matching regulation voltage.

## Charger variants

| Part number | Package | Nominal charge voltage |
| --- | --- | --- |
| ME4086BSPG (ME4086B) | ESOP-8 | 4.35 V |
| ME4086ASPG (ME4086A) | ESOP-8 | 4.20 V |

Both are single-cell versions. [Micro One ME4086 datasheet, selection guide and pin assignment](https://www.onwaytech.com/static/upload/datasheet/ME4086ESPG.pdf#page=3)

If your board uses the **ME4086BSPG**, the proposed 4.20 V replacement is the **ME4086ASPG**. Confirm the fitted part, package, and pinout on your board revision. The 18650 designation describes the cell size. Use the cell datasheet to check the permitted charge voltage and current.

> [!NOTE]
> **Work in progress.** The part numbers and voltages come from the datasheet. Board-specific rework and validation steps are still pending.

- The firmware needs no change for this mod. The battery indicator already counts 4.20 V as 100 % (**Settings → Display → Status bar → Battery**).
- Before normal use, verify the charger voltage and current against the limits in the cell datasheet.
