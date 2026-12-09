# AI 编译器与算子工程师

## 目录

- [岗位职责](#岗位职责)
- [必学知识](#必学知识)
- [学习资源与使用建议](#学习资源与使用建议)
- [主项目](#主项目)
- [完成标准](#完成标准)

## 岗位职责

算子工程师优化具体计算内核；编译器工程师优化计算图、中间表示、调度和代码生成。两个方向相关，但工作对象不同。

## 必学知识

> 算子工程师侧重把单个计算操作实现得更快；AI 编译器工程师侧重分析和变换计算图，并生成适合目标硬件的执行代码。两者共享 GPU 与数值计算基础，但工作层次不同。

### 1. 计算机体系结构与数值计算（学科归属：计算机组成原理、并行体系结构、数值分析）

- **处理器架构：** CPU／GPU 执行模型、SIMD／SIMT、线程层次、Warp、SM 和调度。
- **存储层次：** Register、Shared Memory、Cache、Global Memory、带宽和访存合并。
- **数值表示：** FP32、TF32、FP16、BF16、FP8 和整数格式；理解有效位、动态范围与舍入误差。
- **性能分析：** FLOPs、带宽、Arithmetic Intensity、Roofline Model 和计算／访存瓶颈。

### 2. 编译原理与计算图（学科归属：编译原理、程序语言、图论）

- **编译流程：** 前端解析、中间表示（IR）、优化 Pass、后端代码生成和运行时。
- **计算图：** 算子节点、张量边、静态／动态形状、控制流和依赖关系。
- **图优化：** Constant Folding、Dead Code Elimination、算子融合、公共子表达式消除和布局变换。
- **代码生成：** 指令选择、调度、内存规划和目标硬件适配。

### 3. GPU 编程模型（学科归属：并行计算、GPU 架构、系统编程）

- **CUDA 执行模型：** Kernel、Grid、Block、Thread、Warp 和同步机制。
- **内存与同步：** Shared Memory、Register、Global Memory、原子操作和线程协作。
- **Triton 编程：** Program Instance、Block Pointer、Layout、Mask 和自动调优。
- **性能约束：** Occupancy、寄存器压力、访存合并、Bank Conflict 和同步开销。

### 4. 深度学习核心算子（学科归属：数值线性代数、深度学习系统）

- **矩阵计算：** GEMM、Batch GEMM、矩阵转置和矩阵乘分块。
- **归约算子：** Sum、Max、Softmax、LayerNorm 和 RMSNorm。
- **注意力算子：** QKᵀ、Softmax、AV、FlashAttention 的分块计算和 IO 优化思想。
- **融合算子：** 将多个算子合并以减少 Kernel Launch 和中间张量读写。

### 5. 数值正确性与性能调优（学科归属：数值分析、软件测试、性能工程）

- **数值误差：** 舍入误差、累积误差、溢出、下溢和不同精度之间的偏差。
- **边界条件：** 不同张量形状、非连续内存、动态维度和异常输入。
- **正确性验证：** 与 PyTorch／高精度参考实现对比，定义绝对误差和相对误差容限。
- **性能测量：** Warm-up、同步计时、重复测试、统计波动和端到端收益。

### 6. 编译器与算子工程实践（学科归属：系统软件、自动调优、实验工程）

- **框架接口：** PyTorch Operator、Dispatcher、自定义算子和自动求导接口。
- **编译工具链：** CUDA、Triton、LLVM／MLIR 等工具链的基本定位。
- **自动调优：** Tile Size、Warp 数、Pipeline Stage 和参数搜索。
- **性能归因：** 区分单算子加速、计算图加速和完整模型端到端加速。

## 学习资源与使用建议

| 学习阶段 | 资源（中文名 / English title） | 语言 | 学习侧重 | 内容与使用建议 |
| --- | --- | --- | --- | --- |
| 进阶 | [CUDA 编程指南 / CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/) | 英文 | 理论与工程兼顾 | 解释线程组织、存储层次、同步与编程模型。  |
| 进阶 | [Triton 官方教程 / Triton Tutorials](https://triton-lang.org/main/getting-started/tutorials/index.html) | 英文 | 工程实践偏重 | 包含向量加法、Softmax、矩阵乘等实现与基准测试。先验证正确性，再修改分块和调度参数测量性能。  |
| 进阶 | [机器学习编译项目 / MLC](https://mlc.ai/) | 英文 | 工程实践偏重 | 机器学习编译社区入口，学习计算图、编译与代码生成。  |

## 主项目

**小型 Transformer 算子优化包。**

写 PyTorch 参考实现 → 编写 Triton 实现 → 测试不同形状和精度 → 建立 Benchmark → 分析瓶颈并优化 → 接回模型验证端到端收益。

## 完成标准

交付正确性测试、适用形状说明、数值误差分析、算子与整模型性能对照。走编译器方向时，再增加图融合或调度优化。
