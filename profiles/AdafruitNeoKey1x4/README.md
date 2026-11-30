# Adafruit NeoKey 1×4 key switches

The profile reads `key1`, `key2`, `key3`, `key4` every 100 ms.

## Hardware

- Bench-tested breakout — Adafruit NeoKey 1x4 QT I2C - Four Mechanical Key Switches with NeoPixels (`adafruit-4980`). [Board guide](https://www.adafruit.com/product/4980)
- Board supply and connector — 3–5 V, STEMMA QT.
- Profile I²C addresses — `0x30`.

Leave the address jumpers at their default for `0x30`. The profile identifies Adafruit product 4980 and reads four key switches. NeoPixel control is outside its scope.

## Try it on Axiom

1. Connect the breakout to an Axiom I²C slot using the board’s pinout. Connect Axiom to the Device Library and load the current library into your draft.
2. In Catalogue, add `AdafruitNeoKey1x4` to the draft. Review the complete draft, write it to Axiom, restart and reconnect.
3. In Test & tune, confirm that the detected device is `AdafruitNeoKey1x4`. Press and release each key separately. Only the matching flag, `key1` through `key4`, should indicate a press.

Rob’s [upstream Axiom018 bench result](test-results/2026-11-08-raftcore-bench.md) records what was observed on this breakout. To document a run with the community profile, fill in the [test report template](test-results/TEMPLATE.md).

## Source

Adapted from Rob Dobson’s [RaftCore descriptor](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/records/AdafruitNeoKey1x4.json) under the [MIT licence](../../LICENSES/RaftCore-MIT.txt).
