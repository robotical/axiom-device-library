# LSM9DS1AG upstream bench result

Rob Dobson published this result on 8 November 2026 for the Adafruit LSM9DS1 9-DoF Accel/Mag/Gyro/Temp (STEMMA QT) (`adafruit-4634`).

- Host and firmware — Axiom018, slot 4, `0.1.4-163-gdb6cba6-dirty`.
- Upstream result — pass. The recorded checks covered detection, readings and the RSAO probe.
- Community profile installation on stock v0.1.5 — untested in this contribution.

Z acceleration measured +1.02 g flat and −1.00 g upside down. The gyroscope read 1–4 °/s at rest and reached 460 °/s while turning. The reported chip temperature ranged from 21.6 to 25 °C and read low relative to the other boards.

[Original bench log](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/breakouts/tests.csv#L66) · [RaftCore descriptor at the recorded revision](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/records/LSM9DS1AG.json)
