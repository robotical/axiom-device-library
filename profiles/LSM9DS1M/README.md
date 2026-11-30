# LSM9DS1 three-axis magnetometer

The profile reads `x` (µT), `y` (µT), `z` (µT) every 100 ms.

## Hardware

- Bench-tested breakout — Adafruit LSM9DS1 9-DoF Accel/Mag/Gyro/Temp (STEMMA QT) (`adafruit-4634`). [Board guide](https://www.adafruit.com/product/4634)
- Board supply and connector — 3–5 V, STEMMA QT.
- Profile I²C addresses — `0x1c`, `0x1e`.

The Adafruit breakout defaults to `0x1E` for magnetic readings. For acceleration and angular rate on the same breakout, add the [LSM9DS1AG profile](../LSM9DS1AG/README.md).

## Try it on Axiom

1. Connect the breakout to an Axiom I²C slot using the board’s pinout. Connect Axiom to the Device Library and load the current library into your draft.
2. In Catalogue, add `LSM9DS1M` to the draft. Review the complete draft, write it to Axiom, restart and reconnect.
3. In Test & tune, confirm that the detected device is `LSM9DS1M`. Keep nearby magnetic objects stationary and turn the board over. Its magnetic-field components should change with orientation.

Rob’s [upstream Axiom018 bench result](test-results/2026-11-08-raftcore-bench.md) records what was observed on this breakout. To document a run with the community profile, fill in the [test report template](test-results/TEMPLATE.md).

## Source

Adapted from Rob Dobson’s [RaftCore descriptor](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/records/LSM9DS1M.json) under the [MIT licence](../../LICENSES/RaftCore-MIT.txt).
