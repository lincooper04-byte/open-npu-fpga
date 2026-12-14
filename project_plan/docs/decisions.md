# OpenNPU Design Decision Log

Last updated: 2026-12-12 · D001–D003 recorded on 2026-11-25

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

## D004 实习版本边界 · 2026-12-12

- 状态为已确定的项目范围，具体电路尚待设计。保留 D001–D003 的历史提案，以下条目更新 D002、D003 的阶段与位宽。
- 2027 年 3–4 月实习投递要求在 2 月 28 日前形成可验证成果。V1.0 包含 4×4 阵列、三类缓冲、顶层 FSM、自动对拍、综合及基础时序分析。先验证一个点积和小矩阵映射，再扩阵列。单独的串行矩阵乘 RTL 作为可选对照，以免挤占阵列验证时间。
- 首个矩阵算例固定 4×4，单时钟为建议起点。V2.0 于 3–6 月推进模型和系统扩展，求职优先。完整课程对应关系见[阶段对照](../long_term/LONG_TERM_PLAN.md)。

## D005 数值目标与待决接口 · 2026-12-12

- 已确定有符号 INT8 操作数与 INT32 累加，首版按整数点积逐项对拍，避免引入模型量化误差。数值范围推导见[架构草案](architecture.md)。
- 输出驻留、无停顿转发和寄存器缓冲均为候选。需要先手推 2×2、核算端口，再比较权重驻留和 BRAM 方案。复位、溢出策略、目标器件和时钟仍待确认。扩展 K、偏置或重新量化前重新审视范围、舍入和饱和。
