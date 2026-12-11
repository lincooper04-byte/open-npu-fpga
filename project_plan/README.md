# OpenNPU Learning Project

OpenNPU is a learning-first project for building a lightweight RTL neural-network inference accelerator. The long-term target is a correct, reproducible INT8 design that can be verified in simulation, evaluated on an FPGA, and optionally explored with an open-source ASIC flow.

This repository is also the persistent notebook for a structured course covering semiconductor fundamentals, digital IC design, computer architecture, and AI hardware acceleration. Planned modules are not treated as implemented work; progress is tracked with explicit status labels.

## Current status

- Lesson 1.1, semiconductor transistor and chip overview: taught, understanding not yet checked.
- Lesson 1.1 half-adder exercise: example provided, implementation and verification not yet confirmed.
- Lesson 1.2, intrinsic N-type and P-type semiconductors: next lesson after the checkpoint.
- OpenNPU RTL: planned only; no implementation or verification evidence yet.

Start with [PROGRESS.md](PROGRESS.md), then read [docs/PROJECT_CONTEXT.md](docs/PROJECT_CONTEXT.md) to resume the course or development work.

## Repository map

- `docs/lessons/`: Chinese course notes, examples, exercises, and lesson checkpoints.
- `docs/architecture.md`: evolving accelerator architecture and interface specification.
- `docs/decisions.md`: design decisions and their reasons.
- `docs/test-log.md`: commands, environments, and actual test results.
- `rtl/`: synthesizable RTL, added gradually by the learner.
- `verification/`: testbenches and later automated verification.
- `model/`: Python golden/reference models.
- `fpga/`, `asic/`, `benchmarks/`: later implementation and evaluation work.

## Ground rules

Correctness and understanding come before speed. External code must retain its license and source. Measurements must distinguish simulation, synthesis estimates, theoretical peaks, and hardware results.
