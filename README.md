# tinyriscv RV32IM 五级流水 CPU / Five-Stage CPU Project

本工程目标是实现可仿真、可综合、可上板验证的 RV32IM + Zicsr 五级顺序流水 CPU。



## 1. 架构框架 / Architecture Overview

CPU 主流水线为经典五级结构：

```text
IF -> ID -> EX -> MEM -> WB
```

| Stage | 中文说明 | English Role |
| --- | --- | --- |
| IF | 取指、PC 更新、分支预测、指令预取 | Instruction fetch, PC update, branch prediction, prefetch |
| ID | 指令译码、寄存器读、CSR 读、控制信号生成 | Decode, register/CSR read, control generation |
| EX | ALU、分支解析、访存地址、CSR 读改写、RV32M 乘除法 | ALU, branch resolve, address generation, CSR RMW, RV32M MUL/DIV |
| MEM | load/store 总线访问、读数据对齐和符号扩展 | Data bus access, load alignment and sign extension |
| WB | GPR/CSR 架构状态提交 | Architectural GPR/CSR commit |

当前 ISA 目标：

- RV32I base integer instruction set
- RV32M multiply/divide extension
- Zicsr CSR instructions
- Zifencei compliance coverage where applicable

## 2. 工程目录 / Repository Map

| Path | 中文说明 | English Purpose |
| --- | --- | --- |
| `rtl/` | 可综合 RTL，包括 CPU、SoC、外设、debug、通用模块 | Synthesizable RTL: CPU, SoC, peripherals, debug, utilities |
| `rtl/core/` | 五级流水 CPU 核心 | Five-stage CPU core |
| `rtl/soc/` | SoC 顶层封装 | SoC top-level wrapper |
| `rtl/perips/` | RAM/ROM/UART/SPI/GPIO/timer 等外设 | Memory-mapped peripherals |
| `rtl/debug/` | JTAG/UART debug 下载与访问逻辑 | JTAG/UART debug access logic |
| `tb/` | xsim/regression/compliance/CoreMark testbench | Verilog testbenches |
| `tests/` | riscv-tests、riscv-compliance、CoreMark 和示例程序 | Test programs and benchmark sources |
| `vivado/` | Vivado batch 脚本、生成镜像、仿真报告、综合报告 | Vivado scripts, images, reports |
| `sim/` | ModelSim/VCS 迁移参考和传统仿真资产 | ModelSim/VCS oriented simulation assets |
| `fpga/` | 约束、上板图片和 FPGA 流程资料 | Constraints and FPGA board-flow notes |
| `tools/` | RISC-V GCC、OpenOCD 和辅助脚本 | Toolchains and helper scripts |
| `docs/` | 项目报告、图表和阶段性文档 | Reports, figures, project notes |
| `pic/` | 历史图片资料 | Historical image assets |

## 3. 核心代码功能 / Main Code Responsibilities

| File / Module | Function |
| --- | --- |
| `rtl/core/tinyriscv.v` | CPU core top. Wires IF/ID/EX/MEM/WB, hazard, forwarding, CSR, CLINT, branch predictor, RV32M divider. |
| `rtl/core/pc_reg.v` | PC generation, reset, stall, redirect, predicted/sequential next PC. |
| `rtl/core/if_prefetch.v` | Instruction prefetch/skid buffer; reduces IF-side bubbles. |
| `rtl/core/id.v` | RV32I/RV32M/Zicsr decode and source/destination register control. |
| `rtl/core/ex.v` | ALU, branch/JAL/JALR resolve, CSR operation result, load/store address, MUL/DIV issue. |
| `rtl/core/mem.v` | Load/store request and data formatting. |
| `rtl/core/regs.v` | Integer register file. |
| `rtl/core/csr_reg.v` | Machine CSR storage and CSR/trap write commit. |
| `rtl/core/clint.v` | Trap, interrupt, MRET, mtvec/mepc redirect control. |
| `rtl/core/hazard_unit.v` | Load-use, CSR RAW, memory wait, multi-cycle EX stall, flush control. |
| `rtl/core/forward_unit.v` | EX/MEM/WB forwarding. |
| `rtl/perips/rib.v` | Internal RIB bus interconnect. |
| `rtl/soc/tinyriscv_soc_top.v` | CPU + memory + peripherals SoC wrapper. |

