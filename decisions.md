# Fajita decisions

One row per decision, newest first. **Decided** rows override older text
anywhere in this repository. **Proposed** rows wait for the owner. **Open**
rows need an answer and someone to give it. **Replaced** rows are kept so old
references still resolve. Only Serafina moves a row to Decided.

IDs: `D-<day><month>.<n>`, as in Ogma2 (D-2Dec.1 is the first decision of
2 December).

Decisions about the core that bind Fajita live in [Ogma2's decisions](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md);
[current-system.md](current-system.md) lists them.

## Decided

| ID | Date | Decision | Why | Still to check |
| --- | --- | --- | --- | --- |
| D-2Jan.1 | 2 Jan | **Fajita records its engine data in memory that keeps it when the power goes.** | If Fajita loses power, we still find out what the engine did | How fast and for how long, which sets the chip's size (James) |
| D-30Dec.1 | 30 Dec | **The valve servos get their own power wire from the 2S actuator battery, with one fuse at the battery and one keyed switch on the access panel. It feeds Fajita's three servos and each e-reg's valve. The boards' electronics get separate fused wires, so they stay on, and each e-reg runs its own two vents from its electronics wire.** Details: [valve power disconnect](interfaces/valve-power-disconnect.md). | No main, fill or e-reg valve can open while people are around the feed system, even if the software misbehaves, and we can still read the pressures. EuRoC recommends it (Appendix E1), it isn't required. A switch on Fajita would leave the e-regs' valves live, and one switch for the whole battery feed would turn the boards off. A small key signal to each board would rely on a chip. Serafina proposed it; Seán approved it, 3/5. The e-regs' vents came off the key after his review of 30 Dec, so one break can't stop every vent (LV-0190). Accepted: one more wire down the downcomer, one wire back up that splits between the tanks for the e-regs, two power inputs per board, 22 A through the panel at the very worst, and four vents that can still move with the key out, so they're left open. | The fuse: 25 A slow for five SER0064 servos, more if the valves get a stronger one (James, 5 January); the switch and its vibration test (access panel team); O-9 |
| D-30Dec.2 | 30 Dec | **Fajita's MCU is the 100-pin STM32H563VIT6, the same as Burrito's flight MCU.** | Fajita needs about 52 pins (rough count) and the 64-pin version has about 49 to use. The same chip as Burrito also makes the firmware much easier. Seán agreed. | The pin map. Its two CAN ports are taken: Burrito has one, and the two e-regs share the other (Ogma2 D-31Dec.3). The ground cable gets a CAN controller chip ([ground-link](hardware/fajita/subcircuits/ground-link/README.md)) |
| D-29Dec.2 | 29 Dec | **Each servo's feed has its own protection on the board, smaller than the battery's fuse.** | 8.4 V touching a thin GND wire may not open the big fuse: through 3 m of 26 AWG only about 19 A flows (calculated), so the wire burns first. Agreed with Seán. | The part: an electronic fuse (Seán, 2 January), shared circuit [11-servo-out](https://github.com/ULAS-HiPR/shared-circuits/tree/main/circuits/11-servo-out), once Serafina has checked it |
| D-29Dec.1 | 29 Dec | **The e-reg boards' power doesn't pass through Fajita.** They connect to the 2S battery's feeds themselves; D-30Dec.1 says which feeds. | It keeps the e-regs' current off Fajita's board and connector. Agreed with Seán. | Kione records it in the e-reg repository (its O-3) |

## Proposed

| ID | Date | Proposal | Why | Downside | Alternative | Smallest test |
| --- | --- | --- | --- | --- | --- | --- |
| D-30Dec.6 | 30 Dec | **Both e-matches must read as connected before people leave the pad.** James to confirm, with the e-match's no-fire current (O-8) | A bad one can still be replaced then | People are close while the test current runs, so it has to stay far below the no-fire current | Check only after everyone has left. Safer, but a bad one means walking back | Two resistors in place of the e-matches: unplug each in turn, and only that one reads open |
| D-30Dec.5 | 30 Dec | **The igniter's arm has its own wire from the ground, beside the CAN wire that stays on until lift-off.** Jay and James to agree. Answers O-7 | It can be armed with nobody within 15 m (LV-0030), the fire command can't arm it, and it disarms by itself when the wire comes off | Launch control needs a second output. One more wire that has to pull out cleanly at lift-off | Burrito's radio, which isn't proven yet | Pull the wire while it's armed: it disarms |
| D-30Dec.4 | 30 Dec | **Each e-match has its own switches, and the backup fires only if the igniter's pressure hasn't risen in time.** James to confirm, with how long to wait | One broken e-match or switch doesn't stop the launch. Two e-matches on one switch would also hide an open one | A second set of switches. It relies on the igniter's pressure sensor | Fire both at once | Resistors in place of the e-matches and no pressure rise: the second one fires after the wait |
| D-30Dec.3 | 30 Dec | **Igniter first, valves second: the main valves open only once the igniter's pressure has risen from its reading just before firing.** James to confirm. Details: [igniter driver](hardware/fajita/subcircuits/igniter-driver/README.md#what-serafina-has-chosen-30-december) | If the igniter never lights, no fuel flows. A stuck sensor never counts as lit | If that sensor fails, there's no launch, even with a good igniter. It could change if the igniter burns out before the valves are open (at least 0.5 s): a question for James | Open the valves on a timer | On the bench, feed in a steady pressure reading, then a rising one: the valves move only for the second |

## Open

| ID | Question | Who answers | Note |
| --- | --- | --- | --- |
| O-1 | Propulsion's requirements | James / propulsion | Due at the EuRoC meeting, Thu 26 Nov, 6pm |
| O-2 | Each valve's unpowered state, and what opens the vent if PROP or Fajita dies | Serafina with propulsion | A vent that opens by itself without power is on the list for the meeting on 5 January. Jay wants normally open solenoids (Seán, 30 Dec) |
| O-3 | What Fajita does if Burrito, CAN or the operator link drops mid-fill | Serafina |  |
| O-4 | Whether the vent command after an abort travels on Fajita's own link or on Burrito's radio over bus 1 | Serafina with Seán |  |
| O-5 | Integration date | James |  |
| O-6 | The chamber, assumed for 4 January | Propulsion |  |
| O-7 | What carries the igniter's remote arm (LV-0030): a wire from the rail cabinet or Burrito's radio | Serafina, with Jay and James | D-30Dec.5 proposes the wire. Goes with O-4. More in the [igniter driver](hardware/fajita/subcircuits/igniter-driver/README.md#still-open) |
| O-8 | Which e-match: its all-fire current, no-fire current and resistance | James | Burrito's isn't chosen either |
| O-9 | Do servos move the e-regs' two vents each? Seán thinks so (30 Dec) | Kione with James | They run from each e-reg's electronics wire, not the key's (D-30Dec.1). Two stuck is about 9 A, which sizes that wire and its fuse |

## Replaced

| ID | Was | Replaced by |
| --- | --- | --- |
