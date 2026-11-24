# SbAe9-Drv architecture

SbAe9-Drv is 3xHelix's standalone Linux PCI driver for the Creative Sound
Blaster AE-9, a Sound Core3D card. It owns the card's PCI audio function,
drives its High Definition Audio (HDA) controller and exposes PCM streams
and mixer controls through ALSA. This puts PCI binding and HDA stream
management in SbAe9-Drv for this function. PipeWire and WirePlumber use
the ALSA interfaces when presenting devices and profiles in the desktop
session.

The reference for this page is public **v0.12.17** at `320a69a`. Its PCI
table and probe guard accept the AE-9. The AE-7 development kit and local
ZxR prototype are separate examples of extending the design.
[Pinned upstream tree](https://github.com/3xHelix/SbAe9-Drv/tree/320a69a2843d271d922c4af5ab151d6cd697da00) ·
[PCI driver registration](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_core.c#L5914-L5935) ·
[PCI match and guard](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_core.c#L233-L329)

## What works

| Feature | AE-9 · public v0.12.17 | AE-7 · experimental development | ZxR · local prototype |
| --- | --- | --- | --- |
| Stereo analog playback | RCA and ACM headphones, PCM up to 384 kHz in Direct Mode, reported by 3xHelix | Headphone stereo at 48 kHz in DSP mode and up to 384 kHz in Direct Mode | Linux Mint showed a 48 kHz stereo endpoint. The prototype kept the analog pins disabled |
| Other playback | Analog 5.1, native DSD64 and optical output including passthrough, reported by 3xHelix | Six-channel PCM at 48 kHz in DSP mode. The front pair was checked. Rear and Centre/Sub channel mapping remains open | Outside the prototype tests |
| DSP effects | SBX, EQ, speaker setup and headphone virtualization, reported by 3xHelix | SBX, EQ, Scout Mode and headphone virtualization in kit 10. CrystalVoice announced for kit 11 | DSP startup verified |
| Recording | ACM microphones and RCA AUX, optical input and What U Hear, reported by 3xHelix | Microphone and What U Hear on separate capture PCMs | DBpro identified when present. Its inputs and outputs remain inactive in the prototype |
| Controls and lifecycle | ACM controls, suspend/resume, reload and reboot, reported by 3xHelix | Manual output selection, four jack presence controls and headphone playback after resume. Volume restore handling by output updated in kit 11, as reported by 3xHelix | Startup and ALSA endpoint registration verified |

The AE-9 column follows the upstream feature list. The AE-7 baseline is
kit 10 (`9cfb878`, `ae7=4`). Kit 11 (`c42d2df`) entries reflect
3xHelix's update and await hardware validation. The ZxR column describes
the local bring-up prototype.
[3xHelix feature list](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/README.md#what-works) ·
[Upstream AE-9 hardware scope](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/README.md#hardware) ·
[ZxR bring-up](ZxR-DSP#firmware-and-routing)

## Source tree

The kernel module's source files live at the repository root. Kbuild
links eight C translation units into `snd-hda-codec-creative-ae9.ko`.
This view lists the main files and representative entries in each folder.

```text
SbAe9-Drv/
├── Makefile                      Kernel module composition and Kbuild targets
├── dkms.conf                     DKMS build and install metadata
├── creative_ae9.h                Driver state, interfaces and MMIO access
├── ca0132_regs.h                 CA0132 register and command definitions
├── creative_ae9_core.c           PCI, bring-up, IRQ, power and ALSA registration
├── creative_ae9_corb.c           HDA verb transport and response rings
├── creative_ae9_pcm.c            ALSA streams, DMA buffers and positions
├── creative_ae9_dsp.c            Firmware, boot handshake, SCP and DAC transactions
├── creative_ae9_fx.c             Effects, EQ, speaker setup and mode controls
├── creative_ae9_i2c.c            AE-9 ACM UART frames and transport
├── creative_ae9_seq.c            Startup sequences before and after firmware
├── creative_ae9_seq_run.c        Routing, runtime changes and shutdown sequences
├── creative_ae9_seq.h            Interfaces shared by the sequence files
├── extract_firmware.py           Extracts DSP firmware from Creative's driver file
├── extract_overlay.py            Extracts the DSP overlay
├── extract_hpeq.py               Extracts headphone EQ profiles
├── config/
│   ├── 00-ae9-override.rules     Selects this PCI driver for the AE-9
│   ├── 89-ae9-pipewire.rules     Selects the desktop card profile
│   └── creative-ae9.conf         Defines desktop profiles using the ALSA PCMs
├── scripts/
│   ├── ae9-get-firmware.sh       Prepares firmware for installation
│   └── ae9-full-dump.sh          Collects diagnostic information
├── docs/
│   ├── DEVELOPING.md            Source map and provenance
│   └── OPTIONS.md               Module parameters
└── packaging/
    ├── creative-ae9-dkms.spec    RPM DKMS packaging
    └── deb/build-deb.sh          Debian package assembly
```

The kernel module creates the ALSA devices. The desktop configuration
selects how to present them. For example, the sound udev rule selects an
ALSA Card Profile (ACP) file that maps profile names to available PCM
endpoints.
[Kbuild targets](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/Makefile#L1-L24) ·
[Source map](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/docs/DEVELOPING.md#source-layout) ·
[Desktop profile rule](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/config/89-ae9-pipewire.rules#L1-L6) ·
[ACP profile](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/config/creative-ae9.conf#L1-L25)

## The shared driver and its interfaces

The driver has three distinct jobs at run time. It moves PCM samples with
HDA stream DMA, configures codec and DSP state with HDA commands, and
handles Creative-specific peripheral control through the card's extension
registers. In the AE-9 BAR layout, BAR0 contains the HDA controller
registers and BAR2 contains the Creative extensions. A BAR identifies a
PCI memory region. The CORB and RIRB are command and response rings in host
memory, with control registers in BAR0.

```mermaid
flowchart TB
    app["Application or PipeWire"]
    alsa["ALSA PCM and mixer interfaces"]
    driver["SbAe9-Drv callbacks and board sequences"]
    samples["PCM buffer in host RAM"]
    rings["CORB and RIRB rings in host RAM"]
    hda["HDA controller (BAR0 registers)"]
    codec_cmd["CA0132 codec and DSP command endpoints"]
    route["CA0132 converter widgets and audio router"]
    dac["External DACs"]
    out["Analog output stages"]
    ext["Creative extension registers in BAR2"]
    acm["AE-9 Audio Control Module"]

    app --> alsa
    alsa -->|"Call driver"| driver
    alsa -->|"Buffer playback samples"| samples
    driver -->|"Set DMA buffer list, tag and format"| hda
    driver <-->|"Queue verbs and read replies"| rings
    rings <-->|"Command and response DMA"| hda
    hda -->|"Standard verbs, ChipIO and DSPIO"| codec_cmd
    codec_cmd -.->|"Configure"| route
    samples -->|"Playback DMA"| hda
    hda -->|"PCM over the HDA link"| route
    route -->|"Digital audio"| dac
    dac -->|"Analog signal"| out
    driver -->|"Read and write extension registers"| ext
    ext <-->|"CA0113 DAC register access"| dac
    ext <-->|"UART control and status"| acm
```

Standard HDA verbs set codec widget formats and bind widgets to HDA
streams. ChipIO accesses codec configuration and internal registers.
DSPIO carries SCP, the DSP's message protocol. The AE-9 ACM exchanges
button, encoder and display messages over a UART. The filename
`creative_ae9_i2c.c` retains older naming for this code. The diagram shows the UART control path and
leaves the ACM's analog signal wiring to the hardware pages.
[BAR layout and mapping](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_core.c#L294-L309) ·
[Transport and source map](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/docs/DEVELOPING.md#source-layout) ·
[AE-9 DSP](AE-9-DSP) · [AE-9 ACM](AE-9-ACM)

In normal operation, the verb transport serializes synchronous HDA
transactions. The verb code reads solicited RIRB responses and handles
unsolicited DSP notifications. The IRQ handler acknowledges RIRB status
and services stream interrupts. Longer register sequences have their own
serialization because several individual transactions can belong to one
route or state change.
[CORB serialization](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_corb.c#L889-L911) ·
[IRQ handling](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_core.c#L5518-L5562) ·
[Sequence lock](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_seq_run.c#L24-L61)

The sequences implement operations decoded from traces of Creative's
Windows driver running with PCI passthrough. The Linux code supplies the
transport, state handling and ALSA integration. The DSP firmware is a
separate input to the driver.
[Upstream provenance and file map](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/docs/DEVELOPING.md#where-this-comes-from) ·
[Firmware requirements](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/README.md#firmware)

## Probe and card bring-up

The public PCI table matches `1102:0010` with subsystem `1102:0071`.
The probe checks the cached PCI IDs again before enabling the device or
mapping registers. This also covers probes triggered by an override.
An AE-7 can expose the same PCI vendor and device pair with subsystem
`1102:0081`. The subsystem check is what keeps the AE-9 initialization
from being applied to it in this release.
[PCI table and board lookup](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_core.c#L233-L329) ·
[Probe order and DMA setup](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_core.c#L5252-L5309)

```mermaid
flowchart TD
    probe["PCI core calls SbAe9-Drv probe"]
    match{"Exact AE-9 PCI and subsystem IDs?"}
    reject["Reject before enabling PCI"]
    resources["Enable PCI, set DMA mask and map BAR0 and BAR2"]
    attempt["Check and set up BAR2, then reset HDA"]
    detect["Discover codecs with immediate HDA commands"]
    codec_ok{"DSP codec responds?"}
    corb["Reset HDA again and start CORB and RIRB"]
    init_dsp["Run pre-download codec setup"]
    fw["Transfer firmware, start DSP and run the boot handshake"]
    loaded{"Firmware loader succeeded?"}
    post["Run post-firmware setup"]
    acm["Schedule ACM work"]
    ready{"DSP initialized and handshake OK?"}
    retry{"Another bring-up attempt allowed?"}
    fail["Abort probe before ALSA registration"]
    setup["Create ALSA card, PCM devices and controls"]
    irq["Register the interrupt handler"]
    publish["Register the card with ALSA"]

    probe --> match
    match -->|"No"| reject
    match -->|"Yes"| resources --> attempt --> detect --> codec_ok
    codec_ok -->|"Yes"| corb --> init_dsp --> fw --> loaded
    loaded -->|"Yes"| post --> ready
    post -.-> acm
    ready -->|"Yes"| setup --> irq --> publish
    codec_ok -->|"No"| retry
    loaded -->|"No"| retry
    ready -->|"No"| retry
    retry -->|"Yes"| attempt
    retry -->|"No"| fail
```

The diagram shows the normal path and the major bring-up decisions.
The initial bus reset depends on the hardware state. Codec discovery uses
immediate HDA commands before CORB and RIRB start. Firmware transfer uses
both the HDA stream DMA engine and the DSP's internal DMA engine.
The loader runs the boot handshake. After successful firmware loading,
post-firmware setup queues ACM work that runs independently of ALSA
registration. An incomplete DSP bring-up can be retried. A fatal
bring-up error or exhausted retries aborts probe. Suspend parks active
resources and resume queues work to bring the card back up.
[Immediate-command detection](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_core.c#L465-L521) ·
[Bring-up and retry path](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_core.c#L5020-L5245) ·
[Immediate DSP handshake](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_dsp.c#L2954-L2984) ·
[DSP firmware and boot](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_dsp.c#L3331-L3518) ·
[ALSA registration and cleanup](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_core.c#L5392-L5502) ·
[Suspend and resume](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_core.c#L5782-L5924)

## One PCM playback stream

The following sequence covers ordinary AE-9 PCM playback. Capture,
optical playback and native DSD have separate setup paths. ALSA calls
the driver's `prepare` callback. The driver builds the Buffer Descriptor
List (BDL) in host memory, configures the HDA stream
and sets up the codec route as needed. Its `trigger` callback starts
the prepared stream. When period interrupts are enabled, the driver
handles them and reports PCM progress to ALSA.

```mermaid
sequenceDiagram
    participant App as App or PipeWire
    participant Alsa as ALSA PCM
    participant Driver as SbAe9-Drv
    participant Hda as HDA controller
    participant Codec as CA0132 codec
    participant Dac as DAC

    App->>Alsa: Open and prepare PCM
    Alsa->>Driver: Call prepare
    Driver->>Hda: Set BDL, tag and format
    Note over Driver,Hda: BDL points to audio buffers in RAM
    opt Stream setup needed
        Driver->>Hda: Submit codec commands
        Hda->>Codec: Deliver format, binding and route verbs
    end
    App->>Alsa: Start playback
    Alsa->>Driver: Call trigger
    Driver->>Hda: Start DMA
    loop While playing
        Note over Hda: DMA reads PCM from RAM
        Hda->>Codec: Send PCM over HDA
        Codec->>Dac: Send audio to DAC
        opt Period interrupts enabled
            Hda-->>Driver: Stream period interrupt
            Driver-->>Alsa: Report PCM progress
        end
    end
```

In DSP mode the router sends the stream through the DSP effects path.
On a fresh DSP-mode start in v0.12.17, the driver starts on the direct
route and schedules the switch to DSP mode three seconds after DMA starts.
The switch runs if the stream setup and DSP-mode request are still current.
In Direct Mode the driver configures the bypass route, clocks and DAC
input. The host stream format, the codec route and the DAC input are
programmed separately. The
[AE-9 Direct Mode table](AE-9-DSP#direct-mode-routing-by-sample-rate)
illustrates the rate-dependent paths.
[PCM prepare and trigger](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_pcm.c#L2011-L2179) ·
[Playback route selection](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_seq_run.c#L715-L772) ·
[Deferred DSP switch](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_core.c#L1899-L1954) ·
[Period interrupt](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_core.c#L5557-L5577)

## How it differs from Linux's CA0132 driver

In the in-tree HDA stack, `snd_hda_intel` can bind to Creative's PCI HDA
function. It creates the HDA bus and discovers codec devices through the
shared HDA infrastructure. The CA0132 driver binds as a codec driver on
that bus. SbAe9-Drv binds directly to the PCI function and supplies the
controller, codec communication and ALSA callbacks for that function.
[Linux HDA architecture](https://docs.kernel.org/sound/hd-audio/notes.html) ·
[Linux PCI and codec discovery](https://github.com/gregkh/linux/blob/v7.3.3/sound/hda/controllers/intel.c#L2382-L2431) ·
[CA0132 registration](https://github.com/gregkh/linux/blob/v7.3.3/sound/hda/codecs/ca0132.c#L10148-L10175)

```mermaid
flowchart LR
    subgraph Stock["In-tree Linux HDA stack"]
        direction TB
        stock_pci["Creative PCI audio function"]
        stock_hda["snd_hda_intel and HDA core"]
        stock_drv["CA0132 codec driver"]
        stock_codec["CA0132 hardware"]
        stock_alsa["ALSA PCM and mixer controls"]
        stock_pci -->|"Bound to"| stock_hda
        stock_hda -->|"Discovers HDA codec device"| stock_drv
        stock_hda -->|"Manages HDA streams and DMA"| stock_codec
        stock_drv -->|"Configures over HDA"| stock_codec
        stock_hda -->|"Registers ALSA card"| stock_alsa
        stock_drv -->|"Supplies PCM definitions and controls"| stock_alsa
    end

    subgraph Standalone["SbAe9-Drv v0.12.17"]
        direction TB
        sb_pci["AE-9 PCI audio function"]
        sb_drv["SbAe9-Drv PCI driver"]
        sb_codec["CA0132 hardware"]
        sb_alsa["ALSA PCM and mixer controls"]
        sb_pci -->|"Bound to"| sb_drv
        sb_drv -->|"Manages HDA streams and DMA"| sb_codec
        sb_drv -->|"Configures over HDA"| sb_codec
        sb_drv -->|"Creates PCM and controls, registers ALSA card"| sb_alsa
    end
```

| Responsibility | In-tree `snd_hda_intel` + CA0132 | SbAe9-Drv v0.12.17 |
| --- | --- | --- |
| PCI binding and stream DMA | Controller driver and shared HDA infrastructure | SbAe9-Drv's PCI probe, IRQ handler and PCM code |
| Board selection | Controller discovers codecs. CA0132 chooses board-specific fixups after codec binding | PCI subsystem is checked at the start of probe. The accepted board runs its own bring-up |
| Firmware, routing and PCM definitions | CA0132 configures codec/DSP and provides PCM templates and mixer controls through the common HDA interfaces | SbAe9-Drv sends its sequences directly to the card and registers its own ALSA PCM devices and controls |

The stock CA0132 code can also use Creative-specific MMIO on models that
need it, and it can request a DSP download through the HDA core. The
architectural distinction is ownership of the PCI function and the
controller's DMA. Both stacks still use the card's HDA link and code
specific to the board. SbAe9-Drv also uses shared kernel helpers such as
`snd_hdac_stream_format()` to encode an HDA format word when loading DSP
firmware.
[CA0132 DSP DMA helpers](https://github.com/gregkh/linux/blob/v7.3.3/sound/hda/codecs/ca0132.c#L3039-L3080) ·
[CA0132 MMIO initialization](https://github.com/gregkh/linux/blob/v7.3.3/sound/hda/codecs/ca0132.c#L9488-L9498) ·
[SbAe9-Drv firmware transfer format](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_dsp.c#L2626-L2655)

For example, some Z and ZxR revisions share a **PCI** subsystem ID.
The in-tree CA0132 driver distinguishes them by **HDA codec** subsystem
IDs. Its ZxR handling recognizes the main codec at `0x11020033` and
the DBpro at `0x1102003f`. An independently bound PCI driver still
needs that codec-level distinction before it can apply the right
sequences.
[Linux controller stream setup](https://github.com/gregkh/linux/blob/v7.3.3/sound/hda/controllers/intel.c#L2041-L2077) ·
[CA0132 board fixups and PCM callbacks](https://github.com/gregkh/linux/blob/v7.3.3/sound/hda/codecs/ca0132.c#L9970-L10015) ·
[CA0132's ZxR and DBpro identification](https://github.com/gregkh/linux/blob/v7.3.3/sound/hda/codecs/ca0132.c#L9896-L9915) ·
[CA0132 PCM definitions](https://github.com/gregkh/linux/blob/v7.3.3/sound/hda/codecs/ca0132.c#L7264-L7355) ·
[SbAe9-Drv ALSA creation](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_core.c#L5405-L5466)

## Adding a board variant

A model needs its own hardware identification and sequences. The common
PCI vendor or a CA0132 codec ID alone gives insufficient information about
its register layout, firmware, clocks, converters, pins and external module.
The public v0.12.17 tree has an AE-9-only guard and initialization path.
There is no board registration API in that release.

The separate AE-7 development kit illustrates a board-layer approach.
The `AE9_AE7` build flag enables it. An `ae9_board` descriptor carries
the subsystem ID, expected board identity, capability bits and an optional
`ae9_board_ops` callback table. The board's runtime state is held in the
per-device `creative_chip` structure.

The shared driver calls board operations for checkpoints such as codec
checks, pre-download and post-firmware setup, PCM registration and mixer
controls. The kit's AE-9 descriptor uses the existing AE-9 paths. Its
AE-7 descriptor uses the AE-7 implementations. Capability checks keep
AE-9-only features off the AE-7 path. The AE-7 Direct Mode has its own
control and route logic, so the feature set also depends on the board
callbacks and the selected test mode.

The kit keeps AE-7 code in dedicated `creative_ae7_*.c` files. Those
files are conditionally included by the corresponding AE-9 source files,
which lets them reuse file-local helpers. With a callback present,
`AE9_HOOK` invokes it and returns from the default routine.
`AE9_CALL` invokes it and continues the surrounding shared routine.
Each call site determines whether the board replaces a step or adds
work around it.

```mermaid
flowchart TD
    ids{"PCI IDs and board mode accepted?"}
    reject["Reject before enabling PCI"]
    map["Enable PCI and map the shared controller resources"]
    attach["Attach board descriptor to per-device state"]
    ops["Board callbacks"]
    caps["Board capabilities"]
    init["Shared bring-up calls board checks and setup"]
    expose["Create board PCM devices and enabled mixer controls"]
    register["Register the ALSA card"]
    power["Shared shutdown, suspend and resume paths call board callbacks"]

    ids -->|"No"| reject
    ids -->|"Yes"| map --> attach
    attach --> ops
    attach --> caps
    ops --> init
    init -->|"On success"| expose --> register
    ops -->|"PCM and control hooks"| expose
    caps -->|"Enable model-specific controls"| expose
    ops -.->|"Power and resume hooks"| power
```

This diagram follows the AE-7 development implementation at `9cfb878`.
The probe first checks the PCI IDs and the board mode. It maps the PCI
registers and attaches the descriptor before starting HDA and DSP
bring-up. The shared lifecycle code calls board callbacks at shutdown,
suspend and resume. A scoped binding override can direct PCI probe to
the driver. The probe still checks the board and mode before enabling it.
[Public probe and guard](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_core.c#L233-L329) ·
[AE-9 binding rule](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/config/00-ae9-override.rules#L1-L3)

| Work on a new model | What to establish |
| --- | --- |
| Identify the board | Exact PCI IDs, BAR layout, reset behavior, codec addresses and which codecs respond |
| Bring up the DSP | Correct firmware and a readiness check for the target board |
| Route one playback endpoint | Stream format, connection points, DAC input and clock, output selection, attenuation and mute behavior |
| Expose ALSA capabilities | Publish only the PCM endpoints and controls backed by the implementation |
| Extend and verify | Test the new model's outputs, capture or effects as they are added. Check the existing AE-9 path separately |

For the [AE-7](AE-7), the experimental kit reuses the controller and
transport while supplying board-specific playback, DAC and output logic.
For the [ZxR](ZxR), the local prototype also reuses the shared transport.
Its main board and DBpro daughterboard have distinct HDA codec addresses.
The main DSP and stereo endpoint were brought up in the prototype. Analog
playback and the DBpro inputs and outputs still require validation there.
These are development results outside the public v0.12.17 release.
[AE-7 hardware](AE-7) · [ZxR codec topology](ZxR-DSP#one-pci-function-and-two-codec-addresses)

### AE-7 output levels and voice processing

3xHelix reports that kit 11 keeps separate attenuation values for Speakers
and Headphones when ALSA restores mixer state. The output left unselected
at load starts at −36 dB. A volume restore during initialization updates
the pending level, and the DAC stays muted until the driver applies and
verifies that level. Mute diagnostics mark missing readbacks with `-`.

Kit 11 reuses the AE-9 CrystalVoice DSP messages, including the startup
settings. The controls include Voice Clarity, Echo Cancellation, Noise
Reduction, Smart Volume, Mic EQ and Voice Morphing. When a voice effect is
active, the DSP voice path limits microphone bandwidth to about 8 kHz.
Switching the shared Mic/Line jack to Line-In and microphone monitoring
remain open in this development version.
