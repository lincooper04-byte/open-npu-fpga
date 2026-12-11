# OpenNPU Design Decision Log

Last updated: 2026-11-25

## D001 Learning first development

- Status: accepted from the project handoff
- Decision: build the accelerator incrementally and require learner explanation, exercises, and verification evidence at each stage.
- Reason: the project's primary outcome is independent design ability, not merely possession of generated RTL.
- Consequence: complete OpenNPU modules will not be generated in advance for copying.

## D002 Start with a 4 by 4 array

- Status: planned, not yet accepted as a detailed architecture
- Proposal: after a scalar MAC and matrix-multiplication path are verified, use a 4 by 4 systolic array before considering larger sizes.
- Reason: a small array makes cycle-level data movement and debugging tractable.
- Open items: dataflow, timing, interfaces, numeric behavior, and target device remain undecided.

## D003 INT8 initial arithmetic

- Status: planned, numeric rules undecided
- Proposal: use signed INT8 operands and a wider accumulator in V1.
- Open items: accumulator width, overflow behavior, rounding, saturation, requantization, and reference-model contract must be derived and recorded before implementation.
