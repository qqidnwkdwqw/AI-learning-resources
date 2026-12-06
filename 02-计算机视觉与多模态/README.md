
# 计算机视觉与多模态

> 4 类岗位：计算机视觉算法、多模态算法、图像／视频生成、三维视觉。

## 目录

- [方向说明](#方向说明)
- [岗位总览](#岗位总览)
- [共同基础资源](#共同基础资源)
- [1. 计算机视觉算法工程师](#1-计算机视觉算法工程师)
  - [CNN 与现代卷积神经网络](#cnn-与现代卷积神经网络)
  - [图像分类与迁移学习](#图像分类与迁移学习)
  - [目标检测](#目标检测)
  - [图像分割](#图像分割)
  - [Vision Transformer 与视觉基础模型](#vision-transformer-与视觉基础模型)
  - [其他视觉任务](#其他视觉任务)
  - [高质量课程与理论资源](#高质量课程与理论资源)
  - [工程框架与开发工具](#工程框架与开发工具)
  - [公开数据集](#公开数据集)
  - [经典论文阅读清单](#经典论文阅读清单)
  - [主项目与实践路线](#主项目与实践路线)
- [2. 多模态算法工程师](#2-多模态算法工程师)
- [3. 图像／视频生成算法工程师](#3-图像视频生成算法工程师)
- [4. 三维视觉算法工程师](#4-三维视觉算法工程师)

## 方向说明

本目录覆盖传统视觉任务、现代深度视觉模型、视觉语言模型、生成模型和三维视觉。计算机视觉算法工程师是本方向的核心入口，已扩展 CNN 之后的理论体系、课程、框架、数据集、论文和完整工程实践。

## 岗位总览

| 岗位 | 核心工作 |
| --- | --- |
| 计算机视觉算法工程师 | 分类、检测、分割、OCR、跟踪与视觉模型训练 |
| 多模态算法工程师 | 图文对齐、视觉问答、跨模态检索与视觉语言模型 |
| 图像／视频生成算法工程师 | 扩散模型、图像生成、编辑与视频生成 |
| 三维视觉算法工程师 | 相机几何、三维重建、深度估计与新视角生成 |

## 共同基础资源

- [Stanford CS231n](https://cs231n.stanford.edu/)：斯坦福深度学习视觉课程，包含讲义、作业和实验；重点关注 CNN、检测、分割、自监督学习、扩散模型、CLIP 与 DINO。
- [CS231n 课程笔记](https://cs231n.github.io/)：适合随学随查，覆盖神经网络、卷积网络和训练方法。
- [动手学深度学习（D2L）](https://zh.d2l.ai/)：补充 CNN、现代卷积网络、目标检测和语义分割的数学推导与代码。
- [PyTorch 官方教程](https://pytorch.org/tutorials/)：掌握张量、自动求导、数据加载、训练循环和模型保存。
- [Torchvision](https://docs.pytorch.org/vision/stable/index.html)：获取预训练模型、数据集、图像变换和视觉任务参考实现。
- [Hugging Face Tasks](https://huggingface.co/tasks)：浏览图像分类、目标检测、图像分割、深度估计等任务及模型。
- [Hugging Face Hub](https://huggingface.co/models)：查找模型权重、模型卡片、许可证和推理示例。

## 1. 计算机视觉算法工程师

通过图像与视频完成分类、目标检测、分割、OCR 等任务。主要工作包括数据准备、模型设计或选型、训练调优、指标评估、错误分析和推理部署。

### CNN 与现代卷积神经网络

这是深度学习视觉算法的基础，建议理解网络结构为什么这样设计，而不只是调用预训练模型。

| 知识点 | 需要掌握的内容 | 经典模型 |
| --- | --- | --- |
| CNN 基础 | 卷积、步长、填充、感受野、池化、特征图 | LeNet、AlexNet |
| 网络结构设计 | 深层网络、特征提取、多尺度特征 | VGG、GoogLeNet |
| 深层网络优化 | 梯度消失、残差连接、归一化 | ResNet、DenseNet |
| 轻量化网络 | 深度可分离卷积、参数量、FLOPs | MobileNet、EfficientNet |
| 现代卷积网络 | 大卷积核、训练策略、卷积与 Transformer 的联系 | ConvNeXt |
| 迁移学习 | 预训练权重、冻结层、微调 | ResNet、EfficientNet |

建议先自己实现一个简单 CNN，理解前向传播、损失计算和反向传播，再阅读 ResNet 等成熟网络的结构设计。

### 图像分类与迁移学习

图像分类是最适合第一个完整实践的视觉任务。

**需要掌握：**

- 单标签、多标签分类与类别不平衡。
- Softmax、Cross Entropy、分类损失。
- SGD、Adam、学习率调度。
- Batch Normalization、Dropout、正则化。
- 数据增强、过拟合与泛化。
- 迁移学习、冻结 Backbone 和 Fine-tuning。
- Accuracy、Precision、Recall、F1、混淆矩阵。

经典模型：ResNet、DenseNet、EfficientNet、ConvNeXt。

### 目标检测

目标检测需要识别图像中的对象类别，并定位每个对象的位置。

**需要掌握：**

- Bounding Box、IoU、NMS。
- Anchor 与 Anchor-free 检测。
- One-stage 与 Two-stage 检测器。
- Backbone、Neck、Detection Head。
- FPN 与多尺度特征融合。
- 正负样本分配、分类损失与边界框回归损失。
- AP、AP50、AP75、mAP、Precision、Recall。

| 模型 | 核心特点 | 学习价值 |
| --- | --- | --- |
| Faster R-CNN | 经典两阶段检测器 | 理解候选区域与检测头 |
| SSD | 经典单阶段检测器 | 理解密集预测 |
| YOLO 系列 | 面向实时检测的单阶段方法 | 适合工程实践与部署 |
| RetinaNet | 引入 Focal Loss 缓解类别不平衡 | 理解损失函数设计 |
| DETR | 基于 Transformer 的端到端检测框架 | 理解集合预测与匹配 |
| RT-DETR | 实时端到端检测路线 | 了解实时检测设计 |

建议先理解 Faster R-CNN 与 YOLO 的差异，再学习 DETR。使用 YOLO API 训练模型后，还应理解数据标注格式、损失、NMS 和 mAP 的含义。

### 图像分割

图像分割需要确定图像中每个像素所属的类别或对象实例。

| 任务 | 目标 | 代表模型 |
| --- | --- | --- |
| Semantic Segmentation | 每个像素预测语义类别，不区分同类实例 | FCN、U-Net、DeepLab |
| Instance Segmentation | 区分不同对象实例并生成各自掩码 | Mask R-CNN |
| Panoptic Segmentation | 统一处理背景区域和独立对象实例 | Panoptic FPN、Mask2Former |

**需要掌握：**

- Encoder-Decoder、上采样和转置卷积。
- Skip Connection 与多尺度特征融合。
- Pixel-wise Cross Entropy、Dice Loss、Focal Loss。
- IoU、mIoU、Dice、像素准确率。
- 图像与 Mask 的同步变换、类别映射和边界处理。

建议先手写 U-Net，再用 MMSegmentation 对比 DeepLabV3、SegFormer 等模型。

### Vision Transformer 与视觉基础模型

现代视觉研究已经从 CNN 扩展到 Transformer、自监督学习和大规模预训练模型。

| 方向 | 重点概念 | 代表模型 |
| --- | --- | --- |
| Vision Transformer | Patch Embedding、Self-Attention、位置编码 | ViT |
| 层次化视觉 Transformer | Window Attention、多尺度特征 | Swin Transformer |
| 自监督学习 | 对比学习、无标签特征学习 | DINO、DINOv2 |
| 视觉语言模型 | 图文对齐、跨模态特征 | CLIP |
| 通用视觉分割 | Prompt、Mask Decoder | SAM、SAM 2 |
| 视觉基础模型 | 大规模预训练、迁移、零样本泛化 | DINOv2、SAM 2 |

重点理解：

- **ViT：** 将图像切分为 Patch，再通过 Transformer 建模全局关系。
- **Swin Transformer：** 使用窗口注意力和层次化结构，兼顾局部计算与多尺度特征。
- **DINOv2：** 通过自监督学习获得通用视觉特征，可用于分类、检索、分割等下游任务。
- **CLIP：** 通过图像与文本对比学习建立跨模态语义空间。
- **SAM 2：** 使用点、框等提示进行图像和视频对象分割。

### 其他视觉任务

这些方向不必在入门阶段全部深入，可在掌握分类、检测和分割后按兴趣选择。

| 方向 | 主要知识 | 代表技术或项目 |
| --- | --- | --- |
| OCR 与文档视觉 | 文本检测、文本识别、版面分析、表格结构识别 | DBNet、SVTR、PaddleOCR |
| 姿态估计 | 人体关键点、热力图、关键点回归 | HRNet、RTMPose、MMPose |
| 目标跟踪 | 数据关联、运动预测、多目标跟踪 | SORT、DeepSORT、ByteTrack、MMTracking |
| 图像生成 | GAN、扩散模型、条件生成 | DDPM、Stable Diffusion、Diffusers |
| 图像增强 | 去噪、超分辨率、修复 | ESRGAN、Restormer |
| 视频理解 | 时序建模、动作识别、视频特征 | Video Swin、MMAction2 |
| 三维视觉 | 相机模型、多视图几何、深度估计与重建 | SfM、SLAM、NeRF、3D Gaussian Splatting |

三维视觉需要额外学习相机成像模型、相机标定、坐标变换、极线几何和多视图几何，不能只依赖 CNN 知识。

### 高质量课程与理论资源

| 资源 | 主要内容 | 推荐使用方法 |
| --- | --- | --- |
| [Stanford CS231n](https://cs231n.stanford.edu/) | 斯坦福深度学习视觉课程，包含神经网络、CNN、检测、分割、自监督学习、扩散模型、CLIP 与 DINO，并提供作业 | 首选系统课程。先学习基础讲义并完成分类作业，再逐步进入 Transformer 和现代视觉专题 |
| [CS231n 课程笔记](https://cs231n.github.io/) | CNN、反向传播、训练技巧和视觉识别的文字讲义 | 适合随学随查，配合作业理解公式和代码 |
| [动手学深度学习（D2L）](https://zh.d2l.ai/) | CNN、现代卷积网络、目标检测、语义分割等章节，含推导与代码 | 作为 CS231n 的代码实践和数学细节补充，边读边运行 |
| [PyTorch 官方教程](https://pytorch.org/tutorials/) | Tensor、Autograd、Dataset、DataLoader、训练循环、保存加载、GPU 与性能分析 | 从 Learn the Basics 开始，自己写训练循环，再学习视觉专题 |
| [Torchvision 文档](https://docs.pytorch.org/vision/stable/index.html) | 视觉模型、数据集、图像变换和预训练权重 | 查看官方实现、复用预训练模型和核对 API |
| [Hugging Face Tasks](https://huggingface.co/tasks) | 图像分类、检测、分割、深度估计等任务入口 | 先按任务理解输入输出，再查看对应模型和推理示例 |
| [Hugging Face Hub](https://huggingface.co/models) | 模型权重、模型卡片、数据集和 Spaces | 搜索模型时检查架构、训练数据、许可证、限制和使用示例 |

### 工程框架与开发工具

**核心开发框架**

| 工具 | 定位与主要用途 | 推荐使用方法 |
| --- | --- | --- |
| [PyTorch](https://pytorch.org/) | 深度学习框架，用于搭建模型、训练和推理 | 作为主要训练框架，掌握模块定义、自动求导、数据加载和训练循环 |
| [Torchvision](https://docs.pytorch.org/vision/stable/index.html) | PyTorch 官方视觉库，提供模型、数据集和图像变换 | 从预训练模型和官方微调教程入手，再按任务扩展 |
| [OpenCV](https://opencv.org/) / [文档](https://docs.opencv.org/4.x/) | 图像处理、几何变换、特征处理、视频读写与传统视觉算法 | 学习图像读写、颜色空间、滤波、形态学、几何变换和视频处理 |
| [Ultralytics YOLO](https://github.com/ultralytics/ultralytics) / [文档](https://docs.ultralytics.com/) | 目标检测、实例分割、姿态估计和跟踪的工程框架 | 先跑官方预训练模型，再用自定义数据训练；理解标注格式、训练配置、评估和导出 |
| [OpenMMLab](https://github.com/open-mmlab) | 模块化视觉算法工具箱体系，覆盖分类、检测、分割、OCR、姿态、视频和部署 | 先选一个工具箱跑通配置，再阅读数据集、模型组件和训练流程 |
| [Detectron2](https://github.com/facebookresearch/detectron2) | Meta 开源检测与分割框架，包含 Faster R-CNN、Mask R-CNN 等实现 | 适合研究经典检测和实例分割结构；先跑模型 Zoo，再研究配置与自定义数据 |
| [Albumentations](https://albumentations.ai/docs/) | 图像增强库，支持图像、框、掩码和关键点同步变换 | 在训练前处理数据增强，特别注意目标框和 Mask 必须与图像保持一致 |

**OpenMMLab 专业工具箱**

| 项目 | 主要用途 | 推荐使用方法 |
| --- | --- | --- |
| [MMPreTrain](https://github.com/open-mmlab/mmpretrain) | 图像分类、预训练模型和特征提取 | 比较 Backbone、预训练权重和分类模型 |
| [MMDetection](https://github.com/open-mmlab/mmdetection) | 目标检测、实例分割和全景分割 | 从 Faster R-CNN 或 RetinaNet 配置开始，学习模块组合与配置系统 |
| [MMSegmentation](https://github.com/open-mmlab/mmsegmentation) | 语义分割算法与基准 | 先训练 U-Net、DeepLab 或 SegFormer，再研究数据管线和评价指标 |
| [MMDetection3D](https://github.com/open-mmlab/mmdetection3d) | 点云与三维目标检测 | 适合进入自动驾驶和三维感知方向 |
| [MMOCR](https://github.com/open-mmlab/mmocr) | 文本检测、识别与理解 | 研究 OCR 模型结构和训练流程 |
| [MMPose](https://github.com/open-mmlab/mmpose) | 人体姿态估计和关键点任务 | 用于关键点检测与姿态估计项目 |
| [MMAction2](https://github.com/open-mmlab/mmaction2) | 视频动作识别与时空行为理解 | 从图像任务扩展到视频任务 |
| [MMDeploy](https://github.com/open-mmlab/mmdeploy) | 视觉模型部署与推理后端适配 | 学习模型导出、后端转换和部署验证 |

**OCR 与视觉基础模型**

| 项目 | 主要用途 | 推荐使用方法 |
| --- | --- | --- |
| [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) / [文档](https://www.paddleocr.ai/) | OCR、版面分析、表格结构和文档解析 | 先使用预训练模型完成 OCR，再分别研究文本检测、识别、版面和表格模块 |
| [DINOv2](https://github.com/facebookresearch/dinov2) | 自监督视觉基础模型与通用特征提取 | 先提取图像特征用于分类或检索，再研究特征迁移和下游任务 |
| [SAM 2](https://github.com/facebookresearch/sam2) | 图像与视频提示式分割 | 先使用点和框提示完成分割，再研究视频传播、训练代码和模型局限 |

**数据标注与实验管理**

| 工具 | 用途 | 推荐使用方法 |
| --- | --- | --- |
| [CVAT](https://www.cvat.ai/) | 图像和视频标注，支持检测、分割、跟踪等任务 | 先定义类别和标注规范，再标注少量样本并导出训练格式 |
| [Weights & Biases](https://wandb.ai/) | 训练实验、参数、指标和模型版本追踪 | 每次训练记录配置、指标和模型版本，用于横向对比 |
| [TensorBoard](https://www.tensorflow.org/tensorboard) | Loss、Accuracy、学习率和训练过程可视化 | 在训练代码中记录标量、图像和模型图，观察收敛与过拟合 |
| [Hugging Face Datasets](https://huggingface.co/datasets) | 搜索和管理公开数据集 | 检查数据集卡片、许可、字段和划分方式后再接入训练 |

### 公开数据集

优先使用有公开文档、稳定基准和明确任务定义的数据集。实际使用前必须核对许可证、下载方式、训练用途和数据划分。

| 数据集 | 任务 | 推荐用途 | 官方入口 |
| --- | --- | --- | --- |
| CIFAR-10 | 图像分类 | CNN 入门、模型结构对比 | [官网](https://www.cs.toronto.edu/~kriz/cifar.html) |
| ImageNet | 大规模图像分类与预训练 | 研究预训练和迁移学习；遵守数据获取与使用条款 | [官网](https://www.image-net.org/) |
| COCO | 目标检测、实例分割、关键点 | YOLO、Faster R-CNN、Mask R-CNN 等任务 | [官网](https://cocodataset.org/) |
| PASCAL VOC | 分类、检测、语义分割 | 经典视觉算法基准与入门实验 | [官网](http://host.robots.ox.ac.uk/pascal/VOC/) |
| Cityscapes | 城市场景语义分割 | 道路场景与自动驾驶视觉 | [官网](https://www.cityscapes-dataset.com/) |
| Oxford-IIIT Pet | 图像分类、前景分割 | 小规模分类与分割练习 | [官网](https://www.robots.ox.ac.uk/~vgg/data/pets/) |
| MVTec AD | 工业异常检测 | 工业视觉、缺陷检测与异常定位 | [官网](https://www.mvtec.com/company/research/datasets/mvtec-ad) |

### 经典论文阅读清单

不需要一开始逐篇精读。建议先理解研究问题、模型结构、损失函数和实验结论，再尝试复现关键模块。

| 论文 | 方向 | 阅读重点 |
| --- | --- | --- |
| [Deep Residual Learning for Image Recognition（ResNet）](https://arxiv.org/abs/1512.03385) | CNN | 残差连接解决深层网络训练问题的思路 |
| [Faster R-CNN](https://arxiv.org/abs/1506.01497) | 目标检测 | Region Proposal Network 与两阶段检测 |
| [U-Net](https://arxiv.org/abs/1505.04597) | 图像分割 | Encoder-Decoder 与跳跃连接 |
| [Feature Pyramid Networks（FPN）](https://arxiv.org/abs/1612.03144) | 多尺度特征 | 自顶向下路径与横向连接 |
| [An Image is Worth 16x16 Words（ViT）](https://arxiv.org/abs/2010.11929) | Vision Transformer | Patch Embedding 与自注意力 |
| [DETR](https://arxiv.org/abs/2005.12872) | 目标检测 | 集合预测、匹配与端到端检测 |
| [CLIP](https://arxiv.org/abs/2103.00020) | 视觉语言 | 图文对比学习与跨模态对齐 |
| [DINOv2](https://arxiv.org/abs/2304.07193) | 自监督视觉 | 通用视觉特征学习与迁移 |

### 主项目与实践路线

**项目一：PyTorch 图像分类系统**

- 数据集：CIFAR-10 或 Oxford-IIIT Pet。
- 自己实现一个基础 CNN，再使用 ResNet。
- 完成数据增强、训练、验证、测试和模型保存。
- 比较不同网络的准确率、参数量、FLOPs 和推理速度。
- 输出混淆矩阵、训练曲线和错误样例。

锻炼能力：CNN、PyTorch、迁移学习、训练流程和实验设计。

**项目二：YOLO 自定义目标检测系统**

- 使用 CVAT 制定标注规范并准备自定义数据集。
- 使用预训练 YOLO 模型进行微调。
- 调整数据增强、学习率和模型规模。
- 对比 Precision、Recall、mAP50、mAP50-95。
- 分析小目标、遮挡和类别不均衡问题。
- 实现图片、视频推理，并尝试导出 ONNX。

锻炼能力：目标检测、数据标注、迁移学习、模型评估和推理部署。

**项目三：U-Net 图像分割系统**

- 使用公开分割数据集，正确处理图像与 Mask。
- 自己实现 U-Net，再尝试 DeepLabV3。
- 对比 Cross Entropy、Dice Loss 等损失函数。
- 计算 IoU、mIoU、Dice。
- 可视化预测 Mask 与真实标注的差异。

锻炼能力：Encoder-Decoder、特征融合、像素级预测和分割评估。

**项目四：视觉基础模型应用**

- 使用 DINOv2 提取图像特征。
- 在公开数据集上进行线性分类或特征检索。
- 使用 SAM 2 完成提示式图像或视频分割。
- 对比传统监督训练与预训练特征迁移的差异。

锻炼能力：自监督学习、视觉基础模型、特征迁移和模型应用。

### 推荐学习顺序

| 阶段 | 理论重点 | 实践成果 |
| --- | --- | --- |
| 第一阶段 | CNN、反向传播、分类损失、迁移学习 | CIFAR-10 图像分类工程 |
| 第二阶段 | IoU、NMS、FPN、检测器结构 | YOLO 自定义目标检测 |
| 第三阶段 | Encoder-Decoder、Dice、mIoU | U-Net 图像分割 |
| 第四阶段 | ViT、自监督、图文对齐、视觉基础模型 | DINOv2 特征应用与 SAM 2 分割 |
| 第五阶段 | OCR、跟踪、姿态估计、视频或三维视觉 | 选择一个专业方向深入 |

## 2. 多模态算法工程师

让图像、文本等不同模态共同参与理解，完成视觉问答、图文理解与跨模态检索。

**必学知识：** 视觉编码器、语言模型、连接模块、图文对齐、多模态数据构造与评估。

**学习资源与使用建议：**

- [Stanford CS231n](https://cs231n.stanford.edu/)：补齐视觉编码器、CNN、ViT 和视觉特征基础。
- [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/chapter1/1)：学习 Transformer、Tokenizer、语言模型和微调。
- [nanoVLM](https://github.com/huggingface/nanoVLM)：小型视觉语言模型开源实现，提供模型结构和训练／微调代码。先读 README 并跑小规模示例，再沿数据加载、视觉编码器、连接模块和语言模型阅读源码。
- [CLIP 论文](https://arxiv.org/abs/2103.00020)：理解图文对比学习和跨模态语义空间。
- [DINOv2](https://github.com/facebookresearch/dinov2)：研究自监督视觉特征，可作为视觉编码器或特征提取基线。

**主项目：** 基于 nanoVLM 的小型视觉语言模型。流程：图文数据 → 模型结构分析 → 训练／微调 → 视觉问答评估 → 幻觉分析 → 推理演示。

**完成标准：** 能区分视觉识别错误、图文关联错误和语言生成错误；建立独立测试集，覆盖常见问题和容易混淆的场景。

## 3. 图像／视频生成算法工程师

负责视觉内容生成、编辑，以及生成效果与可控性的优化。

**必学知识：** GAN、扩散模型、潜空间、条件控制、采样、LoRA；视频方向还需要时序建模与一致性知识。

**学习资源与使用建议：**

- [Hugging Face Diffusers](https://huggingface.co/docs/diffusers/training/overview)：生成模型工具库的训练指南，提供文本生成图像、LoRA 等训练脚本及配置说明。先了解推理管线，再选一个微调示例，固定数据和提示词做对比。
- [Stanford CS231n](https://cs231n.stanford.edu/)：课程作业包含扩散模型专题，可用于建立视觉生成的理论背景。
- [动手学深度学习](https://zh.d2l.ai/)：补充生成模型和深度学习基础。

**主项目：** 图像领域适配。流程：数据筛选 → 微调 → 固定提示词评估 → 可控性与多样性对比 → 推理服务。随后再扩展视频任务。

**完成标准：** 保留统一评测条件，检查过拟合、提示词遵循和多样性。图像 LoRA 是入门项目，不代表覆盖视频生成岗位。

## 4. 三维视觉算法工程师

从图像恢复空间结构，进行三维重建、深度估计或新视角生成。

**必学知识：** 相机模型、多视图几何、坐标变换、NeRF、3D Gaussian Splatting。

**学习资源与使用建议：**

- [Nerfstudio 官方文档](https://docs.nerf.studio/)：三维重建工具文档，包含安装、自定义数据、模型训练、可视化和几何导出。先用示例数据训练第一个模型，再按自定义数据指南处理自己的场景。
- [COLMAP](https://colmap.github.io/)：经典 SfM 与多视图立体重建工具，可用于理解相机位姿估计和稀疏／稠密重建流程。
- [Modern Robotics](https://hades.mech.northwestern.edu/index.php/Modern_Robotics)：补充坐标变换、运动学和机器人几何基础。

**主项目：** 场景重建。流程：采集图像 → 相机位姿估计 → 重建训练 → 保留视角评估 → 可视化与几何导出。

**完成标准：** 分析拍摄覆盖、位姿误差与重建缺陷的关系，而不只展示渲染视频。
