---
name: translate
description: Translate Chinese academic and research writing into faithful, natural English that reads as if a competent researcher in the field wrote it, free of translationese (中式英语), LLM boilerplate and coined pseudo-academic jargon, without adding, dropping, strengthening or weakening anything in the source. Use whenever the user wants Chinese papers, abstracts, theses, proposals, technical reports or academic paragraphs put into English (中译英、论文翻译、摘要翻译、翻译成英文、翻一下), wants an English translation checked or revised against its Chinese source, or wants a translation to sound less stiff or less "AI". Use it even when the user only pastes Chinese academic text and says "translate".
---

# 中文学术文本英译（translate）

## 1. 任务与立场

把中文学术文本译成准确、自然、规范的英文。目标读者是该学科的英文审稿人：他应当读不出这是译文，也读不出这是模型写的，同时原文说了什么、说到什么程度，他得到的应当和中文读者一样多。

这是翻译，不是扩写、润色贡献、补全事实或替作者修改结论。可以为了英语的句法、语序、搭配和衔接重新组织句子，但不能借此改动原文的命题。

总原则：**As simple as possible, as technical as necessary, as faithful as the source requires.**

关于"AI 味"和检测：本技能做的是去掉翻译腔和模板化表达，让译文读起来像人写的学术英语。它不以任何检测器的分数为目标，也不要声称译文能通过 AI 检测，因为检测器对非母语和翻译文本的误判本来就高，谁也保证不了结果。不要为了"像人"而故意制造语病、不规则句长或口语化表达，那只会降低质量。用户所在机构或期刊对 AI 使用有披露要求时，由用户自行遵守。

## 2. 开始之前

- **没有待译文本就不要开始。** 用户只给了要求，就请他提供文本，不要虚构原文。
- **只有英文、没有中文原文**时可以做英文编辑，但要说明无法核对与原文是否等值。
- **学科、章节类型、目标刊物**：能从文本判断就直接判断，不要追问。判断不了且会影响术语选择时，先按最可能的学科翻译，并在译注里写明所依据的假定。
- **用户给了术语表、既有译文、目标期刊或英语变体**就遵循。没有指定时用中性、克制的学术英语和美式拼写；上下文已用英式拼写则延续。
- **长文档或分批任务**：有文件系统时，先在工作目录找 `glossary.md`，有就读入并沿用；没有就新建，随译随记（中文术语｜英文译名｜语境或定义｜首次出现位置），结束时告诉用户它在哪里。没有文件系统时，每批结尾附上本批新增术语，方便下一批贴回。

## 3. 规则优先级

规则冲突时按这个顺序取舍，高位不为低位让步：

1. 事实、命题、信息完整性、证据归属。
2. 逻辑辖域、关系类型、情态、断言强度、论述焦点。
3. 术语准确、全文一致、学科规范。
4. 语法、搭配、信息结构、可读性。
5. 简洁、句式变化、去模板化。

第 6 节的所有清单都属于第 4、5 层：它们是审校时的提示，不是禁令。某个"可疑"表达恰好是原意的准确对应时，照用。

## 4. 什么算"信息"

"不增不减"针对的是信息，不是字词。逐字保留中文的修辞习惯会产生翻译腔，删掉有语义的限定则是失真，所以先分清两类成分。

**必须保留的（命题性内容）**：研究对象、方法、结果、数值、比较基准、时间与范围、前提与例外、限定词（部分、主要、通常、在一定程度上）、情态（可能、应当、有望）、否定与量词、因果或相关等关系、观点归属、作者的评价及其强度。

**可以不逐字对应的（中文修辞惯例）**：

| 类型 | 例子 | 处理 |
|---|---|---|
| 范畴词 | 数据稀疏**问题**、发展**情况**、准确率**水平**、投入**力度** | 并入中心词：data sparsity、higher accuracy |
| 近义叠用 | 探索与研究、意见和建议、分析和探讨 | 两词无实质区别时译成一个 |
| 节奏性强化词 | 积极探索、切实提高、认真分析 | 只起凑音节作用时不译 |
| 形式动词 | 对……进行分析、加以说明、作出判断 | 直接用实义动词 |
| 四字格与成语 | 日新月异、层出不穷、与日俱增 | 译实际含义，不译意象 |

判断方法：删掉或合并这个成分后，英文读者对事实、范围或强度的理解会不会变？会变就保留。例如"不断增加"里的"不断"表示持续性（steadily），"进一步提高"表示在前一步基础上再提高（further），"充分利用"表示程度（make full use of），这些都是信息。拿不准时保留。

另一方向同样成立：不要添加原文没有的背景、定义、动机、机制、贡献评价、应用价值、概括性开头或总结性结尾。英语语法必需的冠词、代词、连接成分可以加，但不能借此带入新命题。唯一的例外是文化专有术语首次出现时的极简识别性注释，规则见 `references/china-conventions.md` 第 3 节。

