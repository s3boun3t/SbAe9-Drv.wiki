# AE-9 digital-to-analog converters

The AE-9 uses a stereo ES9038Q2M converter for the front channels and an
ESS9006-family converter for surround. A DAC converts digital sample values
into analog signals. Input selection, clock recovery, filtering, attenuation
and mute control affect how that conversion reaches the output stages.

![AE-9 functional overview](images/ae9-signal-path.png)

The diagram is a functional overview. Converter register meanings alone do
not establish the complete wiring of the board.

## Two devices and two register maps

The ES9038Q2M and the surround converter have separate register maps. In
decoded CA0113 transactions, a command selects the device group at BAR2
offset `0x804`. For a write, the low byte of the word at `0x204` is the DAC
register index and the next byte is the value. The command at `0x20C`
controls the transaction. Group `0x48` selects the stereo device and group
`0x49` selects the surround device. Reading uses a different transaction,
with the result's low byte at `0x208`. These observations describe Creative's
host-facing interface. The DAC register number is an index inside the device
selected by that interface.
[Decoded CA0113 transactions](https://github.com/s3boun3t/SbAe9-Drv/blob/78ba843e3db08214e45e731964669380419a859a/creative_ae9_dsp.c#L3032-L3092)

Creative identifies an ESS9006 surround DAC. The more specific SABRE9006A
register map is a family comparison, not an independently verified silicon
revision of every AE-9. A sequence that addresses several surround channels
does not by itself prove which physical connector each channel reaches.
[Creative AE-9 specifications](https://support.creative.com/kb/ShowArticle.aspx?sid=200209)

## ES9038Q2M input and clock

The stereo DAC can accept different digital input formats. Input selection
and timing determine which incoming data the converter decodes. For an I²S
input, the data and clocks must agree. The converter also exposes an S/PDIF
input selection. An internal S/PDIF connection is a signal path and does not
automatically mean that the external optical connector is in use.

| Register | Function |
| --- | --- |
| `0x01` | Input configuration |
| `0x0A` | Timing; bit 7 selects master mode |
| `0x0B` | S/PDIF input selection |
| `0x0C` | ASRC/DPLL bandwidth |
| `0x40` | Status, including automute at bit 1 and lock indication at bit 0 |
| `0x42–0x45` | DPLL number, four bytes latched on least-significant-byte read |

In a DPLL-locked mode, ESS gives the input sample rate as
`DPLL_NUM × MCLK / 2^32`. The converter's master reference clock (MCLK) must
be known to calculate the rate. For example, at an assumed MCLK of 49.152 MHz,
a DPLL number of `0x00400000` corresponds to 48 kHz. In modes such as
128× synchronous PCM, the status bit can be set without DPLL lock because
the converter uses a different timing relationship. The calculation and
byte-latching rule here apply to the ES9038Q2M.
[ESS ES9038Q2M datasheet, rev. 1.4, pp. 10 and 42–43](https://www.esstech.com/wp-content/uploads/2022/09/ES9038Q2M-Datasheet-v1.4.pdf#page=42)

## Filters, attenuation and mute

The oversampling filter interpolates between the input samples before
conversion. Register `0x07` selects its response in bits 7:5, controls
oversampling filter bypass in bit 3 and mutes both channels in bit 0.
The filter codes are 0–1 for linear-phase filters, 2–3 for minimum-phase
filters, 4 for apodizing, 6 for corrected minimum-phase fast roll-off and
7 for brick-wall. Code 5 is reserved. For example, `0x81` and `0x80` both
select filter code 4. The first mutes both channels and the second releases
the mute. A route change can therefore alter mute without changing the
selected filter.

Registers `0x0F` and `0x10` independently attenuate the left and right
channels. On this converter a step is 0.5 dB, so `0x00` represents 0 dB
and `0x31` represents −24.5 dB relative to the DAC's reference. The 32-bit
master trim defines that common reference. The channel bytes apply the
attenuation and the Xamp stage applies analog gain after conversion. The
[ACM knob](AE-9-ACM#how-a-turn-of-the-knob-changes-volume) sends a digital
event that leads to an attenuation change in the card.

Register `0x06` includes de-emphasis, DoP and the volume-ramp rate.
The volume-rate field in bits 2:0 sets the rate at which the DAC approaches
the new attenuation. ESS defines it as `2^volume_rate × FSR / 512` dB/s,
where FSR is the input sample rate. Register `0x0E` separately controls the
analog soft-start ramp.
[ESS ES9038Q2M datasheet v1.4, pp. 16–33](https://www.esstech.com/wp-content/uploads/2022/09/ES9038Q2M-Datasheet-v1.4.pdf)

## Other stereo DAC registers

| Register | Function |
| --- | --- |
| `0x02` | Channel mixing and automute configuration |
| `0x08` | Two GPIO selectors |
| `0x0D` | THD bypass |
| `0x11–0x14` | Four-byte master trim |
| `0x16–0x19` | THD coefficients |
| `0x1D` | GPIO-output inversion |

A GPIO inversion setting can affect a board-level output circuit, depending
on the board wiring. Its register name alone does not establish that wiring.
Captured initialization values should not be labelled silicon reset defaults.

## Surround converter

The SABRE9006A family comparison identifies per-channel attenuation registers
`0x00–0x07`, volume configuration at `0x10` and master-trim bytes at
`0x18–0x1B`. These locations differ from the ES9038Q2M map. Their use on a
particular AE-9 needs to be interpreted against the actual device and route.
[SABRE9006A datasheet v1.3](https://www.mouser.com/datasheet/2/1082/SABRE9006A_Datasheet_v1_3-3074362.pdf)

See [AE-9 hardware](AE-9), [DSP](AE-9-DSP) and [ACM](AE-9-ACM).
