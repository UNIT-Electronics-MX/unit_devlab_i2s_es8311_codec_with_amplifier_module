## **4 Connectors & Pinouts**

The module brings power, I2C control, digital audio, and amplifier control to its
host header. Connector pin numbers below follow the revision 2.0 schematic.

### **4.1 General Pinout** {.section-page}

The general pinout drawing
(hardware/resources/unit_pinout_v_0_0_1ue0097_es8311_es.pdf) shows the top and
bottom views with every connector, signal, and solder option. The diagram and
table below detail the J4 host header.

**J4 host header pinout**

J4 is the ten-position castellated host header.\
![Top view showing the J4 host header signals and microphone and speaker connectors](hardware/pinout/unit_j4_header_pinout_v_0_1_0_i2s_es8311_codec_with_amplifier_module.png){width=6.5in}

Directions are relative to the module.

| J4 pin | Signal | Direction | Function |
|---:|---|---|---|
| 1 | VCC | Input | Module supply, 5 V nominal (+5V marking) |
| 2 | GND | Return | Ground reference |
| 3 | SCL | Input | I2C clock from host |
| 4 | SDA | Bidirectional | I2C register data |
| 5 | MCLK | Input | Codec master clock |
| 6 | SCLK | Input / output | Serial audio bit clock |
| 7 | ASDOUT | Output | ADC samples to host |
| 8 | LRCK | Input / output | Audio frame clock |
| 9 | DSDIN1 | Input | DAC samples from host |
| 10 | PA_CTRL | Input | NS4150B amplifier control |

SCLK and LRCK are inputs in slave mode and outputs in master mode.

Host software and libraries often use other names for the same signals. BCLK
and SCLK name the same serial bit clock, while WS and LRCK name the same audio
frame clock. Match each software name to the module signal and J4 pin:

| Software function | Module signal / J4 pin |
|---|---|
| PA_CTRL | PA_CTRL / 10 |
| I2C_SDA | SDA / 4 |
| I2C_SCL | SCL / 3 |
| I2S_BCLK | SCLK / 6 |
| I2S_WS (LRCK) | LRCK / 8 |
| I2S_MCLK | MCLK / 5 |
| I2S data to the codec | DSDIN1 / 9 |
| I2S data from the codec | ASDOUT / 7 |

Host software may name DIN and DOUT from the host's perspective. For playback,
connect host transmit (DOUT/TX) to module DSDIN1 on J4 pin 9. For recording,
connect module ASDOUT on J4 pin 7 to host receive (DIN/RX).

The silkscreen marks J4 pin 7 as ASD OUT and pin 9 as DSDIN. ASD OUT is
digital ADC data, not the speaker output.

### **4.2 Host Pinout Compatibility** {.section-page}

| Host requirement | Module connection |
|---|---|
| I2C SCL / SDA | J4 pins 3 / 4 |
| I2S MCLK / SCLK / LRCK | J4 pins 5 / 6 / 8 |
| I2S ADC receive | J4 pin 7 |
| I2S DAC transmit | J4 pin 9 |
| Amplifier control | J4 pin 10 |
| Supply / return | J4 pins 1 / 2 |

The module does not implement an Arduino Nano pinout. Host GPIO numbers and
required firmware depend on the chosen controller. The I2S lines use 3.3 V
logic, and the I2C lines are pulled up to VCC (Section 2.6).

### **4.3 QWIIC Connector** {.section-page}

| J6 pin | Module signal |
|---:|---|
| 1 | AGND |
| 2 | VCC |
| 3 | SDA |
| 4 | SCL |

J6 follows the QWIIC pin order, but its supply contact carries VCC (5 V
nominal), not 3.3 V. Check the attached device's supply and logic voltage
before connecting it.

### **4.4 I2S Connector** {.section-page}

| J20 pin | Module signal |
|---:|---|
| 1 | SCLK |
| 2 | LRCK |
| 3 | DSDIN1 |
| 4 | MCLK |
| 5 | Not connected |
| 6 | AGND |

J20 carries the playback signals only. ASDOUT is not on J20; use J4 pin 7 for
recording. J20 has no supply contact, so the module must be powered through J4.

### **4.5 Microphone Connector** {.section-page}

J2 is the two-position analog microphone connection. Pin 1 routes to MIC1P
and pin 2 to MIC1N.

### **4.6 Speaker Connections**

J1 is the two-position speaker connector: pin 1 is OUT+ and pin 2 is OUT−.
These are the differential outputs of the NS4150B amplifier. Neither contact
is a ground return. Use a 4 Ω to 8 Ω speaker.

### **4.7 3.5 mm Audio Jack** {.section-page}

| J3 pin | Module signal |
|---:|---|
| 1 | MIC1P |
| 2 | OUTP (through 22 Ω) |
| 3 | OUTP (through 22 Ω) |
| 4 | AGND |

Both audio contacts carry the same mono signal. MIC1P is shared with J2 pin 1,
so use either the jack microphone or the J2 microphone, not both at once. The
jack has no plug-detect switch: the speaker amplifier stays enabled when a plug
is inserted, so drive PA_CTRL low when only the jack output is wanted.

### **4.8 Power and Amplifier Control**

VCC enters through J4 and is also present at J6. The module has no USB, BOOT,
or reset circuit. J4 pin 10 connects PA_CTRL directly to the NS4150B CTRL
input, which R11 (10 kΩ) pulls up to VCC.

| PA_CTRL level | Amplifier state |
|---|---|
| High (≥ 1.2 V) or unconnected | Enabled |
| Low (≤ 0.2 V) | Shutdown |

The NS4150B start-up time is 30 ms typical. Because of the pull-up to VCC, a
3.3 V host should drive PA_CTRL with an open-drain output or a 5 V-tolerant pin
when VCC is 5 V.

### **4.9 Solder Options** {.section-page}

Both solder jumpers are on the bottom side of the board and are open as
shipped.

| Silkscreen | Open (default) | Closed |
|---|---|---|
| AMPLIFIER OFF | Amplifier controlled by PA_CTRL (enabled by default) | PA_CTRL tied to ground; amplifier permanently shut down |
| 0X19 I2C ADD | CE pulled low by R5; I2C address 0x18 | CE tied to 3V3; I2C address 0x19 |

### **4.10 Mating Connectors** {.section-page}

| Connector | Type | Mating housing |
|---|---|---|
| J1, J2 | JST ZH, 1.5 mm pitch, two positions | ZHR-2 |
| J6 | JST SH, 1.0 mm pitch, four positions | SHR-04V-S-B (standard QWIIC cable) |
| J20 | JST SH, 1.0 mm pitch, six positions | SHR-06V-S-B |
| J3 | 3.5 mm four-contact jack | 3.5 mm TRS or TRRS plug |
| J4 | Castellated holes, 2.54 mm pitch | 2.54 mm pin header or direct soldering |
