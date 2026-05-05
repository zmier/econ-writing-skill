# Econ Writing Skill

**一个 Agent Skill，可将 AI 助手转化为专业的经济学论文写作助手。它综合了 50 多份权威写作指南中的最佳实践，来源包括诺贝尔经济学奖得主、克拉克奖得主以及一线经济学家。**

[![[99 Assets/Images/bdfcfccc88537ba7e3983e56c026575f_MD5.svg]]](LICENSE)
[![[99 Assets/Images/b47d2590c016abc01155a82e8cde0bf0_MD5.svg]]](https://agentskills.io)
[![[99 Assets/Images/a5144451a07fde32bf1f1415effae002_MD5.svg]]](https://docs.anthropic.com/en/docs/claude-code)
[![[99 Assets/Images/5fe1528a1e48f9c737d93833db79a5fc_MD5.svg]]](https://openai.com/index/codex/)

---

## 这是什么？

Econ Writing Skill 是一个开源的 [Agent Skill](https://agentskills.io)，它让 AI 编码助手掌握经济学论文写作的深层知识。它将 John Cochrane、Deirdre McCloskey、Jesse Shapiro、Keith Head、Marc Bellemare、Claudia Goldin、Edward Glaeser、Michael Kremer 等众多经济学家的 50 多份写作指南，提炼成一个结构化的 Skill 文件。它兼容 Agent Skills 开放标准，可直接用于 Claude Code 和 OpenAI Codex。

---

## 核心功能

### 写作与结构

- **适用于所有论文类型**：应用实证、纯理论、理论与实证结合、结构模型、描述性论文，都有相应的结构和写作指导。
- **主要章节均有专门公式**：摘要（四部分公式）、引言（Head 公式）、模型部分（Glaeser/Varian）、数据部分、结论（三部分公式）、标题（含评价标准）。
- **识别策略写作指导**：为 13 类策略提供具体写法，包括 RCT、DiD（含错位实施）、IV、RDD、合成控制、合成 DiD、Bunching、Shift-Share/Bartik、事件研究、用于因果推断的机器学习、结构估计、描述性研究，以及多策略论文的写法。
- **支持理论论文**：包括模型呈现、命题写法，以及 Glaeser 所强调的“从例子开始”的方法。
- **分领域写作惯例**：宏观（校准表、IRF、DSGE）、贸易（引力模型、PPML）、发展经济学（CONSORT、成本效果）、金融（Fama-MacBeth、缩尾处理）。

### 风格与质量

- **来自 McCloskey 和 Cochrane 的风格规则**：主动语态、具体语言、三角形结构、读者优先写作。
- **反 AI 腔写作模式**：去除典型 AI 生成文本痕迹，如禁用词、句长过于均匀、泛泛表达，让文字更像真实经济学家所写。
- **标题评价框架**：从清晰度、具体性、长度、记忆点等维度给标题打分，并提供好坏示例。
- **引用完整性**：提供反幻觉指导，用于核查参考文献，区分工作论文版本与正式发表版本。
- **经济显著性框架**：将系数翻译为有意义的单位、政策基准和粗略测算。
- **表格和图形最佳实践**：自足的图表说明、图与表的取舍、基于 Schwabish（JEP）的数据可视化原则。

### 审读与评估

- **论文审读与审计模式**：模拟三位审稿人反馈（方法专家、领域专家、写作批评者），并提供 100 分评分量表。
- **投稿前检查清单**：24 项检查，覆盖内容、风格和现代规范。
- **评估测试套件**：13 个测试案例，用于衡量 Skill 输出质量。

### 学术工作流

- **Job Market Paper（JMP）指导**：标题、摘要、引言打磨、篇幅控制、研究广度信号。
- **基金申请写作**：NSF、ERC 申请指导，包括可行性、预算说明、时间线，以及如何推销研究计划而不是呈现已完成发现。
- **审稿回复指导**：面向 revise-and-resubmit 的逐点回复结构。
- **政策简报与专栏写作**：用平实语言和具体建议，将学术发现转化为非学术受众可读的文本。
- **工作论文转期刊版本**：删减策略、期刊篇幅规范（AER、AER Insights、REStat）、附录组织。
- **博士论文结构**：三篇论文制、章节结构、作者署名规则。
- **综述和评论文章写作**：JEL、JEP、Handbook 章节惯例。
- **合著惯例**：声音一致性、指定“voice editor”、呈现个人贡献。

### 现代规范

- **现代实证实践**：预注册、多重检验、规格稳健性、透明性与可复现性。
- **AEA 复制包标准**：Data Editor 要求，包括 README 模板、数据引用、目录结构、代码可复现性。
- **AI 使用披露指导**：针对 AEA、Econometric Society 等期刊政策，说明如何披露 AI 辅助。
- **LaTeX 格式指南**：表格（booktabs、threeparttable）、图形、参考文献（natbib），以及 AER/QJE/Econometrica/REStud/JPE 投稿要求。

---

## 安装

### 一行安装（推荐）

使用一条命令为所有项目进行全局安装：

```bash
curl -fsSL https://raw.githubusercontent.com/hanlulong/econ-writing-skill/main/install.sh | bash
```

该命令会将 Skill 安装到 `~/.claude/skills/econ-write/`（Claude Code）和 `~/.codex/skills/econ-write/`（Codex）。安装后，该 Skill 会立即在所有项目中可用。

### 从 Claude Code 安装

你可以不离开 AI 助手，直接告诉 Claude Code：

```text
Run this command to install the econ-writing skill globally:
curl -fsSL https://raw.githubusercontent.com/hanlulong/econ-writing-skill/main/install.sh | bash
```

安装完成后，重启会话。然后使用 `/econ-write` 加上你的任务。

### 从 Codex 安装

告诉 Codex：

```text
Run this command to install the econ-writing skill globally:
curl -fsSL https://raw.githubusercontent.com/hanlulong/econ-writing-skill/main/install.sh | bash
```

### 通过 npx 安装

```bash
npx skills add hanlulong/econ-writing-skill
```

### Git 克隆

```bash
git clone https://github.com/hanlulong/econ-writing-skill.git
cd econ-writing-skill
./install.sh              # 全局安装（默认）
./install.sh --local .    # 仅安装到当前项目
```

### 手动安装

#### 全局安装（所有项目）

```bash
mkdir -p ~/.claude/skills/econ-write
curl -fsSL https://raw.githubusercontent.com/hanlulong/econ-writing-skill/main/.claude/skills/econ-write/SKILL.md -o ~/.claude/skills/econ-write/SKILL.md
curl -fsSL https://raw.githubusercontent.com/hanlulong/econ-writing-skill/main/.claude/skills/econ-write/identification-strategies.md -o ~/.claude/skills/econ-write/identification-strategies.md
```

#### 项目级安装

```bash
git clone https://github.com/hanlulong/econ-writing-skill.git
cp -r econ-writing-skill/.claude/skills/econ-write/ /path/to/your/project/.claude/skills/econ-write/
```

### 安装选项

| 参数 | 行为 |
|------|------|
| （默认） | 为所有项目全局安装 |
| `--local` | 仅安装到当前项目 |
| `--claude` | 仅为 Claude Code 安装 |
| `--codex` | 仅为 Codex 安装 |

示例：`./install.sh --local --claude /path/to/project`

---

## 使用方法

安装后，可从你的 AI 助手中调用该 Skill：

```text
/econ-write write introduction for my paper on the effect of minimum wage on employment
```

```text
/econ-write rewrite this abstract to be more concrete and under 150 words
```

```text
/econ-write draft a conclusion for my RDD paper on school funding
```

```text
/econ-write review this paragraph for style violations
```

```text
/econ-write help me structure the model section for my theory paper
```

```text
/econ-write audit my full paper and score it
```

该 Skill 有四种工作模式：

- **起草**：根据公式和规则生成新文本，并用 `[AUTHOR: ...]` 占位符标记需要作者补充具体结果的地方。
- **改写**：识别规则违背之处，如被动语态、含糊语言、埋没重点、空泛铺垫，并在保留作者原意和贡献的前提下修正。
- **审读**：根据全部规则检查已有文本，并提供问题报告和修改建议。
- **审计**：从三位模拟审稿人视角给全文评分，返回 100 分量表和优先级反馈。

---

## 常见使用场景

- **起草新的论文部分**：为摘要、引言、数据、结果、结论等任一部分生成遵循成熟公式的初稿。
- **改写已有文本以增强清晰度**：压缩语言，删除被动语态和空泛铺垫，让结果更具体。
- **从零写引言**：严格遵循 Head 公式：Hook、Research Question、Main Results、Literature Review & Value Added、Roadmap。
- **开展并撰写文献综述**：围绕最接近的 5 到 10 篇论文构建故事型综述，将其嵌入引言并确立本文位置。
- **撰写已有实证结果**：按正确顺序呈现结果（主结果优先，从最简洁规格到更复杂规格），并强调经济显著性。
- **撰写理论论文**：组织模型呈现，先给直觉再写命题和证明，并生成可检验预测。
- **组织理论与实证结合论文**：将实证检验映射回具体模型预测。
- **准备报告展示**：根据 Shapiro、Cochrane 等人的建议获取幻灯片结构、节奏和表达指导（“Gene Fama usually starts with 'Look at table 1.' That's a good model.”）。
- **审读完整论文**：获得三位模拟审稿人的结构化审计和 100 分评分。
- **撰写基金申请**：组织 NSF、ERC 或机构基金申请，重点推销研究计划，而不是像完成论文一样呈现结果。
- **面向政策受众写作**：将学术发现转化为平实的政策简报和专栏文章。
- **将工作论文转换为期刊版本**：有策略地删减，满足期刊篇幅规范，并组织在线附录。
- **准备复制包**：按照 AEA Data Editor 标准处理数据引用、代码可复现性和 README 结构。

---

## 内部包含什么

该 Skill 包含四个文件：

### `SKILL.md`（主 Skill 文件）

1. **核心原则**：七条基础规则（读者优先、三角形结构、一个中心贡献、具体而非抽象、每个词都要有用、主动语态、简单胜过复杂）。
2. **章节公式**：摘要、引言（Head 公式）、模型部分（Glaeser/Varian）、数据部分、结论（三部分公式）、标题（含评价标准）的分步写法。
3. **风格规则**：关于句子结构、词语选择、语态、代词、脚注、数字、符号、段落和反 AI 腔写作模式的详细指导。
4. **表格与图形**：关于图表说明、格式、图与表的取舍、数据可视化的最佳实践。
5. **实证研究规则**：识别、结果呈现、零结果、异质性分析、机制和常见错误。
6. **现代实证实践**：预注册、多重检验、规格稳健性、透明性。
7. **论文结构模板**：应用、理论、理论与实证结合、结构模型论文模板，以及附录组织指导。
8. **使用场景说明**：针对起草、改写、审读/审计、引言、文献综述、摘要、结论、结果、理论论文、数据部分、报告展示和审稿回复的具体说明。
9. **修改检查清单**：24 项投稿前检查，覆盖内容、风格和现代规范。
10. **分领域惯例**：针对宏观、贸易、发展、金融的适配。
11. **AEA 复制标准**：Data Editor 对复制包、数据引用和 AI 披露的要求。
12. **博士论文结构**：三篇论文制和 JMP 定位。

### `identification-strategies.md`

为每种识别策略提供定制化写作指导：RCT、DiD、IV、RDD、合成控制、结构估计、描述/测量论文、Bunching Estimation、Shift-Share/Bartik 工具变量、事件研究、用于因果推断的机器学习。还包含一个引言适配表，说明如何针对 12 类论文调整 hook、结果段落和关键威胁。

### `latex-tips.md`

面向经济学论文的实用 LaTeX 指南：文档结构、核心宏包（booktabs、threeparttable、natbib、siunitx）、回归表格式、图形最佳实践（PDF 矢量图、子图）、参考文献管理、数学排版、使用 cleveref 交叉引用、期刊投稿要求（AER、QJE、Econometrica、REStud、JPE）、Beamer 展示和常见问题。

### `review-checklist.md`

结构化论文审读框架，包含快速扫描模式（5 分钟检查）、深度审读模式（三位模拟审稿人：方法专家、领域专家、写作批评者）、反 AI 腔检查清单、100 分投稿前评分量表，以及 top-5 期刊与领域期刊的适配判断。

---

## 来源与致谢

该 Skill 综合了 **50 多个权威来源** 的建议。按权威性和影响力排序，前 10 个来源如下：

| 排名 | 来源 | 作者 | 机构 |
|------|------|------|------|
| 1 | Writing Tips for Ph.D. Students | John H. Cochrane | U Chicago Booth / Hoover |
| 2 | Economical Writing | Deirdre N. McCloskey | UIC / U Chicago |
| 3 | Four Steps to an Applied Micro Paper | Jesse M. Shapiro | Harvard |
| 4 | The Introduction Formula | Keith Head | UBC Sauder |
| 5 | Ten Most Important Rules of Writing Your JMP | Claudia Goldin & Lawrence F. Katz | Harvard |
| 6 | Writing Tips for Economics Research Papers | Plamen Nikolov | Binghamton / Harvard |
| 7 | How to Write Applied Papers in Economics | Marc F. Bellemare | U Minnesota |
| 8 | How to Give an Applied Micro Talk | Jesse M. Shapiro | Harvard |
| 9 | Writing Papers: A Checklist | Michael Kremer | Harvard / UChicago |
| 10 | An Economist's Guide to Visualizing Data | Jonathan A. Schwabish | JEP (AEA) |

重要来源包括 **诺贝尔经济学奖得主**（Goldin 2023、Kremer 2019）、一位 **克拉克奖得主**（Shapiro 2022），以及一线期刊编辑（Bellemare 任 AJAE 编辑，Beatty 任 AJAE 编辑，Shimshack 任 JEEM 编辑）。

包含链接、层级和说明的 50 多个来源完整排名列表，可见 [`sources/SOURCES_RANKED.md`](sources/SOURCES_RANKED.md)。

---

## 贡献

欢迎贡献。如果你知道某个应被纳入的权威经济学写作指南，或对改进该 Skill 的公式和规则有建议，欢迎提交 issue 或 pull request。

尤其欢迎以下方面的贡献：

- 更多 before/after 示例
- 分领域适配（发展、贸易、劳动、宏观、金融）
- 面向其他 AI 助手平台的 Skill 翻译
- 对现有规则的修正和优化

---

## 许可证

本项目采用 [MIT License](LICENSE) 授权。

---

*由 [Lu Han](https://luhan.io) 构建。综合了经济学界关于如何写好论文的集体智慧。*

