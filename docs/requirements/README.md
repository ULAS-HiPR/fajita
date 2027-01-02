# Requirements

Fajita's requirements are captured by 14 December 2026.

Each requirement names its source (a EuRoC rule, another board's interface, or
a stated need), the mechanism that meets it, and how it is verified. Once
frozen, a requirement changes only through a row in
[decisions.md](../../decisions.md).

| ID | Requirement | Source | Mechanism | Verification | State |
| --- | --- | --- | --- | --- | --- |
| R-1 | Fajita has two 2S inputs: servo power, which feeds only the servos, and electronics power, which feeds everything else. Their positives are never joined on the board. Their grounds do meet there, so the servo ground has two contacts: if it came loose, the servo current would go home through the thin electronics ground, and no fuse would see it | D-30Dec.1 | Two inputs, on connectors that can't be swapped | Key out: no servo moves, even with its signal running, and the pressures and valve positions still read | Decided |
| R-2 | A short on one servo's feed is cut off on Fajita before a thin wire burns, and the other servos keep working | D-29Dec.2 | Protection on each servo feed | **Important, once, first board:** short one output; the others still move | Decided |
| R-3 | A stuck servo (about 4.4 A at 8.4 V) doesn't trip its own protection | Needed by R-2 | The size of that protection | Drive one servo against a solid stop for 2 s: its power never cuts out. 2 s is enough, because the electronic fuse decides in about 0.1 s | Proposed |

See [Burrito's requirements](https://github.com/ULAS-HiPR/Ogma2/blob/main/docs/requirements/burrito.md) for a worked
example, and the [rules sweep](https://github.com/ULAS-HiPR/Ogma2/blob/main/docs/requirements/2026-11-21-rules-sweep.md)
for EuRoC SRD 1.1 and IREC 2027 against the core.
