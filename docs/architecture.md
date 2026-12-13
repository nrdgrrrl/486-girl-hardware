# Architecture and targets

The guest-facing machine is a PC-compatible system implemented in FPGA logic. The z486 CPU and PC chipset provide the starting point. The diagram shows the proposed functional boundary for the handheld.

```mermaid
flowchart LR
    subgraph PL["FPGA programmable logic"]
        CPU["z486 CPU, x87, MMU and caches"] <--> PC["PC/AT chipset and bus"]
        CPU <--> MEM["Memory interface"]
        PC <--> MEM
        PC --> VGA["VGA / SVGA"]
        PC --> SB["SB16-compatible audio / OPL3"]
        PC <--> IDE["IDE and boot interface"]
        PC <--> PS2["PS/2-compatible input"]
    end
    MEM <--> RAM["External RAM"]
    VGA --> LCD["Scaler, panel interface and LCD"]
    SB --> AUDIO["DAC, amplifier and speakers"]
    IDE <--> HOST["Storage and boot services"]
    HOST <--> MEDIA["microSD and boot media"]
    PS2 <--> KEYS["Keyboard, game controls and pointer"]
    POWER["Battery, charger and regulators"] -.-> PL
```

The chipset includes interrupt, timer, DMA, RTC and legacy I/O logic. With a standalone FPGA, memory can use a fabric controller and a separate controller can handle host services. A Zynq candidate could use its hardened DDR controller for shared memory and its ARM processing system for boot and storage management. x86 instructions and guest-visible device timing stay in programmable logic for either design.

| Subsystem | Requirement or candidate |
| --- | --- |
| CPU and performance | 486-compatible x86 with paging, protected mode and interrupts. Target Intel DX2-66-class or better, with DX4-100 as stretch. z486 includes an x87 implementation whose precision and exception coverage still need qualification. |
| Memory | 32–64 MiB is the proposed starting range. The AMD feasibility partition used a 64 MiB x16 SDR SDRAM interface. DDR remains a candidate. |
| Software | FreeDOS is the initial OS. Broad DOS game compatibility, DOOM and Windows 3.1 are objectives. Windows 95 is stretch. |
| Video | Guest VGA, with SVGA as an extension. Prefer a readable 4:3 colour LCD around 3.5–5 inches and at least 640 × 480 physical pixels. Preserve the aspect ratio and timing of legacy text and graphics modes. |
| Storage and boot | microSD-backed guest IDE and configuration flash are candidates. Test persistent writes and recovery on a board. |
| Input | Integrated physical keyboard and game controls. The 69-key Solder Party KeebDeck is the prototype keypad choice. Scanning, pointer input and enclosure fit still need validation. |
| Audio and power | Sound Blaster compatibility with SB16-style digital audio and OPL3 FM preferred. Rechargeable battery, speakers and headphones are design goals. Runtime and thermals require measurement. |
| PCB and enclosure | Custom KiCad PCB and an original portrait enclosure. Evaluate assembly availability, stackup, BGA escape, cooling and ergonomics before freezing parts. |

![Concept diagram showing the guest PC in programmable logic and host services in the Zynq processing system](../assets/zynq-architecture-concept.svg)

*Zynq-7020 architecture concept. The diagram illustrates a proposed partition and interface layout.*

## Implementation candidates

| Architecture | Evidence and role |
| --- | --- |
| Cyclone V / MiSTer | Existing upstream full-PC integrations for ao486 and z486. MiSTer provides the simulation starting point and a compatibility reference. |
| Artix-7 A100T and A200T | Routed z486 partition studies with different timing and BRAM outcomes. A100T is the tighter lower-cost reference. The tested A200T speed grade had more resources and missed timing. |
| Kintex-7 K325T | The strongest internal-timing result in the reviewed AMD comparison. A development-board candidate with more fabric headroom and a larger package to integrate. |
| Gowin 138K | The existing 486Tang is an ao486-derived SX-class reference without x87. Whether a comparable z486 configuration can fit and meet timing on this class of device is still open. |
| Zynq-7020 | Hybrid FPGA and ARM architecture under evaluation. Hard DDR and management services could reduce external parts. Native DDR performance and handheld suitability remain unmeasured. |
| Zynq UltraScale+ / z86 Lite | Upstream out-of-order x86 research on KV260. The published build uses UltraRAM and a different memory/display platform. This is a stretch reference outside the initial z486 baseline. |

[Prototype keypad reference](https://www.solder.party/docs/keebdeck/keyboard/) · [Timing evidence](evidence.md) · [Pinned upstream sources](licensing.md)
