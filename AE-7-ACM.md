# AE-7 Audio Control Module

The AE-7 Audio Control Module (ACM) places headphone and microphone connectors on the desk. Its physical knob controls the headphone level.

![Simplified AE-7 signal path](images/ae7-signal-path.png)

## Connections

Creative identifies the module as SB1521. Its two 3.5 mm plugs carry audio
in opposite directions. The headphone lead takes the card's analog output
to the module. The microphone lead returns the selected microphone signal
to the card's mic/line input. The module provides 3.5 mm and 6.3 mm sockets
for each function. Creative describes the headphone connectors as three-pole
stereo and the external microphone connectors as mono. The module's built-in
microphone is available with the two external microphone sockets empty.
[Creative technical specifications](https://support.creative.com/kb/ShowArticle.aspx?c=&sid=200208) ·
[Creative ACM connection notes](https://support.creative.com/kb/ShowArticle.aspx?c=&sid=200222)

## Headphone level

The ESS DAC sets a digital level before conversion. The Xamp stages on the
card drive the left and right headphone channels. The ACM knob adjusts the
analog level delivered to headphones connected to the module. Creative's
guide describes the level set on the computer as the upper limit for this
adjustment. The signals and the gain stages are identified at block level.
The exact wiring of the knob and microphone selector remains open.
[Creative quick start guide](https://files.creative.com/manualdn/Manuals/TSD/14188/7g41NgsIQX/SB%20AE-7%20-%20Quick%20Start%20Guide.pdf) ·
[DAC volume stages](AE-7-DAC#volume-stages)

## Output switching

The card selects the headphone or speaker destination before audio reaches
the ACM. Decoded Windows commands on the examined AE-7 associate HDA codec
node `0x0B` with Front, `0x0F` with Rear and `0x10` with a path shared by
the Centre/Sub and headphone selections. An HDA pin widget controls a codec
endpoint. A board switch setting determines the selected output of the
shared path.

| In the examined sequence | Pin outputs | Board switch |
| --- | --- | --- |
| Speakers | Front and Rear enabled, `0x10` enabled for output | Speaker side |
| Headphones | Front and Rear disabled, output and headphone bits enabled on `0x10` | Headphone side |

For example, an enabled `0x10` output is consistent with either selection.
The switch setting identifies which destination is selected. These decoded
commands cover the playback routes. The microphone switching and analog
input circuitry inside the module remain unmapped.

See [AE-7 hardware](AE-7), [DSP](AE-7-DSP) and [AE-9 ACM](AE-9-ACM).
