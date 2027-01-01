# Valve power disconnect

One switch with a removable key, on the access panel. With it off and the key out, no main valve, fill valve or e-reg
valve can move, whatever the software does. **The e-regs' four vents aren't on the key**, so one broken wire can't stop
every vent. Decided in [D-30Dec.1](../decisions.md#decided).

**Who needs this page:** whoever builds the EuRoC access panel, the battery harness, Fajita's power input and the
e-regs' power inputs.

## How it works

The 2S actuator battery feeds the servos and the electronics on separate wires. The switch is in the servo wire only.

```mermaid
flowchart LR
  B["2S actuator battery"] --> F1["25 A slow fuse"] --> K["SWITCH on the access panel"]
  K --> S["Servo power"]
  S --> V1["Fajita's valve servos"]
  S --> UP["one wire up, splits between the tanks"]
  UP --> V2["e-reg 1's valve servo"]
  UP --> V3["e-reg 2's valve servo"]
  B --> F2["small fuse"] --> E["Electronics power: Fajita"]
  B --> F3["its own fuse"] --> E1["Electronics power: e-reg 1"] --> W1["e-reg 1's two vents"]
  B --> F4["its own fuse"] --> E2["Electronics power: e-reg 2"] --> W2["e-reg 2's two vents"]
```

**The GND wires aren't drawn.** The key breaks only the +, so GND doesn't go through the panel. Fajita's servos have a
thick GND from the battery. The two e-reg valves need one too: one 12 AWG wire straight down from the battery, which
splits between the tanks like the +. Without it, their servo current would go home through the thin electronics GND, and
no fuse would see it.

With the key out, the boards stay on, so we can still read the pressures and where the valves are.

**Why the e-regs' vents are separate:** on the servo wire, one break in the fuse, switch, plug or wire would stop every
vent. With full tanks nobody could vent from a distance (LV-0190), and nobody may walk up either. Each e-reg runs its own
two vents from its electronics wire instead, so no wire is added. If the servo wire breaks, both tanks can still be vented.

The switch breaks the wire itself. No chip or software is involved. EuRoC SRD 1.1, Appendix E1 recommends a manual
disconnect like this (a "should", from Ogma2's
[propulsion boundary](https://github.com/ULAS-HiPR/Ogma2/blob/main/interfaces/ogma-foinse-propulsion-boundary.md#euroc-items-on-the-propulsion-side)).

## When the key is in, and when it's out

**The key is out whenever someone is working near the valves. It's in only when the valves have to move.** The one
exception is connecting the igniter, step 4.

| # | When | Key | Why |
| --- | --- | --- | --- |
| 1 | Building, moving, setting up on the pad | **Out** | Hands are near the valves |
| 2 | Practice run: every tank empty, igniter not connected, nobody near | In | The valves have to move |
| 3 | Loading the fuel by hand (propulsion to confirm it's by hand) | **Out** | People are close, and an open main valve would let fuel into the engine |
| 4 | Connecting the igniter, the last job before everyone leaves | In, **just before** the igniter is connected | Appendix E1 (page 76) puts valve power on just before the igniter (a "should"). The servos get power at this moment, so keep hands clear of the valves |
| 5 | Filling the nitrous, waiting, launch, flight | In | Fajita needs to move its valves |
| 6 | Venting after an abort, from a distance | In | Fajita's vent needs it. With the key out, only the e-regs' vents can still be opened |
| 7 | Walking up to the rocket, after an abort or after it lands | In until the first person reaches it, then **out** | From then on, nothing on the key can move while people work |

**Before anyone walks up after an abort:** vent the tanks from a distance and check on the readings that the pressure is
gone. **Leave all the vents open**, Fajita's and the e-regs' four, and check that they are. Disarm the igniter. If venting
fails, or the readings can't be trusted, nobody approaches.

**At the rocket:** one person goes to the panel, switches off, takes the key out and keeps it. Then everyone else comes.

**Why the vents stay open:** the key freezes Fajita's vent where it is. The e-regs' four can still move with the key out, so
the e-regs must hold them open while anyone is near. If they were shut, liquid nitrous left in the tank could boil and
build the pressure up again.

**What that asks of the e-regs (proposed, for Kione and Diana):** with the key out, only the e-regs' software can move
those four vents, and people are standing beside them. So **after a restart, an e-reg never shuts a vent until Fajita
tells it to.** What a servo does with no signal, and whether it jumps when its power comes back, gets measured in step 7
of the [servo bench test](https://github.com/ULAS-HiPR/shared-circuits/pull/3) (B0).

Seán agreed with these steps on 30 December. Propulsion still has to confirm them.

The key isn't what makes a pressurised rocket safe to approach: nobody walks up to one. It covers what's left after
venting. No pressure doesn't mean empty: there can still be liquid in the tanks, and nothing should open while people are
around the feed system.

A servo stays where it is when it loses power, so switching off doesn't close or open a servo valve.

**What this doesn't solve: a dead battery.** Every servo then stays where it is, the vents included. A vent that opens by
itself without power would cover it ([O-2](../decisions.md#open)). It's on the list for the propulsion and avionics meeting on
5 January. If propulsion picks one, these steps have to be checked again.

**This key doesn't turn the igniter off.** The igniter runs from the electronics side and has its own remote arm (see the
[igniter driver](../hardware/fajita/subcircuits/igniter-driver/README.md)).

## What the access panel has to provide

**Don't buy the switch or the plugs yet.** The currents here will probably go up: see [the numbers](#the-numbers).

| # | Requirement | Why |
| --- | --- | --- |
| 1 | One switch that breaks the servo wire's **positive** side, not GND | Appendix E1 |
| 2 | Rated for at least 50 A continuous, at 12 V DC or more | Twice the 25 A fuse |
| 3 | The key comes out only when the switch is off | Key in your hand = valves off |
| 4 | Reached from outside, from the ground, with the rocket upright and no ladder | A rule: LV-0260 and LV-0270. LV-0280 also puts it on the side away from the rail |
| 5 | Labelled "VALVE POWER", with on and off marked. Its key doesn't fit Salsa's switch | Salsa's arm key is on the same panel |
| 6 | Vibration and airflow can't turn it off in flight | Off in flight freezes every valve where it is |
| 7 | Its two wires run side by side, 12 AWG or thicker, away from the data, arming and USB wires | Side by side, their magnetic fields mostly cancel. This is how 20 A stays out of the other signals |
| 8 | Its connector is keyed, shrouded and locking, takes at least 30 A, and can't mate with Salsa's key lead | Ogma2's rule for flight connectors |

## The numbers

**These are for the SER0064 servo, and that will probably change, so don't buy the switch, fuse, wire or plugs yet.**
James wants at least 5 Nm on the valves. The SER0064 gives 2.8 to 3.5 Nm when it's stuck, so it needs gears or a stronger
servo. Gears keep these numbers. A stronger servo means a bigger fuse, thicker wire and bigger connectors. It's on the
list for the meeting on 5 January.

| What | Value | How we know |
| --- | --- | --- |
| Servos on the key's wire | 5: three on Fajita, and each e-reg's valve | James. Fill and vent on Fajita may turn out to be two valves |
| Vents on each e-reg's electronics wire | 2 | Kione's notes. Seán thinks they'll be servos (30 Dec), not confirmed ([O-9](../decisions.md#open)) |
| One stuck servo | 3.9 A at 7.4 V, about 4.4 A at 8.4 V | element14's page for the SER0064; the second is scaled up |
| All five stuck | 20 A at 7.4 V, about 22 A at 8.4 V | Calculated. Very unlikely, and short: element14's page says the servo's lock-up protection acts after 8 s |
| A bad but believable moment | About 15 A at 8.4 V: two stuck while the other three move | Calculated. A moving servo is taken as half its stuck current, as in actuator-2s.py |
| Fuse on the key's wire | **25 A, slow** (Littelfuse MAXI 299) | Seán, 30 Dec. See below |
| Each e-reg's electronics wire | About 9 A with both vents stuck, plus the board itself | Calculated. Its fuse and wire have to be sized for that |
| Voltage left at Fajita's input | About 6.5 V in the bad moment, and 6.1 V with all five stuck, on 12 AWG wire. The servo needs 5.0 V, and the thin lead from the board to the servo takes some too, which isn't counted | Calculated with [actuator-2s.py](https://github.com/ULAS-HiPR/Ogma2/blob/main/docs/calculations/actuator-2s.py)'s assumptions: 2S2P battery at 7.4 V, 2.5 m to Fajita, plus up to 3 m for the panel |

**Why 25 A:**

* All five stuck is 22 A, which is below the fuse's rating, so the fuse never opens on stuck servos.
* A smaller fuse opens sooner on a real short.
* It was 30 A while the e-regs' vents were on this wire too.

It protects the thick wire only, so **every part of it stays 12 AWG all the way to its board**, after the split too:
the fuse can't protect a thinner wire. Each servo feed has its own smaller protection for the thin wires (D-29Dec.2). Each e-reg vent needs its own
protection too, so a short in one vent can't take its board down.

## Downsides we accept

* The e-regs' four vents can still move with the key out. That's why they're left open.
* The e-regs sit between the tanks, so after the panel the servo wire has to climb back up. It's **one thick wire that
  splits between the tanks**, not one each (Seán, 31 December). If it breaks below the split, both e-reg valves lose power.
  Their vents don't.
* Only the positive wires are separate. The grounds meet on each board. If the thick servo GND comes loose, the servo
  current goes home through the thin electronics GND, and no fuse sees it. So the servo GND gets two contacts
  ([R-1](../docs/requirements/README.md)). The same goes for the e-regs' thick GND.
* On an e-reg, a stuck vent pulls down the same wire the board runs from. Its 3.3 V has to ride through that (shared
  circuit 03 asks for it to work down to about 5 V).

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
| Key out, tell every valve to move | Every assembly, and at the pad before filling | Only the e-regs' vents move. The boards still report pressures and valve positions |
| Key in, move every valve | The same | All move |
| Servo wire unplugged, tell both e-regs to vent | **Important, once** | All four vents open |
| Shake the switch with 5 A through it (a static fire counts) | **Important, once** | The current never drops out |

## Still open

| Question | Who |
| --- | --- |
| Confirm the steps at the pad | Propulsion |
| After landing, how we know from a distance that the tanks are empty. The ground cable is gone by then | Propulsion, with Serafina |
| The length and thickness of each servo's own lead, so a stuck servo still gets 5.0 V | Whoever draws the servo outputs, with propulsion |
| The size of the small electronics fuses, once each board's current is known (Fajita's also carries the igniter) | Whoever draws the power inputs, with Seán |
| Gears or a stronger servo on the valves. It decides the fuse, the wire and the connectors | James, 5 January |
| If one e-reg dies, how its tank is emptied from a distance. The nitrous tank still has Fajita's vent. Does the fuel tank have anything except the main valve? | James, 5 January |
| Whether an e-reg can promise never to shut a vent after a restart until Fajita tells it to | Kione and Diana |
| Which switch or plug, and where it sits on the panel | The access panel team |
| Confirm that servos move the e-regs' vents (Seán thinks so), and that Kione agrees to run them from the electronics wire | Kione, with James |
| The size of each e-reg's electronics fuse and wire, and the protection for each vent | Whoever draws the e-regs' power and vents, with Seán |
| A vent that opens by itself with no power | James and Serafina, 5 January |
| How the 300 bar nitrogen bottle is emptied after an abort. Through the e-regs' valves it needs the key's wire, so a break there would leave the bottle full | James and Kione, 5 January |
