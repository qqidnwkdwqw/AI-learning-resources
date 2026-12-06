
# 搜索、推荐与广告

> 3 类岗位：搜索算法工程师、推荐算法工程师、广告算法工程师。

## 目录

- [方向说明](#方向说明)
- [共同学习资源](#共同学习资源)
- [1. 搜索算法工程师](#1-搜索算法工程师)
- [2. 推荐算法工程师](#2-推荐算法工程师)
- [3. 广告算法工程师](#3-广告算法工程师)

## 方向说明

该方向关注信息检索、用户兴趣建模、内容排序和广告效果优化。搜索与推荐的核心链路通常包含召回、排序和评估；广告算法还需要考虑点击／转化预测、概率校准和业务约束。

## 共同学习资源

- [Introduction to Information Retrieval](https://nlp.stanford.edu/IR-book/information-retrieval-book.html)：经典信息检索教材，覆盖倒排索引、检索评分、排序与评估。
- [Sentence Transformers](https://www.sbert.net/)：向量编码、语义检索、模型训练和重排示例。
- [Datawhale Fun-Rec](https://github.com/datawhalechina/fun-rec)：中文推荐系统学习与实践资料。
- [RecBole](https://recbole.io/)：推荐算法统一实验框架。
- [FuxiCTR](https://github.com/reczoo/FuxiCTR)：CTR 预估实验框架。

## 1. 搜索算法工程师

理解用户查询，找到相关内容并合理排序。

**必学知识：** 倒排索引、BM25、向量检索、双塔模型、负样本、重排、Recall／MRR／nDCG。

**学习资源与使用建议：**

- [Introduction to Information Retrieval](https://nlp.stanford.edu/IR-book/information-retrieval-book.html)：经典信息检索教材，包含倒排索引、检索评分、排序与评估。先读索引、评分和评估相关章节，用小型检索实验对应理解。
- [Sentence Transformers](https://www.sbert.net/)：语义表示与检索工具文档，包含向量编码、语义检索、模型训练和重排示例。先跑语义检索，再做 Retrieve & Re-rank，之后学习训练自己的召回或重排模型。

**主项目：** 两阶段搜索系统。流程：公开检索数据 → BM25 基线 → 向量召回 → 重排 → 分阶段评估 → 接口 → 延迟测试。

**完成标准：** 区分召回遗漏与排序错误，完成硬负样本、混合检索或重排的对照实验。

## 2. 推荐算法工程师

预测用户兴趣，在相关性、多样性和时效之间做取舍。

**必学知识：** 协同过滤、矩阵分解、双塔召回、序列推荐、排序、负采样、冷启动、时间切分。

**学习资源与使用建议：**

- [Datawhale Fun-Rec](https://github.com/datawhalechina/fun-rec)：中文推荐系统社区教程，讲解召回、排序及相关模型，并配有实践内容。先读基础与经典方法，再选择一个实践任务。
- [RecBole](https://recbole.io/)：统一推荐算法实验框架，提供数据格式、模型、配置与评测说明。先按 Quick Start 跑一个数据集和模型，再固定划分与指标比较不同算法。

**主项目：** 召回与排序推荐系统。流程：行为分析 → 时间划分 → 热门基线 → 协同过滤／序列模型 → 召回排序 → 离线评估 → 推荐接口。

**完成标准：** 防止未来行为泄漏，分析新用户、活跃用户与热门物品。RecBole 侧重实验，在线服务需自行补充。

## 3. 广告算法工程师

优化点击、转化与投放效率，处理业务目标和预算等约束。

**必学知识：** 特征交叉、CTR／CVR、类别不平衡、概率校准、延迟反馈；进阶学习竞价与预算分配。

**学习资源与使用建议：**

- [Datawhale Fun-Rec](https://github.com/datawhalechina/fun-rec)：补充推荐、排序和用户行为建模基础。
- [FuxiCTR](https://github.com/reczoo/FuxiCTR)：点击率预估实验框架，包含特征处理、模型配置、训练与评测代码。先跑官方示例，再接入公开广告数据，重点比较 AUC、LogLoss 和概率校准。

**主项目：** CTR 预估与服务系统。流程：公开广告数据 → 特征处理 → LR 基线 → DeepFM／DCN → AUC、LogLoss 与校准评估 → 分群分析 → 预测服务。

**完成标准：** 解释排序能力与概率准确性的区别。FuxiCTR 适合点击率建模，不覆盖完整广告竞价平台。
