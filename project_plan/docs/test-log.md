# OpenNPU Test Log

Last updated: 2026-12-12

## Recording rule

For each run, record date, objective, environment and tool version, exact command or GUI procedure, inputs, expected result, actual result, and conclusion. Distinguish simulation, synthesis estimate, hardware measurement, and theoretical calculation.

## 2026-11-25 Context initialization

- Objective: determine whether existing RTL or verification evidence is present.
- Environment: local workspace inspection only.
- Result: no RTL, testbench, model, synthesis report, or FPGA result was present. The folder was not a Git repository.
- Conclusion: OpenNPU implementation and verification remain unstarted.

## 2026-11-25 Pending test Half adder

- Status: not run.
- Required evidence: learner-authored or learner-explained testbench covering `00`, `01`, `10`, and `11`; simulator or Vivado version; actual result or waveform; and any warnings.

## 2026-12-12 · Windows 工具与仓库核对

- 工作目录为 `D:\NPUprojects\open-npu-fpga`。PowerShell 执行 `git rev-parse --show-toplevel`、`git remote get-url origin`、`git status --short --branch`、`git log -5 --oneline` 和 `git ls-files`。预期为已有克隆，实际确认 `main`、本地 HEAD `c53d812` 及目标 GitHub 远端配置。没有检查远端实时同步状态。
- `git --version` 返回 `2.56.1.windows.2`，`python --version` 返回 `3.10.9`。在临时目录运行 `& 'D:\vivado\Vivado\2023.2\bin\vivado.bat' -version`，返回 Vivado v2023.2 64-bit，SW Build 4029153。安装目录存在 xvlog、xelab 和 xsim 启动文件。
- 本次仅检查工具版本和文件。没有编译、仿真、综合、实现或板测。仓库未见 NPU RTL、Testbench、Python 参考模型或报告。半加器个人实验状态待确认。
- 后续每次增加记录时标明日期、目标、设计版本、工具和器件、步骤、输入与随机种子、预期、实测、首个失败坐标或周期、证据路径、限制和复测。性能记录另列时钟约束、报告阶段与起止沿。
