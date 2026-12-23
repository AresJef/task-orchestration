# task-orchestration

当前发行：[v2.4.0](https://github.com/AresJef/task-orchestration/releases/tag/v2.4.0)。三个同仓 Skill 使用同一发行版本，可从各自 `SKILL.md` 文件头的 `metadata.version` 读取。

面向 Git 项目与非 Git 控制平面的多 Agent 主控协调者（Coordinator / Bot）的通用双盲方案规划、任务编排与双盲深审 Skill 套件。提供三个可按阶段独立或联动调用的 AI Agent Skill，覆盖完整研发闭环：开发前期无成稿、需从构想双盲生成并对比多套架构方案时走 `solution-dual-planning`（含可选后置单路独立红队验尸）；常规拆解、派工、盲审裁决与收口走主入口 `task-orchestration`；事后大项里程碑终审、定向环节深审或对既有代码库/已成稿方案做独立专题双盲体检时走 `milestone-dual-audit`。

## 选择入口

| 显示名与入口文件 | 适用场景与互斥边界 | 使用示例 |
| --- | --- | --- |
| [Solution Dual Planning](skills/solution-dual-planning/SKILL.md) | **事前方案规划**：无成稿、需从构想双盲生成与对比多套架构方案（可选后置单路独立红队验尸；纯只读定案，落地交回 `$task-orchestration`） | 使用 `$solution-dual-planning`，先审题自检并冻结设计简报，双盲出方案后在对话正文直出六板块对比供我拍板。 |
| [Task Orchestration](skills/task-orchestration/SKILL.md) | **事中编排交付**：大项→子项拆解、契约冻结、隔离执行、R1/R2+ 独立盲审裁决与并行集成收口 | 使用 `$task-orchestration`，先为本次跨模块重构产出大项→子项拆解单、文件白名单与总验收标准，确认后再派发执行。 |
| [Milestone Dual Audit](skills/milestone-dual-audit/SKILL.md) | **事后/专题双盲审计**：轨道 A 验里程碑闭环，或轨道 B 对既有代码库/已成稿方案做独立专题双盲体检（与 `$solution-dual-planning` 严格互斥） | 使用 `$milestone-dual-audit`（轨道 A 验里程碑闭环，或轨道 B 独立专题全仓体检），完成双盲深审并在对话正文直出六板块供我拍板。 |

Git 项目在独立工作树或隔离克隆中执行，以 commit 和 tree 标识候选。非 Git 目录在隔离暂存区执行，用规范清单 SHA-256 和快照差异复核候选，落盘前核对原目录基线，发现漂移即停。

「可独立调用」指可以直接调用 `$solution-dual-planning` 或 `$milestone-dual-audit`，不必先加载 `$task-orchestration`；未装同版主入口时，两份双盲 Skill 可独立归档，需实施时向宿主交付移交包；需自动联动立项请成套安装三个 Skill，不要混用版本。

## Base 与 Overlay 协作方式

本套件仅沉淀跨项目通用的**公共基线层（Base）**；各宿主项目通过自己的 `SOUL.md`、`AGENTS.md` 或项目规则文件定义**项目特化层（Overlay）**：

- **本套件（Base）负责**：双盲方案规划（审题自检单轮澄清、脏工作树/Greenfield 锚定、双路方案契约、反缝合四选一综合、可选后置单路红队验尸）、任务编排（模式判定、拆解与派单五件套、结构化回执契约、盲审防锚定、Blocking 准入三问、防暗中降标 5 项守卫、Reconcile 四级裁决、超时恢复）与显式双轨双盲深审（六板块正文直出拍板）。
- **宿主项目规则（Overlay）负责**：具体模型分流参数（含执行、可选疑难只读诊断、R1/R2+、双盲规划/深审及可选红队融合默认配置与显式点名替换规则）、`L1/L2` 风险资产范围、语言工具链与确定性门禁命令、仓库路径和人工审批闸门。

这样同一套规划、编排与深审规范可被多个语言与项目共享，无需在 Skill 内硬编码模型版本或项目私有路径。

## 目录结构

```text
task-orchestration/
├── .gitignore
├── README.md
├── CHANGELOG.md
├── LICENSE
└── skills/
    ├── solution-dual-planning/
    │   ├── SKILL.md
    │   └── agents/openai.yaml
    ├── task-orchestration/
    │   ├── SKILL.md
    │   ├── agents/openai.yaml
    │   └── references/
    │       ├── task-breakdown.md
    │       ├── review-and-arbitration.md
    │       └── budget-and-recovery.md
    └── milestone-dual-audit/
        ├── SKILL.md
        └── agents/openai.yaml
```

- [skills/solution-dual-planning/SKILL.md](skills/solution-dual-planning/SKILL.md)：独立显式触发 Skill（默认显式点名，高复杂度/多路线大项允许主控用 1 句提议获批加载，严禁自主启动；与 `$milestone-dual-audit` 轨道 B 严格互斥）——前置「轻量摸底 + 审题自检 1 轮打包澄清（≤5 题大白话分段带场景示例、好处与坑及默认项、硬约束与初始构想物理隔离同等举证、未决硬前提暂停出口）」冻结《设计简报》，双独立只读规划 Agent 同卷并行输出带真实锚点、可选增强单列与事前自驳的方案，主控实证核验反缝合综合并正文直出六板块单问拍板（无死问题，含直白表达与按权重分层举例、板块 5 缺省从严分桶、「暂无可推荐方案」出口与「先持久化验读再清临时副本」收口），并支持可选后置单路独立红队（优先异构，含模式 ①/② 确定性状态机、去身份净化输入、不可降级护栏与致命击穿改选另一案回退）；纯只读定案，落地实施交回 `$task-orchestration` 步骤 1 并保留独立 `原始需求锚点`。
- [skills/task-orchestration/SKILL.md](skills/task-orchestration/SKILL.md)：主控编排极简入口、模式判定、按需路由表（含步骤 0 双盲规划、步骤 6 双盲深审与复合意图互斥判别）与上下文投喂铁律。
  - [references/task-breakdown.md](skills/task-orchestration/references/task-breakdown.md)：目标三分类、默认单线串行与并行/自动选型切分范式、DAG 切片、阶段 A/B 独占锁排锁、多疑难项先只读诊断后改码、大项/子项五件套模板（含审后双基线 `B0`/`C1`）、结构化回执契约、强制先确认拆解单（含一键切换执行形态与执行前干净会话切换）、大项总装门与复合大项收尾确认门（主干合入前显式点选转入轨道 A 双盲深审与精确路径清理闸门）。
  - [references/review-and-arbitration.md](skills/task-orchestration/references/review-and-arbitration.md)：只读隔离、防锚定与 R2+ 背景包、Blocking 准入三问、防暗中降标 5 项守卫、性能回执 SHA-256 独立复算与最小静默抽验、Prompt 强制透传与 Reconcile 四级裁决。
  - [references/budget-and-recovery.md](skills/task-orchestration/references/budget-and-recovery.md)：条件读取——预算守恒口径、超时六问自查、同候选证据归属与按影响复用、恢复点五要素。
- [skills/milestone-dual-audit/SKILL.md](skills/milestone-dual-audit/SKILL.md)：独立显式触发 Skill（仅显式点名或在复合大项收尾确认门亲手点选触发，严禁自主启动）——显式双轨硬切换（轨道 A 任务验收轨，支持仓外/非主干交付证据绑定；轨道 B 独立专题轨，严禁混跑）、双独立只读盲审、六板块正文直出拍板（含直白表达与按权重分层举例、板块 5 缺省从严分桶、动态推荐、跨问冲突暂停、净修集为零拦截与先持久化验读再清临时副本）；纯只读审计仅定案“修什么”，新修补回同版 `$task-orchestration` 步骤 1 或按选择移交宿主，未合入候选零修订交回宿主常规交付流。
- `agents/openai.yaml`：可选的 OpenAI 界面元数据，流程不依赖它。

## 安装与使用

### 方式一：通过 Skill 安装器安装

把下面这句话发给 Codex（或其他支持 GitHub Skill 安装的宿主）：

> 请用 `$skill-installer` 安装 [AresJef/task-orchestration](https://github.com/AresJef/task-orchestration) 中 `skills/` 下的三个 Skill：`solution-dual-planning`、`task-orchestration` 和 `milestone-dual-audit`。三个都从标签 `v2.4.0` 安装。

如果只需要单独的双盲方案规划或双盲深度审计能力，也可以只安装 `skills/solution-dual-planning` 或 `skills/milestone-dual-audit`。

### 方式二：放置为协调者 / Bot 私有 Skill（推荐多 Agent Bot 使用）

将 `skills/solution-dual-planning/`、`skills/task-orchestration/` 与 `skills/milestone-dual-audit/` 并排放置到对应协调者 Bot 的私有 `skills/` 目录下（不污染底层执行/盲审 worker 的全局 Skill 列表），与各自的 `SOUL.md` / `AGENTS.md` 配合使用；按当前编排阶段只读取对应的 1 份 `references/` 文件，勿一次全量加载。

### 显式调用示例

```text
使用 $solution-dual-planning，先对刚才讨论的跨模块重构想法做审题自检与冻结设计简报，双盲出方案后在对话正文直出六板块对比供我拍板。
```

```text
使用 $solution-dual-planning（加跑后置红队验尸），针对这套存储协议升级构想完成双盲方案规划与异构红队事前验尸后交我定案。
```

```text
使用 $task-orchestration，先为本次跨模块重构产出大项→子项拆解单、文件白名单与总验收标准，确认后再派发执行。
```

```text
使用 $task-orchestration 走纯只读豁免，先做只读差距诊断与根因筛查，不改代码，交回结构化结论与原件路径。
```

```text
使用 $milestone-dual-audit，对本次已收口大项执行里程碑双盲深审（轨道 A），完成需求倒查与六板块正文汇总后交我拍板。
```

```text
使用 $milestone-dual-audit（独立专题轨），从代码精简、删除冗余、消除过度防御、清理历史补丁、安全性与易维护性维度对当前仓库执行双盲体检，在对话正文直出六板块供我拍板。
```

## 权限与验证边界

- 使用本套件不自动授予修改主分支、对外发布、产生费用或跳过项目人工审批闸门的权限。
- 本仓库仅包含 Skill 规范文档，未配置自动化 CI；本地校验覆盖 YAML 元数据严格解析、同仓多包版本一致性、包内及仓根 Markdown 相对链接及去项目化扫描。变更记录见 [CHANGELOG.md](CHANGELOG.md)。

[MIT License](LICENSE)
