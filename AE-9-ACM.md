# AE-9 Audio Control Module

The AE-9 Audio Control Module (ACM) places the headphone and microphone
connections, a volume knob, buttons and a display on the desk. It connects to
the sound card through the dedicated ACM connector.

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

## Analog connections and local controls

The Xamp headphone amplifier in the ACM drives its 3.5 mm and 6.35 mm
headphone sockets, with separate left and right amplification. Creative
specifies 3.5 mm socket priority when both are occupied. The three impedance
selector positions are IEM (16–31 Ω), Normal (32–149 Ω) and High (150–600 Ω).
They select the Xamp gain range. The module has a 3.5 mm microphone
input, rear RCA auxiliary inputs and a combined XLR/TRS microphone input.
The 48 V phantom supply applies to compatible microphones on the XLR
contacts of the combo socket. The knob includes a push button. A
four-character seven-segment LED display and separate lights provide feedback.
The knob press selects speakers or headphones, and the display can indicate
the selected output with `-SP-` or `-HP-`. The SBX button requests a change
to the processing state on the card.
[Creative AE-9 FAQ](https://support.creative.com/kb/ShowArticle.aspx?c=&sid=200207) ·
[Creative quick start guide](https://files.creative.com/manualdn/Manuals/TSD/14189/zenqpJfawb/SB%20AE-9%20-%20Quick%20Start%20Guide.pdf)

Creative calls the dedicated connection ACM Link. The module uses it for
its audio and control connections to the card. The connector has an HDMI-like
shape and a Creative-specific assignment. The individual cable signals and
their pin positions remain outside the established map here.
[Creative AE-9 FAQ](https://support.creative.com/kb/ShowArticle.aspx?c=&sid=200207)

## How a turn of the knob changes volume

1. The rotary encoder records direction and steps. The card reads them in a
   serial `0xC2` response. Direction `0` was observed for clockwise motion.
2. The card applies the corresponding attenuation through the DAC command
   interface. Observed volume updates cover stereo DAC registers `0x0F` and
   `0x10` and several channels in the surround DAC.
3. The ACM display can receive a separate text update. The resulting
   headphone level depends on the digital attenuation and the analog Xamp
   gain range.

The serial byte stream carries controls and status. Samples reach the audio
converters through the paths described in [DSP](AE-9-DSP) and [DACs](AE-9-DAC).
[Encoder observations](https://github.com/s3boun3t/SbAe9-Drv/blob/78ba843e3db08214e45e731964669380419a859a/creative_ae9_core.c#L2899-L2954) ·
[DAC volume writes](https://github.com/s3boun3t/SbAe9-Drv/blob/78ba843e3db08214e45e731964669380419a859a/creative_ae9_core.c#L2803-L2814)

## Serial interface on the card

The controller exposes a 16550-style UART in PCI BAR2. Registers are spaced
four bytes apart. `DLAB`, bit 7 of the line control register, temporarily
selects the clock divider registers at the two data and interrupt offsets.
Clearing it restores normal data and interrupt access.

| BAR2 offset | Function |
| --- | --- |
| `0xC00` | Receive buffer on read, transmit data on write, or low divider byte with DLAB set |
| `0xC04` | Interrupt enable, or high divider byte with DLAB set |
| `0xC08` | FIFO configuration on write |
| `0xC0C` | Line configuration. `0x03` selects eight data bits, no parity and one stop bit |
| `0xC14` | Line status. Bit 0 means a byte is ready, bit 6 means the transmitter is empty |
| `0xC7C` | UART status. Bit 0 is busy, bit 1 indicates space in the transmit FIFO and bit 2 indicates that the FIFO is empty |

For example, a line status of `0x41` means the transmitter is empty and a
received byte is available. Whether that byte belongs to an ACM reply is
determined by reading and decoding the frame.
[UART map and observations](https://github.com/s3boun3t/SbAe9-Drv/blob/78ba843e3db08214e45e731964669380419a859a/creative_ae9_i2c.c#L11-L34)

## Control frames

An ACM message has the layout `F0 type length payload F7`. `length` counts
the payload bytes, so a frame with two payload bytes occupies six bytes on
the link. A binary payload can itself contain `F7`. The length field gives
the position of the frame terminator.

| Type | Observed use |
| --- | --- |
| `0x81` | Identification query with an empty payload |
| `0x83` | Read an ACM register. The reply returns its selector followed by its value |
| `0x03` | Masked register update with fields for register, value and mask. A set mask bit selects a bit to replace |
| `0xC2` | Query the rotary encoder. The reply includes direction and step count |
| `0xB1` | Query a button's press report. Item `0x01` is SBX and `0x02` is the knob. Observed replies include a duration in milliseconds, low byte first |
| `0x11` | Send display text |
| `0x22` | Set a light. Item `0x01` is the SBX light and `0x02` is the knob light |
| `0x05` | Phantom-power control in the observed setup exchange |

For example, `F0 83 01 02 F7` asks for ACM register `0x02`. The reply
`F0 83 02 02 xx F7` returns the same selector and a status byte `xx`.
Each bit in that byte can describe a different physical condition.
[Observed ACM exchanges](https://github.com/s3boun3t/SbAe9-Drv/blob/78ba843e3db08214e45e731964669380419a859a/creative_ae9_seq_run.c#L1664-L1731) ·
[UART frame parsing](https://github.com/s3boun3t/SbAe9-Drv/blob/78ba843e3db08214e45e731964669380419a859a/creative_ae9_i2c.c#L498-L526)

## Jack, amplifier and button status

| Mask in ACM register `0x02` | Observed condition |
| --- | --- |
| `0x01` | Clear while phantom power is on |
| `0x02` | Set while the SBX light is on |
| `0x08` | Set while the SBX button is held |
| `0x10` | Clear when the 3.5 mm microphone jack is occupied |
| `0x20` | Clear when the 3.5 mm headphone jack is occupied |
| `0x40` | Set when the ACM headphone amplifier is enabled |
| `0x80` | Clear while the knob button is held, as observed during normal reporting |

The plug bits and the amplifier bit describe separate states. The two plug
bits above were correlated with the 3.5 mm sockets. Their use does not assign
equivalent bits to the 6.35 mm headphone and XLR/TRS sockets. The SBX light
likewise reports the indicator state. A `0xB1` report can provide a button
duration separately from the instantaneous held or released state.
[Observed amplifier bit](https://github.com/s3boun3t/SbAe9-Drv/blob/78ba843e3db08214e45e731964669380419a859a/creative_ae9_core.c#L2827-L2845) ·
[Observed plug and button bits](https://github.com/s3boun3t/SbAe9-Drv/blob/78ba843e3db08214e45e731964669380419a859a/creative_ae9_core.c#L2899-L3020)

## Presence and retained setup

An identification reply shows that the module is reachable over the serial
link. A separate memory transaction checks whether its setup marker is still
present. The observed exchange uses type `0x54` around memory access, type
`0xD5` to read four bytes at `0x2000` and type `0x55` to write the marker
`0xDEADC0DE` during setup. Observations include `0xAAAAAAAA` after the module
lost its setup. These values describe retained state on the examined module.
Amplifier enable and plug presence are reported separately in register `0x02`.
[Observed memory frames](https://github.com/s3boun3t/SbAe9-Drv/blob/78ba843e3db08214e45e731964669380419a859a/creative_ae9_seq_run.c#L1668-L1693) ·
[Marker observation](https://github.com/s3boun3t/SbAe9-Drv/blob/78ba843e3db08214e45e731964669380419a859a/creative_ae9_seq_run.c#L1348-L1365)
