# 搜索、推荐与广告

> 3 类岗位：搜索算法工程师、推荐算法工程师、广告算法工程师。

## 目录

- [方向说明](#方向说明)
- [岗位文档](#岗位文档)
- [共同学习资源](#共同学习资源)

## 方向说明

关注信息检索、用户兴趣建模、内容排序和广告效果优化。搜索与推荐的核心链路通常包含召回、排序和评估；广告算法还需要考虑点击／转化预测、概率校准和业务约束。

## 岗位文档

| 岗位 | 核心工作 | 详细文档 |
| --- | --- | --- |
| 搜索算法工程师 | 查询理解、倒排索引、向量召回和重排 | [进入文档](搜索算法工程师.md) |
| 推荐算法工程师 | 用户兴趣、召回、排序和推荐评估 | [进入文档](推荐算法工程师.md) |
| 广告算法工程师 | CTR／CVR 预测、特征交叉和投放优化 | [进入文档](广告算法工程师.md) |

## 共同学习资源

- [Introduction to Information Retrieval](https://nlp.stanford.edu/IR-book/information-retrieval-book.html)：经典信息检索教材。
- [Sentence Transformers](https://www.sbert.net/)：向量编码、语义检索、模型训练和重排示例。
- [Datawhale Fun-Rec](https://github.com/datawhalechina/fun-rec)：中文推荐系统学习与实践资料。
- [RecBole](https://recbole.io/)：推荐算法统一实验框架。
- [FuxiCTR](https://github.com/reczoo/FuxiCTR)：CTR 预估实验框架。

先掌握传统检索和排序指标，再学习向量检索、双塔召回和深度排序。推荐和广告项目必须注意时间切分、数据泄漏和类别不平衡；离线指标不能直接等同于线上业务收益。
