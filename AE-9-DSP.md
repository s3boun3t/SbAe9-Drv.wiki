# AE-9 Sound Core3D and DSP

The AE-9 combines a host-facing HDA controller, a CA0132 codec and a
programmable Sound Core3D DSP. Digital samples, configuration commands and
control replies travel through different interfaces before the card converts
audio for the selected outputs.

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

The diagram groups the main blocks used for analog playback.

## From the host to the converters

A playback stream starts as samples in host memory. An HDA stream descriptor
describes buffers for DMA, the controller's mechanism for transferring those
samples without copying each sample individually through a command register.
The controller reads a Buffer Descriptor List (BDL) to find the address and
length of each buffer. The stream format describes the rate, sample size and
channel count. A stream tag on the controller matches the tag selected at the
codec converter widget, which also specifies a starting channel. For example,
HDA format word `0x0031` describes two-channel 48 kHz PCM with 24-bit samples.
That word describes the host-side stream. The codec router and external DAC
have their own rate and clock settings.
[Intel HDA specification, rev. 1.0a](https://www.intel.com/content/dam/www/public/us/en/documents/product-specifications/high-definition-audio-specification.pdf)

The codec and DSP route samples toward the DACs. In a processed path, DSP
modules can apply functions such as equalization and Sound Blaster effects.
Creative describes Direct Mode as bypassing Sound Core3D listening effects.
That description does not establish that the DSP is physically powered down.
The stereo DAC serves the front channels and a separate DAC handles surround.
[Creative AE-9 specifications](https://support.creative.com/kb/ShowArticle.aspx?sid=200209) ·
[Creative FAQ](https://support.creative.com/kb/ShowArticle.aspx?c=&sid=200207)

## HDA commands and responses

HDA control uses codec addresses, node IDs (NIDs), verbs and parameters.
A node identifies a codec function or widget. A verb selects an operation
within that widget. The Command Output Ring Buffer (CORB) carries commands
from host memory to the controller. The Response Input Ring Buffer (RIRB)
carries responses back. These rings carry control messages and are distinct
from the audio stream buffers.

A CORB entry is a 32-bit command. A RIRB entry has a 32-bit response and a
second word whose low four bits identify the codec and whose bit 4 marks an
unsolicited response. An unsolicited response can signal a DSP message
waiting to be read. The two codec addresses observed on the AE-9 each own
their own NID space. The primary codec provides the documented ChipIO and
DSPIO interfaces. The available observations leave parts of the secondary
codec's physical I/O mapping open.
[Intel HDA specification, rev. 1.0a](https://www.intel.com/content/dam/www/public/us/en/documents/product-specifications/high-definition-audio-specification.pdf) ·
[AE-9 unsolicited response handling](https://github.com/s3boun3t/SbAe9-Drv/blob/78ba843e3db08214e45e731964669380419a859a/creative_ae9_corb.c#L940-L950)

## Address spaces

Creative extensions use several separate namespaces. A number has meaning
only with the interface through which it is accessed.

| Namespace | Purpose |
| --- | --- |
| PCI BAR0 | HDA controller registers, including stream descriptors and the registers that control the command rings in host memory |
| PCI BAR2 | Creative control window, including the ACM UART and CA0113 command interface |
| HDA NID `0x15` | ChipIO widget for addressed chip operations |
| HDA NID `0x16` | DSPIO widget for DSP communication |
| ChipIO address | Address selected through chip-control verbs |
| 8051 EXRAM | External memory selected through the embedded controller's interface |
| SCP module and request | Message destination and operation in DSP control traffic |

The shared CA0132 definitions locate DSP XRAM at `0x000000`, YRAM at
`0x040000`, DSP control at `0x100000` and DSP DMA at `0x110000` in the
ChipIO address space. These are defined bases, not proof that every location
is used on every AE-9. [CA0132 register definitions](https://github.com/s3boun3t/SbAe9-Drv/blob/78ba843e3db08214e45e731964669380419a859a/ca0132_regs.h)

For an example of how to read these layers, a ChipIO read uses NID `0x15`
to select a 32-bit internal address in two halves. Verb `0x702` posts the
read and `0xF03` returns a word. On NID `0x16`, `0x702` instead posts a
read from the DSP response queue, with data read through `0xF02`. Include
the node when assigning a meaning to a verb in a command trace.
[ChipIO and DSPIO access](https://github.com/s3boun3t/SbAe9-Drv/blob/78ba843e3db08214e45e731964669380419a859a/creative_ae9_dsp.c#L302-L337) ·
[DSP queue read](https://github.com/s3boun3t/SbAe9-Drv/blob/78ba843e3db08214e45e731964669380419a859a/creative_ae9_dsp.c#L785-L805)

## Firmware, DMA and routing

The DSP uses firmware to provide processing and routing functions. Firmware
loading transfers program and data segments into DSP memory. DSP DMA is a
separate mechanism from the HDA host stream DMA. A firmware transfer can use
an HDA stream to carry words from host memory and DSP DMA to place those words
in the DSP's memory. Program and data segments have different destinations,
including program RAM and XRAM. Subsequent overlays can supply routing data.
A running host transfer, DSP DMA completion and a responding DSP describe
successive states in that chain.

An internal router connects streams to destinations. A stream identifier,
its connection point, channel mapping and clock configuration describe
different parts of a route. In a captured effects path, internal stream
`0x05` takes host audio from connection point `0x43` to DSP input `0x00`.
The DSP's output point `0x09` feeds stream `0x18`, which leads to the DAC
output point `0xD0` configured for 96 kHz. These connection points are
logical endpoints inside the CA0132. For example, connection point `0x43`
identifies the host source, and the same numeral can appear as a register
index in another address space.
[Effects routing observation](https://github.com/s3boun3t/SbAe9-Drv/blob/78ba843e3db08214e45e731964669380419a859a/creative_ae9_seq_run.c#L833-L868)

## Direct Mode routing by sample rate

For stereo analog playback in Direct Mode, HDA converter node `0x02`
carries the host stream format. Inside the CA0132, stream `0x05` starts
at connection point `0x43`. Its destination is set to either the front
DAC route at `0xD0` or the sample-rate converter (SRC) at `0x91`. The
startup sequence also sets the rate code for that destination, configures
the serial clocks and selects the ES9038Q2M input.
[Host stream setup](https://github.com/s3boun3t/SbAe9-Drv/blob/78ba843e3db08214e45e731964669380419a859a/creative_ae9_seq_run.c#L407-L451) ·
[Route and clock setup](https://github.com/s3boun3t/SbAe9-Drv/blob/78ba843e3db08214e45e731964669380419a859a/creative_ae9_seq_run.c#L552-L591)

| Host PCM rate | CA0132 destination / rate code | ES9038Q2M input | Serial transport configuration |
| --- | --- | --- | --- |
| 44.1 kHz | SRC `0x91` / `0x08` | Internal S/PDIF | SRC clock set for the 44.1 kHz family. The I²S interface uses the 48 kHz clock settings |
| 48 kHz | Front DAC route `0xD0` / `0x09` | I²S | 48 kHz clock settings |
| 88.2 kHz | SRC `0x91` / `0x0A` | Internal S/PDIF | SRC set for twice the 44.1 kHz rate. The I²S interface uses the 48 kHz clock settings |
| 96 kHz | Front DAC route `0xD0` / `0x0B` | I²S | 96 kHz clock settings |
| 176.4 kHz | SRC `0x91` / `0x0D` | Internal S/PDIF | SRC set for four times the 44.1 kHz rate. The I²S interface uses the 48 kHz clock settings |
| 192 kHz | Front DAC route `0xD0` / `0x0E` | I²S | 192 kHz clock settings |
| 384 kHz | Front DAC route `0xD0` / `0x0E` | I²S | The documented configuration packs two stereo sample pairs into each 192 kHz link frame |

The table follows decoded startup sequences and the associated rate table.
The 176.4 kHz route is derived from a Windows converter table. The source
reports no Windows playback capture at that rate. At 384 kHz, the CA0132
uses the same connection-point rate code, `0x0E`, as at 192 kHz. The HDA
format encodes 192 kHz with four sample slots for a stereo source at
384 kHz. The serial clock descriptors differ from the regular 192 kHz
row, and the DAC timing register `0x0A` changes from `0x02` to `0x12`.
These are decoded settings. The physical clock rates require a separate
measurement.
[Rate table and frame packing](https://github.com/s3boun3t/SbAe9-Drv/blob/78ba843e3db08214e45e731964669380419a859a/creative_ae9_seq_run.c#L270-L316) ·
[HDA format rate encoding](https://github.com/s3boun3t/SbAe9-Drv/blob/78ba843e3db08214e45e731964669380419a859a/creative_ae9_pcm.c#L303-L338)

The ES9038Q2M selects I²S with `0x01 = 0xC0` and internal S/PDIF with
`0x01 = 0xC1` and `0x0B = 0x20` in these sequences. That S/PDIF signal
stays on the card. The rear optical output is a separate endpoint.
Direct Mode bypasses listening effects. The routes above still depend on
the router, clock configuration and DAC input selection.
[DAC input selection](https://github.com/s3boun3t/SbAe9-Drv/blob/78ba843e3db08214e45e731964669380419a859a/creative_ae9_seq_run.c#L620-L658) ·
[DAC clock and status registers](AE-9-DAC#es9038q2m-input-and-clock)

## DSP messages

SCP messages address a DSP module and a request within that module. A request
can select an effect setting or a routing parameter. The 32-bit header carries
the target in bits 7:0, the source in bits 15:8, the GET flag in bit 16, the
request in bits 23:17 and the device, response and error flags in bits 24 to
26. Bits 31:27 give the number of payload words. Some requests encode their
values as IEEE 754 single-precision floats. The same payload word may carry
a different kind of value under another request.

DSPIO sends each 32-bit word in two 16-bit halves. A reply announcement in
RIRB indicates that words can be fetched through DSPIO. The response header
associates the reply with the relevant module and request and identifies
error responses. The HDA reply to a single DSPIO verb describes that verb
exchange. The SCP reply describes the DSP request itself.
[SCP header layout](https://github.com/s3boun3t/SbAe9-Drv/blob/78ba843e3db08214e45e731964669380419a859a/creative_ae9_dsp.c#L691-L734) ·
[DSPIO verb definitions](https://github.com/s3boun3t/SbAe9-Drv/blob/78ba843e3db08214e45e731964669380419a859a/ca0132_regs.h#L435-L440)

Capture-derived names for individual SCP requests remain interpretations of
the tested operation. A failed historical read does not establish that all
SCP GET requests fail on the hardware. The public CA0132 definitions provide
the protocol constants, while effects and routes can differ by card and
firmware. [Shared CA0132 definitions](https://github.com/s3boun3t/SbAe9-Drv/blob/78ba843e3db08214e45e731964669380419a859a/ca0132_regs.h)

See [AE-9 hardware](AE-9), [DACs](AE-9-DAC) and [ACM](AE-9-ACM).
