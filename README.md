# Open NPU on FPGA

## Project Overview

Open NPU is a learning project in digital hardware design. Its first target is a small, traceable FPGA accelerator for signed integer matrix multiplication. The goal is to follow every operand from local storage to the processing elements and verify each output against an independent Python model.

## Project Status

**Planning and fundamentals · 2026-12-12.** The repository contains course notes, design proposals and a verification plan. No accelerator RTL, runnable testbench, reference model, synthesis results or board measurements have been recorded. The half-adder in the lesson notes is a teaching example.

## Architecture

Proposed V1.0 data path for `C = A × B` with two 4×4 matrices. Each processing element (PE) is intended to accumulate one dot product locally. The schedule and interface are still under review.

```mermaid
flowchart TD
    A["Input buffer · INT8"] -->|Rows| P["4×4 systolic array"]
    B["Weight buffer · INT8"] -->|Columns| P
    P -->|16 sums| C["Output buffer · INT32"]
    F["Top-level FSM"] -.->|Read| A
    F -.->|Read| B
    F -.->|Enable and clear| P
    F -.->|Write| C
```

The first integration test will load both matrices through the top-level interface, start one job, wait for the last write and read back all 16 entries. A second job with different inputs will check for stale partial sums. See the [architecture notes](project_plan/docs/architecture.md) and [decision history](project_plan/docs/decisions.md).

## Features

| Scope | Status | Deliverables |
| --- | --- | --- |
| Learning materials | Available | Semiconductor basics, half-adder exercise and checkpoint questions |
| V1.0 compute | Planned | Signed INT8 multiply, INT32 accumulation, MAC, PE and 4×4 systolic matrix multiplication |
| V1.0 integration | Planned | Local input, weight and output buffers, single-clock controller, self-checking RTL tests and Vivado evaluation |
| V2.0 system | Planned | Quantized inference, memory optimizations, AXI, DMA, host software and FPGA tests |

## Repository Structure

| Purpose | Documents |
| --- | --- |
| Current work | [Progress and weekly checklist](project_plan/PROGRESS.md) · [Knowledge map](project_plan/KNOWLEDGE_MAP.md) |
| V1.0 · Internship | [12-week plan](project_plan/internship/INTERNSHIP_PLAN.md) · [Interview practice](project_plan/internship/INTERVIEW_PREP.md) |
| V2.0 · Long term | [Engineering roadmap and 12-chapter course](project_plan/long_term/LONG_TERM_PLAN.md) |
| Shared references | [Project context](project_plan/PROJECT_CONTEXT.md) · [Working agreements](AGENTS.md) · [Test log](project_plan/docs/test-log.md) |

Planned directories will appear with their first artifacts. RTL will live under `rtl/compute/`, `rtl/memory/`, `rtl/control/` and `rtl/top/`. Tests and tooling will use `tb/`, `model/`, `tests/`, `scripts/`, `constraints/` and `reports/`.

## Simulation

There is no runnable NPU simulation yet. The first exercise is the [half-adder checkpoint](project_plan/docs/lessons/01_01.md). Once the first simulation runs, this section will list the tested tool versions, working directory, source files, test top, commands and expected output.

## Verification

The planned flow uses Python integers to compute exact dot products. A self-checking testbench will compare all 16 results with the reference. Directed cases will cover identity, zeros, asymmetric inputs, signed extremes, reset and consecutive jobs. Seeded random tests will record the first mismatching coordinate, expected value and observed value.

## Performance

No performance numbers are available. Planned reporting separates simulated latency and initiation interval from clock constraints, synthesis estimates, post-route timing and board measurements. Reports will identify the FPGA part, design revision, clock, LUTs, FFs, DSPs, BRAMs and timing slack.

## Roadmap

- **V1.0 · by 2027-02-28** — Verify the complete matrix data path, evaluate resource use and timing, and publish reproducible results. A board demo is optional.
- **V2.0 · March–June 2027** — Extend the verified core toward quantized inference and hardware/software integration.

## License

[MIT](LICENSE)
