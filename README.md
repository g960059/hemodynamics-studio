# Hemodynamics Studio

Interactive clinical physiology workspace for exploring cardiovascular dynamics through case-based hemodynamic simulation.

## Initial Product Slice

The first implementation target is a focused case workbench:

- Open an Anterior AMI case.
- Compare Normal, AMI, and AMI + Dobutamine branches.
- View PV loops, pressure waveforms, and output metrics.
- Read a static explanatory note that clarifies the mechanism.

## Technical Direction

The initial implementation is planned as a Vite + React + TypeScript app using a Web Worker simulation loop. The detailed implementation brief is in:

- [docs/hemodynamics_studio_codex_design_v0_2.md](docs/hemodynamics_studio_codex_design_v0_2.md)

