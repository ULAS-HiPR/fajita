# Igniter driver

Fires the engine's igniter: two e-matches, one main and one backup.

Owner: Arnav. Serafina, who owns Fajita, reviews it with Seán.

**Not decided yet**, but Serafina has [chosen a direction](#what-serafina-has-chosen-30-december). Read that and the
[open questions](#still-open), then draw `igniter-driver.kicad_sch` in this folder, in KiCad 10. One sheet is one
e-match, and Fajita places it twice.

## What Serafina has chosen, 30 December

Proposed, as D-30Dec.3 to D-30Dec.6 in [decisions.md](../../../../decisions.md#proposed). James confirms 1, 2 and 4, and Jay and James
agree 3.

1. **Igniter first, valves second.** Fajita opens the main valves only once the igniter's pressure sensor shows it has
   [lit](#what-counts-as-lit). If it never lights, no fuel flows.
2. **Each e-match has its own switches.** The backup fires only if the igniter's pressure hasn't risen in time.
3. **The arm has its own wire from the ground**, separate from the fire command. It runs beside the CAN wire that stays
   on until lift-off, and it comes off with it, which disarms the igniter. It can't go in the charging umbilical: that's
   pulled at Go, before the igniter fires.
4. **Both e-matches must read as connected before people leave the pad**, while a bad one can still be replaced.

### What counts as lit

Fajita reads the igniter's pressure just before it fires. That reading has to be near zero. **Lit means the pressure then
rises clearly above that reading.** A stuck sensor never rises, so it never counts as lit.

Comparing with the reading just before also cancels most of the sensor's error. A PT5502 can be 0.8 bar off, but it
repeats to about 0.05 bar ([its data](https://github.com/ULAS-HiPR/shared-circuits/blob/main/circuits/06-pt/options.md)).
How big the rise has to be depends on how many bar the igniter makes where the sensor sits, which James has to tell us.

### When Fajita gives up

| What happens | What Fajita does |
| --- | --- |
| The fire button is let go before the main valves open | Stops there: no backup, no valves |
| Neither e-match lights in time | Gives up: no valves |
| The igniter lights after Fajita has given up | Nothing opens |

The fire button has to be a dead man's switch: it only fires while someone holds it (EuRoC SE-0030).

## What it has to do

| # | It has to | Where that comes from |
| --- | --- | --- |
| 1 | Fire either e-match on its own | Propulsion wants a main and a backup ([current system](../../../../current-system.md)) |
| 2 | Be armed and disarmed with nobody within 15 m. Software that goes from arm to fire by itself doesn't count as an arm | EuRoC SRD 1.1, LV-0030 and section 4.2.1, pages 15 and 16 |
| 3 | Never fire because of one fault | Burrito's rule: three switches between the pack and the e-match while it's disarmed, two once it's armed |
| 4 | Stay off after a reset or an abort, or when data is stale or missing | [AGENTS.md](../../../../AGENTS.md) |
| 5 | Keep a shorted e-match or lead away from the valves' supply | Burrito's fire outputs have their own fuse for the same reason ([Ogma2](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md) D-6.1) |
| 6 | Tell us on the pad whether each e-match is connected | Burrito does this with a tiny test current (D-2Nov.14) |
| 7 | Fire with the pack at 6.0 V while the servos move | The 2S actuator pack gives 6.0 to 8.4 V (D-14Dec.5) |

## Start from Burrito's fire channel

Burrito has this circuit already, drawn and reviewed. It hasn't been built yet.

```mermaid
flowchart LR
  P["2S actuator pack"] --> F["its own fuse"] --> A["remote arm"]
  A --> H1["high side 1"] --> M1["main e-match"] --> L1["low side 1"] --> G["GND"]
  A --> H2["high side 2"] --> M2["backup e-match"] --> L2["low side 2"] --> G
```

| Step | Burrito's part | Its job |
| --- | --- | --- |
| Fuse | 0451004.MRL, 4 A fast | Opens if a switch or a lead shorts |
| Arm | A switch on the access panel, wired to a Mini-Fit Jr. 39281023 | Takes the energy away. This is the one that protects people |
| High side | TPS1H100AQPWPRQ1, limited to about 2.0 A by 1.24 kΩ | Switches the pack's side and limits the current |
| Low side | CSD17318Q2, 100 Ω into the gate, 100 kΩ pull-downs | Switches the return. Off at reset |
| Continuity | Four 3.9 kΩ, a divider and a TMUX1511 into the ADC | Shows the e-match is there. Under 1 mA, even with one of the resistors shorted |

To fire: low side on, high side on, high side off, low side off. Only one channel at a time.

Read these in order:

1. [Pyro outputs](https://github.com/ULAS-HiPR/Ogma2/blob/main/docs/architecture/03-energetic-outputs.md): how it works and what each fault does.
2. The sheets in [hardware/burrito](https://github.com/ULAS-HiPR/Ogma2/tree/main/hardware/burrito): `06pyro1`, `06a-arm-boundary`, `06e-continuity` and `06f-continuity-isolation`.
3. [What the review found](https://github.com/ULAS-HiPR/Ogma2/blob/main/docs/reviews/2026-12-09-burrito-revA/lens-c-pyro.md). Its first finding matters here too: keep the continuity resistors' 3.3 V end away from the end that goes to the e-match.

## What's different on Fajita

1. **The arm can't be a key.** Someone turns Burrito's by hand at the panel. This one has to work from 15 m away, so it
   needs its own line from the ground, and the fire command can't touch that line. So launch control needs a second
   output, just for the arm. The key the pad crew keeps (SE-0020) comes on top of that, in series with the launch switch.
2. **The servos share the pack.** The igniter takes its feed ahead of the valves, through its own fuse.
3. **The backup is there in case the main doesn't light.** The igniter has a pressure sensor, so Fajita could fire the
   backup only if the pressure hasn't risen in time.
4. **One chip runs the valves and the igniter.** Put the high-side and low-side pins on different ports, so one bad write
   can't turn both on. Burrito does this (D-2Nov.1).

## Connections

Proposed, for one sheet. The fuse and the arm serve both e-matches, so they go on Fajita's main sheet.

| Label | In / out | What |
| --- | --- | --- |
| `IGN_ARMED` | in | The pack, after the fuse and the arm |
| `+3V3` | in | For the continuity test only |
| `GND` | in | Ground |
| `IGN_FIRE` | in | High side on, from the MCU |
| `IGN_LS` | in | Low side on, from an MCU pin on another port |
| `IGN_HIGH`, `IGN_LOW` | out | The two wires to the e-match |
| `IGN_CONT` | out | Continuity, to the ADC |

## Parts

| Ref | Part | Maker | Datasheet | Stock | Why |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

## How we'll know it works

Proposed. Use a resistor in place of the e-match every time. **Never put a live e-match on the bench.**

| # | Test | Pass |
| --- | --- | --- |
| T1 | Disarmed, tell both sides to switch on | No current in the resistor |
| T2 | Armed, switch the high side on alone, then the low side alone | Under a tenth of the e-match's no-fire current |
| T3 | Fire at 6.0 V and at 8.4 V, through the real length of lead | At least twice the all-fire current for the whole pulse |
| T4 | Armed: reset the MCU, unplug CAN, drop the supply to 5 V | Nothing on the output |
| T5 | Short the output and fire, with a servo moving | The current is limited and the servo doesn't stop |
| T6 | Unplug one e-match, then the other | That one reads open and the other doesn't change |
| T7 | Pull the arm's line while it's armed | It disarms by itself |

## Still open

| Question | Who answers | Why it matters |
| --- | --- | --- |
| Do Jay and James agree to a separate arm wire from the ground? The other way is Burrito's radio | Serafina, with Jay and James | Without it the igniter breaks LV-0030 ([O-7](../../../../decisions.md#open)) |
| Which e-match? We need its all-fire current, its no-fire current and its resistance | James | Sets the current limit, the continuity resistors and how long the pulse is. People stand there while the test current runs, and Burrito's resistors are only good for a no-fire current of 25 mA or more ([O-8](../../../../decisions.md#open)) |
| Is it two igniter cartridges with one e-match in each? | James, with Jay | Two leads and two connectors, or one. With two, a sensor in one may not see the other light, and then the valves never open on the backup |
| How long do we wait for the igniter's pressure before firing the backup, and before giving up? | James | The firing sequence |
| Where is the igniter's pressure sensor, and how many bar does the igniter make there? | James | Choices 1 and 2 depend on it. It sets the rise that counts as lit |
| How long does the igniter burn? | James | The main valves need at least 0.5 s after it lights (0.2 s apart, 0.3 s to turn), and longer with gears. It has to still be burning then |
| If one e-match stops reading as connected after everyone has left, do we launch on the other? | James and Serafina | The firing sequence |
| What happens if the fire button is let go once the main valves have started to open? | James and Serafina | The firing sequence |
| Who gives the fire command: the ground's launch control, or Fajita's own sequence once the ground allows it? | James and Serafina | EuRoC wants launch control to work from 750 m, survive one fault and have a removable interlock (SE-0010 to SE-0030) |
| Which switch does the arm wire close on the board, and who draws it? It can't also short the e-match's leads while it's off: then there would be nothing to read before people leave (choice 4) | Arnav proposes, Serafina decides | The arm is one of the three switches that stop it firing |
| How far are the e-matches from Fajita? | James | The lead's resistance takes some of the current in T3 |
