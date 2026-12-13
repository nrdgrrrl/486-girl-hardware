# 486 Girl

**A handheld 486-compatible PC in FPGA logic.** · [Development blog](https://486girl.com)

486 Girl is an independent hardware engineering project for DOS games, programming and everyday retro computing. The design puts an x86 CPU and the PC devices that software expects into programmable logic, with a colour screen, a thumb keyboard and dedicated game controls in a battery-powered handheld.

![Line drawing of the proposed 486 Girl portrait handheld alongside an original Game Boy for scale](assets/portrait-concept.svg)

*Early form-factor illustration from the development blog. The dimensions, controls and on-screen DOS prompt are illustrative.*

The project has finished its first round of FPGA feasibility testing and has picked a development target: the **Zynq-7020 (XC7Z020-2CLG484I)**, an FPGA with two ARM cores and a hard DDR3 controller. In Vivado, the complete PC with the ARM processing system [met timing at 66.667 MHz](docs/evidence.md#native-zynq-7020-implementation-vivado-no-board), with 95–97% of the FPGA's slices occupied and little placement room to spare. The RTL simulation boots FreeDOS from modeled IDE storage. A Kintex-7 implementation of the tested PC partition met internal timing at 100 MHz and remains the performance fallback. Nothing has run on hardware yet. The final production FPGA, PCB and enclosure are undecided, and board validation is a future milestone.

The performance goal is **at least Intel 486DX2-66 class**, with **DX4-100 as a stretch**. We'll compare complete systems using matched DOS workloads on physical reference PCs. FPGA clock speed alone says little about guest performance when memory latency, VGA and CPU throughput can all change the result.

## Explore the project

- [Architecture and targets](docs/architecture.md) covers the guest PC, proposed handheld hardware and implementation candidates.
- [Feasibility and benchmarks](docs/evidence.md) records what passed in RTL or FPGA tools, what the published historical scores mean, and what requires a board.
- [Roadmap](docs/roadmap.md) covers the Zynq development work and the hardware measurements that gate the final FPGA choice, and works toward a reproducible hardware release.
- [Licensing and upstream projects](docs/licensing.md) records exact upstream revisions, credits and component licensing proposals.

We use small, repeatable tests and compare candidate devices at equivalent functional scope. We record negative results, distinguish degrees of evidence and choose parts using board measurements and ordinary manufacturing costs. Reports with documented physical DX2/DX4 benchmark configurations, experience with FPGA memory interfaces, and feedback on handheld input and display are welcome through GitHub issues.

This repository publishes project documentation and concept artwork. A future open-source hardware release is the goal. The project-owner licensing decision is pending, and this publication grants no open licence for the project documents or artwork. Linked upstream components remain available under the terms identified for their respective files.
