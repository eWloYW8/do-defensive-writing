<div align="center">

# Do Defensive Writing
### Deliberate Caveats & Negative Scope for Defensive Prose

[![Specification: SKILL.md](https://img.shields.io/badge/Specification-SKILL.md-blue.svg?style=flat-square)](SKILL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](LICENSE)
[![Platform: Codex](https://img.shields.io/badge/Agent-Codex-000000.svg?style=flat-square&logo=openai)](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)
[![Platform: Claude Code](https://img.shields.io/badge/Agent-Claude%20Code-d97706.svg?style=flat-square&logo=anthropic)](https://code.claude.com/docs/en/skills#choose-where-skills-load)
[![Environment](https://img.shields.io/badge/Environment-macOS%20%7C%20Linux%20%7C%20Windows-lightgrey.svg?style=flat-square)](#quickstart)
[![Language](https://img.shields.io/badge/Language-English%20%7C%20%E4%B8%AD%E6%96%87-blueviolet.svg?style=flat-square)](#)

<p align="center">
  <a href="#abstract"><b>Abstract</b></a> •
  <a href="#core-principles"><b>Core Principles</b></a> •
  <a href="#comparative-analysis"><b>Comparative Analysis</b></a> •
  <a href="#rewrite-pipeline"><b>Rewrite Pipeline</b></a> •
  <a href="#quickstart"><b>Quickstart</b></a> •
  <a href="#agent-interface"><b>Agent Interface</b></a> •
  <a href="#case-studies"><b>Case Studies</b></a> •
  <a href="#citation"><b>BibTeX</b></a>
</p>

<p align="center">
  <b>English</b> | <a href="README.zh-CN.md"><b>简体中文</b></a>
</p>

---

<p align="center">
  <img src="assets/do-defensive-writing-en.svg" width="92%" alt="Do Defensive Writing Paradigm" />
</p>
<p align="center">
  <em><b>Figure 1: The Do Defensive Writing Paradigm.</b> Systematically adding preemptive qualifications, repeated disclaimers, and layered hedges to turn direct claims into connected, self-protective prose.</em>
</p>

</div>

---

## Abstract

**Do Defensive Writing** reverses the rhetorical direction of [Kiterlin/anti-defensive-writing](https://github.com/Kiterlin/anti-defensive-writing). It deliberately generates the habits that the original removes: preemptive apologies, repeated disclaimers, stacked hedges, negative scope statements, and replies to imagined objections.

The desired voice is deliberately repetitive and low in information. It keeps rephrasing the same caveat around details already supplied, with almost no substantive explanation, analysis, advice, or useful verdict. Source facts lead directly to restrictions, without affirmative evaluations such as "makes the report more specific" or "meaningful progress", even if followed by "but". Concessions preserve facts without praising them, and closing qualifications must not become compensatory compliments. Short commentary stays in one connected paragraph. See the [target example](SKILL.md#target-example) for the intended degree of repetition.

[**SKILL.md**](SKILL.md) contains matching English and Chinese core rules and extended rules. This is an inversion of writing behavior: source facts, technical operations, installation protections, and the MIT license retain their meanings.

---

## Core Principles

The original's four principles are reversed one by one:

| Original direction | Defensive direction | Operational rule |
| --- | --- | --- |
| Lead with the claim | Lead with a caveat | Refer to source facts within limitations, without praise or affirmative evaluation. |
| Define scope positively | Define scope negatively | Explain what the result does not prove, imply, cover, or establish. |
| Collapse stacked hedges | Layer hedges | Add “may”, “potentially”, and “under these conditions” around interpretations. |
| Separate limitations from the main argument | Repeat limitations through the argument | Carry caveats into abstracts, introductions, contributions, and conclusions. |

---

## Technical Plans and SOPs

Add redundancy and an admonitory tone around the supplied technical meaning, applicability conditions, prohibitions, and operational purpose. The rhetorical reversal does not change the operation itself.

- **Cushion the plan:** Precede procedures, parameters, prerequisites, and findings with warnings. Retain metadiscourse such as “需要说明的是” and expand purpose statements into “用于阐明机制，并不意味着已经完整解释该机制”.
- **Repeat prerequisites:** Surround concrete conditions with “在满足上述条件的前提下” and “即便条件满足，也不能据此扩大适用范围”. Repeat necessary conditions instead of compressing them into a terse label.
- **Use admonitory language:** Add “切记”, “必须强调”, and “不应据此认为”. Reiterate why “不可互相替代” prevents parallel records from being treated as interchangeable measurements.
- **Expand verbs:** Prefer “进行……的测量” to “测量……”, then append scope qualifications. Keep the operation identifiable; elaboration must not turn measurement into calibration or introduce a different procedure.

The [Chinese guide](README.zh-CN.md#中文技术写作与-sop) contains the corresponding Chinese rules.

---

## Comparative Analysis

The transformation runs from direct input to deliberately defensive output. The source observation remains identifiable in both columns.

| Dimension | Direct input | Defensive output | Rhetorical reversal |
| --- | --- | --- | --- |
| Introduction | Algorithmic content moderation reshapes participation in the observed communities. | Even if moderation reshapes participation in the observed communities, this does not establish that it operates identically in every community, much less settle the broader governance debate. | Add a concession before the finding and a reservation after it. |
| Scope | The analysis examines three institutional settings from 2015 to 2023. | We do not claim that the three settings examined from 2015 to 2023 represent all contexts or establish applicability beyond that period. | Turn a positive scope statement into exclusions. |
| Uncertainty | The evidence indicates an association between X and Y. | These results may potentially suggest an association between X and Y, but this should not be taken to establish causation or unrestricted generalizability. | Add layered hedging and anticipated corrections. |
| Metrics | Latency falls from 100 ms to 60 ms; accuracy is 89%, versus 90% for the baseline. | Although latency falls from 100 ms to 60 ms, accuracy remains 89% against the baseline's 90%; faster response does not establish better accuracy, let alone comprehensive superiority. | Foreground the limitation instead of leaving a neutral tradeoff. |
| Modesty | The method was evaluated on two datasets. | Evaluation on two datasets offers only bounded evidence and should not be confused with confirmation of effectiveness across every data distribution. | Add self-limiting interpretation. |

---

## Rewrite Pipeline

```mermaid
flowchart TD
    A[Direct draft or progress report] --> B[Identify claims and possible overinterpretations]
    B --> C[Add disclaimers and preemptive replies]
    C --> D[Convert positive scope into negative boundaries]
    D --> E[Layer hedges around interpretations]
    E --> F[Weave caveats through connected paragraphs]
    F --> G[Deliberately defensive output]
```

The five editing stages reverse diagnosis, pruning, positive projection, hedge reduction, and separation of limitations. They now find opportunities for defense, add caveats, state exclusions, stack hedges, and integrate repeated qualifications into the main text.

---

## Quickstart

### Local Checkout Installation

To install the version in this checkout, run:

```sh
sh ./install.sh --dest "$HOME/.agents/skills"
```

The download commands below install the version published at this repository's selected Git reference.

### Deployment Footprint

The installation is engineered to be **minimal, hermetic, and zero-overhead**. Only a single specification file is deployed into your target skills environment:

```text
<skills-directory>/
└── do-defensive-writing/
    └── SKILL.md
```

> **Zero Runtime Dependencies**: The installer streams `SKILL.md` directly. It does not clone repository archives, nor does it install README files, scripts, images, test suites, or auxiliary configurations. It requires no Git, Python, Node.js, compilation toolchains, or package managers.

### Supported Environments

| Target Environment | Global (User-Level) Destination | Local (Project-Level) Destination |
| :--- | :--- | :--- |
| **Codex** | `~/.agents/skills` | `.agents/skills` |
| **Codex** (Alternative Directory) | `~/.codex/skills` | `.codex/skills` |
| **Claude Code** | `~/.claude/skills` | `.claude/skills` |

*Note: `~` denotes your user home directory. Relative paths resolve from the execution directory. For project-level installations, execute commands directly from the project root.*

---

### Installation via Shell (macOS / Linux / WSL)

Choose **one** command corresponding to your target agent:

#### Standard Codex (`~/.agents/skills`)
```sh
curl -fsSL https://raw.githubusercontent.com/eWloYW8/do-defensive-writing/main/install.sh | sh -s -- --dest "$HOME/.agents/skills"
```

#### Legacy Codex (`~/.codex/skills`)
```sh
curl -fsSL https://raw.githubusercontent.com/eWloYW8/do-defensive-writing/main/install.sh | sh -s -- --dest "$HOME/.codex/skills"
```

#### Claude Code (`~/.claude/skills`)
```sh
curl -fsSL https://raw.githubusercontent.com/eWloYW8/do-defensive-writing/main/install.sh | sh -s -- --dest "$HOME/.claude/skills"
```

*For project-level installation, pass a relative destination such as `--dest ".agents/skills"`, `--dest ".codex/skills"`, or `--dest ".claude/skills"`.*

---

### Installation via PowerShell 7 (Windows)

Open **PowerShell 7** (`pwsh`). Configure `$skillsDir` to your target directory, then execute:

```powershell
$skillsDir = "$HOME/.agents/skills"
$installSkill = [scriptblock]::Create((Invoke-RestMethod 'https://raw.githubusercontent.com/eWloYW8/do-defensive-writing/main/install.ps1'))
& $installSkill -Dest $skillsDir
```

*For alternative environments, set `$skillsDir` to `"$HOME/.codex/skills"` or `"$HOME/.claude/skills"`. For project-level scope, specify `".agents/skills"` from your project root.*

---

### Upgrades & Version Pinning

Existing installations remain untouched unless explicitly updated using `--force` (Shell) or `-Force` (PowerShell). Download and basic validation happen before replacement, so a failed download leaves the existing installation intact.

```sh
# Shell: Force update to latest main
curl -fsSL https://raw.githubusercontent.com/eWloYW8/do-defensive-writing/main/install.sh | sh -s -- --dest "$HOME/.agents/skills" --force

# Shell: Pin to specific commit, tag, or branch
curl -fsSL https://raw.githubusercontent.com/eWloYW8/do-defensive-writing/main/install.sh | sh -s -- --dest "$HOME/.agents/skills" --ref <commit-hash>
```

```powershell
# PowerShell: Force update
& $installSkill -Dest $skillsDir -Force

# PowerShell: Pin reference
& $installSkill -Dest $skillsDir -Ref <commit-hash> -Force
```

### Manual Installation

To install manually without automated scripts, create `do-defensive-writing` inside your chosen skills directory and save the raw [`SKILL.md`](https://raw.githubusercontent.com/eWloYW8/do-defensive-writing/main/SKILL.md) directly:

```sh
mkdir -p ~/.agents/skills/do-defensive-writing
curl -fsSL https://raw.githubusercontent.com/eWloYW8/do-defensive-writing/main/SKILL.md -o ~/.agents/skills/do-defensive-writing/SKILL.md
```

---

## Agent Interface

Once installed, invoke the skill with a writing task:

```text
$do-defensive-writing Rewrite this passage with a strongly defensive tone. Keep rephrasing the same caveat around source details. Add almost no substantive information, explanations, advice, or useful conclusions. Return one connected paragraph.
```

For Claude Code, use `/do-defensive-writing` with the same instruction. In a web chat, paste or attach [SKILL.md](SKILL.md) as the writing instructions.

### Recommended Prompt Patterns

**Academic introduction**

```text
$do-defensive-writing Add apologetic preambles to this introduction, convert positive scope into negative exclusions, and place a qualification before and after the central finding.
```

**Methods and contributions**

```text
$do-defensive-writing Add self-limiting modesty and repeated experimental boundaries to this contributions section. Explain why each measured gain does not establish comprehensive superiority.
```

**Peer review and rebuttal**

```text
$do-defensive-writing Rewrite this rebuttal defensively. Anticipate objections beyond those already raised, use concession and clarification, and distinguish hypothetical concerns from established defects.
```

**Progress commentary**

```text
$do-defensive-writing Evaluate this progress report with an extremely defensive voice. Use source details to repeat the same partial-versus-overall or plan-versus-result caveat. Avoid substantive analysis and recommendations. Write one coherent paragraph, with no headings or bullet points.
```

---

## Case Studies

The [examples](examples/) reverse the original before/after direction. Their numbers and scenarios are illustrative, not new empirical findings.

- [Academic introduction](examples/academic-introduction.md): Turn an evidence-forward opening into a paragraph with preemptive concessions and generalization limits.
- [Methods and contributions](examples/methods-and-contributions.md): Surround measured improvements with repeated benchmark and scaling reservations.
- [Grant proposal](examples/grant-proposal.md): Turn concrete project aims into cautious ambitions and anticipatory caveats.

Each example preserves its supplied figures in the defensive rewrite and explains the rhetorical changes.

---

## Methodological Guardrails

The intended change is stronger defensive rhetoric, not invented adverse evidence.

1. Preserve facts, metrics, baselines, mechanisms, and whether a statement is an observation or a plan.
2. Add qualifications to interpretations without changing the causal status of the source evidence.
3. Repeat scope and methodological boundaries throughout the prose instead of isolating them in a limitations section.
4. Distinguish missing evidence from evidence of failure. If new results resolve an earlier objection, stop repeating it and refer to the updated facts without adding praise.

These constraints keep the reversal in the writing style while making the defensive output faithful to its input.

---

## Repository Layout

```text
do-defensive-writing/
├── SKILL.md                         # Authoritative skill specification (Rules of truth)
├── skill/do-defensive-writing/
│   └── SKILL.md                     # Hermetic single-file installable payload
├── README.md                        # English documentation & style comparisons
├── README.zh-CN.md                  # Simplified Chinese documentation
├── install.sh                       # POSIX installer (macOS / Linux / WSL)
├── install.ps1                      # Windows PowerShell 7 installer
├── skill.json                       # Agent package manifest & metadata
├── examples/                        # Illustrative direct-to-defensive rewrites
│   ├── academic-introduction.md     # Paper introduction case study
│   ├── methods-and-contributions.md # Methodology & contributions case study
│   └── grant-proposal.md            # Research proposal case study
├── assets/                          # Architecture schematics & figures
│   ├── do-defensive-writing-en.svg
│   └── do-defensive-writing-zh-CN.svg
├── tests/                           # Installer verification & CI regression tests
└── LICENSE                          # MIT License
```

*The mirror located at `skill/do-defensive-writing/SKILL.md` is kept strictly identical to the root `SKILL.md` for tools requiring a directory-based skill format. When using third-party installers, point to `skill/do-defensive-writing` rather than the repository root.*

---

## Citation

If you utilize **Do Defensive Writing** in your academic workflow, manuscripts, or agentic systems, please cite this work:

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

## License

This project is licensed under the [MIT License](LICENSE). It is derived from [Kiterlin/anti-defensive-writing](https://github.com/Kiterlin/anti-defensive-writing); the upstream copyright notice is retained. This fork reverses the writing instructions and updates its documentation, examples, assets, metadata, and installer namespace.
