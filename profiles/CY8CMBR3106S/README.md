# CY8CMBR3106S capacitive buttons and sliders

The profile reads `cs0`, `cs1`, `cs2`, `cs3`, `cs4`, `cs5`, `slider1`, `slider2` every 100 ms.

## Hardware

- Bench-tested breakout — MikroElektronika Cap Touch 5 Click (`mikroe-3786`). [Board guide](https://www.mikroe.com/cap-touch-5-click)
- Board supply and connector — 3.3 V, mikroBUS.
- Profile I²C addresses — `0x37`.

The tested MikroE board requires a 3.3 V supply and 3.3 V I²C levels. Use a compatible mikroBUS adapter. The board’s stored configuration determines which electrodes act as buttons and sliders. The profile uses `wakeNack` to retry the first access after sleep.

## Try it on Axiom

1. Connect the breakout to an Axiom I²C slot using the board’s pinout. Connect Axiom to the Device Library and load the current library into your draft.
2. In Catalogue, add `CY8CMBR3106S` to the draft. Review the complete draft, write it to Axiom, restart and reconnect.
3. In Test & tune, confirm that the detected device is `CY8CMBR3106S`. Touch the four buttons on the Cap Touch 5 Click and move a finger along each slider. An untouched slider reads 255. Check the button fields against the layout configured on your board.

Rob’s [upstream Axiom018 bench result](test-results/2026-11-08-raftcore-bench.md) records what was observed on this breakout. To document a run with the community profile, fill in the [test report template](test-results/TEMPLATE.md).

## Source

Adapted from Rob Dobson’s [RaftCore descriptor](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/records/CY8CMBR3106S.json) under the [MIT licence](../../LICENSES/RaftCore-MIT.txt).
