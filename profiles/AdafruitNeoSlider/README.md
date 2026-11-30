# Adafruit NeoSlider slide potentiometer

The profile reads `slider` every 100 ms.

## Hardware

- Bench-tested breakout — Adafruit NeoSlider I2C QT Slide Potentiometer (`adafruit-5295`). [Board guide](https://www.adafruit.com/product/5295)
- Board supply and connector — 3–5 V, STEMMA QT.
- Profile I²C addresses — `0x30`.

Leave the address jumpers at their default for `0x30`. The profile identifies Adafruit product 5295 and reads the slider. NeoPixel control is outside its scope.

## Try it on Axiom

1. Connect the breakout to an Axiom I²C slot using the board’s pinout. Connect Axiom to the Device Library and load the current library into your draft.
2. In Catalogue, add `AdafruitNeoSlider` to the draft. Review the complete draft, write it to Axiom, restart and reconnect.
3. In Test & tune, confirm that the detected device is `AdafruitNeoSlider`. Move the slider slowly from one end to the other. Watch `slider` move across its 0–1023 range.

Rob’s [upstream Axiom018 bench result](test-results/2026-11-08-raftcore-bench.md) records what was observed on this breakout. To document a run with the community profile, fill in the [test report template](test-results/TEMPLATE.md).

## Source

Adapted from Rob Dobson’s [RaftCore descriptor](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/records/AdafruitNeoSlider.json) under the [MIT licence](../../LICENSES/RaftCore-MIT.txt).
