# Fajita decisions

[ This file hasn't been filled in yet ]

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
| O-2 | Each valve's unpowered state, and what opens the vent if PROP or Fajita dies | Serafina with propulsion |  |
| O-3 | What Fajita does if Burrito, CAN or the operator link drops mid-fill | Serafina |  |
| O-4 | Whether the vent command after an abort travels on Fajita's own link or on Burrito's radio over bus 1 | Serafina with Seán |  |
| O-5 | Integration date | James |  |
| O-6 | The chamber, assumed for 4 January | Propulsion |  |
| O-7 | What carries the igniter's remote arm (LV-0030): a wire from the rail cabinet or Burrito's radio | Serafina, with Jay and James | D-30Dec.5 proposes the wire. Goes with O-4. More in the [igniter driver](hardware/fajita/subcircuits/igniter-driver/README.md#still-open) |
| O-8 | Which e-match: its all-fire current, no-fire current and resistance | James | Burrito's isn't chosen either |

## Replaced

| ID | Was | Replaced by |
| --- | --- | --- |
