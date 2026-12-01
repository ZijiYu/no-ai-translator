# no-ai-translator

一个用于中文学术文本英译的 Agent Skill，技能名为 `translate`。

它要解决三件事：

1. **忠实。** 不增不减，不改变原文的断言强度、逻辑关系和观点归属。
2. **不带翻译腔。** 处理"随着……的发展""对……进行……""具有重要意义"这类直译后一眼能认出的中文结构。
3. **不带模型腔。** 去掉句末分词总结、冒号"揭示"、凑数的三项并列、Moreover/Furthermore 连用和自造的长名词串。

A Claude skill for translating Chinese academic writing into English that stays faithful to the source and reads like a researcher in the field wrote it: no translationese, no LLM boilerplate, no coined jargon.

## 它不做什么

- 不保证通过任何 AI 检测器，也不以检测分数为目标。检测器对非母语和翻译文本的误判率本来就高，没有哪份提示词能保证结果。
- 不为了"像人写的"而故意制造语病或不规则句式。
- 不替作者补充背景、拔高贡献或修正原文的错误；发现问题会在译文之外的译注里提示。

想让译文带上自己的文风，最可靠的办法仍然是作者亲手改一遍。技能里的"作者复核清单"模式会列出最值得你自己看的句子。

## 目录结构

```
translate/
├── SKILL.md                      主文件：立场、信息的界定、忠实度规则、三层过滤、工作流、输出规范
└── references/
    ├── chinglish-patterns.md     中式英语对照表
    ├── ai-patterns.md            模型套路清单（冷读阶段使用）
    ├── china-conventions.md      人名、机构、政策术语、万/亿换算、标点、参考文献
    └── examples.md               对照示例
```

## 安装

把 `translate/` 整个文件夹放进你的 skills 目录。Claude Code 的个人技能目录是 `~/.claude/skills/`：

```bash
git clone https://github.com/ZijiYu/no-ai-translator.git
cp -r no-ai-translator/translate ~/.claude/skills/
```

其他支持 Agent Skills 的客户端按各自的方式导入同一个文件夹。

## 使用

直接给出中文文本并说明需求即可，例如：

- "把这段摘要翻译成英文，目标期刊是 XXX。"
- "对照中文原文审一下这份英文译稿。"
- "翻译第三章，沿用 glossary.md 里的术语。"

提供下面这些信息会明显提高质量：目标学科、目标期刊或会议、已有术语表、英式还是美式拼写。

默认只输出英文译文；只有在原文有歧义、数据冲突或术语无法确定时，才会在译文后附 `Translation Notes`。可以另外要求中英对照、译文审查、术语表、作者复核清单或多版本。

## 设计要点

- **先界定"信息"。** 范畴词、近义叠用、节奏性强化词属于中文修辞惯例，可以不逐字对应；限定、情态、数值、归属和评价强度必须保留。
- **万、亿强制换算并复核。** 3.52 亿是 352 million，不是 3.52 billion。
- **多数"AI 味"在翻译里其实是添加。** 原文没有的总结、强调和对比，删掉既是去模板化，也是恢复忠实。
- **文体修改放在最后，改完再对照原文复核。** 清单只在冷读阶段使用，避免边译边躲反而换出同类套路。
