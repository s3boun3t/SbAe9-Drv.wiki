# Sound Blaster ZxR hardware

The Sound Blaster ZxR combines a PCIe main card, a DBpro daughterboard and
an external Audio Control Module (ACM). Its Sound Core3D processor handles
audio routing and processing. The main card uses separate digital-to-analog
converters for analog output.

![Sound Blaster ZxR with DBpro and ACM](images/zxr-sb1510-dbpro-acm.png)

*Sound Blaster ZxR, DBpro daughterboard and Audio Control Module*

## Main card and DBpro

The SB1510 main card provides 6.3 mm headphone and microphone connectors,
front left/right RCA outputs, and 3.5 mm rear and centre/subwoofer outputs.
The SB1510A DBpro connects to the main card with a dedicated cable. It adds
RCA stereo input and optical S/PDIF input and output. Creative specifies 5.1
analog speaker support and stereo playback up to 24-bit / 192 kHz.
[Creative ZxR user guide](https://files.creative.com/manualdn/Manuals/TSD/12764/ufcDnke0MC/SBZxR_userguide_EN_revB.pdf) ·
[Creative Z-series comparison](https://support.creative.com/kb/ShowArticle.aspx?sid=112387&type=search)

The main card and DBpro each present a CA0132 codec. On the examined setup,
the main codec was identified by subsystem `1102:0033` and the DBpro codec
by `1102:003f`. The main DSP started during the documented test. The detailed
role of the DBpro processor and its internal routing remain to be established.

## Converters and ACM

Creative identifies a Burr-Brown PCM1794 stereo DAC and a PCM4220 ADC on
the ZxR. A board examination identifies two PCM1798 DACs for the surround
outputs. The PCM1794 serves the front stereo channels. The PCM4220 converts
analog input to digital samples. Their physical markings on the examined
card and the detailed board wiring remain to be documented.
[Creative product history](https://jp.creative.com/camp/bcn/) ·
[ZxR board examination](https://www.legitreviews.com/creative-sound-blaster-zxr-sound-card-review_155706/2)

Both stereo DACs receive serial PCM audio and a system clock. Their hardware
pins select functions including the audio format and mute. Their differential
current outputs need external analog conversion and filtering stages. The
PCM4220 stereo ADC has its own serial audio output and clock configuration.
These are component capabilities. The connections and settings used on a
particular ZxR need to be established separately.
[PCM1794, SLES080C](https://www.ti.com/lit/ds/symlink/pcm1794.pdf) ·
[PCM1798, SLES102B](https://www.ti.com/lit/ds/symlink/pcm1798.pdf) ·
[PCM4220, SBAS407C](https://www.ti.com/lit/ds/symlink/pcm4220.pdf)

The ACM includes a headphone volume control, an integrated microphone and
3.5 mm and 6.3 mm microphone and headphone sockets. Creative's guide
describes the supplied ZxR ACM and its connections.
[Creative ZxR user guide](https://files.creative.com/manualdn/Manuals/TSD/12764/ufcDnke0MC/SBZxR_userguide_EN_revB.pdf)

## Explore the hardware

- [Sound Core3D DSP and routing](ZxR-DSP)
- [DACs and DBpro ADC](ZxR-DAC)
- [Audio Control Module and signal paths](ZxR-ACM)
