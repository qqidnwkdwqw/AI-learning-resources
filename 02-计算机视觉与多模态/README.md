# 计算机视觉与多模态

> 4 类岗位：计算机视觉算法、多模态算法、图像／视频生成、三维视觉。

## 目录

- [方向说明](#方向说明)
- [岗位文档](#岗位文档)
- [快速入门资料](#快速入门资料)
- [推荐学习顺序](#推荐学习顺序)

## 方向说明

覆盖传统视觉任务、现代深度视觉模型、视觉语言模型、生成模型和三维视觉。计算机视觉算法工程师文档是本方向的核心入口。

## 岗位文档

| 岗位 | 核心工作 | 详细文档 |
| --- | --- | --- |
| 计算机视觉算法工程师 | 分类、检测、分割、OCR、跟踪与视觉模型训练 | [进入文档](计算机视觉算法工程师.md) |
| 多模态算法工程师 | 图文对齐、视觉问答、跨模态检索与视觉语言模型 | [进入文档](多模态算法工程师.md) |
| 图像／视频生成算法工程师 | 扩散模型、图像生成、编辑与视频生成 | [进入文档](图像与视频生成算法工程师.md) |
| 三维视觉算法工程师 | 相机几何、三维重建、深度估计与新视角生成 | [进入文档](三维视觉算法工程师.md) |

## 快速入门资料

按入门效率和实用性筛选。先看概念、再动手处理图像，最后学习 CNN 和 PyTorch。

| 资源 | 时间 | 内容与用途 |
| --- | ---: | --- |
| [Microsoft：Introduction to Computer Vision](https://learn.microsoft.com/en-us/training/modules/introduction-computer-vision/) | 34 分钟 | 快速认识视觉任务、图像处理、CNN 和 ViT；适合建立整体概念 |
| [OpenCV Bootcamp](https://opencv.org/university/free-opencv-course/) | 约 3 小时 | 官方免费课程，包含图像读写、基本处理、滤波、视频和特征等实践 |
| [CNN Explainer](https://poloclub.github.io/cnn-explainer/) | 按需交互 | 可视化观察卷积、特征图、ReLU、池化和分类过程；适合建立 CNN 直觉 |
| [Kaggle Learn：Computer Vision](https://www.kaggle.com/learn/computer-vision) | 约 4 小时 | 通过短教程和练习学习卷积、池化、步长、填充和数据增强；代码使用 TensorFlow/Keras，重点借鉴概念即可 |
| [PyTorch：Learn the Basics](https://docs.pytorch.org/tutorials/beginner/basics/intro.html) | 按章节学习 | 学习张量、数据加载、模型构建、自动求导和训练流程 |
| [PyTorch：Transfer Learning](https://docs.pytorch.org/tutorials/beginner/transfer_learning_tutorial.html) | 按教程实践 | 使用预训练 CNN 完成图像分类，练习微调和模型评估 |

## 后续系统学习

以下资料内容更完整，适合完成快速入门后再深入，不必一开始通读。

- [动手学深度学习（D2L）](https://zh.d2l.ai/)：中文教材，重点阅读 CNN、现代卷积网络、目标检测和语义分割章节，兼顾推导与代码。
- [Stanford CS231n](https://cs231n.stanford.edu/) / [课程笔记](https://cs231n.github.io/)：系统学习深度学习视觉理论，适合进一步理解网络结构、训练方法和视觉任务。
- [Torchvision 文档](https://docs.pytorch.org/vision/stable/index.html)：查询 PyTorch 视觉模型、数据集、预训练权重和图像变换。
- [Hugging Face Tasks](https://huggingface.co/tasks)：按图像分类、检测、分割等任务查找模型和示例。

## 推荐学习顺序

1. **快速了解：** 完成 Microsoft 视觉概念模块。
2. **认识图像：** 学习 OpenCV Bootcamp 的图像读写、变换和滤波部分。
3. **理解 CNN：** 先体验 CNN Explainer，再完成 Kaggle CNN 基础课程。
4. **掌握框架：** 学习 PyTorch Learn the Basics。
5. **完成实践：** 跟随 PyTorch Transfer Learning 教程训练一个图像分类模型。

入门阶段先掌握图像表示、基本图像处理、CNN、训练流程和迁移学习。目标检测、分割、OCR、三维视觉等专项内容放到后续阶段。
