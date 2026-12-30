# Hardware

Fajita's KiCad project goes here, in `hardware/fajita/`, once requirements are captured.

Circuits that only Fajita uses get a folder each in `hardware/fajita/subcircuits/`:

| Folder | Circuit | Owner |
| --- | --- | --- |
| [igniter-driver](fajita/subcircuits/igniter-driver/) | Fires the engine's igniter | Arnav |

The ones it shares with the e-regs and Salsa come from [shared-circuits](https://github.com/ULAS-HiPR/shared-circuits).
Copy each folder in beside these and note the commit you copied it from here.

Native KiCad is tracked directly: no submodules. Keep board libraries local.
See [Ogma2's hardware README](https://github.com/ULAS-HiPR/Ogma2/blob/main/hardware/README.md) for how Burrito and
Churro are laid out.
