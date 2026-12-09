## **2 Ratings**

The module is powered from a single VCC input. VCC supplies the speaker
amplifier directly and feeds two 3.3 V regulators for the digital and analog
audio paths. The ES8311 rows describe the codec supplies generated on the
board; the module input range is given by the VCC row.

### **2.1 Recommended Operating Conditions** {.section-page}

| Parameter | Minimum | Typical | Maximum |
|---|---:|---:|---:|
| Module VCC input | 3.3 V | 5.0 V | 5.25 V |
| ES8311 AVDD (A_3V3, from U2) | 1.7 V | 3.3 V | 3.6 V |
| ES8311 PVDD (3V3, from U1) | 1.6 V | 3.3 V | 3.6 V |
| ES8311 DVDD (3V3, from U1) | 1.6 V | 3.3 V | 3.6 V |
| Speaker load (J1) | 4 Ω | | 8 Ω |
| Operating temperature | −40 °C | | 85 °C |

The module is designed for a 5 V VCC. It also operates from 3.3 V; in that
case the AP2112K regulators work in dropout, so 3V3 and A_3V3 follow VCC minus
the regulator drop instead of being regulated, and the available speaker
power is lower. The VCC maximum is set by the NS4150B operating range
(3.0 V to 5.25 V; absolute maximum 6.0 V). The temperature range is the
rated operating range of the NS4150B and AP2112K.

### **2.2 Power Domains and Power Distribution**

The module distributes VCC to the speaker amplifier, power indicator, J4, J6,
the host-side I2C pull-ups, and two regulators. U1 produces 3V3 for the codec
digital supplies, the codec-side I2C pull-ups, the level-shifter gates, and
the I2C-address option. U2 produces A_3V3 for the codec's analog supply.
Analog and digital grounds meet through a zero-ohm coupling element (R8).

### **2.3 Digital Interfaces** {.section-page}

| Interface | Module connection | Logic level | Product function |
|---|---|---|---|
| I2C control | J4 SDA/SCL and J6 SDA/SCL | VCC, level-shifted to 3V3 by Q1 | Configures the ES8311 at 7-bit address 0x18 (default) or 0x19 |
| Digital audio | J4 MCLK, SCLK, LRCK, ASDOUT, DSDIN1; J20 MCLK, SCLK, LRCK, DSDIN1 | 3.3 V | Carries mono capture and playback data; format is configured by the host |
| Amplifier control | J4 PA_CTRL | High ≥ 1.2 V, low ≤ 0.2 V | Enables (high) or shuts down (low) the NS4150B |

The host application selects an audio format and compatible clock mode.

### **2.4 Audio Performance Reference**

The following figures come from the ES8311 User Guide and describe the codec
used on the module.

| Parameter | Value |
|---|---|
| ADC signal-to-noise ratio | 100 dB |
| DAC signal-to-noise ratio | 110 dB |
| ADC output sample rate | Up to 96 kHz |
| DAC sample rate | 8 kHz to 96 kHz |
| Microphone PGA gain | 0 dB to 30 dB |

### **2.5 Speaker Amplifier Ratings** {.section-page}

Values from the NS4150B datasheet at f = 1 kHz, with the amplifier supplied
from VCC.

| Parameter | Condition | Value |
|---|---|---|
| Output power | 5 V, 4 Ω, THD+N = 10 % | 2.8 W (3 W class) |
| Output power | 5 V, 4 Ω, THD+N = 1 % | 2.0 W |
| Output power | 5 V, 8 Ω, THD+N = 10 % | 1.7 W |
| Output power | 5 V, 8 Ω, THD+N = 1 % | 1.3 W |
| Efficiency | 3.6 V, 8 Ω, 0.6 W | 90 % |
| Quiescent current | 3.6 V, no load | 3 mA |
| Shutdown current | PA_CTRL low | 0.1 µA |
| Voltage gain on this board | 300 kΩ internal / 150 kΩ input resistors | 2 V/V (6 dB) |
| Protection | | Over-current, over-temperature, under-voltage |

At full 3 W output into 4 Ω the amplifier draws roughly 0.7 A from VCC.
Size the VCC supply for that peak when the speaker is used at full volume.

### **2.6 Electrical Precautions** {.section-page}

1. Keep host ground common with the module and do not exceed 5.25 V on VCC.
2. The I2C lines on J4 and J6 are pulled up to VCC through 10 kΩ. With a 5 V
   VCC, connect them only to hosts or devices whose I2C pins tolerate 5 V.
3. The I2S signals connect directly to the ES8311 and use 3.3 V logic. Do not
   drive MCLK, SCLK, LRCK, or DSDIN1 with 5 V logic.
4. J6 carries VCC, not 3.3 V. Check the attached device's supply requirements
   before connecting it.
5. Do not derive a speaker load or amplifier output power from the ES8311
   headphone-driver specification. The speaker is driven by the NS4150B.
6. Do not connect a speaker output to a host logic or line-level input, and do
   not connect either speaker terminal to ground.
