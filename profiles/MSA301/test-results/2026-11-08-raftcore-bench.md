# MSA301 upstream bench result

Rob Dobson published this result on 8 November 2026 for the Adafruit MSA301 Triple Axis Accelerometer (`adafruit-4344`).

- Host and firmware — Axiom018, slot 3, `0.1.4-163-gdb6cba6-dirty`.
- Upstream result — pass. The recorded checks covered detection, readings and the RSAO probe.
- Community profile installation on stock v0.1.5 — untested in this contribution.

Z measured +1.08 g flat and −0.93 g upside down. Y measured +0.98 g on an edge. The bench notes report a Z offset of about +0.07 g.

[Original bench log](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/breakouts/tests.csv#L61) · [RaftCore descriptor at the recorded revision](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/records/MSA301.json)
