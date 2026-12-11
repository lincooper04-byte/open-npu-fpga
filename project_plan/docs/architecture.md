# OpenNPU Architecture Notes

Last updated: 2026-11-25

## Status

No architecture has been implemented or verified. The items below are scope boundaries inherited from the project plan, not frozen design decisions.

## Planned evolution

1. A signed INT8 multiply-accumulate building block with an explicitly justified accumulator width.
2. A matrix-multiplication datapath and Python reference model.
3. A verified 4 by 4 systolic array with documented dataflow and cycle timing.
4. CNN operators, activation, and quantization suitable for the existing one-dimensional model.
5. Local buffers and later BRAM, AXI, DMA, and optional double buffering.

## Questions to decide later

- Verilog versus SystemVerilog boundary.
- Exact fixed-point and accumulator formats, saturation or wraparound behavior, and rounding mode.
- Weight-stationary, output-stationary, or another dataflow for the first array.
- Interface and handshake conventions.
- Target FPGA board, clock target, and resource constraints.

Decisions must be made after the prerequisite lesson, with the learner explaining the tradeoff before code is accepted.
