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

| Feature | AE-9 · public v0.12.17 | AE-7 · experimental kit 9 | ZxR · local prototype |
| --- | --- | --- | --- |
| Stereo analog playback | RCA and ACM headphones, PCM up to 384 kHz in Direct Mode, reported by 3xHelix | Headphones tested via PipeWire at 48 kHz and via ALSA in Direct Mode at 44.1, 48, 88.2, 96, 192 and 384 kHz | Linux Mint showed a 48 kHz stereo endpoint. The prototype kept the analog pins disabled |
| Other playback | Analog 5.1, native DSD64 and optical output including passthrough, reported by 3xHelix | Outside the kit 9 headphone tests | Outside the prototype tests |
| DSP effects | SBX, EQ, speaker setup and headphone virtualization, reported by 3xHelix | DSP-mode playback has a separate path. AE-9 SBX controls are disabled in this kit | DSP startup verified |
| Recording | ACM microphones and RCA AUX, optical input and What U Hear, reported by 3xHelix | Outside kit 9 support | DBpro identified when present. Its inputs and outputs remain inactive in the prototype |
| Controls and lifecycle | ACM controls, suspend/resume, reload and reboot, reported by 3xHelix | Headphone level tested. Playback and headphone selection verified after a reload and warm reboot | Startup and ALSA endpoint registration verified |

The AE-9 column follows the upstream feature list. The AE-7 column
describes tests with kit 9 (`3c541fc`, `ae7=4`), including a continuous
384 → 44.1 → 48 kHz test sequence. The ZxR column describes the local
bring-up prototype, whose tests covered boot, DSP and PCM enumeration.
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

![ALSA PCM and control paths through BAR0, BAR2, the codec, the DSP and the AE-9 ACM](images/driver-architecture/driver-interfaces.png)

<details>
<summary>Mermaid source</summary>

```text
flowchart TB
    Apps["Application / PipeWire"]
    ALSA["ALSA card, PCM devices and mixer controls"]
    Apps --> ALSA
    ALSA -->|"Open, prepare, trigger"| PCM["PCM callbacks"]
    ALSA -->|"Control changes"| Control["Controls and board sequences"]
    PCM -->|"Stream descriptor and buffer list"| DMA["HDA controller in BAR0"]
    Control <-->|"CORB commands and RIRB responses"| DMA
    DMA -->|"PCM over the HDA link"| Endpoint["Codec converter widgets and digital audio routing"]
    DMA -->|"Codec commands over the HDA link"| DSP["ChipIO configuration and DSPIO messaging"]
    DSP -.->|"Configures"| Endpoint
    Endpoint -->|"Digital samples"| Converters["Audio converters and output stages"]
    Control -->|"Creative extension registers"| BAR2["BAR2"]
    BAR2 <-->|"CA0113 DAC transactions"| Converters
    BAR2 <-->|"UART control and status"| ACM["AE-9 Audio Control Module"]
```

</details>

ChipIO accesses codec configuration and internal registers. DSPIO carries
SCP, the DSP's message protocol. The AE-9 ACM exchanges button, encoder and
display messages over a UART. The filename `creative_ae9_i2c.c` retains
older naming for this code. The diagram shows the UART control path and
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

![PCI identification, controller reset, DSP firmware and ALSA registration](images/driver-architecture/pci-bring-up.png)

<details>
<summary>Mermaid source</summary>

```text
flowchart TD
    PCI["PCI core calls probe"]
    Guard{"AE-9 PCI match?"}
    PCI --> Guard
    Guard -->|"No"| Reject["Return ENODEV before mapping or reset"]
    Guard -->|"Yes"| Map["Enable PCI, set up DMA, map BAR0 and BAR2"]
    Map --> Reset["Validate BAR2, set up board registers, reset HDA link"]
    Reset --> Detect["Discover responding codecs with immediate commands"]
    Detect --> Codec{"DSP codec replies?"}
    Codec -->|"No"| Recover["Bring-up retry or probe failure"]
    Codec -->|"Yes"| Rings["Second HDA reset, start CORB and RIRB"]
    Rings --> Before["Pre-download codec setup"]
    Before --> FW["Transfer firmware, start DSP, run boot handshake"]
    FW --> Loaded{"Firmware loaded?"}
    Loaded -->|"No"| Recover
    Loaded -->|"Yes"| After["Post-firmware setup and deferred ACM work"]
    After --> Ready{"DSP and handshake ready?"}
    Ready -->|"No"| Recover
    Ready -->|"Yes"| Expose["Create ALSA PCM and controls, register IRQ, register ALSA card"]
```

</details>

