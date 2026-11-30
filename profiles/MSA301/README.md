# MSA301 three-axis accelerometer

The profile reads `ax` (g), `ay` (g), `az` (g) every 100 ms.

## Hardware

- Bench-tested breakout — Adafruit MSA301 Triple Axis Accelerometer (`adafruit-4344`). [Board guide](https://www.adafruit.com/product/4344)
- Board supply and connector — 3–5 V, STEMMA QT.
- Profile I²C addresses — `0x26`.

The board has a fixed address of `0x26`. RaftCore lists a conflict with M5-Weight and power-management hardware at this address. Check the address map for your slot before connecting.

## Try it on Axiom

1. Connect the breakout to an Axiom I²C slot using the board’s pinout. Connect Axiom to the Device Library and load the current library into your draft.
2. In Catalogue, add `MSA301` to the draft. Review the complete draft, write it to Axiom, restart and reconnect.
3. In Test & tune, confirm that the detected device is `MSA301`. Lay the board flat, flip it over, then rest it on an edge. The gravity reading should change sign on the vertical axis and move to another axis on the edge.

Rob’s [upstream Axiom018 bench result](test-results/2026-11-08-raftcore-bench.md) records what was observed on this breakout. To document a run with the community profile, fill in the [test report template](test-results/TEMPLATE.md).

## Source

Adapted from Rob Dobson’s [RaftCore descriptor](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/records/MSA301.json) under the [MIT licence](../../LICENSES/RaftCore-MIT.txt).
