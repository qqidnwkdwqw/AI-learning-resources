# AI Infra 基础设施与部署

> 5 类岗位：分布式训练、推理优化、AI 编译器与算子、模型部署／端侧 AI、机器学习平台。

## 目录

- [方向说明](#方向说明)
- [岗位文档](#岗位文档)
- [共同知识地图](#共同知识地图)
- [建议学习顺序](#建议学习顺序)

## 方向说明

AI Infra 的共同目标是让模型训练和运行得更快、更稳，并合理使用计算资源。它是一组专业分工，不要求一个人同时精通全部方向。

## 岗位文档

| 岗位 | 核心工作 | 详细文档 |
| --- | --- | --- |
| 分布式训练工程师 | 多 GPU 训练、通信、显存与容错 | [进入文档](分布式训练工程师.md) |
| 推理优化工程师 | 吞吐、延迟、KV Cache 和服务调度 | [进入文档](推理优化工程师.md) |
| AI 编译器与算子工程师 | GPU 内核、算子优化、计算图与代码生成 | [进入文档](AI编译器与算子工程师.md) |
| 模型部署／端侧 AI 工程师 | 模型导出、量化、运行时和设备集成 | [进入文档](模型部署与端侧AI工程师.md) |
| 机器学习平台工程师 | 训练、实验、发布、监控和平台复用 | [进入文档](机器学习平台工程师.md) |

## 共同知识地图

| 知识层 | 学习阶段 | 学习重点 | 资源入口（中文名 / English title） | 语言 | 学习侧重 |
| --- | --- | --- | --- | --- | --- |
| 模型计算 | 基础→进阶 | Transformer、张量形状、Attention、前向反向、显存组成 | [动手学深度学习 / Dive into Deep Learning](https://zh.d2l.ai/)、[斯坦福语言模型课程 / Stanford CS336](https://cs336.stanford.edu/) | 中文／英文 | 理论与工程兼顾 |
| 计算机系统 | 基础 | 进程线程、内存、并发、网络、文件与存储 | 操作系统、计算机网络、计算机体系结构基础教材 | 中文／英文可选 | 理论偏重 |
| GPU | 进阶 | 线程组织、存储层次、带宽、同步、计算与访存瓶颈 | [CUDA 编程指南 / CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/) | 英文 | 理论与工程兼顾 |
| 训练系统 | 基础→进阶 | DDP、FSDP、张量并行、通信、检查点 | [PyTorch 分布式训练教程 / PyTorch Distributed Tutorials](https://docs.pytorch.org/tutorials/distributed.html) | 英文 | 工程实践偏重 |
| 推理系统 | 进阶 | Prefill／Decode、KV Cache、批处理、调度 | [vLLM 官方文档 / vLLM Documentation](https://docs.vllm.ai/en/latest/) | 英文 | 工程实践偏重 |
| 性能分析 | 进阶 | 正确计时、Profiler、吞吐、延迟、显存、瓶颈定位 | PyTorch Profiler、CS336 系统作业 | 英文 | 理论与工程兼顾 |
| 算子开发 | 进阶 | 分块、融合、矩阵乘、归约、Attention | [Triton 官方教程 / Triton Tutorials](https://triton-lang.org/main/getting-started/tutorials/index.html) | 英文 | 工程实践偏重 |

## 建议学习顺序

能看懂模型计算 → 测量性能 → 定位瓶颈 → 学习对应系统机制 → 实现优化 → 验证正确性与收益。CUDA 文档适合按问题查阅，不必初学时全文通读。
