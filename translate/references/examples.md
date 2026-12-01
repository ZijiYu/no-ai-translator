# 对照示例

示例展示的是取舍的理由，不是固定的词汇替换。A 组是忠实度问题，B 组是"忠实但生硬"与"忠实且自然"的差别，C 组是模型套路，D 组是数值与中国语境。

## A. 忠实度

### A1 避免贡献升格

**中文：** 该方法在部分实验中取得了较好的结果，但其在未见数据集上的表现仍有待评估。

**不合格：** The proposed framework demonstrates substantial improvements across experimental settings, underscoring its potential for robust generalization.

**合格：** The method achieved relatively good results in some experiments, but its performance on unseen datasets remains to be evaluated.

理由：保留"部分实验"、程度限制和尚未完成的评估，不添加鲁棒泛化的结论。

### A2 相关不是因果

**中文：** 在控制模型规模后，检索次数与准确率之间仍存在相关性，但这一结果不足以证明检索次数的增加能够提高准确率。

**不合格：** Controlling for model size confirms that more retrievals lead to higher accuracy.

**合格：** The number of retrievals remains associated with accuracy after adjustment for model size, but this result is insufficient to establish that increasing the number of retrievals improves accuracy.

### A3 保留推测与限定

**中文：** 我们推测，额外检索可能有助于减少某些类型的错误。

**不合格：** We demonstrate that additional retrieval effectively mitigates model errors.

**合格：** We speculate that additional retrieval may help reduce certain types of errors.

理由：推测、可能性、辅助作用、错误类型四层限定都在。上下文明确提出待检验假设时，We hypothesize 可能更贴切。

### A4 不消除有功能的对比

**中文：** 该策略并不总能提高准确率，但可以降低推理成本。

**不合格：** This strategy improves accuracy and reduces inference costs.

**合格：** The strategy does not always improve accuracy, but it can reduce inference costs.

### A5 真实的三项并列照译

**中文：** 该框架包含检索、验证和修订三个阶段。

**合格：** The framework consists of three stages: retrieval, verification, and revision.

理由：三个阶段是技术内容。不要因为"三项并列像模板"而删改，这里的冒号也是在引出列表，属正常用法。

### A6 百分比与百分点

**中文：** 与基线相比，准确率由 60% 提升至 72%，增加了 12 个百分点。

**不合格：** Accuracy improved by 12% over the baseline.

**合格：** Compared with the baseline, accuracy increased from 60% to 72%, a gain of 12 percentage points.

## B. 忠实但生硬 对 忠实且自然

这一组的"生硬"译文没有信息错误，问题在于中文结构原样留在了英文里。

### B1 句首套话

**中文：** 随着人工智能技术的快速发展，大语言模型的可靠性问题受到了广泛关注。

**生硬：** With the rapid development of artificial intelligence technology, the reliability problem of large language models has received extensive attention.

**自然：** As artificial intelligence has advanced rapidly, the reliability of large language models has attracted widespread attention.

理由："随着"译成 as 从句，保持伴随关系而不写成因果；"技术""问题"是范畴词，并入中心词；"广泛关注"的范围义保留为 widespread。

### B2 形式动词与范畴词

**中文：** 本文对数据稀疏问题进行了深入分析。

**生硬：** This paper conducts an in-depth analysis on the problem of data sparsity.

**自然：** This paper analyzes data sparsity in depth.

理由："进行……分析"用实义动词；"问题"不译；"深入"表示分析的程度，保留。

### B3 主题先行

**中文：** 在模型训练方面，我们采用了 Adam 优化器，学习率设为 0.001。

**生硬：** In terms of model training, we adopted the Adam optimizer, and the learning rate was set to 0.001.

**自然：** We trained the model with the Adam optimizer at a learning rate of 0.001.

理由：训练、优化器、学习率三项信息都在，主题成分进入了谓语。

### B4 强化词的取舍

**中文：** 近年来，我国不断加大对基础研究的投入力度，科研水平得到了进一步提升。

**生硬：** In recent years, our country has continuously increased the intensity of investment in basic research, and the level of scientific research has been further improved.

**自然：** China has steadily increased its investment in basic research in recent years, and the standard of its research has risen further.

理由："不断"表持续（steadily），"进一步"表在原有基础上（further），都是信息，保留；"力度"是范畴词，并入 increased；"我国"译 China。

**中文：** 学者们对此进行了积极探索，取得了丰硕成果。

**生硬：** Scholars have carried out active explorations on this and achieved fruitful results.

**自然：** Researchers have explored this question and obtained substantial results.

理由："积极"只起节奏作用，不译；"丰硕"是作者的评价，保留为 substantial。

