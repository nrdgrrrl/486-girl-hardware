# Feasibility and benchmarks

## Confirmed in RTL simulation

The pinned z486 CPU passed 30/30 bundled integer smoke cases, 110/110 protected-mode cases and 13/13 x87 integration checks. Cache and memory-order checks also passed. The full-PC RTL simulation ran its CPU smoke probe and a PIT/PIC interrupt test, then cold-booted FreeDOS 1.4 from modeled IDE storage and passed a file-operation smoke test in one clean DOS profile. Storage backing and COM1 observation used behavioral models. Audio was disabled in these runs.

DOOM 1.9 reached startup and WAD initialization in the PC simulation. There is no completed RTL timedemo score. A separate DOSBox run completed demo3 and exercised the benchmark parser using emulator time. Both observations are diagnostic. Managed memory profiles, repeat boots, Windows, sound, physical input and persistent storage still need qualification.

## Confirmed by FPGA implementation tools

Selected Vivado post-route results for the z486 PC partition with an external SDR SDRAM interface. The design includes x87, L1 and L2 caches, VGA planes, IDE, floppy, PC/AT peripherals and SB16/OPL3 logic. The timing covers the constrained partition. External pin timing, actual board clocks and a DDR interface remain outside this evidence.

| Device | System clock | Worst setup slack | BRAM36 tiles used / free |
| --- | ---: | ---: | ---: |
| Artix-7 XC7A100T-2FGG484I | 66 MHz | +0.153 ns | 115 / 20 |
| Artix-7 XC7A200T-1FBG484I | 66 MHz | −1.481 ns | 115 / 250 |
| Artix-7 XC7A200T-1FBG484I | 85 MHz | −4.035 ns | 115 / 250 |
| Kintex-7 XC7K325T-2FFG676I | 66 MHz | +2.377 ns | 115 / 330 |
| Kintex-7 XC7K325T-2FFG676I | 85 MHz | +0.923 ns | 115 / 330 |
| Kintex-7 XC7K325T-2FFG676I | 100 MHz | +0.413 ns | 115 / 330 |

The corrected K325T partition met its setup and hold constraints at all three clocks. A second 100 MHz K325T build tested an optional block-RAM TLB mapping, saving 1,979 routed LUTs at the cost of two BRAM36 tiles and a smaller positive setup margin. The A100T margin and remaining BRAM favor a lean display pipeline. Tool power estimates are vectorless and low-confidence. They supply no battery-runtime figure.

## Native Zynq-7020 implementation (Vivado, no board)

Vivado 2026.2 post-route results on the XC7Z020-2CLG484I, industrial grade. Each build implements the whole system: the ARM processing system (PS7) block design and the complete PC partition in programmable logic. The system clock is the PS-generated 66.667 MHz, constrained by the PS7 IP at 14.999 ns. All 19 PC blocks survive routing: CPU, x87, L1 and L2 caches, VGA, both IDE channels, floppy, interrupt/timer/DMA/RTC logic, PS/2, SB16 and OPL3, plus the guest-memory and management bridges. Every build in the table below is fully routed with no failing setup or hold endpoints. These runs have no board pinout, so external I/O timing is outside this evidence.

| Configuration | Placements | Worst setup slack | Worst hold slack | LUTs (of 53,200) | Occupied slices (of 13,300) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Baseline CPU (no timing changes) | 1 (default) | +0.073 ns | +0.045 ns | 46,525 (87.5%) | 12,810 (96.3%) |
| CPU timing changes, set A | 3 | +0.190 to +0.427 ns | +0.057 ns | 46,524–46,564 | 12,647 (95.1%) |
| CPU timing changes, set B (A plus one) | 3 | +0.314 to +0.521 ns | +0.033 to +0.036 ns | 46,527–46,546 | 12,851–12,911 (96.6–97.1%) |

All three use 117.5 of 140 BRAM36 tiles (84%; a half tile is one BRAM18) and 34 DSP slices. All Zynq builds use the block-RAM TLB mapping described above. Sets A and B are cycle-preserving changes to the z486 CPU's critical paths, not yet published. Both are cycle-identical to the baseline CPU across 65 CPU timing kernels and the full-PC simulation guests, including the FreeDOS boot and file-operation check. Both remain candidate configurations: B has the larger setup margin and A occupies the fewest slices. With 95–97% of slices occupied, little placement room is left for platform logic such as the display path. That is the next thing to measure.

Speed grade matters. A slower -1 grade part (XC7Z020-1CLG400C, set A) failed 66.667 MHz by 1.96 ns and closed only at 57.143 MHz. A -2 part in the same smaller CLG400 package closed 66.667 MHz (+0.223 ns, set A). Both runs had no pinout.

On this design, guest RAM sits in the processing system's DDR3L, reached through an AXI high-performance port, and the ARM cores provide host services such as boot and storage. x86 execution and guest-visible device timing stay in programmable logic. The memory path has been tested only in RTL and full-PC simulation against a latency-programmable memory model. There are no measurements yet of DDR latency, bandwidth or contention on silicon, nor of power, thermals, board-level timing or guest performance. A 66.667 MHz FPGA clock does not establish 486DX2-66 equivalence.

These results led to the XC7Z020-2CLG484I being chosen as the project's **development target** in December 2026. That is not a final production selection. The Kintex-7 K325T results above remain the performance fallback.

## Performance validation plan

Run SpeedSys CPU and system-memory bandwidth, 3DBench 1.0c and DOOM shareware 1.9 demo3 at maximum detail with sound disabled on the candidate FPGA and on physical Intel DX2-66 and DX4-100 reference machines. Require the median to meet or exceed the corresponding physical reference on **each** of the four metrics, alongside passing the compatibility suite. Report sound-on tests separately.

Use the same workloads, media versions and guest settings across the compared machines, with one warm-up and five recorded samples per series. Record the video bus, cache configuration, memory, clocks and firmware. Cross-check DOOM's guest time against independent elapsed time. Keep emulator results, simulator results, routed timing and physical benchmark results separately identified.

Published historical scores give planning context. One Chaintech DX2-66 system scored 28.6 FPS in DOOM with VLB VGA and 21.0 FPS with ISA VGA. The published DX4-100 median of 36.4 FPS comes from a different set of machines. The spread shows why the project needs matched reference runs before claiming 486 performance equivalence. [Chaintech test results](https://www.dosdays.co.uk/topics/review_chaintech_4sle_pt2.php) · [Historical DX4 comparison](https://nand2mario.github.io/posts/2026/z86/#72-performance-vs-historical-x86-cpus--linux)
