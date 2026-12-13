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

The chipset includes interrupt, timer, DMA, RTC and legacy I/O logic. On the Zynq-7020 development target, guest memory uses the processing system's hardened DDR3L controller, and the ARM cores provide boot and storage management. With a standalone FPGA such as the Kintex-7 fallback, memory would use a fabric controller and a separate controller would handle host services. Either way, x86 instructions and guest-visible device timing stay in programmable logic.

| Subsystem | Requirement or candidate |
| --- | --- |
| CPU and performance | 486-compatible x86 with paging, protected mode and interrupts. Target Intel DX2-66-class or better, with DX4-100 as stretch. z486 includes an x87 implementation whose precision and exception coverage still need qualification. |
| Memory | 32–64 MiB is the proposed starting range, with a 64 MiB guest map. The AMD feasibility partition used a 64 MiB x16 SDR SDRAM interface. On the Zynq development target, guest RAM is in the processing system's DDR3L, so far tested only in simulation. |
| Software | FreeDOS is the initial OS. Broad DOS game compatibility, DOOM and Windows 3.1 are objectives. Windows 95 is stretch. |
| Video | Guest VGA, with SVGA as an extension. Prefer a readable 4:3 colour LCD around 3.5–5 inches and at least 640 × 480 physical pixels. Preserve the aspect ratio and timing of legacy text and graphics modes. |
| Storage and boot | microSD-backed guest IDE and configuration flash are candidates. Test persistent writes and recovery on a board. |
| Input | Integrated physical keyboard and game controls. The 69-key Solder Party KeebDeck is the prototype keypad choice. Scanning, pointer input and enclosure fit still need validation. |
| Audio and power | Sound Blaster compatibility with SB16-style digital audio and OPL3 FM preferred. Rechargeable battery, speakers and headphones are design goals. Runtime and thermals require measurement. |
| PCB and enclosure | Custom KiCad PCB and an original portrait enclosure. Evaluate assembly availability, stackup, BGA escape, cooling and ergonomics before freezing parts. |

![Concept diagram showing the guest PC in programmable logic and host services in the Zynq processing system](../assets/zynq-architecture-concept.svg)

*Zynq-7020 architecture concept, the current development target. The diagram illustrates the proposed partition and interface layout.*

## Implementation candidates

| Architecture | Evidence and role |
| --- | --- |
| Cyclone V / MiSTer | Existing upstream full-PC integrations for ao486 and z486. MiSTer provides the simulation starting point and a compatibility reference. |
| Artix-7 A100T and A200T | Routed z486 partition studies with different timing and BRAM outcomes. A100T is the tighter lower-cost reference. The tested A200T speed grade had more resources and missed timing. |
| Kintex-7 K325T | The strongest internal-timing result in the reviewed AMD comparison, with far more fabric headroom and a larger package to integrate. **Performance fallback** if the Zynq-7020 fails its hardware gates. |
| Gowin 138K | The existing 486Tang is an ao486-derived SX-class reference without x87. Whether a comparable z486 configuration can fit and meet timing on this class of device is still open: the vendor tools were not run. **Deferred** while the Zynq-7020 is the development target. |
| Zynq-7020 | **Development target** (XC7Z020-2CLG484I, December 2026), not a final production choice. The complete PC and the ARM processing system [close timing at 66.667 MHz](evidence.md#native-zynq-7020-implementation-vivado-no-board) in Vivado, with 95–97% of slices occupied. Hard DDR and the ARM host could reduce external parts. DDR performance, power and handheld suitability are unmeasured until a board exists. |
| Zynq UltraScale+ / z86 Lite | Upstream out-of-order x86 research on KV260. The published build uses UltraRAM and a different memory/display platform. This is a stretch reference outside the initial z486 baseline. |

[Prototype keypad reference](https://www.solder.party/docs/keebdeck/keyboard/) · [Timing evidence](evidence.md) · [Pinned upstream sources](licensing.md)
