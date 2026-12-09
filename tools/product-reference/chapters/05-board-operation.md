## **5 Board Operation**

The module operates as an audio peripheral controlled by an external host. The
host configures its audio paths over I2C, provides or receives the selected
audio clocks, and exchanges samples over I2S/PCM.

### **5.1 Getting Started with a Host Controller** {.section-page}

Choose a host with an I2C controller and serial audio interface. Connect
supply, ground, SCL, SDA, serial audio data, and PA_CTRL to the J4 functions
in Chapter 4. Connect MCLK when selected as the codec's internal clock source,
and set the host's SCLK and LRCK direction to match the mode in Section 3.4.
The I2S lines use 3.3 V logic and the I2C lines are pulled up to VCC; see
Section 2.6. The host pin numbers and codec driver depend on the host platform.

### **5.2 First Power-up and Inspection**

Check connector orientation, then apply 5 V to VCC, preferably from a
current-limited source for the first power-up. The power LED indicates VCC
presence. Measure 3V3 and A_3V3 at the regulator outputs (3.3 V each) before
connecting a speaker or microphone.

### **5.3 Control and Clock Workflow**

Use I2C to detect the codec at the 7-bit address 0x18, or 0x19 if the I2C ADD
jumper is closed. Configure the serial audio format, word length, clock
source, and clock dividers using the ES8311 User Guide. After reset the codec
defaults to slave mode, so the host drives SCLK and LRCK. If master mode is
selected, the codec drives those lines; the host must not drive them at the
same time. MCLK remains an input when selected as the clock source. Enable the
record and playback paths required by the application, following the reset
and power-up sequence in section 9 of the ES8311 User Guide.

### **5.4 Recommended Bring-up Sequence** {.section-page}

| Step | Check | Expected observation |
|---:|---|---|
| 1 | Power | VCC present; 3V3 and A_3V3 at 3.3 V; power LED on |
| 2 | Control | ES8311 acknowledges at 0x18 (or 0x19 with the jumper closed) |
| 3 | Clocks | MCLK, SCLK, and LRCK follow the selected mode |
| 4 | Playback | DSDIN1 carries audio data |
| 5 | Record | ASDOUT carries audio data |
| 6 | Amplifier | PA_CTRL high enables the speaker; low mutes it |
| 7 | External audio | Sound from a 4 Ω to 8 Ω speaker on J1 and from J3; signal from the J2 microphone |

### **5.5 Firmware Example Collection** {.section-page}

No Arduino C++, MicroPython, or other host example has been validated for
the product.

### **5.6 Audio Buffer Planning** {.section-page}

Allocate host-side buffers for the selected sample format, clock rate, and
latency target. The module itself has no application RAM or storage.
Buffer size, DMA strategy, and supported host configurations depend on the
host system.

### **5.7 Recording Operation** {.section-page}

J2 supplies the ES8311 analog microphone path. Configure input selection,
PGA gain (0 dB to 30 dB), filtering, ALC, and ADC output format using the
ES8311 User Guide. Use an analog microphone; the ES8311 input is intended for
microphones, not line-level sources.

### **5.8 Playback and Recording Coexistence** {.section-page}

The module exposes separate capture and playback data paths. Recording data
returns to the host while playback reaches the jack and speaker amplifier.
For simultaneous use, the host must coordinate clocks, serial audio slots,
buffers, and PA_CTRL.

### **5.9 Troubleshooting Guide** {.section-page}

| Symptom | Check |
|---|---|
| No I2C response | VCC, ground, 3V3, J4 pin 3 SCL / pin 4 SDA, I2C ADD jumper state (0x18 or 0x19), host I2C voltage tolerance |
| No digital audio | Clock source, SCLK/LRCK direction, matching format and word length, DSDIN1/ASDOUT routing, 3.3 V I2S logic |
| No speaker sound | PA_CTRL level, AMPLIFIER OFF jumper open, speaker on J1, VCC, playback path |
| No microphone signal | J2 wiring, PGA enabled and gain, ADC path and routing |
| Unexpected noise | Supply and ground arrangement, clock wiring, analog connections |
