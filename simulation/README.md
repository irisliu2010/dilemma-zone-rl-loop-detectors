# VISSIM Simulation Model Notes

## Software Version
- **Simulator:** PTV VISSIM `2025.00-03 [288532]` (Training version)
- **Files:**
  - `model1.inpx`: Intersection network definition (XML, 34 links, 12 signal heads, 12 loop detectors, 4 vehicle inputs, 8 driving behavior definitions).
  - `model1.layx`: VISSIM GUI layout configuration.

## What Is—and Is Not—Included
- `model1.inpx` contains the geometric layout and baseline signal controller (`FIXEDTIME`, 120 s cycle, 3 signal groups) for the Brown Deer Rd. & N. Range Line Rd. intersection.
- The Python/PyTorch DQN agent and VISSIM COM automation scripts used during the 2024–2025 experiments were lost during a relocation and are not included here.
- Raw SQLite output stubs from local test runs contained no evaluation tables and were omitted.

## Opening the Model
1. Open PTV VISSIM 2025 (or newer).
2. Load `model1.inpx` (`File -> Open`). `model1.layx` will load automatically if kept in the same directory.
3. Run the baseline simulation via `Simulation -> Continuous`.
