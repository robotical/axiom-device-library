# AdafruitNeoSlider upstream bench result

Rob Dobson published this result on 8 November 2026 for the Adafruit NeoSlider I2C QT Slide Potentiometer (`adafruit-5295`).

- Host and firmware — Axiom018, slot 3, `0.1.4-163-gdb6cba6-dirty`.
- Upstream result — pass. The recorded checks covered detection, readings and the RSAO probe.
- Community profile installation on stock v0.1.5 — untested in this contribution.

The slider read 272–273 at rest and spanned 2–1023 when moved end to end. A NeoSlider, NeoKey and MMC5603 sharing address 0x30 on separate slots each identified correctly.

[Original bench log](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/breakouts/tests.csv#L72) · [RaftCore descriptor at the recorded revision](https://github.com/robdobsn/RaftCore/blob/027113836b21875c0ac7b933015e3b44bd27a0ce/devtypes/records/AdafruitNeoSlider.json)
