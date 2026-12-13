# Development roadmap

1. **Establish comparable reference runs.** Fill out the RTL regression matrix and capture the four performance baselines on physical Intel DX2-66 and DX4-100 PCs. Keep the DOS boot profile, game settings and asset identifiers with each run.
2. **Develop on the Zynq-7020 target.** The XC7Z020-2CLG484I was chosen as the development target in December 2026, based on [native implementation and simulation results](evidence.md#native-zynq-7020-implementation-vivado-no-board). It is not the final production FPGA, and the Kintex-7 K325T remains the performance fallback. The next steps are:
   - Integrate the minimum handheld platform logic, including a panel-independent display output, and measure the remaining fabric headroom for both candidate CPU configurations.
   - Build the ARM host software and hardware bring-up diagnostics.
   - Qualify affordable replacement display panels.
   - Design the electrical foundation and get real landed costs for a development board or a simplified bring-up PCB.
3. **Measure on hardware before choosing the handheld FPGA.** Constrain actual I/O and board clocks. Measure DDR latency, bandwidth and contention, then run FreeDOS, DOOM, sound and Windows 3.1 checks with real peripherals and the matched DX2-66 benchmarks. Compare thermal behavior, rail power, manufacturability and assembled cost. Other FPGA families are reconsidered only if these gates fail or sourcing changes materially.
4. **Prototype handheld subsystems.** Test the keypad and game controls, panel scaling and latency, audio output, microSD persistence and power sequencing. Confirm part availability and use these measurements to size the PCB, regulators, battery and enclosure.
5. **Build and validate a custom KiCad PCB.** Review schematics, layout, assembly, signal integrity and thermals before fabrication. Bench-test the prototype and repeat compatibility, performance and battery tests on representative units.
6. **Release reproducible open hardware.** Publish approved editable design sources, BOM, assembly guidance, firmware build instructions and test procedures. Pin upstream revisions and identify all patches, tool requirements and legally acquired inputs. Apply owner-approved licences by component after provenance and redistribution review.

These milestones are ordered by technical dependencies. The development blog records progress as evidence becomes available. [486 Girl development blog](https://486girl.com)
