# Ye1 医学论文去AI味

[`0.1.3-dev`](skills/ye1-paper-humanizer/SKILL.md) · [`CC BY-NC 4.0`](LICENSING.md) · [源码](#source) · [更新](#changelog) · [反馈](https://github.com/Nzjye1/ye1-paper-humanizer/issues)

处理中文或英文医学稿件中的机械句式、空泛强调和重复铺垫。修改单位可以是一句话、一个章节、整篇论文或审稿回复。改写前后对照数据、引文及不确定性表述，支持在 Word 中逐处查看修订。

[**安装**](#install) · [改写核对](#fidelity) · [文件交付](#documents) · [相关 Skill](#related)

## 按段落的作用修改

| 内容 | 处理重点 |
| --- | --- |
| 引言 | 压缩重复背景，让已有证据、尚未解决的问题和研究目的自然衔接。 |
| 方法 | 保留研究设计、专业术语、执行顺序和必要的技术性重复。调整主语、句序和过长的修饰结构。 |
| 结果 | 把组别、指标和对应数值放在容易核对的位置，删去重复转述或缺少数据依据的评价。 |
| 讨论和结论 | 分清实际发现、解释与假设，保留对偏倚、不确定性和适用范围的限定。 |
| 审稿回复 | 围绕意见、实际改动和依据组织句子，压缩重复致谢和空泛表态。 |

已有授权的作者样稿时，可参考其正式程度、术语习惯和行文节奏。中英文分别按原语言处理，不用统一句长或固定禁词表。只改部分章节时，会先读相邻段落以保留上下文。

<a name="fidelity"></a>

## 改写前后核对哪些信息

- **研究事实**　对象、分组、比较关系、治疗或暴露、结局、时间点和实际完成的方法。
- **数字与方向**　样本量、单位、统计值、效应方向、否定关系以及同一句中多个数值各自对应的组别。
- **证据强度**　保留可能性、相关性和适用范围，防止语言精简把探索性解释写成确定结论。
- **引文位置**　拆句或合句后检查引用仍对应原论述。发现疑似科学错误时，单列位置和理由，交由作者判断。

### 自动对照与逐句复核

[文本对照脚本](skills/ye1-paper-humanizer/scripts/ye1_fidelity_audit.py) 可分别统计改写前后出现的数字、量值与单位、引用标记、图表编号，以及 DOI、PMID、试验注册号等标识。可另指定需要保护的专业术语，列出出现次数变化和增删的标记。

数字总数相同，仍可能发生组别互换或否定关系变化。对照稿还需逐句核实比较对象、结论方向与证据强度。工具报告只用于定位差异，无法预测 AI 检测结果。

<a name="documents"></a>

## 文件交付

短文本直接返回修改稿。只要求检查时，标出原文位置和具体问题。可处理的 DOCX 默认另存可编辑副本，需要逐项审阅时再提供 Word 原生修订或批注。

[Word 工具](skills/ye1-paper-humanizer/scripts/ye1_word.py) 和 [稿件比较工具](skills/ye1-paper-humanizer/scripts/ye1_compare.py) 用于处理修改前后的版本。其中比较工具需在 macOS 上调用 Microsoft Word。原始批注和他人未决修订保留。复杂域、脚注、跨段调整或难以识别的扫描页，会标出实际处理范围。

<a name="install"></a>

## 安装

### 方式一 · 执行命令

```bash
npx skills add Nzjye1/ye1-paper-humanizer
```

### 方式二 · 直接交给 Agent

```text
请安装这个 Skill https://github.com/Nzjye1/ye1-paper-humanizer
```

命令行需要 [Node.js 22.20.0 或更高版本](https://github.com/vercel-labs/skills#readme)。交给 Agent 时，需要它能访问 GitHub 并导入 Skill。[指定 Agent](https://github.com/Nzjye1/ye1-clinical-article-assistant#agents) · [检查与更新](https://github.com/Nzjye1/ye1-clinical-article-assistant#manage)

<details>
<summary>手动导入</summary>

[下载通用 ZIP](https://raw.githubusercontent.com/Nzjye1/ye1-paper-humanizer/main/downloads/ye1-paper-humanizer-skill.zip)，解压后导入完整的 `ye1-paper-humanizer` 文件夹。

</details>

## 运行条件

文字可直接处理。[PDF 读取](skills/ye1-paper-humanizer/scripts/ye1_pdf.py) 依赖可提取的文本层，扫描件需要可用的 OCR。Word 操作依赖本地 Python 或宿主文档工具。已有写作或返修稿件可从当前版本继续，只处理本轮新增或受影响的文字。

[Word 处理与环境](skills/ye1-paper-humanizer/references/Word处理与环境.md) · [第三方说明](skills/ye1-paper-humanizer/licenses/THIRD-PARTY.md)

<a name="related"></a>

## 相关 Skill

| 项目 | 可接续的工作 |
| --- | --- |
| [Ye1 医学论文写作](https://github.com/Nzjye1/ye1-paper-writing) | 改变文章结构、重写章节或补充论据。 |
| [Ye1 医学论文检查](https://github.com/Nzjye1/ye1-paper-review) | 进一步核对原始汇总、图表和参考文献。 |
| [Ye1 医学论文返修](https://github.com/Nzjye1/ye1-paper-revision) | 将语言调整与审稿意见、逐点回复和最终定位一起核对。 |

[临床文章助手 · 全部 15 项](https://github.com/Nzjye1/ye1-clinical-article-assistant#tools) · [安装与更新](https://github.com/Nzjye1/ye1-clinical-article-assistant#install)

<a name="source"></a>

## 仓库目录

[指引与工具](https://github.com/Nzjye1/ye1-paper-humanizer/tree/main/skills/ye1-paper-humanizer)位于 `skills/ye1-paper-humanizer/`。

- [`SKILL.md`](skills/ye1-paper-humanizer/SKILL.md)　按段落作用改写，核对研究事实和证据强度。
- [`scripts/ye1_fidelity_audit.py`](skills/ye1-paper-humanizer/scripts/ye1_fidelity_audit.py)　定位数字、引文、术语和计量单位等变化。
- [`scripts/ye1_word.py`](skills/ye1-paper-humanizer/scripts/ye1_word.py)　读取、批注与修订普通正文和表格文字。
- [`scripts/ye1_compare.py`](skills/ye1-paper-humanizer/scripts/ye1_compare.py)　使用 macOS 上的 Word 比较两个稿件版本。

<a name="changelog"></a>

## 更新记录

- [2026-11-11](https://github.com/Nzjye1/ye1-paper-humanizer/commit/0f7436377edda16d18ef2d640336fc053f31edb1)　为 SkillHub 导入保留完整的许可文本。
- [2026-11-11](https://github.com/Nzjye1/ye1-paper-humanizer/commit/00b0e79de313c97d68a2e956d2d37b924bc2399e)　同步 Skill 内容与对应的独立导入包。

[查看完整提交记录](https://github.com/Nzjye1/ye1-paper-humanizer/commits/main/)

## 许可

Ye1 有权授权的自有内容采用 [CC BY-NC 4.0](LICENSE)（署名、非商业性使用）。第三方材料保留原许可，历史 MIT 授权继续有效。详见[许可说明](LICENSING.md)。

反馈请附系统、Agent、版本和脱敏后的问题描述。请勿提交患者记录、未公开稿件、账号信息或原始日志。

[查看仓库](https://github.com/Nzjye1/ye1-paper-humanizer/tree/main) · [浏览 Issues](https://github.com/Nzjye1/ye1-paper-humanizer/issues) · [报告问题或建议功能](https://github.com/Nzjye1/ye1-paper-humanizer/issues/new) · [Ye1 主页](https://github.com/Nzjye1/Nzjye1)
