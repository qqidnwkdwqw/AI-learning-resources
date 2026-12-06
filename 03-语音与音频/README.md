
# 语音与音频

> 4 类岗位：语音识别、语音合成、音频算法、语音大模型。

## 目录

- [方向说明](#方向说明)
- [共同学习资源](#共同学习资源)
- [1. 语音识别算法工程师](#1-语音识别算法工程师)
- [2. 语音合成算法工程师](#2-语音合成算法工程师)
- [3. 音频算法工程师](#3-音频算法工程师)
- [4. 语音大模型算法工程师](#4-语音大模型算法工程师)

## 方向说明

该方向围绕音频信号处理、语音识别、语音生成和语音语言模型展开。除深度学习外，还需要掌握波形、频谱、采样率和音频质量评价。

## 共同学习资源

- [Hugging Face Audio Course](https://huggingface.co/learn/audio-course/chapter0/introduction)：官方音频课程，包含音频表示、处理和各类模型任务；先从采样率、波形与频谱学起。
- [ESPnet](https://espnet.github.io/espnet/)：语音训练工具箱，提供识别、合成与增强等任务的代码和训练配方；先运行预训练推理，再选择一个 recipe 学习数据准备、训练和评估。
- [PyTorch 官方教程](https://pytorch.org/tutorials/)：掌握深度学习训练流程。

## 1. 语音识别算法工程师

将语音转换为文字，并优化口音、噪声、实时性等场景中的效果。

**必学知识：** 声学特征、CTC、编码器—解码器、解码、CER／WER；进阶学习流式识别。

**学习资源与使用建议：**

- [Hugging Face Audio Course](https://huggingface.co/learn/audio-course/chapter0/introduction)：介绍音频表示、数据处理、分类、识别与合成。先学波形、频谱和预处理，再选择对应任务章节边读边运行代码。
- [ESPnet](https://espnet.github.io/espnet/)：端到端语音工具箱，包含识别、合成、增强等任务的训练配方。先运行预训练模型推理，再选一个任务 recipe，按数据准备、训练、解码、评估逐步执行。

**主项目：** 语音识别微调系统。流程：音频与转写清洗 → 微调 → 解码 → 错误率评估 → 噪声／口音分析 → 识别接口。

**完成标准：** 同时报告识别质量与推理耗时，区分替换、删除、插入等错误类型。

## 2. 语音合成算法工程师

将文字转换为自然、清晰且符合目标韵律的语音。

**必学知识：** 文本规范化、发音表示、声学建模、声码器／音频 Token、韵律与主观评价。

**学习资源与使用建议：**

- [Hugging Face Audio Course](https://huggingface.co/learn/audio-course/chapter0/introduction)：学习音频表示、预处理和语音生成基础。
- [CosyVoice](https://github.com/QwenAudio/CosyVoice)：语音生成项目，提供模型、推理示例以及训练和部署相关代码。先用预训练模型理解输入输出，再阅读数据准备与微调说明，最后检查音质和延迟。
- [ESPnet](https://espnet.github.io/espnet/)：查看端到端语音合成训练配方。

**主项目：** 基于授权数据的语音合成适配。流程：数据准备 → 微调 → 合成 → 可懂度、音质和延迟评估 → 服务化。

**完成标准：** 使用未参与训练的文本进行评测，检查长句、数字、停顿等问题，并结合试听与客观指标。

## 3. 音频算法工程师

处理降噪、声源分离、声音识别等任务。

**必学知识：** STFT、频谱处理、时域模型、信号质量指标与音频数据增强。

**学习资源与使用建议：**

- [Hugging Face Audio Course](https://huggingface.co/learn/audio-course/chapter0/introduction)：学习波形、频谱、音频数据处理和常见模型任务。
- [ESPnet](https://espnet.github.io/espnet/)：包含识别、合成、增强等任务的训练配方。先运行预训练推理，再选一个任务 recipe，按数据准备、训练、评估逐步执行。

**主项目：** 语音降噪系统。流程：干净语音与噪声 → 构造混合音频 → 训练 → 客观评估与试听 → 批量或流式处理。

**完成标准：** 在未见噪声与不同信噪比下测试，检查语音失真，以及降噪是否有利于后续识别。

## 4. 语音大模型算法工程师

训练基于语音表示的生成与交互模型。

**必学知识：** 音频 Token、语音语言建模、多模态对齐、生成与流式机制。

**学习资源与使用建议：**

- [Hugging Face Audio Course](https://huggingface.co/learn/audio-course/chapter0/introduction)：先学音频表示、数据处理和识别／合成任务基础。
- [ESPnet Speech Language Model](https://espnet.github.io/espnet/recipe/speechlm1.html)：语音语言模型任务文档，说明数据与训练流程，并提供分阶段 recipe。先选择小型示例，检查每阶段产物，再替换数据或调整模型。
- [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/chapter1/1)：补充语言模型、Tokenizer 和 Transformer 基础。

**主项目：** 从小型 SpeechLM recipe 入手。流程：语音处理 → 表示／Token → 模型训练 → 生成 → 质量评估，再扩展交互能力。

**完成标准：** 能说明数据表示、训练目标与生成质量的关系。将 ASR、LLM、TTS 接起来是应用项目，不等同于语音大模型训练。
