# 486 Girl

**A handheld 486-compatible PC in FPGA logic.** · [Development blog](https://486girl.com)

486 Girl is an independent hardware engineering project for DOS games, programming and everyday retro computing. The design puts an x86 CPU and the PC devices that software expects into programmable logic, with a colour screen, a thumb keyboard and dedicated game controls in a battery-powered handheld.

![Line drawing of the proposed 486 Girl portrait handheld alongside an original Game Boy for scale](assets/portrait-concept.svg)

*Early form-factor illustration from the development blog. The dimensions, controls and on-screen DOS prompt are illustrative.*

The project is in architecture and FPGA feasibility testing. The current RTL simulation boots FreeDOS from modeled IDE storage. A Kintex-7 implementation of the tested PC partition met internal timing at 100 MHz in Vivado. The final FPGA, PCB and enclosure are undecided, and handheld assembly and board validation are future milestones.

The performance goal is **at least Intel 486DX2-66 class**, with **DX4-100 as a stretch**. We'll compare complete systems using matched DOS workloads on physical reference PCs. FPGA clock speed alone says little about guest performance when memory latency, VGA and CPU throughput can all change the result.

## Explore the project

- [Architecture and targets](docs/architecture.md) covers the guest PC, proposed handheld hardware and implementation candidates.
- [Feasibility and benchmarks](docs/evidence.md) records what passed in RTL or FPGA tools, what the published historical scores mean, and what requires a board.
- [Roadmap](docs/roadmap.md) starts with development-board measurements and works toward a reproducible hardware release.
- [Licensing and upstream projects](docs/licensing.md) records exact upstream revisions, credits and component licensing proposals.

We use small, repeatable tests and compare candidate devices at equivalent functional scope. We record negative results, distinguish degrees of evidence and choose parts using board measurements and ordinary manufacturing costs. Reports with documented physical DX2/DX4 benchmark configurations, experience with FPGA memory interfaces, and feedback on handheld input and display are welcome through GitHub issues.

This repository publishes project documentation and concept artwork. A future open-source hardware release is the goal. The project-owner licensing decision is pending, and this publication grants no open licence for the project documents or artwork. Linked upstream components remain available under the terms identified for their respective files.
