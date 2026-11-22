# ZxR converters and audio interfaces

The Sound Blaster ZxR uses separate converters for analog playback and
capture. The main board has a stereo DAC for the front path and stereo DACs
for the rear and centre/subwoofer paths. The DBpro daughterboard has a stereo
analog-to-digital converter (ADC) for its RCA auxiliary input.

| Device | Function | Card location and evidence |
| --- | --- | --- |
| TI/Burr-Brown PCM1794 | Stereo digital-to-analog converter | Front path, identified in Creative's product history and board examinations |
| TI/Burr-Brown PCM1798 | Stereo digital-to-analog converter | Two devices reported for rear and centre/subwoofer in board examinations |
| TI/Burr-Brown PCM4220 | Stereo analog-to-digital converter | DBpro auxiliary capture, identified in Creative's product history and board examinations |

The component markings, connected pins and selected modes on the examined
board remain to be checked. [Creative product history](https://jp.creative.com/camp/bcn/) ·
[Board examination](https://www.custompcreview.com/reviews/creative-sound-blaster-zxr-review/)

## Playback path

The Sound Core3D routes digital samples to the converter paths. The PCM1794
provides the stereo front path for the main card's RCA outputs and headphone
amplification path. The PCM1798 devices are reported for the additional four
analog speaker channels. Creative's guide identifies the physical Front,
Rear and Centre/Sub outputs. The exact board-level signal and switch wiring
remain to be mapped. [Creative ZxR guide, rev. B, pp. 3–4](https://files.creative.com/manualdn/Manuals/TSD/12764/ufcDnke0MC/SBZxR_userguide_EN_revB.pdf) ·
[Physical board examination](https://www.legitreviews.com/creative-sound-blaster-zxr-sound-card-review_155706/2)

Both DACs accept PCM samples over a serial input. DATA carries sample bits,
BCK clocks the bits, and LRCK identifies the sample frame and channel. SCK
supplies the system clock. TI specifies automatic detection of SCK ratios of
128, 192, 256, 384, 512 and 768 times the sample rate, subject to the
datasheet's operating conditions. The DAC then oversamples and converts the
samples. Its differential current outputs need an external current-to-voltage
stage and filtering to produce a usable analog signal.
[PCM1794 SLES080C, pp. 1, 14–17](https://www.ti.com/lit/ds/symlink/pcm1794.pdf) ·
[PCM1798 SLES102B, pp. 1, 12–15](https://www.ti.com/lit/ds/symlink/pcm1798.pdf)

## DAC hardware controls

The PCM1794 and PCM1798 use hardware control pins. Their audio format and
filter choices follow combinations of pin levels. The PCM1794 table illustrates
how a single pin's meaning depends on the other selectors.

| Pin | Function described by TI |
| --- | --- |
| `FMT0`, `FMT1` | Select I²S, left-justified or supported standard formats with the other mode pins |
| `MONO`, `CHSL` | Select stereo or mono channel behavior and, in stereo, filter rolloff |
| `MUTE` | High requests a gradual mute of both channels |
| `RST` | Reset input |
| `DEM` | De-emphasis selection |
| `ZERO` | Output indicating detected zero audio data |

For PCM1794 stereo with `MONO=0` and `CHSL=0`, `FMT1/FMT0` selects I²S at
`00`, left-justified at `01`, 16-bit standard at `10` and 24-bit standard at
`11`. With `CHSL=1`, the same `11` format bits select mono operation with
digital filter bypass. The ZxR's pin levels remain to be verified.
[PCM1794 SLES080C, p. 17, table 2](https://www.ti.com/lit/ds/symlink/pcm1794.pdf)

On both devices, asserting MUTE high ramps the output toward zero in 0.5 dB
steps at a rate of one step per sample period. At 48 kHz, a 60 dB transition
at that rate takes about 2.5 ms. Reset and external analog switches can add
their own timing. TI specifies pin compatibility between the PCM1798 and
PCM1794, while each device has its own electrical characteristics. The
PCM1794A has a separate part number. The marking on a particular board
determines which device is fitted.
[PCM1794 SLES080C, p. 17](https://www.ti.com/lit/ds/symlink/pcm1794.pdf) ·
[PCM1798 SLES102B, pp. 1, 15](https://www.ti.com/lit/ds/symlink/pcm1798.pdf) ·
[PCM1794A SLES117B](https://www.ti.com/lit/ds/symlink/pcm1794a.pdf)

## DBpro analog capture

The DBpro RCA Aux-In sockets accept left and right line-level analog sources.
The PCM4220 ADC converts differential analog input signals to
digital sample data for further processing. Optical S/PDIF input and output
are separate DBpro connectors. The complete physical signal routing inside
the daughterboard remains to be established.
[Creative ZxR guide, rev. B, p. 4](https://files.creative.com/manualdn/Manuals/TSD/12764/ufcDnke0MC/SBZxR_userguide_EN_revB.pdf)

In PCM mode, the ADC serial port uses `DATA` output on pin 32, `BCK` on pin
33 and `LRCK` on pin 34. MCKI is the master-clock input. `S/M` selects
whether the ADC supplies or receives BCK/LRCK, while `FMT0/FMT1` select
left-justified, I²S or TDM format. `OWL0/OWL1` select output word length.
`FS1/FS0` select normal, double or quadruple sampling mode. `11` is reserved.
TI specifies MCKI at 256 times the sampling rate in normal mode, 128 times in
double speed and 64 times in quadruple speed. PCMEN, reset, filter controls
and per-channel overflow indicators are also exposed as pins. Their
connections on the ZxR remain to be verified.
[PCM4220 SBAS407C, pp. 7–8, 19–20](https://www.ti.com/lit/ds/symlink/pcm4220.pdf)

See [ZxR overview](ZxR), [Sound Core3D and routing](ZxR-DSP), and
[Audio Control Module](ZxR-ACM).
