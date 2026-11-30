# ADXL345 upstream bench result

Rob Dobson published this result on 8 November 2026 for the Adafruit ADXL345 Triple-Axis Accelerometer (`adafruit-1231`).

- Host and firmware — Axiom018, slot 4, `0.1.4-163-gdb6cba6-dirty`.
- Upstream result — pass. The recorded checks covered detection, readings and the RSAO probe.
- Community profile installation on stock v0.1.5 — untested in this contribution.

The Z axis measured −1.03 g upside down and 0.92 g resting on the bench. On an edge, Y measured −1.02 g. The configuration was unchanged after the RSAO probe.

[Original bench log](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/breakouts/tests.csv#L62) · [RaftCore descriptor at the recorded revision](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/records/ADXL345.json)
