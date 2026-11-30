# MLX90393 upstream bench result

Rob Dobson published this result on 8 November 2026 for the Adafruit Wide-Range Triple-axis Magnetometer - MLX90393 (`adafruit-4022`).

- Host and firmware — Axiom018, slot 1, `0.1.4-163-gdb6cba6-dirty`.
- Upstream result — pass. The recorded checks covered detection, readings and the RSAO probe.
- Community profile installation on stock v0.1.5 — untested in this contribution.

At rest, the axes read about +2, −40 and −7 µT, for a field magnitude around 40 µT. Moving a magnet or handling the board changed all three axes. The test also confirmed identification ahead of the MCP9808 profile.

[Original bench log](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/breakouts/tests.csv#L63) · [RaftCore descriptor at the recorded revision](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/records/MLX90393.json)
