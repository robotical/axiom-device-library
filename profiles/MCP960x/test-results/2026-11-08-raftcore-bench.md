# MCP960x upstream bench result

Rob Dobson published this result on 8 November 2026 for the Adafruit MCP9601 (MCP96L01) Thermocouple Amplifier (`adafruit-5165`).

- Host and firmware — Axiom018, slot 3, `0.1.4-163-gdb6cba6-dirty`.
- Upstream result — pass. The recorded checks covered detection and readings.
- Community profile installation on stock v0.1.5 — untested in this contribution.

With read probing enabled, the board identified 1.45 seconds after boot and polled at 2 Hz. The cold junction read 24.9 °C. The bench had no thermocouple attached, so hot-junction accuracy and the open-circuit flag were not verified. The test used RaftCore 5eb9e39 and RaftI2C 2bf63b0 for read probing.

[Original bench log](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/breakouts/tests.csv#L84) · [RaftCore descriptor at the recorded revision](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/records/MCP960x.json)
