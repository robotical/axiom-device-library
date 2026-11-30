# ICM20948 upstream bench result

Rob Dobson published this result on 8 November 2026 for the Adafruit ICM-20948 9-DoF IMU (`adafruit-4554`).

- Host and firmware — Axiom018, slot 3, `0.1.4-163-gdb6cba6-dirty`.
- Upstream result — pass. The recorded checks covered detection, readings and the RSAO probe.
- Community profile installation on stock v0.1.5 — untested in this contribution.

Z acceleration changed from +1.00 g flat to −1.01 g upside down. The gyroscope read under 1 °/s when still and reached 500 °/s while turning. The AK09916 magnetometer was outside the test.

[Original bench log](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/breakouts/tests.csv#L65) · [RaftCore descriptor at the recorded revision](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/records/ICM20948.json)
