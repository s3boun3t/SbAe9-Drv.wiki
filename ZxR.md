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
by `1102:003f`. Each codec has its own HDA widget addresses.

## Converters and ACM

Published board examinations identify a Burr-Brown PCM1794 for front stereo,
two PCM1798 DACs for the surround channels and a PCM4220 ADC on the DBpro.
The PCM4220 converts the daughterboard's analog input to digital samples.
[ZxR board examination](https://www.custompcreview.com/reviews/creative-sound-blaster-zxr-review/) ·
[Second board examination](https://www.legitreviews.com/creative-sound-blaster-zxr-sound-card-review_155706/2)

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

## Standalone ZxR driver

The RCA-capable V21 implementation of `SbAe9-Drv` exposes front stereo
playback, the main-card microphone input and an optional stereo loopback.
The table gives the ALSA formats and sample rates advertised by the driver.

| ALSA device | Endpoint | Sample rates (kHz) | Sample format |
| --- | --- | --- | --- |
| PCM 0 playback | ACM headphones or front RCA speakers | 44.1, 48, 88.2, 96, 192 | `S16_LE` or 24 valid bits in `S32_LE` |
| PCM 0 capture | Main-card microphone input, including a connected ACM | 16, 44.1, 48, 88.2, 96 | `S16_LE` or 24 valid bits in `S32_LE` |
| PCM 1 playback | Front RCA Direct Stereo | 44.1, 48, 88.2, 96, 192 | `S16_LE` or 24 valid bits in `S32_LE` |
| PCM 2 capture | What U Hear stereo loopback, when available | 48 | 24 valid bits in `S32_LE` |

With the ZxR PipeWire profiles, **Headphones** and **Speakers** are
two ports of the same stereo output. In pavucontrol, choose the port
under **Output Devices**. During a normal switch, the driver briefly
mutes the output and keeps the playback stream running.

For Direct playback, choose **RCA Direct Stereo + Microphone + What U Hear**
or **RCA Direct Stereo + Microphone** under **Configuration**. Both
profiles use software volume and mute. A switch between processed and
Direct playback requires preparing the playback stream again.
[Standalone playback paths](ZxR-DSP#standalone-playback-paths)

## Explore the hardware

- [Sound Core3D DSP and routing](ZxR-DSP)
- [DACs and DBpro ADC](ZxR-DAC)
- [Audio Control Module and signal paths](ZxR-ACM)
