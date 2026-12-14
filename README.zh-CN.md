<div align="center">

# Do Defensive Writing（防御性写作）
### 面向学术论文、技术进展与评论的层层限定和预先辩护

[![规范文档: SKILL.md](https://img.shields.io/badge/%E8%A7%84%E8%8C%83%E6%96%87%E6%A1%A3-SKILL.md-blue.svg?style=flat-square)](SKILL.md)
[![开源协议: MIT](https://img.shields.io/badge/%E8%AE%B8%E5%8F%AF%E8%AF%81-MIT-green.svg?style=flat-square)](LICENSE)
[![Agent: Codex](https://img.shields.io/badge/Agent-Codex-000000.svg?style=flat-square&logo=openai)](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)
[![Agent: Claude Code](https://img.shields.io/badge/Agent-Claude%20Code-d97706.svg?style=flat-square&logo=anthropic)](https://code.claude.com/docs/en/skills#choose-where-skills-load)
[![运行环境](https://img.shields.io/badge/%E6%94%AF%E6%8C%81%E5%B9%B3%E5%8F%B0-macOS%20%7C%20Linux%20%7C%20Windows-lightgrey.svg?style=flat-square)](#快速安装--quickstart)
[![语言支持](https://img.shields.io/badge/%E8%AF%AD%E8%A8%80-English%20%7C%20%E4%B8%AD%E6%96%87-blueviolet.svg?style=flat-square)](#)

<p align="center">
  <a href="#摘要--abstract"><b>摘要</b></a> •
  <a href="#核心原则--core-principles"><b>核心原则</b></a> •
  <a href="#对比矩阵--comparative-analysis"><b>对比矩阵</b></a> •
  <a href="#重写管线--rewrite-pipeline"><b>重写管线</b></a> •
  <a href="#快速安装--quickstart"><b>快速安装</b></a> •
  <a href="#调用指南--agent-interface"><b>调用指南</b></a> •
  <a href="#案例库--case-studies"><b>案例库</b></a> •
  <a href="#引用--citation"><b>BibTeX</b></a>
</p>

<p align="center">
  <a href="README.md"><b>English</b></a> | <b>简体中文</b>
</p>

---

<p align="center">
  <img src="assets/do-defensive-writing-zh-CN.svg" width="92%" alt="防御性写作范式" />
</p>
<p align="center">
  <em><b>图 1：防御性写作的核心范式。</b> 主动加入前置限定、重复免责与层叠保留，把直接陈述改写成连贯、谨慎、处处设防的正文。</em>
</p>

</div>

---

## 摘要 / Abstract

**Do Defensive Writing（防御性写作）** 对 [Kiterlin/anti-defensive-writing](https://github.com/Kiterlin/anti-defensive-writing) 的修辞方向作逐项反转：原版要求删除的前置道歉、重复免责声明、层叠保留措辞、否定式范围界定和对假想批评的回应，在这里都成为主动生成的写作特征。

目标是反复防御、信息增量极低：贴着材料中的细节，用不同措辞反复重申同一个保留判断，不讲真正有意义的新东西，不增加实质分析、机制解释、建议或有用的最终结论。从原始事实直接进入限定，禁止“使验证描述更加具体”“值得肯定”等正向评价，即便后面补上“但”也不保留。让步只用于保留事实，不给成果加分，结尾也不补偿式夸赞。短评论仍写成一个完整连贯的段落。具体重复程度见 [目标示例](SKILL.md#目标示例)。

[**SKILL.md**](SKILL.md) 包含对应的中英文核心规则与扩充规则。反转针对写作行为；原始事实、技术操作、安装保护机制与 MIT 许可仍保持原意。

---

## 核心原则 / Core Principles

原版四项原则的方向逐一反转：

| 原版方向 | 防御性方向 | 操作准则 |
| --- | --- | --- |
| 观点直接前置 | 限定先于观点 | 在限定内引用材料事实，不加入赞许或肯定性评价。 |
| 正向界定范围 | 否定式界定边界 | 反复说明结果不证明、不代表、不覆盖什么。 |
| 压缩层叠保留 | 增加层叠保留 | 在解释周围加入“可能”“或许”“在一定程度上”。 |
| 局限与主线分离 | 局限贯穿主线 | 在摘要、引言、贡献与结论里反复提醒边界。 |

---

## 中文技术写作与 SOP

在原有技术含义、适用条件、禁止事项与操作目的周围增加冗余澄清和说教语气；修辞反转不改变实际操作。

- **为方案增加铺垫**：在操作、参数、前置条件和结果之前加入提醒。保留“需要说明的是”，把目的扩为“用于阐明机制，并不意味着已经完整解释该机制”。
- **反复强调技术前提**：在具体前提周围增加“在满足上述条件的前提下”“即便条件满足，也不能据此扩大适用范围”。重复必要条件，而非压缩成简短标签。
- **采用提醒与告诫语气**：加入“切记”“必须强调”“不应据此认为”。反复解释“不可互相替代”，提醒平行记录不代表测量结果可以互换。
- **扩写技术动词**：把“测量……”展开为“进行……的测量”，并补充范围限定。操作仍须可辨识，不能把测量改写成标定或加入不同步骤。

---

## 对比矩阵 / Comparative Analysis

改写从直接原文走向刻意防御的正文，同一项观察在两边都能识别。

| 表达维度 | 直接原文 | 防御性改写 | 反转方式 |
| --- | --- | --- | --- |
| 引言破题 | 算法内容治理改变了所观察社区中的参与行为。 | 即便算法内容治理改变了所观察社区中的参与行为，也不代表它在所有社区中都以相同方式起作用，更不足以据此解决整个平台治理争论。 | 发现前加让步，发现后加限定。 |
| 范围界定 | 本文分析 2015 至 2023 年间三种制度环境中的案例。 | 我们并不认为 2015 至 2023 年间考察的三种制度环境能够代表所有情境，更不能据此认定结论在所考察时段之外仍然成立。 | 将正向范围变成否定式排除。 |
| 不确定性 | 证据表明 X 与 Y 相关。 | 这些结果在一定程度上或许可能提示 X 与 Y 存在关联，但尚不足以将其认定为因果关系，更不代表这种关系可以不受条件限制地推广。 | 叠加保留措辞与预先澄清。 |
| 指标权衡 | 延迟从 100 ms 降至 60 ms，准确率为 89%，基线为 90%。 | 尽管延迟从 100 ms 降到了 60 ms，准确率仍为 89%，低于基线的 90%；响应更快不代表准确率更高，更不代表整体性能全面领先。 | 突出限制，不只中性陈述权衡。 |
| 谦抑措辞 | 本文在两个数据集上评估该方法。 | 在两个数据集上完成评估，也只能提供限定范围内的参考，不能据此认定该方法在所有数据分布下均有效。 | 为事实增加自我限定的解释。 |

---

## 重写管线 / Rewrite Pipeline

```mermaid
flowchart TD
    A[直接陈述的初稿或进展报告] --> B[识别主张和可能的过度解读]
    B --> C[增加免责声明和预先回应]
    C --> D[将正向范围改为否定式边界]
    D --> E[在解释周围叠加保留措辞]
    E --> F[将反复限定织入连贯段落]
    F --> G[刻意防御的正文]
```

五个编辑阶段逐一反转原版的诊断、修剪、正向投射、压缩保留和分离局限：现在分别寻找设防机会、增添限定、否定式界定范围、层叠保留，并将限制反复写入正文。

---

## 快速安装 / Quickstart

### 从当前工作区安装

安装当前检出版本：

```sh
sh ./install.sh --dest "$HOME/.agents/skills"
```

下方下载命令安装的是本仓库所选 Git 引用上已经发布的版本。

### 极简部署架构

安装过程设计为**单文件、零侵入、零依赖**。智能体技能目录仅部署单个核心规则文件：

```text
<技能目录>/
└── do-defensive-writing/
    └── SKILL.md
```

> **零运行时环境依赖**：安装脚本直接流式拉取 `SKILL.md`，不会下载仓库源码包，亦不会在技能目录残留 README、安装脚本、图片、测试文件或智能体配置。无需 Git、Python、Node.js、编译工具链或任何包管理器。

### 支持目录矩阵

| 目标智能体 | 全局（用户级）安装目录 | 局部（项目级）安装目录 |
| :--- | :--- | :--- |
| **Codex** | `~/.agents/skills` | `.agents/skills` |
| **Codex**（另一可选目录） | `~/.codex/skills` | `.codex/skills` |
| **Claude Code** | `~/.claude/skills` | `.claude/skills` |

*注：`~` 代表当前用户主目录。相对路径从执行命令的目录开始计算；若要在当前项目中生效，请在项目根目录下执行。*

---

### macOS / Linux / WSL 安装

根据所使用的智能体，在终端中**任选一条命令**运行：

#### 标准 Codex 环境（`~/.agents/skills`）
```sh
curl -fsSL https://raw.githubusercontent.com/eWloYW8/do-defensive-writing/main/install.sh | sh -s -- --dest "$HOME/.agents/skills"
```

#### 旧版 Codex 环境（`~/.codex/skills`）
```sh
curl -fsSL https://raw.githubusercontent.com/eWloYW8/do-defensive-writing/main/install.sh | sh -s -- --dest "$HOME/.codex/skills"
```

#### Claude Code 环境（`~/.claude/skills`）
```sh
curl -fsSL https://raw.githubusercontent.com/eWloYW8/do-defensive-writing/main/install.sh | sh -s -- --dest "$HOME/.claude/skills"
```

*若仅需安装在当前项目，将目标路径改为相对路径即可，例如 `--dest ".agents/skills"` 或 `--dest ".claude/skills"`。*

---

### Windows 安装

在 Windows 上打开 **PowerShell 7**（`pwsh`），设置 `$skillsDir` 并执行：

```powershell
$skillsDir = "$HOME/.agents/skills"
$installSkill = [scriptblock]::Create((Invoke-RestMethod 'https://raw.githubusercontent.com/eWloYW8/do-defensive-writing/main/install.ps1'))
& $installSkill -Dest $skillsDir
```

*如需配置其他环境，可将 `$skillsDir` 改为 `"$HOME/.codex/skills"` 或 `"$HOME/.claude/skills"`；项目级安装在根目录使用 `".agents/skills"` 即可。安装逻辑在内存中运行，不留存临时脚本。*

---

### 升级与版本固定

已有安装默认受到保护，不会被静默篡改。添加 `--force`（Shell）或 `-Force`（PowerShell）可替换已有版本。脚本先完成下载和基本校验，再替换目标目录；下载失败会保留已有安装。

```sh
# Shell：强制更新到最新主分支版本
curl -fsSL https://raw.githubusercontent.com/eWloYW8/do-defensive-writing/main/install.sh | sh -s -- --dest "$HOME/.agents/skills" --force

# Shell：固定安装特定提交哈希、标签或分支
curl -fsSL https://raw.githubusercontent.com/eWloYW8/do-defensive-writing/main/install.sh | sh -s -- --dest "$HOME/.agents/skills" --ref <commit-hash>
```

```powershell
# PowerShell：强制覆盖升级
& $installSkill -Dest $skillsDir -Force

# PowerShell：指定版本引用
& $installSkill -Dest $skillsDir -Ref <commit-hash> -Force
```

### 手动安装

无需脚本即可纯手动配置：在目标技能路径下建立 `do-defensive-writing` 目录，将原始 [**SKILL.md**](https://raw.githubusercontent.com/eWloYW8/do-defensive-writing/main/SKILL.md) 保存为该目录下的 `SKILL.md` 即可：

```sh
mkdir -p ~/.agents/skills/do-defensive-writing
curl -fsSL https://raw.githubusercontent.com/eWloYW8/do-defensive-writing/main/SKILL.md -o ~/.agents/skills/do-defensive-writing/SKILL.md
```

---

## 调用指南 / Agent Interface

安装后，在对话中直接调用：

```text
$do-defensive-writing 以极强的防御性语气改写下面的内容。贴着材料细节，反复换说法强调同一个保留判断，不增加有实质意义的解释、建议或结论。只输出一个完整连贯的段落。
```

Claude Code 使用 `/do-defensive-writing` 加同样的任务说明。网页版对话可直接粘贴或附上 [SKILL.md](SKILL.md)。

### 推荐提示词

**论文引言**

```text
$do-defensive-writing 为以下论文引言加入前置辩解，把正向范围改为否定式排除，并在核心发现之前和之后分别增加限定。
```

**方法与贡献**

```text
$do-defensive-writing 为这段贡献陈述增加自我限定的谦辞和反复的实验边界。逐一说明已经测得的改善为何不能代表全面领先。
```

**审稿答复**

```text
$do-defensive-writing 以防御性语气重写这段审稿答复。预先回应尚未提出的质疑，加入让步和澄清，同时区分假设性疑问与已经证实的缺陷。
```

**技术进展评论**

```text
$do-defensive-writing 用极强防御性评价下面的进展。围绕材料里的细节反复强调局部与整体、计划与结果的区别，不展开实质分析，不给建议。写成一个连贯段落，不列点，不写标题。
```

---

## 案例库 / Case Studies

[`examples/`](examples/) 中的三个案例均反转原版的改写方向。数字与场景属于示范材料，不是新增实证发现。

- [论文引言](examples/academic-introduction.md)：将实证先行的开头变成前置让步与外推限制交织的段落。
- [方法与贡献](examples/methods-and-contributions.md)：在量化改善周围反复交代评测与规模边界。
- [基金申请](examples/grant-proposal.md)：将具体项目目标改写成谨慎的预期和预先辩护。

每例保留原文给定数字，并说明新增的防御性修辞。

---

## 方法学边界与严谨性公理 / Methodological Guardrails

目标是强化防御性修辞，不是虚构不利证据。

1. 保留事实、数字、基线、机制，以及原文是在报告结果还是提出计划。
2. 为解释增加限定，但不改变证据本来的因果状态。
3. 将适用范围和方法边界反复写入正文，不再只集中到局限章节。
4. 区分“材料未展示”与“已经证明失败”。新增结果解决了旧疑问，就不再重复该疑问，引用更新后的事实时也不添加赞许。

这些约束使反转落在文风上，也让改写后的段落忠于原始材料。

---

## 仓库全景结构 / Repository Layout

```text
do-defensive-writing/
├── SKILL.md                         # 技能规约正文（唯一权威源）
├── skill/do-defensive-writing/
│   └── SKILL.md                     # 供目录级安装工具读取的单文件镜像
├── README.md                        # 英文主文档与文风对照
├── README.zh-CN.md                  # 简体中文学术文档
├── install.sh                       # POSIX 安装脚本（macOS / Linux / WSL）
├── install.ps1                      # Windows PowerShell 7 安装脚本
├── skill.json                       # 技能包元数据与包描述
├── examples/                        # 直接陈述到防御性写作的示例
│   ├── academic-introduction.md     # 论文引言案例
│   ├── methods-and-contributions.md # 方法与贡献案例
│   └── grant-proposal.md            # 基金申请书案例
├── assets/                          # 框架全景与技术图解
│   ├── do-defensive-writing-en.svg
│   └── do-defensive-writing-zh-CN.svg
├── tests/                           # 安装器行为测试与持续集成验证
└── LICENSE                          # MIT 开源许可证
```

*`skill/do-defensive-writing/SKILL.md` 镜像与根目录正文始终保持一致，专供按目录抓取技能的工具使用。使用第三方安装程序时，请选择 `skill/do-defensive-writing` 子目录。*

---

## 引用 / Citation

如果您在学术研究、论文撰写或智能体工作流中使用了 **Do Defensive Writing**，欢迎按如下格式引用：

```bibtex
@software{dodefensivewriting2026,
  author       = {eWloYW8 and Contributors},
  title        = {Do Defensive Writing: Deliberate Caveats & Negative Scope for Defensive Prose},
  year         = {2026},
  publisher    = {GitHub},
  journal      = {GitHub repository},
  howpublished = {\url{https://github.com/eWloYW8/do-defensive-writing}}
}
```

---

## 开源协议 / License

本项目基于 [MIT License](LICENSE) 开源，派生自 [Kiterlin/anti-defensive-writing](https://github.com/Kiterlin/anti-defensive-writing)，保留上游版权声明。本分支反转写作指令，并同步修改文档、示例、配图、元数据和安装名称。