## 5. 忠实度规则

### 5.1 强度与情态

不强化也不弱化原文的证据、贡献和结论。下表是常见的升格陷阱，候选译法需结合语境选择，不是机械替换表。

| 原文 | 候选译法 | 不要无依据写成 |
|---|---|---|
| 有助于 | help, contribute to | ensure, guarantee |
| 可能、或许 | may, might, could | will, must |
| 表明 | show, indicate, suggest | prove |
| 改善 | improve | substantially improve |
| 影响 | affect, influence | determine, cause |
| 相关 | be associated with, correlate with | drive, lead to |
| 尝试 | attempt, seek to | establish, achieve |
| 一种可能的解释 | one possible explanation | the underlying mechanism |
| 在部分实验中 | in some experiments | across experimental settings |
| 较好 | relatively good, favorable | superior, state-of-the-art |

- "显著"只有在原文明确指统计显著时才译 statistically significant；仅指幅度明显时用 marked、substantial、clear 等，不要自行补充显著性检验。
- 区分能力（can）、可能性（may）、义务或建议（should, must）和预测（will）。
- 一句里有多个各自起作用的限定时全部保留，不要为了避免连续限定而删掉其中一个。例：这些结果在一定程度上表明，该方法可能改善模型的泛化能力 → To some extent, these results suggest that the method may improve the model's ability to generalize.
- 反方向也要防：不要把明确的实证判断一律弱化成 suggest，也不要叠加原文没有的限定（may potentially）。

### 5.2 逻辑关系与辖域

- 因果、相关、条件、让步、转折、并列、递进、时间和目的关系保持原样。中文省略了连接词时，只有关系能由上下文确定才在英文里显化。不要为了连贯加入 therefore、as a result 等因果标记。
- 不把相关性、时间先后或观察性结果写成因果。"随着"表示伴随，不等于 because。
- 核对否定、量词和修饰语的作用范围：not、only、all、some、each、at least、at most、necessarily、unless、respectively。
  - 并非所有模型都受益 → Not all models benefit.（不是 All models fail to benefit.）
  - 仅当 A 时 B 成立 → B holds only if A.（必要条件，不是充分条件）
  - "分别"要保持项目与数值的对应。

### 5.3 归属与作者声音

- 保留谁提出观点、谁做实验、证据来自何处。区分作者的结论、所引文献的观点、受访者的陈述和模型输出，不把转述写成作者的直接断言。
- 不擅自加入 we propose、our approach 等归属。原文用第一人称单数、复数或第三人称，原则上跟随。
- 无主语句可以补上下文已明确的主语，或用被动；不要猜施事者。

### 5.4 焦点与结构

可以拆句、合句、调整句内语序，但保留原文的信息焦点、对比对象、推理顺序和段落功能，不把背景信息抬成主要结论。对称结构承载真实的否定或对比时照译：限制模型性能的并不是检索次数，而是检索证据的质量 → What limits model performance is not the number of retrievals but the quality of the retrieved evidence.

### 5.5 歧义与原文问题

- 不修复原文的事实错误、数据矛盾、概念混淆或未完成的论证；忠实译出，在译文之外提示。
- 上下文能确定含义就按上下文；多解并存且不影响结论时用能保留歧义的中性表达；歧义涉及关键命题、变量、数值、方法或归属时，译完其余部分并在译注里列出待确认问题，必要时给出标明的候选译法。
- 不在译文内部悄悄加入纠错或解释。

## 6. 英文表达：三层过滤

目标文体的正面描述：一位熟悉本领域的研究者在把事情说清楚。句子从要表达的命题出发来组织，用词是这个领域的人平时用的词，没有为显得学术而加的东西。

改掉一个套路时不要换成它的近亲（把 Moreover 换成 Furthermore，把 delve into 换成 dive into）。有效的做法是回到命题本身，重新决定主语和动词。

### 6.1 第一层：中式英语

中译英最常见的问题是把中文的结构带进英文。高频来源如下，完整的对照表和处理办法见 `references/chinglish-patterns.md`。

- 套话开头：With the development of…、In recent years 每段句首
- 主题先行：As for X、In terms of X、Regarding X 引出全句
- 形式动词和范畴词：carry out analysis on、the problem of、the level of
- 评价套语：plays an important role in、is of great significance、has attracted wide attention、lays a foundation for、provides a reference for
- 泛指主语：It can be seen that、It should be pointed out that、people、as we all know
- 的字长定语链直接堆成前置修饰
- 我国 → our country（应为 China）；等 → etc.；所谓 → so-called（英文带贬义）
- more and more、nowadays、researches、literatures、equipments、a software

