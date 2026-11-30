# BMM150 three-axis magnetometer

The profile reads `x` (µT), `y` (µT), `z` (µT), `valid` every 100 ms.

## Hardware

- Bench-tested breakout — DFRobot Gravity: BMM150 Triple-Axis Magnetometer (`dfrobot-sen0529`). [Board guide](https://wiki.dfrobot.com/sen0529/)
- Board supply and connector — 3.3–5 V, Gravity I²C.
- Profile I²C addresses — `0x10-0x13`.

The DFRobot board defaults to `0x13`. The profile wakes the chip before reading its ID. Use a separate slot for initial testing if an RSAO accessory also occupies an address in this range.

## Try it on Axiom

1. Connect the breakout to an Axiom I²C slot using the board’s pinout. Connect Axiom to the Device Library and load the current library into your draft.
2. In Catalogue, add `BMM150` to the draft. Review the complete draft, write it to Axiom, restart and reconnect.
3. In Test & tune, confirm that the detected device is `BMM150`. Rotate the board and watch the three magnetic-field components change. Interpret a sample when `valid` is 1. The profile applies factory compensation and leaves board and environmental offsets in the readings.

Rob’s [upstream Axiom018 bench result](test-results/2026-11-08-raftcore-bench.md) records what was observed on this breakout. To document a run with the community profile, fill in the [test report template](test-results/TEMPLATE.md).

## Source

Adapted from Rob Dobson’s [RaftCore descriptor](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/records/BMM150.json) under the [MIT licence](../../LICENSES/RaftCore-MIT.txt). The BMM150 compensation formulas come from the [Bosch Sensor API](https://github.com/boschsensortec/BMM150_SensorAPI/tree/0dce0617873cda1f6d51f6b7b961fdc2641e0c7c) under its [BSD-3-Clause licence](../../LICENSES/Bosch-BMM150-BSD-3-Clause.txt).
