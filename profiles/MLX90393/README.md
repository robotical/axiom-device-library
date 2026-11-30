# MLX90393 three-axis magnetometer

The profile reads `x` (µT), `y` (µT), `z` (µT), `temp` (°C) every 100 ms.

## Hardware

- Bench-tested breakout — Adafruit Wide-Range Triple-axis Magnetometer - MLX90393 (`adafruit-4022`). [Board guide](https://www.adafruit.com/product/4022)
- Board supply and connector — 3–5 V, STEMMA QT.
- Profile I²C addresses — `0x0c-0x0f`, `0x18-0x1b`.

The Adafruit board uses the -011 variant and defaults to `0x18`. The -012 variant uses the lower address range. Confirm the device is identified as MLX90393, especially on a slot with other profiles for `0x18`.

## Try it on Axiom

1. Connect the breakout to an Axiom I²C slot using the board’s pinout. Connect Axiom to the Device Library and load the current library into your draft.
2. In Catalogue, add `MLX90393` to the draft. Review the complete draft, write it to Axiom, restart and reconnect.
3. In Test & tune, confirm that the detected device is `MLX90393`. Rotate the board, or move a small magnet toward it and away again. Watch the field change on each axis. The fourth reading is the chip temperature.

Rob’s [upstream Axiom018 bench result](test-results/2026-11-08-raftcore-bench.md) records what was observed on this breakout. To document a run with the community profile, fill in the [test report template](test-results/TEMPLATE.md).

## Source

Adapted from Rob Dobson’s [RaftCore descriptor](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/records/MLX90393.json) under the [MIT licence](../../LICENSES/RaftCore-MIT.txt).
