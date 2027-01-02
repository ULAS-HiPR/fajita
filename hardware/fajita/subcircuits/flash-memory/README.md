# Flash memory

Records the engine's data on Fajita: the pressures, the temperatures and what the valves did.

Owner: Rory (proposed, to confirm). Serafina, who owns Fajita, reviews it with Seán.

**Only requirement 1 is decided.** Everything else is a proposal, and questions about it are welcome.

## Where to look

| You're working on | Read |
| --- | --- |
| The schematic (Rory) | [Why Fajita needs it](#why-fajita-needs-it) to [How we'll know it works](#how-well-know-it-works). Draw `flash-memory.kicad_sch` in this folder, in KiCad 10 |
| The firmware | [For the firmware](#for-the-firmware) |
| Propulsion (James) | [Still open](#still-open) |

**How firm each thing is:**

| Word | Can it change? |
| --- | --- |
| Physics | No |
| Team rule | Only if Seán agrees |
| Decided | Yes, with a good reason and the agreement of whoever decided it |
| Proposed | Yes. Question it |

**Nothing in this brief waits for the meeting on 5 January,** so it can start now. James's answer about the recording speed only changes which size of chip is fitted, not the drawing.

## Why Fajita needs it

1. After a test or a flight, propulsion wants to see what the engine did, moment by moment.
2. Fajita reads about eight sensors, up to 1,000 times a second. That's too much to send over CAN, which only carries slow
   readings (Ogma2's [D-2Nov.9](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md)).
3. So Fajita keeps the full-speed data itself, in a **flash memory**: a chip that remembers data with the power off.

It isn't needed to fly safely. If it fails, Fajita carries on and we lose the recording.

## What it has to do

| # | It has to | How firm | Where that comes from |
| --- | --- | --- | --- |
| 1 | Keep the data when the power goes | Decided | Serafina, 2 January ([D-2Jan.1](../../../../decisions.md)). If Fajita loses power, we still find out what the engine did |
| 2 | Store about 16 kB a second while the engine fires | Proposed | 8 sensors × 1,000 readings × 2 bytes. James hasn't confirmed the speed |
| 3 | Never stop Fajita from working if it fails | Proposed | It only records. The valves, the igniter and aborts matter more |
| 4 | Stay unselected while the MCU starts up | Proposed | So a stray signal can't write to it |
| 5 | Be readable afterwards over Fajita's USB-C | Proposed | Nothing has to be taken off the board |

## Copy Burrito's circuit

Burrito already has this circuit, drawn and reviewed, and it uses the same MCU. It's U3604 and the parts round it on
[03-sensors-storage](https://github.com/ULAS-HiPR/Ogma2/blob/main/hardware/burrito/03-sensors-storage.kicad_sch).
Copy it, with the changes listed below the table.

```mermaid
flowchart LR
  M["MCU"] -- "clock, through 22 Ω" --> F["Flash chip"]
  M -- "chip select" --> F
  M <-- "4 data lines" --> F
  M -- "reset" --> F
  V["3.3 V"] --> F
```

| Part on Burrito | Its job | Flash pin |
| --- | --- | --- |
| U3604, W25Q01JVSFIQ | The memory: 128 MB | |
| R3609, 22 Ω | Calms ringing on the clock line, the fastest signal here | 16, clock |
| R3605, 47 kΩ to 3.3 V | Keeps the chip unselected until the MCU is ready | 7, chip select |
| R3606 and R3610, 47 kΩ to 3.3 V | Hold the reset line high, so the chip doesn't reset by accident | 3, reset |
| R3607, 47 kΩ to 3.3 V | Stops this data line floating. At start-up it's the "write protect" pin | 9, data 2 |
| R3608, 47 kΩ to 3.3 V | Stops this data line floating | 1, data 3 |
| C3603, 4.7 µF, and C3604 to C3606, 100 nF each | Keep the supply voltage steady | 2, supply |

Data 0 is pin 15 and data 1 is pin 8. They go straight to the MCU. GND is pin 10.

**Rename the symbol and the footprint in Fajita's copy.** On Burrito they're called MX66L2G45GMI00, after an earlier chip
that couldn't be bought (Ogma2's D-9Dec.2). The pins are right.

### Proposed: copy Burrito's circuit, but leave out these three parts

| Leave out | What it does on Burrito |
| --- | --- |
| R3606 or R3610, one of the two 47 kΩ resistors on the reset line | Each holds the reset line high, so the chip doesn't reset by accident. One is enough |
| C3605 and C3606, two of the three 100 nF capacitors | Each was for another chip that has since been removed |

**Why they're on Burrito:** the flash used to have its own switched supply, with two **isolator** chips (U3602 and U3603)
between it and the MCU. The reset line needed a resistor on each side of the isolator, and each isolator had its own
100 nF capacitor. The switch and the isolators were removed later (Ogma2's D-27Nov.2), which joined the two sides
together. The resistors and capacitors stayed on the board. Fajita never has the isolators, so it doesn't need their parts.

**Keep C3604 (100 nF) right beside the flash's supply pin, and C3603 (4.7 µF) close by.** They're decoupling capacitors:
they give the chip quick bursts of current, so its voltage doesn't dip.

Leaving all three extra parts in would do no harm, so if you're unsure, keep them and ask Seán.

## Which chip?

| Chip | Size | Full-speed recording | Rough price for one | Notes |
| --- | --- | --- | --- | --- |
| **W25Q128JVFIQ** (proposed) | 16 MB | About 17 minutes | £2 | Simplest to use |
| W25Q01JVSFIQ, as on Burrito | 128 MB | About 2 hours 20 minutes | £26 | Two chips in one package, so the firmware has to switch between them |

Both come in the same package (SOIC-16, 300 mil), so **one footprint should take either**, and we can choose late. Check
that every pin matches in the two datasheets before relying on it.

**Why the small one is probably enough:** the full speed is only needed around ignition. Ten minutes of it is about 10 MB,
and recording 10 times a second for the other 6 hours adds about 3.5 MB (calculated).

## Connections

Proposed. The pins are Burrito's. They become final in Fajita's pin map, which Serafina is making.

| Label | In / out | What | MCU pin on Burrito |
| --- | --- | --- | --- |
| `+3V3` | in | Supply | |
| `GND` | in | Ground | |
| `FLASH_CLK` | in | Clock | PA3 |
| `FLASH_CS_N` | in | Chip select, low = selected | PE11 |
| `FLASH_IO0` | both ways | Data 0 | PD11 |
| `FLASH_IO1` | both ways | Data 1 | PD12 |
| `FLASH_IO2` | both ways | Data 2 | PE2 |
| `FLASH_IO3` | both ways | Data 3 | PD13 |
| `FLASH_RESET_N` | in | Reset, low = reset | Any free pin |

**Layout:** keep the flash close to the MCU, with the 22 Ω at the MCU's end of the clock line.

## Parts

Fill this in.

**Check stock first, on DigiKey.ie or Mouser.ie** (Seán's preference). If a part is out of stock, check its lead time. If
that isn't short, choose another part.

| Ref | Part | Maker | Datasheet | Stock | Why |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

## What could go wrong

| Fault | What happens | What we do |
| --- | --- | --- |
| The chip doesn't answer | No recording | Fajita reports "no recording" before filling and carries on |
| Power goes while writing | The last piece of data is damaged | The firmware marks each block, so a damaged one is skipped. The rest is safe |
| The memory fills up | It stops recording, or overwrites old data | Firmware: never overwrite the ignition data |

## How we'll know it works

| # | Test | Priority | Pass |
| --- | --- | --- | --- |
| 1 | Read the chip's ID number | **MUST, every board** | It matches the datasheet |
| 2 | Write a pattern, switch the board off and on, read it back | **MUST, first board** | Every byte matches |
| 3 | Record at full speed for a minute while a servo moves | **MUST, first board** | Nothing missing or damaged |
| 4 | Cut the power in the middle of a recording | Optional | Everything before the cut is still readable |

## For the firmware

Proposed. The schematic doesn't depend on this section.

- **Interface:** OCTOSPI1 in quad mode, 16 MHz to start, as on Burrito
  ([firmware interface](https://github.com/ULAS-HiPR/Ogma2/blob/main/docs/firmware-interface.md)).
- **Record slowly while waiting, and at full speed from just before ignition.**
- **Erase before the day, not on the pad.** Flash has to be erased before it's written again, and that's slow.
- **Recording never blocks anything.** If the flash is slow or dead, the valves and aborts carry on.
- On the 128 MB chip, the two halves are chosen with a "die select" command (C2h).

## Still open

### For James

| Question | Why it matters | Who needs the answer |
| --- | --- | --- |
| How fast do you want the data recorded, and for how long? | It decides between the 16 MB and the 128 MB chip | Parts list, firmware |

### For Seán

| Question | Why it matters | Who needs the answer |
| --- | --- | --- |
| Are you happy with the smaller chip? Burrito's firmware could be reused more directly with the same one | Price against one shared driver | Parts list, firmware |

## When it's due

Proposed: a first rough drawing by **Friday 8 January**, and ready for review by **Friday 15 January**. Put it on a branch
and open a draft pull request early, so Seán and Serafina can help while you work.
