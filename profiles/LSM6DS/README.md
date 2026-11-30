# LSM6DS — Accelerometer & Gyroscope

Draft integration migrated from Axiom's seed catalogue. No current-stack hardware test
is claimed here. Legacy polling bus-speed fields have been removed. The original source revision and
compiled-library hash are recorded in [metadata.json](metadata.json).

## Descriptor requirements

- Manufacturer recorded by the descriptor: ST
- Possible I²C addresses: `0x6a`
- Saved Axiom polling interval: 50 ms
- Declared reading fields: `gx` (&deg;/s), `gy` (&deg;/s), `gz` (&deg;/s), `ax` (g), `ay` (g), `az` (g)

These are descriptor declarations, not measured results. An address match alone does not
identify a sensor or establish that its initialization and readings work.

Catalogue eligibility: Eligible to add under the current Catalogue policy. This is not a hardware test result.

## Hardware and software setup

Axiom018 configures 400 kHz on slots 1–4 and 7 for its built-in `LSM6DS3` type in
`DevMan.typeSettings`. This shared profile retains the legacy key `LSM6DS`. Use the
built-in type for the onboard IMU. To set a bus speed for the legacy key on a custom
board, configure that key in the board's type settings.

Before testing, identify the exact breakout board, supply voltage, logic levels and wiring.
Confirm compatibility with Axiom's connector and document the slot used. Those details have
not been established by this migration; follow the board manufacturer's documentation.
Use Axiom firmware with Device Library support and a desktop browser supporting Web Serial.
Record exact firmware, board, browser and OS versions in the test report.

## Try the integration

1. Connect Axiom and export any existing custom library as a backup.
2. In Install, use Reset draft from Axiom to retain existing custom entries.
3. Find `LSM6DS` in Catalogue and choose Add to draft when it is eligible. Alternatively,
   import [profile.json](profile.json) through Advanced JSON. Read all restriction messages.
4. Review the draft and any same-name replacement. Writing replaces the complete custom file.
5. Write, restart, reconnect and refresh; inspect the boot result and rejected entries.
6. In Test & tune, scan and record identity checks, startup and subsequent readings.
7. Check a known stimulus or reference where applicable, then restart and check again.
8. Restore your backup if needed. Save successful, partial or failed observations using
   [the test-report template](test-results/TEMPLATE.md) and link the report from metadata.json.

On current firmware a same-name custom profile replaces the built-in definition at startup.
To restore the built-in definition, remove the custom entry, write the file and restart.

## Feedback and attribution

Open an issue or PR with the profile commit, exact hardware/software combination, steps and
observations. Preserve existing reports and attribution. This profile was copied from
Robotical's ISC-licensed axiom-web-updater; see metadata.json and the repository licence.
