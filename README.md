# Axiom Device Library

Shared device profiles, setup guides, examples and test results for Axiom.

## Integrations

The catalogue includes 35 profiles migrated from the original Axiom Catalogue and 12
breakout profiles contributed from RaftCore. Each new guide identifies the breakout and
firmware used in the upstream bench test. All 47 integrations are in draft review.

| Integration | Purpose | Status |
|---|---|---|
| [AdafruitGamepad](profiles/AdafruitGamepad/README.md) | Adafruit Gamepad | Draft |
| [AdafruitNeoKey1x4](profiles/AdafruitNeoKey1x4/README.md) | Adafruit NeoKey 1×4 key switches | Draft |
| [AdafruitNeoSlider](profiles/AdafruitNeoSlider/README.md) | Adafruit NeoSlider slide potentiometer | Draft |
| [AdafruitSoilSensor](profiles/AdafruitSoilSensor/README.md) | Soil Moisture Sensor | Draft |
| [ADXL313](profiles/ADXL313/README.md) | Accelerometer | Draft |
| [ADXL345](profiles/ADXL345/README.md) | ADXL345 three-axis accelerometer | Draft |
| [AHT20](profiles/AHT20/README.md) | Temperature & Humidity Sensor | Draft |
| [AMG8833](profiles/AMG8833/README.md) | Thermal Camera | Draft |
| [AS5600](profiles/AS5600/README.md) | Magnetic Encoder | Draft |
| [BMM150](profiles/BMM150/README.md) | BMM150 three-axis magnetometer | Draft |
| [CAP1203](profiles/CAP1203/README.md) | Capacitive Touch | Draft |
| [CY8CMBR3106S](profiles/CY8CMBR3106S/README.md) | CY8CMBR3106S capacitive buttons and sliders | Draft |
| [GravityO2](profiles/GravityO2/README.md) | Oxygen Sensor | Draft |
| [HX711](profiles/HX711/README.md) | Force Sensor | Draft |
| [ICM20948](profiles/ICM20948/README.md) | ICM-20948 accelerometer and gyroscope | Draft |
| [LIS2DW12](profiles/LIS2DW12/README.md) | LIS2DW12 accelerometer and temperature sensor | Draft |
| [LPS25](profiles/LPS25/README.md) | Pressure Sensor | Draft |
| [LSM6DS](profiles/LSM6DS/README.md) | Accelerometer & Gyroscope | Draft |
| [LSM9DS1AG](profiles/LSM9DS1AG/README.md) | LSM9DS1 accelerometer and gyroscope | Draft |
| [LSM9DS1M](profiles/LSM9DS1M/README.md) | LSM9DS1 three-axis magnetometer | Draft |
| [LTR-329](profiles/LTR-329/README.md) | Light Sensor (IR and visible) | Draft |
| [LTR-390](profiles/LTR-390/README.md) | Light Sensor (UV and visible) | Draft |
| [M5-Weight](profiles/M5-Weight/README.md) | Weight Sensor | Draft |
| [M5Encoder](profiles/M5Encoder/README.md) | Rotary Encoder | Draft |
| [MAX17048](profiles/MAX17048/README.md) | Battery Fuel Gauge | Draft |
| [MAX30101](profiles/MAX30101/README.md) | Heart Sensor | Draft |
| [MCP960x](profiles/MCP960x/README.md) | MCP960x Type K thermocouple amplifier | Draft |
| [MCP9808](profiles/MCP9808/README.md) | Temperature Sensor | Draft |
| [MLX90393](profiles/MLX90393/README.md) | MLX90393 three-axis magnetometer | Draft |
| [MMC5603](profiles/MMC5603/README.md) | Magnetometer | Draft |
| [MPRLS](profiles/MPRLS/README.md) | Pressure Sensor | Draft |
| [MSA301](profiles/MSA301/README.md) | MSA301 three-axis accelerometer | Draft |
| [MXC400xXC](profiles/MXC400xXC/README.md) | Accelerometer | Draft |
| [QwiicButton](profiles/QwiicButton/README.md) | QWIIC Button | Draft |
| [QwiicLEDStick](profiles/QwiicLEDStick/README.md) | RGB LED Stick | Draft |
| [SCD30](profiles/SCD30/README.md) | CO2 Sensor | Draft |
| [SCD40](profiles/SCD40/README.md) | CO2 Sensor | Draft |
| [SGP30](profiles/SGP30/README.md) | Gas Sensor (VOC) | Draft |
| [SGP40](profiles/SGP40/README.md) | SGP40 | Draft |
| [SHT40](profiles/SHT40/README.md) | Temperature & Humidity Sensor | Draft |
| [STCC4](profiles/STCC4/README.md) | CO2 Sensor | Draft |
| [TMP117](profiles/TMP117/README.md) | Temperature Sensor | Draft |
| [VCNL4040](profiles/VCNL4040/README.md) | Light Sensor (ambient & proximity) | Draft |
| [VL53L0X](profiles/VL53L0X/README.md) | Distance Sensor | Draft |
| [VL53L1X](profiles/VL53L1X/README.md) | Distance Sensor | Draft |
| [VL53L4CD](profiles/VL53L4CD/README.md) | Distance Sensor | Draft |
| [VL6180](profiles/VL6180/README.md) | Distance Sensor | Draft |

AHT20's existing documentation and test work are preserved. Its worked-example PR records
partial results, including unresolved humidity saturation; migration adds no verification claim.

## Catalogue publication

This repository is the source for shared profiles. The private Device Library service reads
only `main`, caches a complete commit and serves the Catalogue to the web application.
Open PRs appear in Community and are not installed or published as Catalogue changes.
After a reviewed PR merges, a signed webhook queues refresh; periodic reconciliation covers
missed events. GitHub or validation failures retain the last good snapshot.

The connection is live in [Axiom's Catalogue](https://updates.robotical.io/axiom/web-updater/library.html?tab=catalogue).
Reload an open page to load newer merged content. Profile installation is always an explicit
user action; a repository merge never writes to connected hardware.

See [CONTRIBUTING.md](CONTRIBUTING.md) for feedback, contribution and review instructions.
Contributors retain their copyright. The repository uses the [ISC licence](LICENSE).
The imported RaftCore descriptors retain
their [MIT notice](LICENSES/RaftCore-MIT.txt), and the BMM150 compensation formulas carry
[Bosch’s BSD-3-Clause notice](LICENSES/Bosch-BMM150-BSD-3-Clause.txt).
