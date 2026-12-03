## 📋 Bill of Materials (BoM)

**BoM sheet (Google Drive):** [Team05 Project Aries BoM](https://docs.google.com/spreadsheets/d/1wex3lcbfXjOJDXOEl8Emo7mMbeh4rrNjbJF9q_fA5wA/edit)

The same list is in the repo as [`Documentation/BOM.csv`](https://github.com/MakersAsylumPrograms/IS_2026_W52_Cohort09_Team05/blob/main/Documentation/BOM.csv).

| # | Component | Qty | Link | Note |
|---|---|---|---|---|
| 1 | ESP32-S3 (30 pins) | 1 |  | Calculations (re-used from kit provided) |
| 2 | PMS5003 Particulate Matter Sensor | 1 | [Link](https://robu.in/product/plantower-pm5003-gas-sensor-uart/) | Detect concentration of PM2.5 and PM10 |
| 3 | DHT22 Sensor | 1 | [Link](https://robu.in/product/dht22-digital-temperature-humidity-sensor-temperature-humidity-module-am2302/) | Detect temperature and humidity |
| 4 | MQ135 Sensor | 1 | [Link](https://robu.in/product/mq-135-air-quality-gas-detector-sensor-module-for-arduino/) | Detect NH3, benzene, smoke and CO2 |
| 5 | Jumper Cables |  |  | Connecting different components (re-used from kit provided) |
| 6 | MQ9 Sensor | 1 | [Link](https://robocraze.com/products/mq-9-gas-sensor-module) | Detect CO, methane and LPG |
| 7 | 8P Switch Board and cable for PMS5003 | 1 | [Link](https://robu.in/product/8p-switch-board-and-cable-for-pms5003/) | Connecting PMS5003 to the rest of the circuit |
| 8 | SmartElex 3.2 inch TFT Display | 1 | [Link](https://robu.in/product/smartelex-3-2-tft-display-240x320/) | Display information |
| 9 | DC-DC XY-3606 Step Down Converter | 1 | [Link](https://robu.in/product/24v-12v-to-5v-5a-power-module-dc-dc-xy-3606-power-converter/) | Connecting the ESP32 to the power source |
| 10 | 12V 2A Power Supply with 5.5mm DC plug | 1 | [Link](https://robu.in/product/standard-12v-2a-power-supply-with-5-5mm-dc-plug-3-pin-input-plug/) | Connecting converter to power supply |
| 11 | RGB LED (common anode, pack of 10) | 10 | [Link](https://robocraze.com/products/rgb-led-common-anode-pack-of-10) | Visual communication of AQI band |
| 12 | 220 ohm Resistors | 12 |  | Connected to RGB LEDs (re-used from kit provided) |
| 13 | 400 pin Breadboard | 1 | [Link](https://robu.in/product/solderless-400-pin-breadboard-normal-quality-without-packing/) | Common power rail (available at MA) |

<details>
<summary>CSV (copy / paste)</summary>

```csv
Name of the Material/Component,Quantity,Reference Link,Additional Note
ESP32-S3 (30 pins),1,,Calculations (re-used from kit provided)
PMS5003 Particulate Matter Sensor,1,https://robu.in/product/plantower-pm5003-gas-sensor-uart/,Detect concentration of PM2.5 and PM10
DHT22 Sensor,1,https://robu.in/product/dht22-digital-temperature-humidity-sensor-temperature-humidity-module-am2302/,Detect temperature and humidity
MQ135 Sensor,1,https://robu.in/product/mq-135-air-quality-gas-detector-sensor-module-for-arduino/,"Detect NH3, benzene, smoke and CO2"
Jumper Cables,,,Connecting different components (re-used from kit provided)
MQ9 Sensor,1,https://robocraze.com/products/mq-9-gas-sensor-module,"Detect CO, methane and LPG"
8P Switch Board and cable for PMS5003,1,https://robu.in/product/8p-switch-board-and-cable-for-pms5003/,Connecting PMS5003 to the rest of the circuit
SmartElex 3.2 inch TFT Display,1,https://robu.in/product/smartelex-3-2-tft-display-240x320/,Display information
DC-DC XY-3606 Step Down Converter,1,https://robu.in/product/24v-12v-to-5v-5a-power-module-dc-dc-xy-3606-power-converter/,Connecting the ESP32 to the power source
12V 2A Power Supply with 5.5mm DC plug,1,https://robu.in/product/standard-12v-2a-power-supply-with-5-5mm-dc-plug-3-pin-input-plug/,Connecting converter to power supply
"RGB LED (common anode, pack of 10)",10,https://robocraze.com/products/rgb-led-common-anode-pack-of-10,Visual communication of AQI band
220 ohm Resistors,12,,Connected to RGB LEDs (re-used from kit provided)
400 pin Breadboard,1,https://robu.in/product/solderless-400-pin-breadboard-normal-quality-without-packing/,Common power rail (available at MA)
```

</details>
