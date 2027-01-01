# Igniter driver

Fires the engine's igniter: two e-matches, one main and one backup.

Owner: Arnav. Serafina, who owns Fajita, reviews it with Seán.

**Nothing here is decided yet.** Serafina has [chosen a direction](#what-serafina-has-chosen-30-december), and questions
about it are welcome.

## Where to look

| You're working on | Read |
| --- | --- |
| The schematic (Arnav) | [What it has to do](#what-it-has-to-do) to [How we'll know it works](#how-well-know-it-works). Draw `igniter-driver.kicad_sch` in this folder, in KiCad 10. One sheet is one e-match, and Fajita places it twice |
| The firmware | [For the firmware](#for-the-firmware) |
| The ground cable or launch control | [For the ground cable and launch control](#for-the-ground-cable-and-launch-control) |
| Propulsion (James, Jay) | [Still open](#still-open) |

**How firm each thing is:**

| Word | Can it change? |
| --- | --- |
| Physics | No |
| EuRoC rule | No |
| Team rule | Only if Seán agrees. These are for safety |
| Decided | Yes, with a good reason and the agreement of whoever decided it |
| Proposed | Yes. Question it |

## What Serafina has chosen, 30 December

All four are **proposed**, as D-30Dec.3 to D-30Dec.6 in [decisions.md](../../../../decisions.md#proposed). James confirms
1, 2 and 4, and Jay and James agree 3.

1. **Igniter first, valves second.** Fajita opens the main valves only once the igniter's pressure sensor shows it has
   [lit](#what-counts-as-lit). If it never lights, no fuel flows. (This could change if the igniter burns out before the
   valves are open: see [the question for James](#for-james).)
2. **Each e-match has its own switches.** The backup fires only if the igniter's pressure hasn't risen in time.
3. **The arm has its own wire from the ground**, separate from the fire command. It comes off at lift-off, which disarms
   the igniter.
4. **Both e-matches must read as connected before people leave the pad**, while a bad one can still be replaced.

## What it has to do

| # | It has to | How firm | Where that comes from |
| --- | --- | --- | --- |
| 1 | Fire either e-match on its own | Proposed | Propulsion wants a main and a backup ([current system](../../../../current-system.md)). Firing them separately is choice 2 |
| 2 | Be armed and disarmed with nobody within 15 m. Software that goes from arm to fire by itself doesn't count as an arm | EuRoC rule | SRD 1.1, LV-0030 and section 4.2.1, pages 15 and 16 |
| 3 | Never fire because of one fault | Team rule | Burrito's rule: three switches between the pack and the e-match while it's disarmed, two once it's armed |
| 4 | Stay off after a reset or an abort, or when data is stale or missing | Team rule | [AGENTS.md](../../../../AGENTS.md) |
| 5 | Keep a shorted e-match or lead away from the valves' supply | Proposed | Burrito's fire outputs have their own fuse for the same reason ([Ogma2](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md) D-6.1) |
| 6 | Tell us on the pad whether each e-match is connected | Proposed | Choice 4. Burrito does this with a tiny test current (D-2Nov.14) |
| 7 | Fire with the pack at 6.0 V while the servos move | Decided | The 2S actuator pack gives 6.0 to 8.4 V (D-14Dec.5) |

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
   needs its own line from the ground, and the fire command can't touch that line.
2. **The servos share the pack.** The igniter takes its feed ahead of the valves, through its own fuse.
3. **The backup waits for the main.** The igniter has a pressure sensor, so Fajita fires the backup only if the pressure
   hasn't risen in time.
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

## For the firmware

Proposed. The schematic doesn't depend on this section.

### A normal ignition

1. Someone on the ground holds down the fire button. It has to be a dead man's switch, which only fires while it's held
   (EuRoC rule, SE-0030).
2. Fajita fires the main e-match, which lights the igniter.
3. The igniter's pressure rises, so Fajita knows it has lit.
4. Fajita opens the main valves.

If the pressure doesn't rise in time, Fajita fires the backup e-match and waits again.

### What counts as lit

Fajita reads the igniter's pressure just before it fires. That reading has to be near zero. **Lit means the pressure then
rises clearly above that reading.** A stuck sensor never rises, so it never counts as lit.

Comparing with the reading just before also cancels most of the sensor's error. A PT5502 can be 0.8 bar off, but it
repeats to about 0.05 bar ([its data](https://github.com/ULAS-HiPR/shared-circuits/blob/main/circuits/06-pt/options.md)).
How big the rise has to be depends on how many bar the igniter makes where the sensor sits, which James has to tell us.

### When Fajita gives up

Giving up means Fajita ends this launch attempt. It keeps the main valves shut and ignores anything that happens next,
until people restart it.

| What happens | What Fajita does | Why |
| --- | --- | --- |
| The fire button is let go before the main valves open | Gives up. It doesn't fire the backup or open the valves, even if the igniter then lights | Letting go means "stop" |
| Both e-matches have been fired and the pressure never rose | Gives up | With no flame, opening the valves would only pour fuel and nitrous into the engine |
| The igniter lights after Fajita has given up | Keeps the valves shut. The igniter burns out by itself | An e-match can light late, when people think the launch is off |

**Trying again:** if no e-match was fired, people can restart once the cause is fixed. If one was, vent the tanks, disarm,
wait in case it lights late, then replace the igniter and check the engine.

### If one e-match stops reading as connected after everyone has left

| When | What we do | Why |
| --- | --- | --- |
| Before the nitrous is filled | Disarm, walk up and fix it | It costs little while the tank is empty |
| After it's filled | Launch on the other e-match (James to confirm) | Fixing it means venting first either way, so trying costs little. If it doesn't light, the valves stay shut |

## For the ground cable and launch control

Proposed, except where a EuRoC rule is named.

- **The arm wire runs beside the CAN wire** that stays on until lift-off, and comes off with it. It can't go in the
  umbilical, the cable that charges the batteries on the rail: that's pulled at Go, before the igniter fires.
- **Launch control needs a second output**, just for the arm, which works with nobody within 15 m (EuRoC rule, LV-0030).
- **The key the pad crew keeps comes on top of that**, in series with the launch switch (EuRoC rule, SE-0020).

## Still open

### For James

| Question | Why it matters | Who needs the answer |
| --- | --- | --- |
| **How long does the igniter burn?** | The main valves need at least 0.5 s after it lights (0.2 s apart, 0.3 s to turn), and longer with gears. If it has burned out by then, choice 1 has to change | Firmware |
| Where is the igniter's pressure sensor, and how many bar does the igniter make there? | Choices 1 and 2 depend on it. It sets the rise that counts as lit | Firmware |
| How long do we wait for the pressure before firing the backup, and before giving up? | The firing sequence | Firmware |
| If one e-match stops reading as connected once the nitrous is filled, do we launch on the other? | [We suggest yes](#if-one-e-match-stops-reading-as-connected-after-everyone-has-left) | Firmware |
| What happens if the fire button is let go once the main valves have started to open? Serafina decides with James | The firing sequence | Firmware |
| Who gives the fire command: the ground's launch control, or Fajita's own sequence once the ground allows it? Serafina decides with James | EuRoC wants launch control to work from 750 m, survive one fault and have a removable interlock (SE-0010 to SE-0030) | Firmware, launch control |
| Which e-match? We need its all-fire current, its no-fire current and its resistance | Sets the current limit, the continuity resistors and how long the pulse is. People stand there while the test current runs, and Burrito's resistors are only good for a no-fire current of 25 mA or more ([O-8](../../../../decisions.md#open)) | Schematic |
| How far are the e-matches from Fajita? | The lead's resistance takes some of the current in T3 | Schematic, harness |

### For Jay, with James

| Question | Why it matters | Who needs the answer |
| --- | --- | --- |
| Do you agree to a separate arm wire from the ground? The other way is Burrito's radio | Without a remote arm the igniter breaks LV-0030 ([O-7](../../../../decisions.md#open)) | Schematic, ground cable, launch control |
| Is it two igniter cartridges with one e-match in each? | Two leads and two connectors, or one. With two, a sensor in one may not see the other light, and then the valves never open on the backup | Schematic, harness, firmware |

### For Arnav to propose, and Serafina to decide

| Question | Why it matters |
| --- | --- |
| Which switch does the arm wire close on the board, and who draws it? | The arm is one of the three switches that stop it firing. It can't also short the e-match's leads while it's off: then there would be nothing to read before people leave (choice 4) |
