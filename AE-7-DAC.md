# AE-7 stereo DAC and clock observations

The photographed AE-7 SB1800 REV:A carries an ESS ES9018K2M stereo DAC at U35. It converts digital audio into analog signals for the front and headphone paths. The component marking identifies the device on that board; it does not establish every physical connection.

```mermaid
flowchart TB
  Host["PCIe host"]
  Bridge["ASM1085 PCIe-to-PCI bridge"]
  Core["HDA controller and CA0132 router"]
  Stereo["ES9018K2M stereo DAC"]
  Front["Front L/R line output"]
  Xamp["On-card Xamp stages"]
  Headphone["Card headphone jack"]
  ACM["ACM headphone level and sockets"]
  Surround["CA0132 surround converters"]
  RearSub["Rear L/R and Centre/Sub jacks"]
  Host --> Bridge
  Bridge --> Core
  Core -->|I2S or internal S/PDIF| Stereo
  Stereo -->|Front route| Front
  Stereo -->|Headphone route| Xamp
  Xamp --> Headphone
  Headphone -->|When ACM is connected| ACM
  Core -->|Multichannel DSP route| Surround
  Surround --> RearSub
```

## Register observations

The following table pairs decoded AE-7 control sequences with the
ES9018K2M register map. A Creative command in PCI BAR2 selects group `0x48`
and supplies a DAC register and value. The ESS chip's physical I²C address
depends on its `ADDR` pin. The group's number and the physical address are
separate observations.

| Register | Interpreted role | Observation or boundary |
| --- | --- | --- |
| `0x01` | Input selection | Bits 1:0 select the format. `0x80` selects 32-bit I²S and `0x81` selects S/PDIF with auto selection disabled |
| `0x07` | Filter and mute | Bits 6:5 select the filter and bits 1:0 control channel mute. `0x83` mutes both channels with the fast-rolloff filter selected, and `0x80` releases the mute with the same filter |
| `0x0A` | Clock mode | `0x05` uses normal mode and `0x15` sets bit 4 for synchronous operation. Bit 7 stays clear in both cases, so the DAC takes the bit and frame clocks as inputs |
| `0x0B` | Channel and S/PDIF selection | `0x12` selects `DATA2` through bits 6:4 and retains the default digital left/right channel assignment |
| `0x0C` | DPLL and ASRC settings | Configures bandwidth for clock recovery in the applicable input mode |
| `0x0E` | Analog soft start | Controls the output ramp and its interaction with a loss of lock |
| `0x0F`, `0x10` | Channel attenuation | Each byte controls its selected channel in 0.5 dB steps |
| `0x11–0x14` | Master trim | Examined sequences use these bytes for headphone gain |
| `0x16–0x19` | Harmonic compensation | Two coefficients. Decoded output changes use one of the coefficient bytes differently for speakers and headphones |
| `0x40` | Read-only chip status | Bit 0 reports input lock. Bit 1 reports automute, and bits 4:2 identify the chip family |

The register meanings are specified by ESS. Board observations establish
selected values through the Creative interface. The complete analog and
control-bus wiring remains open. [ESS ES9018K2M datasheet, rev. 3.7](https://www.esstech.com/wp-content/uploads/2024/09/ES9018K2M-Datasheet-v3.7.pdf)

## Clock and input

Over I²S, a bit clock clocks each bit and a frame clock marks the left and
right sample slots. S/PDIF encodes data and timing together. In the AE-7's
44.1 and 88.2 kHz Direct paths, the internal transmitter supplies that
encoded signal to `DATA2`. Changing between the paths requires both ends to
agree. The decoded change keeps the DAC muted while the CA0132's data
output function and the ES9018K2M's input format are changed.

In the examined 384 kHz I²S path, `0x0A = 0x15` selects the ESS synchronous
option. ESS specifies a master clock related to the incoming sample rate
for this option. The path analysis checks the codec's clock descriptors
and DAC configuration in this mode. In non-synchronous operation, the lock
bit describes whether the converter has locked to its input. It provides
no reading of the headphone level or the state of the analog switch.
[ESS ES9018K2M datasheet, rev. 3.7](https://www.esstech.com/wp-content/uploads/2024/09/ES9018K2M-Datasheet-v3.7.pdf) ·
[DSP and routing](AE-7-DSP#processing-and-direct-paths)

## Volume stages

Master trim defines the DAC's common reference level. It is a 32-bit value
stored with its least significant byte at `0x11`. The examined headphone
load presets use trims of approximately −8 dB, −4.5 dB and 0 dB. The
channel attenuation registers then reduce the channel level relative to
that reference. For example, a trim of −4.5 dB and a channel byte of `0x0A`
(−5 dB) give about −9.5 dB of digital attenuation on that channel. The
headphone amplifier and the ACM's analog knob determine the level after
conversion. [ESS ES9018K2M datasheet, rev. 3.7](https://www.esstech.com/wp-content/uploads/2024/09/ES9018K2M-Datasheet-v3.7.pdf) ·
[ACM and headphone routing](AE-7-ACM)

Creative identifies the board's DAC family in its [AE-7 product information](https://us.creative.com/p/sound-blaster/sound-blaster-ae-7).
