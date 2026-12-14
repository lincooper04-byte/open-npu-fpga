# Open NPU on FPGA · 长期计划

2026-12-12 整理。先按[实习计划](../internship/INTERNSHIP_PLAN.md)完成 V1.0。下方保留 2026-11-25 的十二章课程，可按项目需要选学。完成情况统一记在[进度](../PROGRESS.md)，各知识点的前置要求见[知识地图](../KNOWLEDGE_MAP.md)。

## V2.0 · 2027 年 3–6 月

面试周暂停新增功能，保留可复现的 V1.0 演示。3–4 月每周先排投递、手写题、面试和复盘，剩余时间一次只验证一项扩展。主线有缺陷先补回归。

| 时间 | 前置与扩展 | 验收 |
| --- | --- | --- |
| 3 月 | 基于稳定矩阵乘，选已有一维睡眠分类 CNN 的一层，定义量化比例、舍入和饱和 | 交付浮点与整数软件对照、误差说明和单层映射 |
| 4 月 | 单层正确后扩展分块、BRAM 分组、复用与搬运调度，按需尝试双缓冲 | 同输入比较访问次数、等待周期、资源与结果，说明瓶颈 |
| 5 月 | 先定软硬件寄存器和内存映射，再接 AXI、DMA，编写主机侧驱动与自检 | 覆盖背压、边界与连续传输，主机写入、启动、读回可对拍 |
| 6 月 | 串联更多层、激活和必要池化，优化性能并争取板上端到端推理 | 按层核对精度与输出，报告延迟、吞吐和资源。无板卡只报告已验证层级 |

更大阵列与开源 ASIC 流程留作后续研究。每次扩展先对照[设计决策](../docs/decisions.md)，写清接口和预期，再按[架构与验证计划](../docs/architecture.md)逐层对拍。

## 十二章课程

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

## 选学与练习

- 第 1–2 章穿插补基础。用磷和硼解释电中性，再画 PN 结耗尽区、反相器导通路径和输出电容充放电过程。
- 第 3–5 章围绕 MAC 与 PE 展开，先手算极值，画逐拍表，再核对波形。第 6 章先掌握流水线与访存，后续用 RISC-V 追踪取指、译码和冒险。
- 第 7–9 章从 FIFO、片上存储与带宽过渡到一维卷积、量化和阵列复用。先画数据去向，再估算所需端口与并行度。
- 第 10–12 章串起系统集成、实现评估和作品展示。分别记录仿真、综合、实现后报告和硬件测量。量化前后准确率、功耗及面积仅在有依据时报告。

## 原交接稿中的参考资料

- 数字设计与体系结构可参考 Harris 的《Digital Design and Computer Architecture》RISC-V 版、HDLBits、Nand2Tetris 和 Berkeley CS61C。器件部分选读 Razavi 的《Fundamentals of Microelectronics》。
- 加速器可参考《Efficient Processing of Deep Neural Networks》、Gemmini、NVDLA 和 FINN。处理器和物理实现可参考 PicoRV32 与 OpenROAD。使用外部代码时标明来源和许可。
- 现阶段沿用 Vivado、Verilog 和 Python。需要扩展验证时再考虑 SystemVerilog、Verilator、cocotb 和 GTKWave。开放 ASIC 流程可选 Yosys、OpenSTA、OpenROAD 和 SKY130。

## 原阶段如何迁移

| 2026-11-25 旧阶段 | 2026-12-12 起的安排 |
| --- | --- |
| V1 Basic compute | V1.0 的 MAC、矩阵乘、Python 模型和测试 |
| V2 Parallel architecture | 4×4 脉动阵列、数据流和控制提前到 V1.0。8×8、16×16 留作远期选题 |
| V3 CNN inference | V2.0 先映射已有睡眠分类一维 CNN 的一层，再扩到激活、池化与量化推理 |
| V4 System integration | 三类缓冲提前到 V1.0，BRAM 优化、AXI、DMA、可选双缓冲及上板深化放入 V2.0 |
| V5 Engineering depth | 自动化验证、综合及基础 STA 提前到 V1.0。Yosys、OpenROAD、SKY130 留作可选研究，无流片承诺 |
