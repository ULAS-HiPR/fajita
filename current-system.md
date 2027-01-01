# Fajita current system

Updated 30 December 2026. Decisions live in [decisions.md](decisions.md); this file states
what is true now. Nothing is designed, built or flown yet.

Owner: Serafina. Helpers: Rory, Arnav. Next milestone: schematics reviewed.

The working numbers, and who still has to answer what, are in "Fajita: the numbers we're
working from" in the [Notion brief](https://app.notion.com/p/3e3cc5f72fe281c1959de7809c5ae47d).
Where anything disagrees with [Ogma2's decisions](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md), Ogma2's decisions win.
One exception until Ogma2 catches up: power to the valve servos follows D-30Dec.1 here, not D-14Dec.10 and D-14Dec.13.

## Purpose

Run the engine's valves and sensors from fill to burnout, and leave the vehicle safe after an abort. Fajita is ours; propulsion sets its requirements, and it governs itself (D-20Nov.2).

## Must demonstrate

- Valve actuation and sensor readings on the bench with the real valves.
- Safe behaviour when bus 1 or Burrito drops out.
- A remotely controlled vent or offload after an abort (LV-0190).
- Six hours on the rail from the 2S actuator pack.

## Simple description of Fajita

Fajita is the engine control unit (PCB). It sits at the bottom of the rocket, by the main valves and the igniter, and does three things:

1. Opens and closes the 2 main valves (fuel, oxidiser) and the nitrous fill and lower vent (one valve or two: open). All are on/off ball valves, each turned by a DFRobot SER0064 servo (D-14Dec.13). Proposed: a Hall switch at each end of travel, to confirm the valve moved.
2. Fires 1 igniter: 1 e-match and 1 backup, the same e-match as Burrito.
3. Reads at least 3 PTs: chamber, igniter and nitrous tank. The part is open; a 5 V supply with 0.5–4.5 V output is proposed. About 4 thermocouples (type K or T) are planned, but whether Fajita or the e-reg boards read them is open.

The chamber PT also gates the hold-down release, at about 17 bar.

The e-reg valves are the only ones that turn to an angle. They belong to the e-reg boards.

Firmware (rough idea, to be detailed later): software decides what happens in each state: safe → fill → armed → fire. Any of those states can go to abort → vent.

## Interfaces

Set by Ogma2's decisions unless marked proposed. Changing one needs the other
owner's agreement and a row in both repositories.

| With | What | Ogma2 decision |
| --- | --- | --- |
| Burrito | CAN bus 1: Harwin Gecko-SL 3-way to Burrito's J501 (Fajita's end has to match), 500 kbit/s Classical CAN, two nodes, fixed termination. Carries permissions, mode, slow state and health; no sensor streams, nothing unsafe when stale. | D-18Nov.4, D-21Nov.13, D-2Nov.9 |
| 2S actuator pack | 6.0–8.4 V, on two inputs. **Servo power** comes through a fuse at the pack (25 A slow) and the keyed switch on the access panel; each servo then has its own protection on Fajita. **Electronics power** has its own small fuse and stays on with the key out. Neither passes through Churro, and nothing on Churro switches them. Fajita reports "servo supply OK" in its CAN health message. | D-14Dec.5, D-14Dec.10, D-14Dec.12, D-14Dec.13; D-29Dec.2 and D-30Dec.1 here |
| e-regs | Each is its own board. Both share one CAN line, on Fajita's second CAN port and never on bus 1: Fajita, then the nitrous tank's e-reg, then the fuel tank's, with 120 Ω on Fajita and on the last one. Fajita keeps the main valves and overpressure protection. Their power doesn't pass through Fajita; their valve servos share the switched servo wire, and each runs its own two vents from its electronics wire (D-30Dec.1 here). | D-21Nov.10, D-31Dec.3 |
| USB-C | One on Fajita, used during integration with the vehicle open; no firmware over CAN, nothing flashed on the rail. | D-19Nov.9, D-21Nov.4 |
| Access panel | The valve power switch: [what the panel has to provide](interfaces/valve-power-disconnect.md#what-the-access-panel-has-to-provide). | D-30Dec.1 here |
| Board size | 80 mm wide, any length. | D-21Nov.6 |

## Also known

- The MCU is the 100-pin STM32H563VIT6, like Burrito's (D-30Dec.2).
- With the valve power key out, Fajita can't move its vent, but the e-regs can still move theirs. Vent first, leave every vent open, then take the key out.
- A servo stays where it is when it loses power. What opens the nitrous vent if its board loses power is open: a spring-return actuator, a normally-open solenoid or a relief valve are the options so far.

## External rules

LV-0190 (remote vent or offload after an abort); LV-0030 (igniter armed and disarmed with nobody within 15 m); LV-0110, 0130, 0150 (loading); LV-1020 (hold-down); Appendix E1 (valve power disconnect); LV-0300–0320 (the 2S actuator pack: no LiPo, charged through the umbilical, 6 h); SE-0010–0030 (launch control, propulsion's).

## Parts one person can own (rough, not decided yet)

1. Servo outputs (power protection and signal for each servo) and valve position switches
2. Sensor front ends: pressure and temperature
3. The sequence and the links: fill, fire and abort logic with propulsion; bus 1 to Burrito; the vent path after an abort
4. Power and harness: the 2S feed, regulation, connectors, PTFE wire near the nitrous
5. Igniter driver: Arnav has this one, in [its own folder](hardware/fajita/subcircuits/igniter-driver/)

## Timeline

| Milestone | Date |
| --- | --- |
| Requirements captured | 14 December 2026 |
| Schematics reviewed | 5 January 2027 |
| PCBs laid out | 19 January 2027 |
| Design review | 2 February 2027 |
| PCBs ordered | 15 February 2027 |
| Boards in hand | 8 March 2027 |
| Testing, firmware and integration | from 8 March 2027 |
| All electronics on one table | 3 weeks before the integrated vehicle |

From the [Electronics page](https://app.notion.com/p/3c8cc5f72fe28092aaf7dc3baacb4f67)'s avionics timeline.

## State

Repository created 22 November 2026. No requirements, schematic, layout or
firmware yet. Shared circuits are being drawn in
[shared-circuits](https://github.com/ULAS-HiPR/shared-circuits). Open questions
are in [decisions.md](decisions.md#open) and the Notion numbers table.
