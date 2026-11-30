# ADXL345 three-axis accelerometer

The profile reads `ax` (g), `ay` (g), `az` (g) every 100 ms.

## Hardware

- Bench-tested breakout — Adafruit ADXL345 Triple-Axis Accelerometer (`adafruit-1231`). [Board guide](https://www.adafruit.com/product/1231)
- Board supply and connector — 3–5 V, STEMMA QT.
- Profile I²C addresses — `0x53`, `0x1d`.

The Adafruit board defaults to `0x53`. Use its ALT ADDRESS pin for `0x1D`. The ADXL313 shares these addresses and has a different device ID.

## Try it on Axiom

1. Connect the breakout to an Axiom I²C slot using the board’s pinout. Connect Axiom to the Device Library and load the current library into your draft.
2. In Catalogue, add `ADXL345` to the draft. Review the complete draft, write it to Axiom, restart and reconnect.
3. In Test & tune, confirm that the detected device is `ADXL345`. Rest the board on a level surface, then turn it upside down. The axis pointing up should measure about 1 g and reverse sign when flipped.

Rob’s [upstream Axiom018 bench result](test-results/2026-11-08-raftcore-bench.md) records what was observed on this breakout. To document a run with the community profile, fill in the [test report template](test-results/TEMPLATE.md).

## Source

Adapted from Rob Dobson’s [RaftCore descriptor](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/records/ADXL345.json) under the [MIT licence](../../LICENSES/RaftCore-MIT.txt).