This is the successful path with the major rejection points. Some reset
steps depend on board and controller state. The first codec discovery uses
the HDA immediate-command registers. The normal command rings come up
before the pre-download replay. The DSP transfer uses HDA stream DMA and
the DSP's internal DMA mechanism, and its boot handshake checks firmware
readiness. The probe aborts before registering ALSA if DSP bring-up
ultimately fails. Suspend parks active resources and the resume callback
queues work to bring the card back up.
[Immediate-command detection](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_core.c#L465-L521) ·
[Bring-up and retry path](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_core.c#L5020-L5245) ·
[Immediate DSP handshake](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_dsp.c#L2954-L2984) ·
[DSP firmware and boot](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_dsp.c#L3331-L3518) ·
[ALSA registration and cleanup](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_core.c#L5392-L5502) ·
[Suspend and resume](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_core.c#L5782-L5924)

## One PCM playback stream

The following sequence covers ordinary AE-9 PCM playback. Capture,
optical playback and native DSD have separate setup paths. The ALSA
`prepare` callback describes the host buffers with a Buffer Descriptor
List (BDL), configures the HDA stream and sets up the codec route as
needed. `trigger` starts the prepared HDA stream. Period interrupts
notify ALSA as playback progresses.

![PCM playback from ALSA buffer preparation and stream DMA to the output DAC](images/driver-architecture/pcm-playback.png)

<details>
<summary>Mermaid source</summary>

```text
sequenceDiagram
    participant A as App or PipeWire
    participant L as ALSA PCM
    participant H as HDA controller
    participant C as CA0132 router
    participant D as Output DAC
    A->>L: Open and prepare PCM
    L->>H: Prepare BDL, tag and format
    L->>H: Send codec verbs
    H->>C: Set format, bind and route
    A->>L: Start playback
    L->>H: Start stream DMA
    H->>C: Transfer PCM over HDA
    C->>D: Route PCM to DAC
    H-->>L: Period interrupt
    L-->>A: Period complete
```

</details>

In DSP mode the router sends the stream through the DSP effects path.
In Direct Mode it selects an effects-bypass path and configures the
appropriate clocks and DAC input. The host stream format, the codec
route and the DAC input are separately programmed. The [AE-9 Direct Mode
table](AE-9-DSP#direct-mode-routing-by-sample-rate) illustrates the
rate-dependent paths.
[PCM prepare and trigger](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_pcm.c#L2011-L2179) ·
[Playback route selection](https://github.com/3xHelix/SbAe9-Drv/blob/320a69a2843d271d922c4af5ab151d6cd697da00/creative_ae9_seq_run.c#L715-L772) ·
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

![PCI controller and codec responsibilities in SbAe9-Drv and the Linux HDA stack](images/driver-architecture/linux-ca0132-comparison.png)

<details>
<summary>Mermaid source</summary>

```text
flowchart LR
    subgraph Stock["In-tree Linux HDA stack"]
        direction TB
        Lpci["Creative PCI audio function"]
        Lpci --> Lctl["snd_hda_intel and shared HDA code"]
        Lctl -->|"HDA codec device"| Lcodec["CA0132 codec driver"]
        Lctl -->|"Controller DMA and interrupts"| Lalsa["ALSA PCM and controls"]
        Lcodec -->|"Codec PCM definitions, routing and mixer"| Lalsa
    end
    subgraph Standalone["SbAe9-Drv v0.12.17"]
        direction TB
        Spci["AE-9 PCI audio function"]
        Spci --> Sdriver["SbAe9-Drv owns the HDA controller"]
        Sdriver -->|"Own HDA verb and board setup code"| Scodec["CA0132 hardware and AE-9 peripherals"]
        Sdriver -->|"Own DMA, PCM and mixer callbacks"| Salsa["ALSA PCM and controls"]
    end
```

</details>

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

![Experimental board identification, board operations and lifecycle checks](images/driver-architecture/adding-a-board.png)

<details>
<summary>Mermaid source</summary>

```text
flowchart TB
    Identity["Check cached PCI and subsystem IDs"]
    Select{"Exact supported board in this build?"}
    Identity --> Select
    Select -->|"No"| Reject["Reject before board-specific initialization"]
    Select -->|"Yes"| Common["Shared PCI resources, HDA transport, and firmware and PCM helpers"]
    Common --> Board["Board descriptor and per-card state"]
    Board --> Ops["Board operations for setup, routing and power transitions"]
    Board --> Caps["Capability checks for model-specific features"]
    Ops --> ALSA["Verified PCM endpoints and mixer controls"]
    Caps --> ALSA
    ALSA --> Lifecycle["Check reload, shutdown, suspend and resume on the target board"]
```

</details>

This diagram describes the extension method used in development. The
public release still protects the AE-9 path with its exact probe guard.
In an experimental build, a scoped binding override can route a device
to the probe for evaluation. The probe still needs to identify the board
and accept it explicitly.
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
