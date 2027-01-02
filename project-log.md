# Project Log

Append-only; oldest to newest. Add a dated correction instead of rewriting an
earlier entry. Spelling and broken links may be corrected in place.

[`current-system.md`](current-system.md) is the canonical snapshot. This log
preserves how it changes.

## 22 November 2026: repository created

- Seán made this repository in ULAS-HiPR and asked for it to be set up the way
  Ogma2 is arranged.
- Seeded from the [Notion brief](https://app.notion.com/p/3e3cc5f72fe281c1959de7809c5ae47d) and Ogma2's decisions as of 22 Nov: purpose,
  what it must demonstrate, interfaces, external rules, the parts one person
  can own, and the open questions (as Open rows in `decisions.md`).
- Owner: Serafina. Helpers: Rory, Arnav.
- Discussion lives in the Fajita post in Discord's avionics-projects forum.

## 22 November 2026: EuRoC meeting date corrected

- The seed copied "25 Nov" for the EuRoC meeting from the Notion brief. Jay,
  in #avionics on 20 Nov, answering whether the avionics meeting would run at
  18:00 Thursday next week: "No, we'll be doing the EuRoac meeting then". So
  it's Thursday 26 November, 6pm; place not stated. Fixed here and in Notion.

## 22 November 2026: brought in line with Ogma2's later decisions

- Seán asked for every avionics brief to match the latest decisions. Checked
  the Notion brief and this repository against Ogma2's decisions up to
  D-22Nov.30 and fixed what had gone stale: USB-C stays at the av-bay, not the
  panel (D-21Nov.4); the arm-switch headers (D-21Nov.12); the umbilical's
  Churro end, J801 (D-22Nov.6); the PROP and ACT branches retry after a fault
  and limit at 19.4 A minimum (D-22Nov.4), whichever of these applies here.

  ## 24 November 2026: outlined simple description of Fajita

  
## 22 December 2026: current system brought up to date

- Updated `current-system.md` from the Notion numbers table and Ogma2's
  decisions of 14 December: 2S power, SER0064 servos, which valves and PTs are
  Fajita's. Removed 6S, 24 V servos, the PT5502 and the nine-valve count.
- Deleted the unmerged `valve-table` branch; the Notion table replaces it.

## 28 December 2026: new dates

- The timeline now matches the avionics page on Notion: schematics reviewed by 5 January, boards laid out by
  19 January, design review on 2 February, order on 15 February, boards in hand around 8 March.

## 30 December 2026: the igniter driver goes to Arnav

- Seán gave Arnav the igniter driver, after going through Fajita's circuits with Serafina on 29 December.
- `hardware/fajita/subcircuits/` is for the circuits only Fajita uses, one folder each. The shared ones are copied in
  beside them. A submodule wouldn't work: KiCad writes each board's part references into the sheet file itself.
- `igniter-driver` has what the circuit has to do, Burrito's fire channel as the starting point, what's different on
  Fajita, the tests and the open questions. Nothing in it is decided. Added O-7 and O-8 to `decisions.md`.

## 30 December 2026: the valve servos get their own power wire and a key

- Serafina met Seán on 29 December: the e-regs' power doesn't pass through Fajita (D-29Dec.1), and each servo feed gets
  its own protection (D-29Dec.2).
- That left the valve power disconnect with no good place on Fajita. Serafina proposed one switch on the access panel, in
  a separate servo power wire. Seán approved it on 30 December, 3/5, after asking whether the key has to break the power
  itself. It does, or it would rely on a chip (D-30Dec.1).
- [The page for the access panel team](interfaces/valve-power-disconnect.md) has the requirements, the fuse, two switches
  that would do and the order of work at the pad. Seán is setting up the panel's repository and linking to it.
- For Ogma2: D-14Dec.10 and D-14Dec.13 still describe one PROP feed with a 20 A fuse. That's Seán's to change.
- The MCU is the 100-pin STM32H563VIT6 (D-30Dec.2).
- Later the same day: Seán agreed with the steps at the pad and thinks the e-regs' vents will be servos. That's nine
  servos, not five, so the proposed fuse goes from 25 A to 30 A.
- Seán agreed to the 30 A fuse.

## 31 December 2026: the e-regs' vents come off the key

- Seán's review of the valve power page: on one wire, a single break stopped every vent. The e-regs' four vents now run
  from each e-reg's electronics wire. The key keeps Fajita's three servos and the two e-reg valves, so its fuse is 25 A
  again. Serafina agreed on 31 December. Kione still has to.
- Also from his review: two contacts for the servo ground (R-1), a 10 s stall test (R-3), 12 AWG to every board, and the
  igniter connected last, after the valves have power (Appendix E1).
- Still open: a dead battery leaves every servo where it is (O-2). It goes to the propulsion and avionics meeting on
  5 January.
- Seán, later the same day: one thick wire goes up to both e-regs and splits between the tanks, instead of one each.

## 31 December 2026: folders for the ground link and the flash memory

- Serafina went through Fajita's circuits. Besides the igniter driver, only Fajita needs a CAN controller for the cable
  to the ground, and flash memory to record the engine's data. Each has a folder in `hardware/fajita/subcircuits/`,
  with what we know so far. She writes the briefs, and nothing in them is decided.
- The servo outputs got a folder in shared-circuits instead, `11-servo-out`, because the e-regs and Salsa drive servos
  too.

## 1 January 2027: Seán approved the valve power page, with four additions

- The sizes on the page are for the SER0064. James wants at least 5 Nm on the valves and that servo gives 2.8 to 3.5 Nm
  when it's stuck, so it will probably be gears or a stronger servo. The page now says not to buy the switch, fuse, wire
  or plugs yet.
- The e-regs' valve servos need a thick GND as well as a thick +. It comes straight down from the battery.
- Proposed, for Kione and Diana: after a restart, an e-reg never shuts a vent until Fajita tells it to.
- New question for 5 January: how a tank is emptied from a distance if its e-reg dies.

## 1 January 2027: the igniter's four choices, as proposals

- Serafina's four choices of 30 December have rows in `decisions.md` now, D-30Dec.3 to D-30Dec.6. All are proposed, and
  the brief has the detail Seán asked for in his review.
- Added to the brief: what counts as lit, and when Fajita gives up. Letting go of the fire button before the valves open
  stops everything (Seán's suggestion, SE-0030).
- The arm doesn't short the e-matches' leads while it's off, because then they couldn't be checked before people leave.
- The brief is laid out by reader now: schematic, firmware, ground cable and launch control, and propulsion. It says how
  firm each thing is, and the open questions are grouped by who answers them.
- New, from Serafina's goal of making a safe launch on the day as likely as possible (proposed, James to confirm): if an
  e-match drops out before the nitrous is filled, disarm and fix it; after that, launch on the other one.

## 1 January 2027: both e-regs on Fajita's second CAN port

- Agreed on 31 December by Seán, Serafina and Kione, and recorded in Ogma2 as D-31Dec.3: the two e-regs share one CAN
  line instead of having a link each. Fajita needs no extra chip for them.
- One bad cable can silence both. So an e-reg that stops hearing Fajita makes itself safe. On the pad its valve closes.
  What its valve does in flight, and what its vents do, is James's to say.
- Kione agreed on 1 January to run each e-reg's two vents from its electronics wire (D-30Dec.1).

## 2 January 2027: briefs for the flash memory and the ground link

- Both briefs are written, laid out like the igniter driver's. Serafina decided that the engine data has to survive a
  power loss (D-2Jan.1). Everything else in them is proposed.
- The ground link waits for the meeting on 5 January, because the circuit depends on the cable being CAN.

## 2 January 2027: an electronic fuse on each servo

- D-29Dec.2 left the part open. Seán chose the electronic fuse over his own idea, a slow 5 A fuse: it comes back by
  itself, and it opens before the board's supply falls. It's $4.77 a servo against $0.30.
- The sheet is 11-servo-out in shared-circuits, for Serafina to check.
