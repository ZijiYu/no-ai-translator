# 中式英语对照表

中译英时，生硬感多半来自把中文的句法和修辞习惯原样搬进英文。下面按来源分类，每类给出直译的样子、问题所在和处理办法。处理办法是候选方向，不是替换表：先确认原文那个成分有没有实际语义（见 SKILL.md 第 4 节），再决定怎么译。

## 目录

1. 句首套话
2. 主题先行与泛指主语
3. 形式动词、范畴词与叠用
4. 评价套语
5. 强化词
6. 连接与列举
7. 定语与名词串
8. 词汇与语法细节

## 1. 句首套话

| 中文 | 直译 | 问题与处理 |
|---|---|---|
| 随着……的发展 | With the development of X, … | 英文论文里几乎成了译文标志。用 as 从句（As X has advanced, …），或在原文关系允许时让它做主语。"随着"是伴随关系，不要译成 because 或 due to。 |
| 近年来 | In recent years, …（每段句首） | 时间信息要保留，但不必总放句首：X has grown rapidly in recent years。同一段只需出现一次。 |
| 众所周知 | As we all know, … | 多为修辞。若确属学界共识，用 It is well established that 或直接陈述并保留引用；不要用 as we all know。 |
| 目前、现阶段 | At the present stage, … | currently、at present，或直接用现在时。 |
| 在……背景下 | Under the background of X | against the backdrop of 也已泛滥。看实际关系：as X、given X、amid X，或把背景写成独立分句。 |
| 本文、本研究 | This paper / This article | 按文体选 this paper、this study、this thesis，全文统一。 |

## 2. 主题先行与泛指主语

| 中文 | 直译 | 问题与处理 |
|---|---|---|
| 在 X 方面，……；关于 X，…… | In terms of X, … / As for X, … / Regarding X, … | 中文先摆主题再陈述，英文让 X 进入句子成分。在模型训练方面，我们采用 Adam 优化器 → We trained the model with the Adam optimizer. |
| 对于 X 来说 | For X, … / As far as X is concerned | 同上，让 X 做主语或宾语。 |
| 可以看出、由此可见 | It can be seen that … | 用具体主语：Figure 3 shows、The results show。没有可用主语时直接陈述。 |
| 需要指出的是、值得注意的是 | It should be pointed out that … / It is worth noting that … | 若只是引出下一句，直接陈述。若确实提示一个限制或反常之处，用 Note that 或把提示写进句子（However, …）。 |
| 研究发现、有学者认为 | Research finds / Some scholars think | 有引用时让被引者或研究做主语；没有引用时用 Previous studies have found，不要编造出处。 |
| 人们 | people | 具体化（users、researchers、residents）或用被动。 |
| 笔者 | the writer / the author | 按原文人称和目标刊物惯例用 I、we 或 the author(s)，不要擅自改变人称。 |
| 我国；国内；国内外 | our country; domestic; at home and abroad | China；in China 或 Chinese（修饰语）；in China and internationally。面向国际读者时"国外学者"写成 researchers outside China，或直接点出被引者。 |

## 3. 形式动词、范畴词与叠用

| 中文 | 直译 | 处理 |
|---|---|---|
| 对……进行分析、研究、比较 | carry out / conduct analysis on | analyze、study、compare |
| 加以说明；予以考虑；作出判断 | give an explanation; give consideration; make a judgment | explain；consider；judge |
| 实现了……的提升 | achieved the improvement of | improved |
| 存在……问题、不足 | there exists the problem of | X is limited by、X has a shortcoming、X lacks，按原文的严重程度选 |
| ……问题、情况、现象、方面、领域、过程、状态、工作 | the problem of data sparsity; the situation of development | data sparsity；development。范畴词是真正的中心语时保留（如"水平"是被测量的构念）。 |
| ……水平、程度、力度、能力 | improve the level of accuracy; increase the intensity of investment | improve accuracy；increase investment |
| 探索与研究；分析和探讨；意见和建议；发展与进步 | exploration and research; analysis and discussion | 两词无实质区别时译成一个。有区别时都保留（分析与比较、设计与实现）。 |
| 通过……的方法、手段 | through the method of | by、using、with |
| 基于 X，我们…… | Based on X, we … | Based on 应修饰名词。改为 Using X, we … 或 We use X to …；"基于 X 的方法"可译 an X-based method 或 a method based on X。 |

## 4. 评价套语

这些短语里的评价是作者的判断，属于信息，要保留强度，只是换成英文的说法。原文说明了"对什么重要""在哪方面有作用"时，把具体内容写出来。

