# ICM-20948 accelerometer and gyroscope

The profile reads `ax` (g), `ay` (g), `az` (g), `gx` (°/s), `gy` (°/s), `gz` (°/s), `temp` (°C) every 100 ms.

## Hardware

- Bench-tested breakout — Adafruit ICM-20948 9-DoF IMU (`adafruit-4554`). [Board guide](https://www.adafruit.com/product/4554)
- Board supply and connector — 3–5 V, STEMMA QT.
- Profile I²C addresses — `0x69`.

Set AD0 high for `0x69`, the address this profile supports. The profile exposes acceleration, angular rate and chip temperature. The board’s AK09916 magnetometer needs separate support.

## Try it on Axiom

1. Connect the breakout to an Axiom I²C slot using the board’s pinout. Connect Axiom to the Device Library and load the current library into your draft.
2. In Catalogue, add `ICM20948` to the draft. Review the complete draft, write it to Axiom, restart and reconnect.
3. In Test & tune, confirm that the detected device is `ICM20948`. Keep the board still, then rotate it. The gyroscope should respond while it turns and settle when it stops. Flipping the board should reverse the acceleration on its vertical axis.

Rob’s [upstream Axiom018 bench result](test-results/2026-11-08-raftcore-bench.md) records what was observed on this breakout. To document a run with the community profile, fill in the [test report template](test-results/TEMPLATE.md).

## Source

Adapted from Rob Dobson’s [RaftCore descriptor](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/records/ICM20948.json) under the [MIT licence](../../LICENSES/RaftCore-MIT.txt).
