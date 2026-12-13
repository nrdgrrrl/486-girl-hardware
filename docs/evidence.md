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

A constrained placement on a different FPGA can serve as a Zynq-sized proxy. Such a proxy addresses fabric fit only within its own model, while behavioral AXI simulation tests logic against modeled memory latency. The public timing table contains neither proxy nor native Zynq results. There is no measured Zynq DDR latency, guest performance or working handheld to report.

## Performance validation plan

Run SpeedSys CPU and system-memory bandwidth, 3DBench 1.0c and DOOM shareware 1.9 demo3 at maximum detail with sound disabled on the candidate FPGA and on physical Intel DX2-66 and DX4-100 reference machines. Require the median to meet or exceed the corresponding physical reference on **each** of the four metrics, alongside passing the compatibility suite. Report sound-on tests separately.

Use the same workloads, media versions and guest settings across the compared machines, with one warm-up and five recorded samples per series. Record the video bus, cache configuration, memory, clocks and firmware. Cross-check DOOM's guest time against independent elapsed time. Keep emulator results, simulator results, routed timing and physical benchmark results separately identified.

Published historical scores give planning context. One Chaintech DX2-66 system scored 28.6 FPS in DOOM with VLB VGA and 21.0 FPS with ISA VGA. The published DX4-100 median of 36.4 FPS comes from a different set of machines. The spread shows why the project needs matched reference runs before claiming 486 performance equivalence. [Chaintech test results](https://www.dosdays.co.uk/topics/review_chaintech_4sle_pt2.php) · [Historical DX4 comparison](https://nand2mario.github.io/posts/2026/z86/#72-performance-vs-historical-x86-cpus--linux)