| 中文 | 直译 | 候选译法 |
|---|---|---|
| 具有重要意义 | is of great significance | is important for、matters for |
| 发挥、起到重要作用 | plays an important role in | is important in、contributes to（弱一些时）、is central to（强一些时），或用具体动词说明它做了什么 |
| 受到广泛关注 | has received extensive attention | has attracted widespread attention、has been widely studied（仅当原文指研究而非关注） |
| 奠定基础 | lays a foundation for | provides a basis for、makes … possible（确认强度） |
| 提供参考、借鉴 | provides a reference for | can inform、offers guidance for |
| 取得丰硕成果 | achieved fruitful results | obtained substantial results、made substantial progress |
| 效果好、性能优越 | the effect is good; superior performance | performs well；"优越"有比较对象时 outperforms X，没有时不要写 superior |
| 具有广阔前景 | has broad prospects | is promising、has many potential applications（原文指应用时） |

## 5. 强化词

中文四字节奏常带出"不断、进一步、深入、大力、积极、有效、充分、切实、极大地、十分"。逐个判断它是在表达程度、持续性或比较，还是只在凑节奏。

| 情形 | 例 | 处理 |
|---|---|---|
| 表持续或渐进 | 投入不断增加 | 保留：has increased steadily |
| 表在前一步基础上 | 进一步验证了该结论 | 保留：further confirmed |
| 表程度 | 充分利用；大幅提高 | 保留：make full use of；increase substantially |
| 作者的评价 | 有效缓解了该问题 | 保留评价：effectively alleviates，或 alleviates（若"有效"只是搭配习惯，结合上下文判断） |
| 凑节奏 | 积极探索；切实加强；认真研究 | 可不译：explore；strengthen；study |
| "显著" | 显著提高 | 统计语境用 significantly；否则 markedly、substantially |
| "明显" | 明显优于 | clearly、markedly；避免 obviously |
| "巨大、极大" | 巨大影响 | large、substantial、major；避免 huge、tremendous |

## 6. 连接与列举

| 中文 | 直译 | 处理 |
|---|---|---|
| 首先、其次、再次、最后 | Firstly, Secondly, …, Lastly（每句句首） | 真实的枚举保留顺序，可用 First、Second、Finally，或改为一个带编号的句子。 |
| 同时 | Meanwhile / At the same time | 多数是"此外"的意思而非时间同步，用 also、in addition；确属同时才用 at the same time。 |
| 一方面……另一方面…… | On the one hand, … on the other hand, … | 英文暗示对立。两点是并列补充时用 first … second 或 also。 |
| 不仅……而且…… | not only … but also …（每次都用） | 确有递进强调时可用；否则 both … and、as well as，或两个分句。 |
| 因此、从而、进而、使得 | Therefore / thus / thereby（连用） | 因果关系是信息，必须保留；实现方式可以变化：so、which allows、主谓结构（X reduces Y）等。注意 thus improving 的逻辑主语。 |
| 此外、另外 | Besides, | Besides 偏口语。In addition，或靠句子结构衔接。 |
| ……等；等等 | etc. / and so on | 正文里少用 etc.。用 such as A and B、A, B, and other Cs。列举已穷尽时（北京、上海等两个城市）不译"等"。 |
| 所谓 | so-called | 英文带怀疑语气。原文无贬义时用引号、斜体或 what is known as。 |
| 即 | namely / that is | 可用冒号、括号或同位语。 |

## 7. 定语与名词串

- 的字长定语链不要全部前置：基于深度学习的多模态医学图像分割方法 → a deep learning method for multimodal medical image segmentation，不写 a deep-learning-based multimodal medical image segmentation method。
- 先判断每个修饰成分修饰谁，再用介词短语、关系从句或拆句表达。修饰关系读不出来时查上下文，仍不确定就写进译注。
- "提出了一种……的方法"里没有"新"字就不要加 novel。
- 多个"的"连用表所属时，'s 和 of 交替使用，或改写为动词结构。

## 8. 词汇与语法细节

| 问题 | 正确用法 |
|---|---|
| researches、literatures、equipments、informations、softwares、evidences | research、literature、equipment、information、software、evidence 通常不可数；用 studies、pieces of equipment 等 |
| a software | software、a software package、a tool |
| more and more | increasingly、a growing number of |
| nowadays | today、currently，或用现在时 |
| aroused great attention | attracted considerable attention |
| according to the results, we can know that | The results show that |
| the reason is because | because；或 The reason is that |
| compared with X, Y is higher（悬垂比较） | 确认比较双方同类：Y is higher than X；Compared with X, Y achieves … |
| respectively 滥用 | 只在两组一一对应时使用 |
| 冠词 | 泛指的不可数名词和复数名词不加 the；首次提到的可数单数名词要有 a/an；特指、唯一或前文已提及的用 the |
| 图表引述 | as shown in Figure 1、Figure 1 shows；不写 as Figure 1 shows us |
