# BMM150 upstream bench result

Rob Dobson published this result on 8 November 2026 for the DFRobot Gravity: BMM150 Triple-Axis Magnetometer (`dfrobot-sen0529`).

- Host and firmware — Axiom018, slot 2, `0.1.4-163-gdb6cba6-dirty`.
- Upstream result — pass. The recorded checks covered detection and readings.
- Community profile installation on stock v0.1.5 — untested in this contribution.

The board identified at 0x13 after reconnecting. At rest, X/Y/Z read 16, 16 and −73 µT. All three components responded when the board turned. The valid flag stayed at 1, and one decoded sample matched a separate calculation using Bosch’s compensation formula.

[Original bench log](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/breakouts/tests.csv#L82) · [RaftCore descriptor at the recorded revision](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/records/BMM150.json)
