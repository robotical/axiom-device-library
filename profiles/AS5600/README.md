# AS5600 — Magnetic Encoder

This profile uses the same six register checks and six-byte polling layout as Axiom's
built-in AS5600. The checks distinguish an external sensor from the MAX17048 on slot 7.
The exact RaftCore source is recorded in [metadata.json](metadata.json).

## Descriptor requirements

- Manufacturer recorded by the descriptor: AMS
- Possible I²C addresses: `0x36`
- Saved Axiom polling interval: 100 ms
- Declared reading fields: `angle` (degrees), `magnet`, `tooWeak`, `tooStrong`, `agc`, `magnitude`

These are descriptor declarations, not measured results. An address match alone does not
identify a sensor or establish that its initialization and readings work.

You can add this profile from the Catalogue. Connect the sensor to an external Axiom port.
The onboard MAX17048 uses the same address on a separate mux slot (slot 7).

## Hardware and software setup

Before testing, identify the exact breakout board, supply voltage, logic levels and wiring.
Confirm compatibility with Axiom's connector and document the slot used. Those details have
not been established by this migration; follow the board manufacturer's documentation.
Use Axiom firmware with Device Library support and a desktop browser supporting Web Serial.
Record exact firmware, board, browser and OS versions in the test report.

## Try the integration

In Catalogue, choose **Add to draft** for `AS5600`. In Test & tune, select the external port
you used and check the sensor's identity and readings. Record the board, firmware version, port
and observations in [the test-report template](test-results/TEMPLATE.md).

## Feedback and attribution

Open an issue or PR with the profile commit, exact hardware/software combination, steps and
observations. Preserve existing reports and attribution. The descriptor is adapted from RaftCore's AS5600 record. See metadata.json for attribution.
