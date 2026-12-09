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

## 学习资源

基础课程、系统教材和官方文档统一放在一张表中，按学习阶段排列。语言指资源主要正文或授课语言。

| 学习阶段 | 资源（中文名 / English title） | 时间 | 语言 | 学习侧重 | 内容与使用建议 |
| --- | --- | ---: | --- | --- | --- |
| 基础 | [计算机视觉简介 / Introduction to Computer Vision](https://learn.microsoft.com/en-us/training/modules/introduction-computer-vision/) | 34 分钟 | 英文 | 理论偏重 | 快速认识视觉任务、图像处理、CNN 和 ViT，建立整体概念。 |
| 基础 | [OpenCV 入门训练营 / OpenCV Bootcamp](https://opencv.org/university/free-opencv-course/) | 约 3 小时 | 英文 | 工程实践偏重 | 官方免费课程，包含图像读写、基本处理、滤波、视频和特征等实践。 |
| 基础 | [CNN 可视化解释器 / CNN Explainer](https://poloclub.github.io/cnn-explainer/) | 按需交互 | 英文 | 理论偏重 | 交互式观察卷积、特征图、ReLU、池化和分类过程，建立 CNN 直觉。 |
| 基础 | [Kaggle 计算机视觉课程 / Kaggle Learn: Computer Vision](https://www.kaggle.com/learn/computer-vision) | 约 4 小时 | 英文 | 理论与工程兼顾 | 通过短教程和练习学习卷积、池化、步长、填充和数据增强；代码使用 TensorFlow/Keras，重点借鉴概念即可。 |
| 基础 | [PyTorch 基础教程 / Learn the Basics](https://docs.pytorch.org/tutorials/beginner/basics/intro.html) | 按章节学习 | 英文 | 工程实践偏重 | 学习张量、数据加载、模型构建、自动求导和训练流程。 |
| 基础→进阶 | [动手学深度学习 / Dive into Deep Learning](https://zh.d2l.ai/) | 按章节学习 | 中文 | 理论与工程兼顾 | 中文教材，重点阅读 CNN、现代卷积网络、目标检测和语义分割章节，兼顾推导与代码。 |
| 基础→进阶 | [斯坦福计算机视觉课程 / CS231n: Deep Learning for Computer Vision](https://cs231n.stanford.edu/) | 按课程学习 | 英文 | 理论与工程兼顾 | 系统学习深度学习视觉理论，适合深入理解网络结构、训练方法和视觉任务。 |
| 基础→进阶 | [PyTorch 迁移学习教程 / Transfer Learning for Computer Vision](https://docs.pytorch.org/tutorials/beginner/transfer_learning_tutorial.html) | 按教程实践 | 英文 | 工程实践偏重 | 使用预训练 CNN 完成图像分类，练习微调和模型评估。 |
| 进阶 | [Torchvision 官方文档 / Torchvision Documentation](https://docs.pytorch.org/vision/stable/index.html) | 按需查阅 | 英文 | 工程实践偏重 | 查询 PyTorch 视觉模型、数据集、预训练权重和图像变换。 |
| 进阶 | [Hugging Face 任务索引 / Hugging Face Tasks](https://huggingface.co/tasks) | 按需查阅 | 英文 | 工程实践偏重 | 按图像分类、检测、分割等任务查找模型和示例。 |

## 推荐学习顺序

1. **快速了解：** 完成 Microsoft 视觉概念模块。
2. **认识图像：** 学习 OpenCV Bootcamp 的图像读写、变换和滤波部分。
3. **理解 CNN：** 先体验 CNN Explainer，再完成 Kaggle CNN 基础课程。
4. **掌握框架：** 学习 PyTorch Learn the Basics。
5. **完成实践：** 跟随 PyTorch Transfer Learning 教程训练一个图像分类模型。

入门阶段先掌握图像表示、基本图像处理、CNN、训练流程和迁移学习。目标检测、分割、OCR、三维视觉等专项内容放到后续阶段。
