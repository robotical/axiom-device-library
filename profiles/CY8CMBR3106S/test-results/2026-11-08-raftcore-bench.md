# CY8CMBR3106S upstream bench result

Rob Dobson published this result on 8 November 2026 for the MikroElektronika Cap Touch 5 Click (`mikroe-3786`).

- Host and firmware — Axiom018, slot 4, `0.1.4-163-gdb6cba6-dirty`.
- Upstream result — pass. The recorded checks covered detection, readings and the RSAO probe.
- Community profile installation on stock v0.1.5 — untested in this contribution.

CS0 through CS3 responded to touch. Both sliders returned 255 at rest and values from 0 to 44 during a finger sweep. The board could miss its initial scan while asleep and stayed awake when polled at 10 Hz.

[Original bench log](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/breakouts/tests.csv#L76) · [RaftCore descriptor at the recorded revision](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/records/CY8CMBR3106S.json)
