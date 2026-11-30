# AdafruitNeoKey1x4 upstream bench result

Rob Dobson published this result on 8 November 2026 for the Adafruit NeoKey 1x4 QT I2C - Four Mechanical Key Switches with NeoPixels (`adafruit-4980`).

- Host and firmware — Axiom018, `0.1.4-163-gdb6cba6-dirty`.
- Upstream result — pass. The recorded checks covered detection, readings and the RSAO probe.
- Community profile installation on stock v0.1.5 — untested in this contribution.

Each of the four keys registered on its corresponding input. All were released at rest. GPIO readings and pull-ups were unchanged after the RSAO probe.

[Original bench log](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/breakouts/tests.csv#L74) · [RaftCore descriptor at the recorded revision](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/records/AdafruitNeoKey1x4.json)
