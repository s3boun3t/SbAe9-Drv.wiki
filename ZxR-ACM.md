# ZxR Audio Control Module

The ZxR Audio Control Module (ACM) is a desktop unit with a headphone volume
knob, built-in beamforming microphone and sockets for external headphones and
microphones. It connects to the main sound card with separate headphone and
microphone leads.

## Connecting the module

Creative's ZxR guide shows 3.5 mm ACM plugs connected to the main card's
6.3 mm headphone and microphone sockets using 6.3 mm-to-3.5 mm adapters.
The headphone lead carries the analog headphone output to the desktop module.
The microphone lead carries the selected microphone signal toward the card.
The cable conductor assignments and the internal microphone switching
circuit remain to be established.
[Creative ZxR user guide, rev. B, p. 18](https://files.creative.com/manualdn/Manuals/TSD/12764/ufcDnke0MC/SBZxR_userguide_EN_revB.pdf#page=19)

The main card also provides front RCA line outputs. Those connect to powered
speakers or an external receiver. The main card's headphone and microphone
connectors are the connections for the ACM. The DBpro provides independent
RCA auxiliary inputs and optical input/output.
[Creative ZxR guide, rev. B, pp. 3–4](https://files.creative.com/manualdn/Manuals/TSD/12764/ufcDnke0MC/SBZxR_userguide_EN_revB.pdf)

## Headphone outputs and volume

The desktop module has 3.5 mm and 6.3 mm headphone sockets. Creative states
that both headphones can be connected at once and receive the same output.
The top knob adjusts the headphone playback level at the module. Its exact
internal circuit and its conductor wiring have not been mapped here.

The front DAC provides digital-to-analog conversion in the headphone path.
Creative describes support for headphones up to 600 ohms in the guide's
section on the ACM and documents Normal and High gain for Headphone Out.
The physical partition of amplification between the card and the module
remains to be established.
[Creative ZxR guide, rev. B, pp. 18–19 and 34](https://files.creative.com/manualdn/Manuals/TSD/12764/ufcDnke0MC/SBZxR_userguide_EN_revB.pdf)

With the standalone ZxR driver, the **Headphones** port selects the
main card's route to the ACM. The ACM knob adjusts the analog level at
the module. The ALSA **ACM 600 Ohm Gain** control switches a relay on the
card. To enable high gain, the headphone route must be active and both
channels of **Master Playback Volume** must be at −36 dB or below.
[Standalone ZxR driver](ZxR#standalone-zxr-driver)

## Microphone inputs

The ACM has separate 3.5 mm and 6.3 mm microphone sockets plus a built-in
beamforming microphone. Creative documents the priority of the three inputs.

1. An external microphone in the 6.3 mm socket.
2. An external microphone in the 3.5 mm socket.
3. The built-in microphone when the external sockets are unoccupied.

The selected microphone signal travels back to the main card through the
ACM microphone lead. The DBpro RCA auxiliary input is a separate line-level
capture connection. The ADC for that path is described on the
[converter page](ZxR-DAC#dbpro-analog-capture).
[Creative ZxR guide, rev. B, pp. 4–5 and 19](https://files.creative.com/manualdn/Manuals/TSD/12764/ufcDnke0MC/SBZxR_userguide_EN_revB.pdf)

## ACM variants

This page describes the ACM supplied with the ZxR. A physical comparison of
another Creative module's plugs, wiring and operation is needed before
establishing its compatibility with the ZxR.

See [ZxR overview](ZxR), [converters](ZxR-DAC) and [Sound Core3D](ZxR-DSP).
