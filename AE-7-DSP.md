# AE-7 Sound Core3D DSP and routing

The CA0132 Sound Core3D combines an HD Audio interface, internal audio routing and a programmable DSP. It exchanges control messages with the host and routes audio to the card's conversion paths.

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

## HDA transport and Creative extensions

On the examined board, the PCIe-to-PCI bridge connects the host to the
Creative HDA controller. The codec responded at address 1 with vendor/device
ID `0x11020011`. The controller reads PCM from the host's DMA buffers and
puts it on the HDA link with a stream tag. The converter's tag and channel
selection tell it which samples to accept. The controller transfers command
words through the CORB ring and returns replies through the RIRB ring.
An HDA converter widget is the digital endpoint of this stream. The ESS
chip later performs the physical digital-to-analog conversion.
[Intel HDA specification, rev. 1.0a](https://www.intel.com/content/dam/www/public/us/en/documents/product-specifications/high-definition-audio-specification.pdf)

Creative extensions provide ChipIO and DSPIO access alongside HDA. These names refer to different address spaces and operations.

| Identifier | Meaning |
| --- | --- |
| HDA codec address and node ID | Select the codec and widget for an HDA verb |
| ChipIO, HDA node `0x15` | Selects an internal address for register or memory access, or a parameter for routing control |
| DSPIO, HDA node `0x16` | Carries 32-bit DSP message words in two halves and exposes a response queue |
| PLL/PMU selector | Selects a codec clock or pin control through a ChipIO verb |
| PCI BAR2 offset | Selects a register in the controller's mapped Creative extension window |
| SCP target and request | Select the destination module and operation in a DSP message |

For example, the `0x43` identifier for the host-side connection point in
the router and PLL/PMU selector `0x43` for the data-pin function refer to
different blocks. ChipIO selects a stream, then its source, destination
and channel count. A separate parameter sets the rate code for a connection
point. The shared [SCP description](AE-9-DSP#dsp-messages) explains the message
format. The available requests depend on the firmware.
[CA0132 register definitions](https://github.com/s3boun3t/SbAe9-Drv/blob/78ba843e3db08214e45e731964669380419a859a/ca0132_regs.h)

## Processing and Direct paths

In the decoded Windows effects path, internal stream `0x05` carries the host
audio from connection point `0x43` to the DSP input at `0x00`. The DSP can
apply equalization and SBX effects there. Stream `0x18` then connects the
DSP output at `0x09` to the DAC-facing connection point `0xD0`, configured
for six channels and 96 kHz. The HDA music stream in an earlier comparison
was configured for 48 kHz, 24-bit samples and six channels. These settings
describe two stages. The DAC's physical clock remains a separate quantity.
[Creative AE-7 product information](https://us.creative.com/p/sound-blaster/sound-blaster-ae-7)

Direct Mode gives the host stream a separate route to the digital output
interface feeding the DAC. The codec router, clock settings, data-pin
function and DAC input selection all have to describe the same route.
Decoded rate changes on the examined card show these configurations.

| Direct Mode rates | Digital route to the stereo DAC | CA0132 PLL/PMU `0x43` | DAC input `0x01` |
| --- | --- | --- | --- |
| 48, 96, 192 and 384 kHz | Front DAC interface over I²S | `0xC7` | `0x80` |
| 44.1 and 88.2 kHz | Internal S/PDIF transmitter, connected to DAC `DATA2` | `0x06` | `0x81` |

For 44.1 or 88.2 kHz, the decoded sequence configures the transmitter's
clock and divider, enables the transmitter, selects S/PDIF at the DAC and
chooses `DATA2` as its source. The table refers to the transmitter feeding
the ES9018K2M on the card. The rear optical connector is a separate output
connection. At 384 kHz, the examined I²S path selects the DAC's synchronous
mode. See [DAC input and clock](AE-7-DAC#clock-and-input) for what these modes
mean at the converter.

## Firmware and startup

The DSP needs program code and data in its local memory before it can
provide the effects route. Firmware segments identify their destination
and size. The host-facing HDA engine transports words from host memory,
and the DSP-side DMA transfers them into the selected DSP memory region.
Startup messages can then configure the processing and routing modules.

An earlier transfer analysis reported three large matching segments at
`0x80020`, `0x00000` and `0x40000`, and smaller segments corresponding to
an output-related overlay. The original records of that comparison are
unavailable for rechecking. The reported matches cover those segments.
The complete set of startup commands and dependencies remains specific
to the card and firmware.

See [AE-7 hardware](AE-7), [DAC and clock observations](AE-7-DAC) and
[AE-9 DSP](AE-9-DSP).
