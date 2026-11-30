# LIS2DW12 accelerometer and temperature sensor

The profile reads `temp` (°C), `ax` (g), `ay` (g), `az` (g) every 100 ms.

## Hardware

- Bench-tested breakout — DFRobot LIS2DW12, logged as `dfrobot-sen0405`. [SEN0405 board guide](https://wiki.dfrobot.com/sen0405/)
- The SEN0405 exposes I²C on its header. Match VCC, GND, SCL and SDA to the manufacturer’s pinout.
- Profile I²C addresses — `0x18-0x19`.

The bench used `0x18`. SEN0405 defaults to `0x19` and uses `0x18` when SDO is pulled low. Confirm the detected identity because the MPRLS pressure profile also claims `0x18`.

## Try it on Axiom

1. Connect the breakout to an Axiom I²C slot using the board’s pinout. Connect Axiom to the Device Library and load the current library into your draft.
2. In Catalogue, add `LIS2DW12` to the draft. Review the complete draft, write it to Axiom, restart and reconnect.
3. In Test & tune, confirm that the detected device is `LIS2DW12`. Rest the board on different faces. The axis aligned with gravity should read close to +1 g or −1 g. Holding the board should gradually raise its temperature reading.

Rob’s [upstream Axiom018 bench result](test-results/2026-11-08-raftcore-bench.md) records what was observed on this breakout. To document a run with the community profile, fill in the [test report template](test-results/TEMPLATE.md).

## Source

Adapted from Rob Dobson’s [RaftCore descriptor](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/records/LIS2DW12.json) under the [MIT licence](../../LICENSES/RaftCore-MIT.txt).
