# ZxR Sound Core3D DSP and routing

The ZxR combines a host-facing High Definition Audio (HDA) controller with
two Creative CA0132 codecs. The main card's Sound Core3D DSP provides
audio routing and programmable processing. It feeds digital audio to
external converters, which turn the samples into analog signals. Creative
describes Sound Core3D as a quad-core audio and voice processor.
[Creative Z-series announcement](https://sg.creative.com/corporate/pressroom?id=13285)

## One PCI function and two codec addresses

The SB1510 main card provides the PCIe connection. The SB1510A DBpro
daughterboard connects to it through Creative's dedicated cable. On the
examined setup, PCI device `1102:0012` exposed both codec addresses on the
same HDA link. Both codecs answered as `1102:0011`.
[Creative DBpro connection guide](https://support.creative.com/kb/ShowArticle.aspx?sid=112159) ·
[Linux stable v7.3.3 codec identification](https://github.com/gregkh/linux/blob/v7.3.3/sound/hda/codecs/ca0132.c#L9896-L9915)

| Board | HDA address on the examined setup | HDA codec subsystem ID |
| --- | --- | --- |
| SB1510 main card | 1 | `1102:0033` |
| SB1510A DBpro | 2 | `1102:003f` |

The PCI ID identifies the host-facing controller. The HDA subsystem ID
identifies the variant behind a codec address. The two codecs each have
their own node IDs, so a node number needs its codec address to identify
an endpoint. The DBpro provides a separate analog capture endpoint and
optical digital I/O in the documented HDA configuration.
[Intel HDA specification, rev. 1.0a, sections 4.3 and 4.4](https://www.intel.com/content/dam/www/public/us/en/documents/product-specifications/high-definition-audio-specification.pdf) ·
[Linux stable v7.3.3 DBpro endpoint configuration](https://github.com/gregkh/linux/blob/v7.3.3/sound/hda/codecs/ca0132.c#L7324-L7355)

## Audio samples and control commands

For playback, an HDA stream descriptor tells the controller where to find
buffers in host memory. The controller transfers the PCM data using DMA.
A stream tag identifies the stream on the HDA link, and the converter widget
selects that tag and a starting channel. The converter widget is a digital
endpoint in the codec graph. The separate [DACs](ZxR-DAC) produce the analog
signal.

Control uses HDA verbs. The Command Outbound Ring Buffer (CORB) carries
commands to codec nodes and the Response Input Ring Buffer (RIRB) collects
responses. Creative extends this control path with ChipIO for internal
registers and routing and DSPIO for messages to the DSP firmware.
[Intel HDA specification, rev. 1.0a, sections 4.4 and 4.5](https://www.intel.com/content/dam/www/public/us/en/documents/product-specifications/high-definition-audio-specification.pdf) ·
[Linux stable v7.3.3 CA0132 definitions](https://github.com/gregkh/linux/blob/v7.3.3/sound/hda/codecs/ca0132.c#L45-L75)

| Identifier | What it selects |
| --- | --- |
| HDA codec address and node ID | One widget on the selected codec |
| ChipIO, node `0x15` | Internal addresses or control parameters, including stream and connection-point parameters |
| DSPIO, node `0x16` | DSP command and response traffic, including SCP messages |
| SCP module and request | A firmware function and the operation it accepts |
| PCI BAR2 offset | A register in the card's memory-mapped Creative control area |
| PLL/PMU selector | A clock or power-management control accessed through the codec |

An SCP request can set a processing parameter such as an effect level.
The DSP interprets the target module, request number and payload according
to the loaded firmware. See [SCP message layout](AE-9-DSP#dsp-messages)
for the shared protocol structure.

## Firmware and routing

The main DSP requires code and data in its internal memory. The startup
sequence configures the codec's audio serial interface and clocks,
transfers firmware segments from `ctefx.bin` to DSP memory and releases
the processor to run. The ready check reads `0x40004` through ChipIO
and expects the value `1`.
[Linux stable v7.3.3 ready check](https://github.com/gregkh/linux/blob/v7.3.3/sound/hda/codecs/ca0132.c#L3601-L3615) ·
[ZxR audio serial and clock setup](https://github.com/gregkh/linux/blob/v7.3.3/sound/hda/codecs/ca0132.c#L9150-L9186)

The router connects internal streams to source and destination connection
points. Each route has a channel count and rate settings. One documented
Z-series startup route used by the ZxR configures stream `0x14` from
connection point `0x48` to `0x91` with two channels and both ends set to
96 kHz. The configured connection rate is specific to that internal route.
The host PCM rate and the physical clock at the DAC are separate quantities.
[Linux stable v7.3.3 stream setup](https://github.com/gregkh/linux/blob/v7.3.3/sound/hda/codecs/ca0132.c#L7811-L7829)

## Playback, voice processing and optical I/O

```mermaid
flowchart TB
    Host["Host PCM"] <--> HDA["PCIe HDA controller"]
    HDA <--> Main["Main CA0132 router and DSP"]
    HDA <--> DBpro["DBpro CA0132"]
    Mic["Main card microphone input"] --> Main
    Main --> DAC["External DACs"] --> Analog["Analog speaker and headphone paths"]
    Aux["DBpro RCA input"] --> ADC["PCM4220 ADC"] --> DBpro
    DBpro <--> SPDIF["DBpro optical S/PDIF"]
```

The diagram shows playback and capture at board level, including the main
card's microphone and the DBpro's analog and optical connections.

In a processed playback path, the main DSP can apply functions such as
equalization, virtual surround and bass redirection before audio reaches
the output interfaces. CrystalVoice offers capture-side processing such
as echo cancellation and noise reduction for the microphone path.
[Creative ZxR manual, Speakers/Headphones and CrystalVoice](https://files.creative.com/manualdn/Manuals/TSD/12764/ufcDnke0MC/SBZxR_userguide_EN_revB.pdf) ·
[Creative Z-series announcement](https://sg.creative.com/corporate/pressroom?id=13285)

The main board's published pin configuration assigns the following
default roles. A pin widget represents an endpoint in the codec's
connection graph. The selected mode can change a widget's role.
Analog routing and gain also depend on the board circuitry.
[Linux stable v7.3.3 ZxR pin table](https://github.com/gregkh/linux/blob/v7.3.3/sound/hda/codecs/ca0132.c#L1225-L1238)

| HDA pin on the main codec | Documented role |
| --- | --- |
| `0x0b` | Front left/right |
| `0x0f` | Headphone output |
| `0x10` | Centre and LFE (subwoofer) |
| `0x11` | Rear left/right in the ZxR playback assignment |
| `0x12` | Analog input |

The DBpro RCA input goes through an analog-to-digital conversion stage.
Its optical input and output carry S/PDIF digital audio. Each path has
its own endpoints and routing.
[Creative ZxR manual, About Your Hardware](https://files.creative.com/manualdn/Manuals/TSD/12764/ufcDnke0MC/SBZxR_userguide_EN_revB.pdf#page=5)

## Standalone playback paths

This section describes the RCA-capable V21 implementation of
`SbAe9-Drv`. The ZxR-specific routing and mixer code uses the driver's
shared HDA command transport. The two ALSA playback devices share one
HDA playback descriptor, so only one can be open at a time. The driver
binds the DMA stream tag to the converter widget for the selected mode.

| Mode | Host PCM and main-codec widget | Internal playback route | Analog output |
| --- | --- | --- | --- |
| Processed stereo | PCM 0 → `0x02` | Stream `0x14` from connection point `0x48` to `0x91` at 96 kHz, with DSP playback stream `0x0c` available for processing | ACM headphones or front RCA |
| RCA Direct Stereo | PCM 1 → `0x06` | Stream `0x14` from `0x48` to `0x00`, with the source set to the selected host rate | Front RCA |

Widgets `0x02` and `0x06` select digital sample paths inside the main
CA0132. The external stereo DAC converts samples for the analog front
path. The standalone driver uses pin `0x0b` for the front RCA connectors
and pin `0x10` in its ACM headphone mode.
[Converters and playback interfaces](ZxR-DAC#playback-path)

In processed mode, **SBX** controls Surround, Dialog Plus, Smart Volume,
Crystalizer and Bass. The equalizer has its own switch, pre-gain and
ten frequency bands. It can stay active with SBX off. Direct Stereo
bypasses both, and returning to Speakers restores their saved settings.
The processed ports use the hardware **Master Playback Volume**. The
Direct profile applies volume and mute in PipeWire. The raw Direct PCM
feeds a line-level output.

In Direct mode, the driver configures connection point `0x91` for 192 kHz
when the host selects 192 kHz and for 96 kHz at the other advertised
rates. The host DMA sample rate, the firmware connection-point rate
and the external DAC clock describe different parts of the path.

During stream preparation, the driver reads back the converter's stream
tag and waits for the firmware's routing queue to become idle. It uses
stream `0x07` as a reference to program and verify the corresponding
entries for stream `0x14`, then enables the front RCA pin.

**What U Hear** exposes the main codec's stereo loopback as PCM 2 with
its own capture DMA descriptor. It is separate from the microphone and
from the DBpro's physical RCA inputs. The desktop profiles can expose
the microphone and loopback as separate sources. The Direct profile
with only the microphone as a capture source remains available when
PCM 2 is absent.

See [ZxR overview](ZxR), [DACs and ADC](ZxR-DAC), and [ACM](ZxR-ACM).
