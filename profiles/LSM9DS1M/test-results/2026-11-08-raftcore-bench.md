# LSM9DS1M upstream bench result

Rob Dobson published this result on 8 November 2026 for the Adafruit LSM9DS1 9-DoF Accel/Mag/Gyro/Temp (STEMMA QT) (`adafruit-4634`).

- Host and firmware — Axiom018, slot 4, `0.1.4-163-gdb6cba6-dirty`.
- Upstream result — pass. The recorded checks covered detection, readings and the RSAO probe.
- Community profile installation on stock v0.1.5 — untested in this contribution.

Z measured −38 µT flat and +47 µT upside down. Y reached +55 µT on an edge. The total field magnitude ranged from 39 to 58 µT. The accelerometer/gyroscope record for the same board was present during this run.

[Original bench log](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/breakouts/tests.csv#L67) · [RaftCore descriptor at the recorded revision](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/records/LSM9DS1M.json)
