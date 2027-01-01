# Ground link

Connects Fajita to the ground over CAN, through a cable, while the rocket is on the rail.

Owner: not named yet. Serafina, who owns Fajita, reviews it with Seán.

**The brief isn't written yet, and nothing here is decided.** What we know so far:

- Fajita's STM32H563 has two CAN ports. One goes to Burrito (Ogma2's
  [D-18Nov.4](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md)) and the two e-regs share the other (agreed on
  31 December, still to go in the decisions). So this link needs a CAN controller chip beside the MCU.
- This folder is for that chip and what it needs. The transceiver, its protection and the connector are
  [05-can](https://github.com/ULAS-HiPR/shared-circuits/tree/main/circuits/05-can), as on the other links.
- The igniter's arm wire comes from the ground too, but it stays separate: it's in the
  [igniter driver](../igniter-driver/).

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
| What's at the other end of the cable, and does it speak CAN? | James and Serafina | Launch control is propulsion's (SE-0010 to SE-0030) |
