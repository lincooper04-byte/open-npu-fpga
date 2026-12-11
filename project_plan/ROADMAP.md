# OpenNPU Learning and Project Roadmap

Last updated: 2026-11-25

## Status vocabulary

- **Planned**: present only in the roadmap.
- **Taught**: explained in a lesson; understanding is not implied.
- **Understood**: demonstrated through explanation or exercises.
- **Implemented**: code or hardware artifact exists.
- **Verified**: evidence from a recorded test supports correctness.

## Course route

1. Semiconductor physics: intrinsic semiconductors, doping, electrons and holes, energy bands, and PN junctions.
2. MOSFET and CMOS: NMOS and PMOS, operating regions, inverter, logic gates, and power.
3. Digital integrated circuits: binary, two's complement, fixed point, combinational and sequential logic, adders, and multipliers.
4. Verilog and RTL design: synthesizable code, parameterization, datapaths, finite-state machines, and interfaces.
5. Timing and verification: setup and hold, pipelining, testbenches, handshakes, and clock-domain crossing.
6. Computer architecture: ISA, RISC-V, ALU, single-cycle CPU, pipelines, and hazards.
7. Memory and on-chip communication: registers, FIFO, cache, BRAM, AXI, and DMA.
8. Hardware implementation of AI algorithms: matrix multiplication, CNN convolution, quantization, INT8, FP16, and attention basics.
9. AI accelerator architecture: GPU versus NPU, MAC units, systolic arrays, dataflow, bandwidth, and parallelism.
10. OpenNPU integration: compute, buffers, control, interfaces, and verification.
11. ASIC flow: synthesis, STA, place and route, PPA, and optional open-source practice.
12. Portfolio completion: reproducible tests, performance report, documentation, and interview preparation.

## Project phases

### V1 Basic compute

Planned: signed INT8 MAC, sufficiently wide accumulation, matrix multiplication, Python reference model, and testbench.

### V2 Parallel architecture

Planned: verified 4 by 4 systolic array, dataflow, and controller. Larger arrays are considered only after correctness.

### V3 CNN inference

Planned: convolution, activation, quantization, necessary pooling, and an attempt to deploy the existing one-dimensional sleep-classification CNN.

### V4 System integration

Planned: input weight and output buffers, BRAM, AXI, DMA, optional double buffering, and FPGA demonstration.

### V5 Engineering depth

Planned: automated verification, synthesis, STA, and optional Yosys OpenROAD SKY130 exploration. This is not a claim of fabrication.

## Current gate

Lesson 1.1 has been retaught from zero. Use its short exercises to guide the transition to Lesson 1.2. When running an RTL experiment, record the simulator or Vivado version, procedure, and result in `docs/test-log.md`.
