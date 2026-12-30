# Valve power disconnect

One switch with a removable key, on the access panel. With it off and the key out, no servo-driven propulsion valve can
move, whatever the software does. Decided in [D-30Dec.1](../decisions.md#decided).

**Who needs this page:** whoever builds the EuRoC access panel, the battery harness, Fajita's power input and the
e-regs' power inputs.

## How it works

The 2S actuator battery feeds the servos and the electronics on separate wires. The switch is in the servo wire only.

```mermaid
flowchart LR
  B["2S actuator battery"] --> F1["30 A slow fuse (proposed)"] --> K["SWITCH on the access panel"]
  K --> S["Servo power"]
  S --> V1["Fajita's valve servos"]
  S --> V2["e-reg 1's valve and vent servos"]
  S --> V3["e-reg 2's valve and vent servos"]
  B --> F2["small fuses"] --> E["Electronics power: Fajita, e-reg 1, e-reg 2"]
```

With the key out, the boards stay on, so we can still read the pressures and where the valves are.

The switch breaks the wire itself. No chip or software is involved. EuRoC SRD 1.1, Appendix E1 recommends a manual
disconnect like this (a "should", from Ogma2's
[propulsion boundary](https://github.com/ULAS-HiPR/Ogma2/blob/main/interfaces/ogma-foinse-propulsion-boundary.md#euroc-items-on-the-propulsion-side)).

## What we do with it

| When | Step |
| --- | --- |
| Before filling | Tanks empty: key in, switch on, then everyone leaves. The servos get power at this moment, so keep hands clear of the valves |
| Fill, launch or abort | The key stays in. **The vent needs it: with the switch off, nobody can open the vent from a distance** |
| Before anyone approaches | From a distance: vent the tanks and check on the readings that the pressure is gone. **Leave the vent open** and check that it is. Disarm the igniter |
| If venting fails, or the readings can't be trusted | Nobody approaches |
| First thing at the rocket | One person goes to the panel, switches off, takes the key out and keeps it. Then everyone else comes |

**Why the vent stays open:** the key freezes it where it is. If it were shut, liquid nitrous left in the tank could boil and
build the pressure up again, with no way to let it out from a distance.

Seán agreed with these steps on 30 December. Propulsion still has to confirm them.

The key isn't what makes a pressurised rocket safe to approach: nobody walks up to one. It covers what's left after
venting. No pressure doesn't mean empty: there can still be liquid in the tanks, and nothing should open while people are
around the feed system.

A servo stays where it is when it loses power, so switching off doesn't close or open a servo valve. If propulsion picks a
vent that springs open or shut without power ([O-2](../decisions.md#open)), these steps have to be checked again.

**This key doesn't turn the igniter off.** The igniter runs from the electronics side and has its own remote arm (see the
[igniter driver](../hardware/fajita/subcircuits/igniter-driver/README.md)).

## What the access panel has to provide

| # | Requirement | Why |
| --- | --- | --- |
| 1 | One switch that breaks the servo wire's **positive** side, not GND | Appendix E1 |
| 2 | Rated for at least 50 A continuous, at 12 V DC or more | Well above the 30 A fuse and the 40 A worst case |
| 3 | The key comes out only when the switch is off | Key in your hand = valves off |
| 4 | Reached from the ground, with the rocket closed | It's used with people standing there |
| 5 | Labelled "VALVE POWER", with on and off marked. Its key doesn't fit Salsa's switch | Salsa's arm key is on the same panel |
| 6 | Vibration and airflow can't turn it off in flight | Off in flight freezes every valve where it is |
| 7 | Its two wires run side by side, 12 AWG or thicker, away from the data, arming and USB wires | Side by side, their magnetic fields mostly cancel. This is how 20 A stays out of the other signals |
| 8 | Its connector is keyed, shrouded and locking, takes at least 40 A, and can't mate with Salsa's key lead | Ogma2's rule for flight connectors |

## The numbers

| What | Value | How we know |
| --- | --- | --- |
| Servos on this wire | 9: three on Fajita, and three on each e-reg (its valve and two vents) | Fajita's and the e-reg valves: James. The vents: Seán thinks they'll be servos (30 Dec), not confirmed. Fill and vent on Fajita may turn out to be two valves |
| One stuck servo | 3.9 A at 7.4 V, about 4.4 A at 8.4 V | element14's page for the SER0064; the second is scaled up |
| All nine stuck | 35 A at 7.4 V, about 40 A at 8.4 V | Calculated. Very unlikely, and short: element14's page says the servo's lock-up protection acts after 8 s |
| A bad but believable moment | About 22 A: two stuck while the other seven move | Calculated. A moving servo is taken as half its stuck current, as in actuator-2s.py |
| Fuse | **30 A, slow** (Littelfuse MAXI 299). Proposed, for Seán to check | See below |
| Voltage left at Fajita's input | About 5.9 V in the bad moment. With all nine stuck, 5.0 V on 12 AWG wire or 5.5 V on 10 AWG. The servo needs 5.0 V, and the thin lead from the board to the servo takes some too, which isn't counted | Calculated with [actuator-2s.py](https://github.com/ULAS-HiPR/Ogma2/blob/main/docs/calculations/actuator-2s.py)'s assumptions: 2S2P battery at 7.4 V, 2.5 m to Fajita, plus up to 3 m for the panel |

**Why 30 A, and not 40 A:**

* All nine stuck is 40 A, which is 133 % of a 30 A fuse. At 135 % this slow fuse holds for at least 60 s, and the servos
  let go after about 8 s.
* It carries the bad moment (22 A) for as long as needed: Littelfuse allows it 28 A at 65 °C.
* A smaller fuse opens sooner on a real short.
* The first version of this page said 25 A, for five servos. If the e-regs' vents turn out not to be servos, 25 A is
  enough. So don't buy the fuse until [O-9](../decisions.md#open) is confirmed.

It protects the thick wire only. Each servo feed has its own smaller protection for the thin wires (D-29Dec.2).

## A switch that would do

Yes, they exist. They're small battery isolators from vans and boats.

| | SCI MBS10.1 (12 Volt Planet P02927) | Baywatt BD50 |
| --- | --- | --- |
| Continuous current | 50 A | 50 A |
| Voltage | 50 V DC at most | 50 V DC at most |
| Key | Removable knob, comes out in its own OUT position | The same |
| Size | 45 mm across, 51 mm long, 22 mm panel hole, sticks out about 20 mm | Not on the page |
| Wires | 4 mm screw clamps | M4 studs |
| Price | About $13, 24 in stock | €8.50, stock not shown |

Shop pages read on 30 December 2026, not datasheets. **Neither gives a vibration rating**, so requirement 6 needs the
shake test below. Studs or crimped ring terminals are the safer choice against vibration.

If the knob sticks out too far or shakes loose, the other option is a pull-plug: a locking plug with a wire loop
inside, where pulling it breaks the circuit.

## How we'll know it works

| Test | When | Pass |
| --- | --- | --- |
| Key out, tell every valve to move | Every assembly, and at the pad before filling | Nothing moves. The boards still report pressures and valve positions |
| Key in, move every valve | The same | All move |
| Shake the switch with 5 A through it (a static fire counts) | **Important, once** | The current never drops out |

## Still open

| Question | Who |
| --- | --- |
| Check the 30 A fuse | Seán |
| Confirm the steps at the pad | Propulsion |
| 12 AWG or 10 AWG for the servo wire, now that it feeds nine servos | The harness owner, with Seán |
| The length and thickness of each servo's own lead, so a stuck servo still gets 5.0 V | Whoever draws the servo outputs, with propulsion |
| The size of the small electronics fuses, once each board's current is known (Fajita's also carries the igniter) | Whoever draws the power inputs, with Seán |
| Which switch or plug, and where it sits on the panel | The access panel team |
| Confirm that servos move the e-regs' vents (Seán thinks so) | Kione, with James |