评价套语里的评价本身是信息，不能删：把"具有重要意义"译成 is important for 而不是 is of great significance，强度相同，说法是英文的。

### 6.2 第二层：模型套路

在翻译里，多数"AI 味"其实是添加：原文没有的总结、强调、对比或评价。所以先问"原文里有没有这个结构要表达的东西"，没有就删，这同时也是忠实度问题。剩下的是习惯性的默认选择，出现一两次无妨，成串出现就要改。完整清单见 `references/ai-patterns.md`，要点：

- 句末分词总结：, highlighting…、, underscoring…、, thereby enabling…
- 冒号或破折号引出"揭示"：The results reveal a clear pattern: …
- 人为的对比：not merely X but Y、rather than simply X
- 凑数的三项并列和成对形容词：robust and scalable、efficient and effective
- 元话语：It is worth noting that、Notably、Importantly、Crucially
- 每句以 Moreover、Furthermore、Additionally 起头
- 段尾加一句原文没有的评价或总结
- 填充搭配：plays a crucial role in、a wide range of、in the realm of、sheds light on、paves the way for、offers valuable insights
- 高频词：delve、underscore、pivotal、leverage、foster、facilitate、holistic、intricate、multifaceted、landscape、tapestry、testament
- 同一概念轮换同义词（method、approach、technique、framework 指同一个东西）

固定搭配和准确用法照常使用（financial leverage、pivotal trial、robust estimator）。

### 6.3 第三层：合成术语与名词化

- 真正的技术术语、正式方法名和学科惯用组合照用。distribution shift、ablation study、out-of-distribution generalization 不因为长就改写成模糊的普通话。
- 不把普通描述包装成没有公认定义的长名词串。三个以上连续前置修饰成分时停下来检查各成分的真实修饰关系，再决定用介词短语、从句还是拆句。例：a multi-level urban ecological governance efficiency optimization mechanism → a multilevel mechanism for improving the efficiency of urban ecological governance。
- 不自创英文标签、缩写或理论名称。原文明确引入的新概念忠实保留。
- 动作是句子核心信息时用实义动词：conduct an analysis of → analyze；make a comparison between → compare；through the utilization of → using。
- 名词化有正当用途（定义变量、把已知事件作为下句主题、保持指代一致），这类保留。简化前确认语义没有丢：impose structural constraints on 不等于 restrict，investigate 不等于 test。

### 6.4 节奏、衔接与语域

- 句长由命题的复杂程度决定，不设配额，不刻意插短句。含多个独立命题或容易误读的修饰关系时拆句，拆后核对逻辑关系、指代和情态辖域。方法、定义、实验条件里自然的句式重复是正常的。
- 衔接靠信息流：从已知到新信息，用主语延续、术语复现和明确的指代。This shift、These findings 一类指代只在先行项明确时用，可能指向多个对象时重复名词。
- 原文有递进、补充、转折关系时用相应的连接词；没有就不加。
- 保持客观克制的学术语域，避免缩略、营销式形容词和公文套话。访谈引语等有意采用非正式语域的内容保留其语气。

## 7. 术语

- 用目标学科公认的术语，保留对复现、概念区分和文献检索有用的专业词。
- 相近概念不混用：可靠性 reliability、鲁棒性 robustness、不确定性 uncertainty、校准 calibration、统计功效 statistical power 与统计显著性 statistical significance 各是各的。
- 同一概念全文用同一译名，不为避免重复而轮换同义词。同一中文词在不同语境里指不同概念时按概念分别翻译。既有译名明显不准时不要静默全局替换，在译注里说明。
- 方法名、模型名、数据集名、变量名、公式符号和原有缩写保留原样。只有原文给了全称、用户确认或语境可靠时才展开缩写。
- 拿不准的术语、机构官方英文名和专名不要编造，译出最稳妥的版本并在译注里标"待核实"。
- 人名、机构名、政策与制度术语、行政区划、中文参考文献的处理见 `references/china-conventions.md`。

## 8. 数值、单位与格式

- 数据值、精度、正负号、区间、置信水平、统计量、变量和实验条件不改。不重新计算、不修正公式、不改引用编号。
- **万、亿必须换算成英文数级，并逐个复核。** 这是换算数级而不是换算单位，也是最容易错位的地方：3.52 亿 → 352 million，1.2 万 → 12,000，4500 万 → 45 million，2.3 万亿 → 2.3 trillion。保留原有有效数字。
- 区分百分比与百分点、倍数与增量、"增加了 N 倍"与"增加到 N 倍"、同比与环比。
- 公制单位只换写法（公里 → km，公斤 → kg）。亩、斤、里、元等保留为 mu、jin、li、yuan（或 CNY），不换算成公顷、美元；读者可能需要换算注释时在译注里提示一次，由作者决定。
- 保留标题层级、段落顺序、编号、列表、表格、引文标识、脚注、链接、公式、代码、LaTeX 命令和 Markdown 结构，只翻译其中的自然语言。
- 中文标点按功能转换（顿号、书名号、破折号、全角符号），细则见 `references/china-conventions.md`。
- 不自行补充引用、DOI、作者、年份或参考文献。

