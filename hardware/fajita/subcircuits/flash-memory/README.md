# Flash memory

Records the engine's data on Fajita: the pressures, the temperatures and what the valves did.

Owner: not named yet. Serafina, who owns Fajita, reviews it with Seán.

**The brief isn't written yet, and nothing here is decided.** What we know so far:

- CAN doesn't carry sensor readings at full speed (Ogma2's
  [D-2Nov.9](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md)), so Burrito can't record them for Fajita.
- Burrito's circuit can be copied. Both boards use the 100-pin STM32H563, so the pins are the same too: PA3 clock,
  PE11 chip select, PD11, PD12, PE2 and PD13 data
  ([firmware interface](https://github.com/ULAS-HiPR/Ogma2/blob/main/docs/firmware-interface.md)).
- On Burrito it's U3604 and the parts around it, on
  [03-sensors-storage](https://github.com/ULAS-HiPR/Ogma2/blob/main/hardware/burrito/03-sensors-storage.kicad_sch).
- The part is a W25Q01JVSFIQ, 128 MB. The symbol and the footprint are still called MX66L2G45GMI00, the 256 MB one
  that couldn't be bought (D-9Dec.2).

## What it has to do

| # | It has to | Where that comes from |
| --- | --- | --- |
| | | |

## Connections

| Label | In / out | What |
| --- | --- | --- |
| | | |

## Parts

| Ref | Part | Maker | Datasheet | Stock | Why |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

## How we'll know it works

| # | Test | Pass |
| --- | --- | --- |
| | | |

## Still open

| Question | Who answers | Why it matters |
| --- | --- | --- |
| How fast does propulsion want the data recorded, and for how long? | James | It sets the size. Eight sensors at 1000 readings a second make about 16 kB/s, so 128 MB lasts about two hours (calculated). A smaller chip may do |