更详细的模块说明见 `rtl/core/README.md`。For detailed microarchitecture notes, see `rtl/core/README.md`.

## 4. 测试程序说明 / Test Programs

| Test Set | 中文说明 | English Description |
| --- | --- | --- |
| `tests/isa/rv32ui/` | RV32I 基础整数指令 riscv-tests | RV32I base integer riscv-tests |
| `tests/isa/rv32um/` | RV32M 乘除法扩展 riscv-tests | RV32M multiply/divide riscv-tests |
| `tests/riscv-compliance/` | 官方 compliance signature 测试 | Official compliance signature tests |
| `tests/example/coremark/` | CoreMark benchmark 源码和移植层 | CoreMark source and port layer |
| `tests/example/*` | UART/GPIO/SPI/timer/simple 示例程序 | Bare-metal peripheral examples |

测试结束约定 / riscv-tests pass convention:

```text
x26 = 1  -> program finished
x27 = 1  -> test passed
```

compliance 测试通过 TESTUTIL 地址导出 signature，并与 reference output 逐行比较。

Compliance tests export signatures through TESTUTIL writes and compare them against reference outputs line by line.

## 5. 基本测试流程 / Basic Test Flow

### 5.1 Vivado 环境检查 / Vivado Environment Check

```cmd
cmd /c "call vivado\setup_vivado_env.cmd && vivado -version"
```

### 5.2 RV32IM riscv-tests 回归 / RV32IM riscv-tests Regression

```cmd
python vivado\prepare_riscv_tests.py
cmd /c "call vivado\setup_vivado_env.cmd && vivado -mode batch -source vivado/run_riscv_tests_xsim.tcl"
```

单项测试 / Single test:

```cmd
cmd /c "set ONLY_TEST=rv32um-p-div&& call vivado\setup_vivado_env.cmd && vivado -mode batch -source vivado/run_riscv_tests_xsim.tcl"
```

### 5.3 RISC-V compliance

```cmd
python vivado\prepare_compliance_tests.py
cmd /c "call vivado\setup_vivado_env.cmd && vivado -mode batch -source vivado/run_compliance_xsim.tcl"
```

### 5.4 CoreMark smoke test

```cmd
python vivado\prepare_coremark.py --iterations 10 --arch rv32im_zicsr
cmd /c "set COREMARK_ITERATIONS=10&& call vivado\setup_vivado_env.cmd && vivado -mode batch -source vivado/run_coremark_xsim.tcl"
```

`iterations=10` 只适合快速 smoke test。正式性能比较建议使用 `1000` 或 `10000`。

`iterations=10` is for quick smoke testing only. Use `1000` or `10000` for stable performance comparison.

### 5.5 Zynq-7020 synthesis

```cmd
cmd /c "call vivado\setup_vivado_env.cmd && vivado -mode batch -source vivado/run_zynq7020_synth.tcl"
```

Target device:

```text
xc7z020clg400-1
```

## 6. 当前基线 / Current Known-Good Baseline

最近一次 RV32IM 上板前检查结果：

Recent known-good pre-board state:

- RV32IM riscv-tests: 47/47 PASS
- RISC-V compliance: 55/55 PASS
- CoreMark smoke: PASS, iterations=10, cycles=3,850,781
- CoreMark/MHz @ 50 MHz: about 2.5969
- Zynq-7020 synthesis: PASS, 0 errors, 0 critical warnings

Detailed report:

```text
vivado/reports/rv32im_coremark_report.md
```

## 7. 修改建议 / Change Safety Checklist

功能 RTL 修改建议顺序：

Recommended order for functional RTL changes:

1. 跑一个最相关单测 / Run one targeted single test.
2. 跑完整 RV32IM riscv-tests / Run full RV32IM riscv-tests.
3. 若修改 CSR、trap、branch、load/store、pipeline control，跑 compliance / Run compliance for CSR/trap/control changes.
4. 若修改流水线性能路径，跑 CoreMark smoke / Run CoreMark smoke for latency/performance changes.
5. 上板前跑 Zynq-7020 综合 / Run synthesis before board preparation.

文档修改不需要重新跑仿真，但不应误改 RTL、测试脚本或生成数据。

Documentation-only changes do not require simulation reruns, but should not accidentally edit RTL, test scripts, or generated data.
