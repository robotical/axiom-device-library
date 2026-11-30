# MCP960x Type K thermocouple amplifier

The profile reads `hot` (°C), `cold` (°C), `openCircuit`, `shortCircuit` every 500 ms.

## Hardware

- Bench-tested breakout — Adafruit MCP9601 (MCP96L01) Thermocouple Amplifier (`adafruit-5165`). [Board guide](https://www.adafruit.com/product/5165)
- Board supply and connector — 3–5 V, STEMMA QT.
- Profile I²C addresses — `0x63`, `0x66-0x67`.

The tested Adafruit board defaults to `0x67`. Use firmware with `probeByRead` support. On the tested MCP9601, an address-only probe stopped communication until power was cycled. This profile configures a Type K thermocouple.

## Try it on Axiom

1. Connect the breakout to an Axiom I²C slot using the board’s pinout. Connect Axiom to the Device Library and load the current library into your draft.
2. In Catalogue, add `MCP960x` to the draft. Review the complete draft, write it to Axiom, restart and reconnect.
3. In Test & tune, confirm that the detected device is `MCP960x`. Connect a Type K probe using the board’s polarity markings. Compare the cold-junction reading with room temperature, then warm the probe tip and watch the hot-junction reading. The meanings of the fault bits vary by chip model.

Rob’s [upstream Axiom018 bench result](test-results/2026-11-08-raftcore-bench.md) records what was observed on this breakout. To document a run with the community profile, fill in the [test report template](test-results/TEMPLATE.md).

## Source

Adapted from Rob Dobson’s [RaftCore descriptor](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/records/MCP960x.json) under the [MIT licence](../../LICENSES/RaftCore-MIT.txt).
