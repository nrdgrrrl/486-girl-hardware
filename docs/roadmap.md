# Development roadmap

1. **Establish comparable reference runs.** Fill out the RTL regression matrix and capture the four performance baselines on physical Intel DX2-66 and DX4-100 PCs. Keep the DOS boot profile, game settings and asset identifiers with each run.
2. **Bring up a development-board prototype.** Choose a test platform based on integration risks and board availability. Constrain actual I/O and board clocks. Measure sustained memory bandwidth and cache-miss latency, then run FreeDOS, DOOM, sound and Windows 3.1 checks with real peripherals. Compare thermal behavior, rail power and assembled cost before selecting the handheld FPGA.
3. **Prototype handheld subsystems.** Test the keypad and game controls, panel scaling and latency, audio output, microSD persistence and power sequencing. Confirm part availability and use these measurements to size the PCB, regulators, battery and enclosure.
4. **Build and validate a custom KiCad PCB.** Review schematics, layout, assembly, signal integrity and thermals before fabrication. Bench-test the prototype and repeat compatibility, performance and battery tests on representative units.
5. **Release reproducible open hardware.** Publish approved editable design sources, BOM, assembly guidance, firmware build instructions and test procedures. Pin upstream revisions and identify all patches, tool requirements and legally acquired inputs. Apply owner-approved licences by component after provenance and redistribution review.

These milestones are ordered by technical dependencies. The development blog records progress as evidence becomes available. [486 Girl development blog](https://486girl.com)
