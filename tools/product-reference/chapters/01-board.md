## **1 The Board**

### **1.1 Accessories** {.section-page}

| Accessory | Purpose |
|---|---|
| I2S-capable host controller | Supplies digital audio and clocks |
| Power source | Supplies VCC (5 V nominal) and ground |
| Analog microphone | Connects to J2 |
| Mono speaker, 4 Ω to 8 Ω | Connects to J1 |
| 3.5 mm plug or headset | Connects to J3 |
| Four-position JST SH 1.0 mm cable | Connects to J6 (I2C) |
| Six-position JST SH 1.0 mm cable | Connects to J20 (I2S) |

Mating connector types are listed in Section 4.10.

### **1.2 Board Identification**

| Item | Value |
|---|---|
| Product | UNIT I2S ES8311 Codec with Amplifier Module |
| SKU / MPN | UE0097 |
| Hardware revision | 2.0 |
| Product family | UNIT DevLab ecosystem |
| Product type | Mono audio codec and amplifier module |
| Audio codec | ES8311 |
| Amplifier | NS4150B |

### **1.3 Main Assemblies**

| RefDes | Part | Role in the product |
|---|---|---|
| IC1 | ES8311 | Mono audio ADC, DAC, and digital audio interface |
| IC2 | NS4150B | Class-D differential speaker amplifier |
| U1, U2 | AP2112K-3.3V | Separate 3.3 V regulator outputs |
| Q1 | BSS138AKDW | Dual N-MOSFET I2C level shifter |
| RN1 | 4 × 10 kΩ resistor array | I2C pull-ups on the VCC and 3V3 sides |
| J1 | JST ZH 1.5 mm, two-position, vertical | Differential speaker output |
| J2 | JST ZH 1.5 mm, two-position, vertical | External microphone input |
| J3 | PJ-320D | 3.5 mm audio jack |
| J4 | 10-position castellated header, 2.54 mm pitch | Power, I2C, I2S, and amplifier control |
| J6 | JST SH 1.0 mm, four-position, horizontal | Ground, power, SDA, and SCL |
| J20 | JST SH 1.0 mm, six-position, horizontal | I2S playback signals and ground |
| D1 | Orange LED | Power indicator |

### **1.4 Board Views** {.section-page}

![Top view of the module](hardware/resources/unit_top_v_1_1_0_i2s_es8311_codec_with_amplifier_module.png){width=4.8in}

![Bottom view of the module](hardware/resources/unit_bottom_v_1_1_0_i2s_es8311_codec_with_amplifier_module.png){width=4.8in}

The views show connector placement and labels. Chapter 4 identifies the
electrical connections of each connector.

### **1.5 Handling** {.section-page}

Observe normal ESD precautions. Remove power before changing microphone,
speaker, jack, or host wiring. Check connector pin 1 and polarity before
applying power.
