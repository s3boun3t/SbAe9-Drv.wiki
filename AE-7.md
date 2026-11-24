# Sound Blaster AE-7 hardware

The Sound Blaster AE-7 is a PCIe sound card built around Creative's Sound Core3D processor. An external Audio Control Module (ACM) provides headphone and microphone connections and a headphone volume knob.

![Sound Blaster AE-7](images/ae7-sb1800.png)

*Sound Blaster AE-7*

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

## Components on the examined board

The photographed specimen is marked **SB1800 REV:A**. Its markings identify an ASMedia ASM1085 at U76, a Creative CA0132 at U14, a Creative CA0113 at U58 and an ESS ES9018K2M stereo DAC at U35. The ASM1085 bridges PCI Express to PCI. These markings identify parts on this specimen; they do not establish every physical connection between them.

The observed audio controller identifies as `1102:0010`, with subsystem `1102:0081`. Its parent bridge identifies as `1b21:1080`, revision 03. Other boards may have different revisions.

## Signal paths

The host communicates with the Creative controller over the PCI connection.
The controller sends HDA commands to configure the codec and carries PCM
samples in separate streams. Inside the CA0132, the router directs samples
through the programmable DSP for effects or toward the conversion path
selected in Direct Mode. The [DSP page](AE-7-DSP) follows these paths and
gives examples of their clock and routing settings.

| Card connection | Role |
| --- | --- |
| Front L/R, Rear L/R, Centre/Sub | Three separate analog jacks carry the six channels of a 5.1 speaker setup |
| Headphone/headset | Feeds headphones directly or through the ACM. Creative places the discrete left and right Xamp stages on the card |
| Mic/line | A shared analog input with separate microphone and line selections. It receives the ACM's microphone lead |
| Optical output | Carries digital audio over TOSLINK to external equipment |

The diagram shows the analog playback paths at block level.
The ES9018K2M is a two-channel converter. Its registers and the headphone
output switch are described on the [DAC](AE-7-DAC) and [ACM](AE-7-ACM) pages.
The available board observations leave the complete analog map for the
surround outputs open.
[Creative product information](https://us.creative.com/p/sound-blaster/sound-blaster-ae-7) ·
[Creative technical specifications](https://support.creative.com/kb/ShowArticle.aspx?c=&sid=200208)

## Technical references

- [ACM, headphone and microphone connections](AE-7-ACM)
- [Sound Core3D DSP, transport and routing](AE-7-DSP)
- [Stereo DAC and register observations](AE-7-DAC)
- [Sound Blaster AE-9](AE-9)

Manufacturer references: [AE-7 product information](https://support.creative.com/kb/ShowArticle.aspx?sid=200208) · [AE-7 quick start guide](https://files.creative.com/manualdn/Manuals/TSD/14188/7g41NgsIQX/SB%20AE-7%20-%20Quick%20Start%20Guide.pdf)
