# Sound Blaster AE-9

The Sound Blaster AE-9 is a PCIe sound card built around Creative's
Sound Core3D processor and an external Audio Control Module (ACM). This page
introduces its main hardware blocks and the connections between them.

![Sound Blaster AE-9](https://github.com/user-attachments/assets/f8d5531e-df28-4b41-982b-4bf7eacc418c)

*Sound Blaster AE-9*

```mermaid
flowchart TB
  Host["PCIe host"]
  Controller["HDA controller"]
  Core["CA0132 router and DSP"]
  Stereo["ES9038Q2M stereo DAC"]
  Front["Front RCA L/R"]
  ACM["ACM Xamp via ACM Link"]
  Headphone["ACM headphone outputs"]
  Surround["ESS9006-family DAC"]
  RearSub["Rear L/R and Centre/Sub jacks"]
  Host -->|Via PCIe bridge| Controller
  Controller -->|HDA stream| Core
  Core -->|Stereo path| Stereo
  Stereo -->|Front route| Front
  Stereo -->|Headphone route| ACM
  ACM --> Headphone
  Core -->|Surround path| Surround
  Surround --> RearSub
```

The diagram shows the analog playback paths at block level.

## How audio moves through the card

The PCIe bridge connects the host to the card's High Definition Audio (HDA)
controller. During playback, the controller transfers audio samples from host
memory to the converter endpoints programmed for the stream. The CA0132 codec
contains the Sound Core3D digital signal processor (DSP). Its routing selects
where the digital channels go, and its processing path can apply effects such
as SBX. Direct Mode selects an effects-bypass route. The [DSP page](AE-9-DSP)
explains stream tags, codec commands and DSP routing.

| Connection | Function |
| --- | --- |
| Front left/right RCA outputs | Stereo analog line output using the ESS ES9038Q2M DAC |
| Rear and centre/subwoofer 3.5 mm outputs | Remaining analog channels for a 5.1 speaker setup, served by the ESS9006-family DAC |
| Optical input and output | Digital S/PDIF connections. Optical output sends a digital signal to an external receiver for conversion there |
| ACM Link | Dedicated connection to the external headphone amplifier, microphones and controls described on the [ACM page](AE-9-ACM) |

The six analog speaker channels are split between the stereo DAC and the
surround DAC. Their input selection, attenuation and muting have separate
register maps. The [DAC page](AE-9-DAC) describes what those registers do.
[Creative AE-9 specifications](https://support.creative.com/kb/ShowArticle.aspx?sid=200209) ·
[Creative quick start guide](https://files.creative.com/manualdn/Manuals/TSD/14189/zenqpJfawb/SB%20AE-9%20-%20Quick%20Start%20Guide.pdf)

In the other direction, Creative identifies the TI PCM4220 as the card's
analog-to-digital converter (ADC). The HDA controller transfers capture
samples to host memory. The [capture section](AE-9-DAC#analog-capture-and-pcm4220)
describes the ADC and the separate endpoints for the microphone, AUX,
optical input and playback loopback.
[Creative AE-9 FAQ](https://support.creative.com/kb/ShowArticle.aspx?c=&sid=200207)

## How the external module fits in

The ACM provides the Xamp headphone amplifier, 3.5 mm and 6.35 mm headphone
outputs and microphone inputs, including a combined XLR/TRS socket. Its Xamp
stage supplies the current needed to drive the headphones. The impedance
selector sets the amplifier range, while the rotary encoder reports volume
changes to the card. The card supplies the ACM through its dedicated link and
requires the six-pin auxiliary PCIe power connection for ACM operation.
[Creative AE-9 FAQ](https://support.creative.com/kb/ShowArticle.aspx?c=&sid=200207) ·
[Creative quick start guide](https://files.creative.com/manualdn/Manuals/TSD/14189/zenqpJfawb/SB%20AE-9%20-%20Quick%20Start%20Guide.pdf)

The card receives PCM over HDA, addresses its converters through the card's
command interface, and exchanges control messages with the ACM over a serial
link. For example, a turn of the ACM knob is reported in a serial message. The
resulting volume change is applied at the DAC. The [ACM protocol](AE-9-ACM#control-frames)
and [DAC attenuation registers](AE-9-DAC#filters-attenuation-and-mute) document
each side of that exchange.

## Explore the card

- [Audio Control Module and control protocol](AE-9-ACM)
- [DSP and control paths](AE-9-DSP) · [Direct Mode routing](AE-9-DSP#direct-mode-routing-by-sample-rate)
- [DACs and register reference](AE-9-DAC) · [Analog capture and PCM4220](AE-9-DAC#analog-capture-and-pcm4220)
