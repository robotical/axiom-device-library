# LIS2DW12 upstream bench result

Rob Dobson published this result on 8 November 2026 for a DFRobot LIS2DW12 breakout, logged under `dfrobot-sen0405`. The upstream inventory calls it a Gravity board. DFRobot lists SEN0405 as the Fermion breakout and SEN0409 as the Gravity board. Confirm the SKU on your unit before wiring. [SEN0405 guide](https://wiki.dfrobot.com/sen0405/) · [SEN0409 guide](https://wiki.dfrobot.com/sen0409/)

- Host and firmware — Axiom018, slot 3, `0.1.4-163-gdb6cba6-dirty`.
- Upstream result — pass. The recorded checks covered detection, readings and the RSAO probe.
- Community profile installation on stock v0.1.5 — untested in this contribution.

The WHO_AM_I register read 0x44. Acceleration magnitude ranged from 0.94 to 1.04 g across the sampled orientations. The negative X face was not demonstrated. Temperature rose from 23.9 °C at rest to 30.1 °C when held.

[Original bench log](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/breakouts/tests.csv#L83) · [RaftCore descriptor at the recorded revision](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/records/LIS2DW12.json)
