# Ground link

Connects Fajita to the ground over CAN, through a cable, while the rocket is on the rail.

Owner: Arnav or Rory (proposed, to confirm), whoever has more time. Serafina, who owns Fajita, reviews it with Seán.

**Nothing here is decided yet,** and some of it waits for the propulsion and avionics meeting on Tuesday 5 January. Those
parts are marked **[After 5 Jan]**.

## What may change after 5 January

| Question for the meeting | If the answer is different from what we expect |
| --- | --- |
| Is the cable definitely CAN? | If not, this circuit changes completely. The fallback is [RS-485](#why-an-extra-can-chip) |
| How long is the cable? | It sets how fast the link can run. The drawing stays the same |
| What's at the other end, and who makes it? | It decides the connector, the plug at the rocket's skin and the 120 Ω at the far end |

**What's safe to do before then:** read this brief and the datasheet, and choose the crystal. **Don't draw it until we know
the cable is CAN.**

## Where to look

| You're working on | Read |
| --- | --- |
| The schematic (Arnav or Rory) | [What it's for](#what-its-for) to [How we'll know it works](#how-well-know-it-works). Draw `ground-link.kicad_sch` in this folder, in KiCad 10 |
| The firmware | [For the firmware](#for-the-firmware) |
| The ground cable | [For the ground cable](#for-the-ground-cable) |
| Propulsion (James, Jay) | [Still open](#still-open) |

**How firm each thing is:**

| Word | Can it change? |
| --- | --- |
| Physics | No |
| EuRoC rule | No |
| Team rule | Only if Seán agrees. These are for safety |
| Decided | Yes, with a good reason and the agreement of whoever decided it |
| Proposed | Yes. Question it |

## What it's for

1. On the pad, people on the ground tell Fajita what to do: fill, stop, vent, abort and fire. Fajita sends its readings back.
2. Those messages go through a cable, which comes off at lift-off.
3. The link uses **CAN**: two wires that carry messages, with error checking built in. Fajita's other links use it too.
4. **The problem:** Fajita needs three CAN links, but its MCU only has two CAN ports.

| Link | Port |
| --- | --- |
| Burrito | The MCU's first CAN port (decided, Ogma2's [D-18Nov.4](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md)) |
| Both e-regs | The MCU's second CAN port (decided, Ogma2's [D-31Dec.3](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md)) |
| The ground | **This circuit** |

5. **The fix:** a **CAN controller**, a small chip that does the same job as the MCU's own CAN port. The MCU talks to it over SPI.

```mermaid
flowchart LR
  M["MCU"] <-- "SPI" --> C["CAN controller (this circuit)"]
  C <-- "TX and RX" --> T["Transceiver, protection, connector (05-can)"]
  T <-- "2 wires and a reference" --> G["Cable to the ground"]
  X["Crystal"] --> C
```

**This folder is only the controller and what it needs.** The transceiver, the chip that drives the two wires, comes from
[05-can](https://github.com/ULAS-HiPR/shared-circuits/tree/main/circuits/05-can), as on the other links.

## Why an extra CAN chip?

| Option | Good | Bad |
| --- | --- | --- |
| **An extra CAN chip** (proposed; Serafina agreed on 31 December) | All the links work the same way | One more chip, and it needs its own crystal |
| RS-485 on a port the MCU already has | Fewer parts, good over long cables | We'd write the message checks ourselves. **This is the fallback if the ground box isn't CAN** |
| Share Burrito's link | No new parts | Against a decision: only Burrito and Fajita are on that link (D-18Nov.4) |
| Share the e-regs' link | No new parts | A damaged ground cable could stop the e-regs |
| A bigger MCU with three CAN ports | No extra chip | The MCU is decided (D-30Dec.2), and it's the same as Burrito's |

The extra chip goes on the ground link because that's the only one not needed in flight.

## What it has to do

| # | It has to | How firm | Where that comes from |
| --- | --- | --- | --- |
| 1 | Pass the ground's commands to the MCU, and Fajita's readings back | Proposed | Launch control belongs to propulsion (SE-0010 to SE-0030) |
| 2 | Let the nitrous and the fuel be vented or emptied from a distance after an abort | EuRoC rule | LV-0190. The vent command comes down this link |
| 3 | Show a broken link as broken, never as a good one | Team rule | Old or missing messages count as Safe ([AGENTS.md](../../../../AGENTS.md)) |
| 4 | Stay quiet while the MCU starts up or resets | Proposed | A half-started chip mustn't disturb the link |
| 5 | Not take the other CAN links down if it fails | Proposed | It has its own chip and its own wires |
| 6 | Run from 3.3 V | Proposed | The MCU runs from 3.3 V, so the signals match |

**The igniter's arm doesn't go through this link.** It has its own wire, in the [igniter driver](../igniter-driver/).

## The chip: MCP2518FD (proposed)

From Microchip's [datasheet](https://ww1.microchip.com/downloads/aemDocuments/documents/OTH/ProductDocuments/DataSheets/External-CAN-FD-Controller-with-SPI-Interface-DS20006027B.pdf).
Proposed part: MCP2518FDT-H/SL, in SOIC-14. It runs from 2.7 to 5.5 V, and its SPI goes up to 20 MHz. It can also do the
newer, faster CAN FD, which we don't use.

| Pin | Name | Connect it to |
| --- | --- | --- |
| 1 | TXCAN | The transceiver's TXD, in 05-can |
| 2 | RXCAN | The transceiver's RXD, in 05-can |
| 3 | CLKO/SOF | Nothing |
| 4 | INT | An MCU pin with an interrupt. It says "a message is here" |
| 5, 6 | OSC2, OSC1 | The crystal and its two capacitors |
| 7 | VSS | GND |
| 8 | INT1/GPIO1 | Check in the datasheet what to do when it's unused. It can be an input, and an input mustn't float |
| 9 | INT0/GPIO0/XSTBY | It can put the transceiver to sleep. If 05-can doesn't need that, treat it like pin 8 |
| 10 | SCK | SPI clock |
| 11 | SDI | SPI data from the MCU |
| 12 | SDO | SPI data to the MCU |
| 13 | nCS | SPI chip select, with a pull-up to 3.3 V, so the chip stays unselected until the MCU is ready |
| 14 | VDD | 3.3 V, with a 100 nF capacitor right beside it |

**Choosing the crystal:** the chip takes 40, 20 or 4 MHz. Start with 40 MHz and check stock. Its two capacitors come from
the crystal's own datasheet: each is about twice the "load capacitance", minus twice the board's stray capacitance (often
guessed as 3 to 5 pF).

## Connections

Proposed. The MCU pins come from Fajita's pin map, which Serafina is making.

| Label | In / out | What |
| --- | --- | --- |
| `+3V3` | in | Supply |
| `GND` | in | Ground |
| `GLINK_SCK` | in | SPI clock |
| `GLINK_MOSI` | in | SPI data from the MCU |
| `GLINK_MISO` | out | SPI data to the MCU |
| `GLINK_CS_N` | in | Chip select, low = selected |
| `GLINK_INT_N` | out | Low = a message is waiting |
| `GLINK_CAN_TX` | out | To 05-can |
| `GLINK_CAN_RX` | in | From 05-can |

They start with `GLINK`, not `GND`, so nobody mistakes them for ground. They may have to change to match 05-can, which
isn't drawn yet.

**Give it its own SPI port if the pin map allows it** (proposed), not one shared with the thermocouples. Then a faulty
thermocouple chip can't block an abort command.

## Parts

Fill this in.

**Check stock first, on DigiKey.ie or Mouser.ie** (Seán's preference). If a part is out of stock, check its lead time. If
that isn't short, choose another part. On 1 January, both listed
thousands of the MCP2518FDT-H/SL. The counts change, so check again.

| Ref | Part | Maker | Datasheet | Stock | Why |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

## What could go wrong

| Fault | What happens | What we do |
| --- | --- | --- |
| The cable breaks or comes loose | No messages | After 1 s of silence, Fajita follows its rules for [a silent ground](#for-the-firmware) |
| The cable gets damaged slowly | More and more damaged messages | The chip counts errors. Fajita checks the count before filling |
| The controller chip dies | No messages | The same as a broken cable. Filling is refused |
| The crystal doesn't start | The chip doesn't work at all | Test 1 finds it on the bench |
| The cable is plugged into another CAN socket | The wrong box is on the line | Label every socket. Before filling, each box has to say who it is |

## How we'll know it works

| # | Test | Priority | Pass |
| --- | --- | --- | --- |
| 1 | Write to one of the chip's registers over SPI, and read it back | **MUST, every board** | The same value comes back |
| 2 | Send messages both ways between Fajita and another CAN device for 10 minutes | **MUST, first board** | None lost, and the error count stays at 0 |
| 3 | Unplug the cable while it's running, then plug it back in | **MUST, first board** | Fajita notices within 1 s, and the link comes back by itself |
| 4 | Test 2 again through the real cable, at the real speed, with a servo moving **[After 5 Jan]** | **MUST, once** | The same |
| 5 | Reset the MCU while the other device is sending | Optional | The other device sees no errors |

The transceiver's own tests are in 05-can.

## For the firmware

Proposed. The schematic doesn't depend on this section.

- **Speed:** 500 kbit/s, ordinary (classical) CAN, like the other links. **[After 5 Jan]** A longer cable has to run slower,
  which is physics. A common guide is about 100 m at 500 kbit/s and 500 m at 125 kbit/s.
- **"I'm here" messages:** each box sends one 10 times a second, with a number that goes up each time.
- **The link counts as lost after 1 s of silence.** An abort command still acts at once.
- **Before filling:** the ground has to be talking, and the error count has to be low.

**When the ground goes silent** (Serafina agreed on 31 December; James to confirm):

| Stage | What Fajita does |
| --- | --- |
| Waiting | Nothing moves |
| Filling | Stops filling |
| Ready, tank full | Holds, and refuses to light. It vents by itself after 10 minutes (the 10 is a guess for James to set) |
| Ignition, clamps still on | Aborts |
| Clamps released, or flying | Carries on, because the cable is meant to come off |

## For the ground cable

Proposed. Who makes it isn't known yet. **[After 5 Jan]**

- It carries CAN H, CAN L and a reference wire. The igniter's arm wire can run beside it.
- **Two contacts for each wire**, so one bad contact changes nothing. 05-can's connector has six contacts and uses three, so
  there's room, but its pin table would need to change for this link. Agree that with Seán first.
- Its plug at the rocket pulls out at lift-off, so it can't lock. Clamp the cable to the rail near the plug.
- 120 Ω between CAN H and CAN L at **both** ends of the link: one on Fajita, one in the ground box.

## Still open

### For James and Jay, 5 January

| Question | Why it matters | Who needs the answer |
| --- | --- | --- |
| Is the cable definitely CAN? What box is at the other end, and who makes it? | Everything here depends on it | Schematic, ground cable |
| How long is the cable? | It sets the speed | Firmware, ground cable |
| Who makes the cable and the plug at the rocket's skin? | Somebody has to own it | Ground cable |
| Do you agree with what Fajita does when the ground goes silent? | See the table above | Firmware |

### For Seán

| Question | Why it matters | Who needs the answer |
| --- | --- | --- |
| Can this link's connector use two contacts for each wire? | 05-can leaves contacts 4 to 6 unused | Schematic, ground cable |
| If the ground cable breaks with the tank full, can the vent command come through Burrito's radio? | It's the backup ([O-4](../../../../decisions.md#open)) | Firmware |

### For the owner to propose, and Serafina to decide

| Question | Why it matters |
| --- | --- |
| Which crystal, and what to do with the unused pins 8 and 9? | They finish the drawing |

## When it's due

Proposed: start after the meeting, and have it ready for review by **Friday 15 January**. Put it on a branch and open a
draft pull request early, so Seán and Serafina can help while you work.