### B5 评价套语

**中文：** 该研究对理解城市热岛效应的形成机制具有重要意义。

**生硬：** This research is of great significance for understanding the formation mechanism of the urban heat island effect.

**自然：** This study is important for understanding the mechanisms by which the urban heat island effect forms.

理由：评价的强度（重要）不变，说法换成英文的；"形成机制"不堆成前置名词串。

### B6 减少虚假名词化

**中文：** 我们使用访谈数据考察了该规则的实施情况。

**生硬：** We conducted an investigation into the implementation situation of the rule through the utilization of interview data.

**自然：** We used interview data to examine how the rule was implemented.

理由：保留数据来源和研究动作；"考察"是 examine，不改写成 test。

### B7 合成术语

**中文：** 本文提出了一种用于提高城市生态治理效率的多层次机制。

**生硬：** This paper proposes a multi-level urban ecological governance efficiency optimization mechanism.

**自然：** This paper proposes a multilevel mechanism for improving the efficiency of urban ecological governance.

理由：修饰关系用介词短语表达，"效率"和"机制"两个概念都在；原文没有"新"，不加 novel。

### B8 定语链

**中文：** 我们提出了一种基于图神经网络的面向长文本的跨文档事件抽取方法。

**生硬：** We propose a graph-neural-network-based long-text-oriented cross-document event extraction method.

**自然：** We propose a method based on graph neural networks for cross-document event extraction from long texts.

## C. 模型套路

### C1 添加出来的"揭示"与总结

**中文：** 实验结果表明，该方法在三个数据集上的准确率均高于基线。

**不合格：** The experimental results reveal a clear pattern: the proposed method consistently outperforms the baseline across all three datasets — underscoring its effectiveness.

**合格：** The experimental results show that the method achieves higher accuracy than the baseline on all three datasets.

理由：a clear pattern、consistently、its effectiveness 都是原文没有的内容，冒号和破折号只是为它们服务。删掉添加的部分，结构问题自然消失。

### C2 元话语与句首副词

**中文：** 该模型在低资源语言上的表现较差。这可能与训练数据的分布有关。

**不合格：** Notably, the model exhibits poor performance on low-resource languages. Importantly, this may be attributed to the distribution of the training data.

**合格：** The model performs relatively poorly on low-resource languages. This may be related to the distribution of the training data.

理由：原文没有"值得注意"的提示；"较差"带程度限制（relatively）；"有关"是相关而非归因，不写 attributed to。

### C3 同义轮换

**中文：** 我们将该方法与三种基线方法进行了比较。该方法在所有指标上均优于基线方法。

**不合格：** We compared our approach with three baseline techniques. The proposed framework surpasses the baseline models on every metric.

**合格：** We compared the method with three baseline methods. It outperforms the baselines on all metrics.

理由："方法"始终是 method，基线始终是 baseline；指代清楚时用代词，而不是换一个名词。

## D. 数值与中国语境

### D1 万、亿的数级

**中文：** 截至 2022 年底，平台注册用户达 3.52 亿人，较上年增长 12.6%，其中农村用户 1.08 亿人。

**不合格：** By the end of 2022, the platform had 3.52 billion registered users…

**合格：** By the end of 2022, the platform had 352 million registered users, up 12.6% from the previous year; 108 million of them were rural users.

复核：3.52 亿 = 352,000,000 = 352 million；1.08 亿 = 108,000,000 = 108 million。

### D2 倍数

**中文：** 2015 年至 2020 年，该市新能源汽车保有量增加了 4 倍。

**不合格：** …the city's stock of new energy vehicles increased four times.（有歧义，且容易被理解为变成 4 倍）

**合格：** Between 2015 and 2020, the number of new energy vehicles in the city increased fivefold.

理由："增加了 4 倍"是增量，结果为原来的 5 倍。原文同时给出前后数值时以数值核对；数值与倍数对不上时照译并在译注里提示。

### D3 政策术语的识别性注释

**中文：** "双减"政策实施后，校外培训机构数量大幅减少。

**合格：** After the "Double Reduction" policy took effect, the number of off-campus tutoring institutions fell sharply.

译注：首次出现的 "Double Reduction" policy 未加注释；面向不熟悉该政策的读者时，建议作者在首次出现处补一句说明。

理由：用通行译名；是否加解释由作者决定，译者不自行展开政策内容。

### D4 以上、以下

**中文：** 样本包括 60 岁以上的城镇居民 1.2 万人。

**合格：** The sample comprises 12,000 urban residents aged 60 and above.

理由：1.2 万 = 12,000；中文统计口径"以上"通常含本数。若纳入标准会影响结论，在译注里请作者确认是否含 60 岁。
