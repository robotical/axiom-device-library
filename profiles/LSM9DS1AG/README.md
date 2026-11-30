# LSM9DS1 accelerometer and gyroscope

The profile reads `gx` (°/s), `gy` (°/s), `gz` (°/s), `ax` (g), `ay` (g), `az` (g), `temp` (°C) every 100 ms.

## Hardware

- Bench-tested breakout — Adafruit LSM9DS1 9-DoF Accel/Mag/Gyro/Temp (STEMMA QT) (`adafruit-4634`). [Board guide](https://www.adafruit.com/product/4634)
- Board supply and connector — 3–5 V, STEMMA QT.
- Profile I²C addresses — `0x6a-0x6b`.

The Adafruit breakout defaults to `0x6B` for acceleration and angular rate. Its magnetic sensor has a separate I²C address. Add the [LSM9DS1M profile](../LSM9DS1M/README.md) to read all nine axes.

## Try it on Axiom

1. Connect the breakout to an Axiom I²C slot using the board’s pinout. Connect Axiom to the Device Library and load the current library into your draft.
2. In Catalogue, add `LSM9DS1AG` to the draft. Review the complete draft, write it to Axiom, restart and reconnect.
3. In Test & tune, confirm that the detected device is `LSM9DS1AG`. Flip the board to reverse the gravity reading, then rotate it while watching the gyroscope. The chip temperature is also available.

Rob’s [upstream Axiom018 bench result](test-results/2026-11-08-raftcore-bench.md) records what was observed on this breakout. To document a run with the community profile, fill in the [test report template](test-results/TEMPLATE.md).

## Source

Adapted from Rob Dobson’s [RaftCore descriptor](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/records/LSM9DS1AG.json) under the [MIT licence](../../LICENSES/RaftCore-MIT.txt).