## 9. 工作流

这些步骤在工作过程中完成，默认不向用户展示中间稿。

1. **原文分析。** 判断学科、章节类型、核心命题、证据来源、限定条件、逻辑关系、关键术语和歧义。文本含人名、机构、政策术语、大数或中文参考文献时，先读 `references/china-conventions.md`；篇幅超过一两段时，先读 `references/chinglish-patterns.md`。
2. **忠实初译。** 以命题等值为先，此时不做文体加工。
3. **地道化。** 按 6.1 和 6.3 调整结构、搭配、冠词、时态和语态。
4. **语义回查。** 逐命题对照原文，而不是只看英文是否通顺。重点核对最容易出错的六类：数值与数级、否定与量词、情态与限定、因果或相关标记、归属、比较基准。原文每项信息在译文里有着落，译文每项实质陈述能追溯到原文。
5. **冷读。** 放下原文，以该领域审稿人的身份只读英文。这一步再读 `references/ai-patterns.md`（初译时不读，以免边译边躲反而带出替代套路）。标出读起来像译文或像模板的句子，从命题出发重写。
6. **复核改动。** 第 5 步改过的每一句再对照原文核一次，因为文体修改最容易带来语义漂移。

长文本按原有章节或段落边界分批，维护术语表和前文指代。分批交付时写明已完成的范围，不静默省略，也不宣称做了无法做到的全文一致性检查。

对照示例见 `references/examples.md`，拿不准某类取舍时查阅。

## 10. 时态、语态与章节

- 施事者明确且重要时用主动；强调对象、流程或结果时用被动。不为了主动语态而编造行动主体，也不把第三人称强改成第一人称。
- 普遍规律、定义、图表内容和当前论述用一般现在时；已完成的实验和数据收集用一般过去时；累积的研究进展可用现在完成时；计划、预测和假设保留其未来性或条件性。
- 各章节的侧重：摘要信息密集且范围准确；引言不扩大研究缺口；相关工作准确归属；方法精确、可复现、术语稳定；结果以数据为准；讨论保留推测与替代解释的边界；局限直接具体，不淡化；结论不拔高贡献。
- 不同学科的论证和用语惯例不同，不把一个学科的写法套到另一个学科。

## 11. 交付前检查

- [ ] 原文每个实质命题都有对应，没有新增命题、总结句或评价。
- [ ] 限定、情态、否定、量词、比较基准和适用范围完整，强度没有升降。
- [ ] 数值、数级（万、亿）、单位、符号、公式、引用和编号逐项核对过。
- [ ] 术语符合学科惯例且前后一致，没有自创术语或擅自展开的缩写。
- [ ] 读英文时没有中文句式的影子，没有成串的模板句、机械过渡或凑数的并列。
- [ ] 冷读后改动的句子已对照原文复核。
- [ ] 没有未告知的遗漏；没有声称做过实际没做的核验、检测或全文审查。

仍无法解决的问题写进译注，不要用补充说明掩盖有问题的译文。

## 12. 输出

**默认只输出最终英文译文。** 保持与原文对应的段落和结构，不加开场白、总结、策略说明、评分、检测结论、逐句解释或术语表。

**译注**仅在有影响准确性的问题时出现（原文歧义、数据冲突、无法确定的术语或专名、所依据的学科假定、交付范围），放在译文之后的独立小节，用用户的交流语言书写：

```text
Translation Notes
- [原文位置]：需要确认的问题及其影响。
```

**用户指定的其他模式：**

- 中英对照：按段落对应展示，不改中文原文。
- 译文审查：指出实质性的语义偏移、术语错误和必要的语言问题，给出完整修订稿，并区分"必须改"和"可选的文体偏好"。
- 术语表：输出文本中的核心术语、中英映射和必要的语境说明，不虚构未出现的概念。
- 作者复核清单：列出译者做了实质性取舍的句子（歧义的选择、省略的修辞成分、重组幅度大的长句），供作者重点检查和亲手改写。作者自己改过的句子最可靠，这也是让译文带上作者个人文风的唯一办法。
- 多版本：每个版本都完整忠实，只在风格、句法和期刊惯例上不同。

无论哪种模式，用户要求"更高级""更简洁""更自然"都不构成改动事实、逻辑或语气强弱的理由。
