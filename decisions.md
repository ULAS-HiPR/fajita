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
| D-30Dec.1 | 30 Dec | **The valve servos get their own power wire from the 2S actuator battery, with one fuse at the battery and one keyed switch on the access panel. It feeds Fajita's three servos and each e-reg's valve. The boards' electronics get separate fused wires, so they stay on, and each e-reg runs its own two vents from its electronics wire.** Details: [valve power disconnect](interfaces/valve-power-disconnect.md). | No main, fill or e-reg valve can open while people are around the feed system, even if the software misbehaves, and we can still read the pressures. EuRoC recommends it (Appendix E1), it isn't required. A switch on Fajita would leave the e-regs' valves live, and one switch for the whole battery feed would turn the boards off. A small key signal to each board would rely on a chip. Serafina proposed it; Seán approved it, 3/5. The e-regs' vents came off the key after his review of 30 Dec, so one break can't stop every vent (LV-0190). Accepted: one more wire down the downcomer, one wire back up that splits between the tanks for the e-regs, two power inputs per board, 22 A through the panel at the very worst, and four vents that can still move with the key out, so they're left open. | The fuse: 25 A slow for five SER0064 servos, more if the valves get a stronger one (James, 5 January); the switch and its vibration test (access panel team); O-9 |
| D-30Dec.2 | 30 Dec | **Fajita's MCU is the 100-pin STM32H563VIT6, the same as Burrito's flight MCU.** | Fajita needs about 52 pins (rough count) and the 64-pin version has about 49 to use. The same chip as Burrito also makes the firmware much easier. Seán agreed. | The pin map; three or more CAN links on a chip with two CAN ports |
| D-29Dec.2 | 29 Dec | **Each servo's feed has its own protection on the board, smaller than the battery's fuse.** | 8.4 V touching a thin GND wire may not open the big fuse: through 3 m of 26 AWG only about 19 A flows (calculated), so the wire burns first. Agreed with Seán. | Which part: a slow fuse of about 5 A (Seán) or an eFuse |
| D-29Dec.1 | 29 Dec | **The e-reg boards' power doesn't pass through Fajita.** They connect to the 2S battery's feeds themselves; D-30Dec.1 says which feeds. | It keeps the e-regs' current off Fajita's board and connector. Agreed with Seán. | Kione records it in the e-reg repository (its O-3) |

## Proposed

| ID | Date | Proposal | Why | Downside | Alternative | Smallest test |
| --- | --- | --- | --- | --- | --- | --- |

## Open

| ID | Question | Who answers | Note |
| --- | --- | --- | --- |
| O-1 | Propulsion's requirements | James / propulsion | Due at the EuRoC meeting, Thu 26 Nov, 6pm |
| O-2 | Each valve's unpowered state, and what opens the vent if PROP or Fajita dies | Serafina with propulsion | A vent that opens by itself without power is on the list for the meeting on 5 January. Jay wants normally open solenoids (Seán, 30 Dec) |
| O-3 | What Fajita does if Burrito, CAN or the operator link drops mid-fill | Serafina |  |
| O-4 | Whether the vent command after an abort travels on Fajita's own link or on Burrito's radio over bus 1 | Serafina with Seán |  |
| O-5 | Integration date | James |  |
| O-6 | The chamber, assumed for 4 January | Propulsion |  |
| O-7 | What carries the igniter's remote arm (LV-0030): a wire from the rail cabinet or Burrito's radio | Serafina, with Jay and James | Goes with O-4. More in the [igniter driver](hardware/fajita/subcircuits/igniter-driver/README.md#still-open) |
| O-8 | Which e-match: its all-fire current, no-fire current and resistance | James | Burrito's isn't chosen either |
| O-9 | Do servos move the e-regs' two vents each? Seán thinks so (30 Dec) | Kione with James | They run from each e-reg's electronics wire, not the key's (D-30Dec.1). Two stuck is about 9 A, which sizes that wire and its fuse |

## Replaced

| ID | Was | Replaced by |
| --- | --- | --- |
