# task-orchestration

当前发行：[v2.1.2](https://github.com/AresJef/task-orchestration/releases/tag/v2.1.2)。两个 Skill 使用同一发行版本，可从各自 `SKILL.md` 文件头的 `metadata.version` 读取。

面向多 Agent 项目主控协调者（Coordinator / Bot）的通用任务编排与双盲深审 Skill 套件。提供两个可按任务独立或联动调用的 AI Agent Skill：常规拆解、派工、盲审裁决与收口走主入口 `task-orchestration`；维护者显式点名大项里程碑终审、定向环节深审或无前序任务的独立专题/全仓双盲体检时，既可由主入口按需转入，也可直接独立调用 `milestone-dual-audit`。

## 选择入口

| 显示名与入口文件 | 使用示例 |
| --- | --- |
| [Task Orchestration](skills/task-orchestration/SKILL.md) | 使用 `$task-orchestration`，先为本次跨模块重构产出大项→子项拆解单、文件白名单与总验收标准，确认后再派发执行。 |
| [Milestone Dual Audit](skills/milestone-dual-audit/SKILL.md) | 使用 `$milestone-dual-audit`（轨道 A 验里程碑闭环，或轨道 B 独立专题全仓体检），完成双盲深审并在对话正文直出六板块供我拍板。 |

「可独立调用」指可以直接调用 `$milestone-dual-audit` 发起双盲审计（尤其适合无前序任务的轨道 B 独立专题/全仓体检），不必先加载 `$task-orchestration`；`milestone-dual-audit` 已内置轨道 A/B 完整准入标尺，支持独立安装零断链。若需要完整编排与双盲联动，请从同一标签或提交成对安装两个 Skill，不要混用版本。

## Base 与 Overlay 协作方式

本套件仅沉淀跨项目通用的**公共基线层（Base）**；各宿主项目通过自己的 `SOUL.md`、`AGENTS.md` 或项目规则文件定义**项目特化层（Overlay）**：

- **本套件（Base）负责**：模式判定、拆解与派单五件套、结构化回执契约、盲审防锚定、Blocking 准入三问、防暗中降标 5 项守卫、Reconcile 四级裁决、超时恢复流程与显式双轨双盲深审（六板块正文直出拍板）。
- **宿主项目规则（Overlay）负责**：具体模型分流参数（含执行、R1/R2+ 与双盲深审默认配置及显式点名替换规则）、`L1/L2` 风险资产范围、语言工具链与确定性门禁命令、仓库路径和人工审批闸门。

这样同一套编排与深审规范可被多个语言与项目共享，无需在 Skill 内硬编码模型版本或项目私有路径。

## 目录结构

```text
task-orchestration/
├── .gitignore
├── README.md
├── CHANGELOG.md
├── LICENSE
└── skills/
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

- [skills/task-orchestration/SKILL.md](skills/task-orchestration/SKILL.md)：主控编排极简入口、模式判定、按需路由表与上下文投喂铁律。
  - [references/task-breakdown.md](skills/task-orchestration/references/task-breakdown.md)：目标三分类、并行/单线执行形态先定后拆、DAG 切片、阶段 A/B 独占锁排锁、多疑难项先只读诊断后改码、大项/子项五件套模板（含原始需求锚点与中途变更同步底线）、结构化回执契约、强制先确认拆解单（含一键切换执行形态与执行前干净主会话切换）与大项总装门。
  - [references/review-and-arbitration.md](skills/task-orchestration/references/review-and-arbitration.md)：只读隔离、防锚定与 R2+ 背景包、Blocking 准入三问、防暗中降标 5 项守卫、性能回执 SHA-256 独立复算与最小静默抽验、Prompt 强制透传与 Reconcile 四级裁决。
  - [references/budget-and-recovery.md](skills/task-orchestration/references/budget-and-recovery.md)：条件读取——预算守恒口径、超时六问自查、同候选证据归属与按影响复用、恢复点五要素。
- [skills/milestone-dual-audit/SKILL.md](skills/milestone-dual-audit/SKILL.md)：独立显式触发 Skill（严禁自主触发）——显式双轨硬切换（轨道 A 任务验收轨：全局大项/定向深审；轨道 B 独立专题轨：无前序任务的冷启动全仓/专题工程体检，严禁混跑），双独立只读审核 Agent（推荐跨模型家族，兼容同家族双实例）同卷盲审、完整自包含准入标尺、覆盖盲区声明与六板块对话正文直出拍板（严禁仅折叠进 Artifact/附件，含全篇单方来源必标 `仅 A`/`仅 B`、分歧三方建议、板块 5 全量 P2 透明保留加主控逐条三档判断与“建议+可选排除不加”审批快捷项、台账附件同步底线与“是否开启新一轮 + 并行/单线”合问）；审计拍板仅定案“修什么”，开启新一轮时严格切回 `$task-orchestration` 步骤 1 先确认拆解单再开工。
- `agents/openai.yaml`：可选的 OpenAI 界面元数据，流程不依赖它。

## 安装与使用

### 方式一：通过 Skill 安装器安装

把下面这句话发给 Codex（或其他支持 GitHub Skill 安装的宿主）：

> 请用 `$skill-installer` 安装 [AresJef/task-orchestration](https://github.com/AresJef/task-orchestration) 中 `skills/` 下的两个 Skill：`task-orchestration` 和 `milestone-dual-audit`。两个都从标签 `v2.1.2` 安装。

如果只需要独立的双盲深度审计能力，也可以只安装 `skills/milestone-dual-audit`。

### 方式二：放置为协调者 / Bot 私有 Skill（推荐多 Agent Bot 使用）

将 `skills/task-orchestration/` 与 `skills/milestone-dual-audit/` 并排放置到对应协调者 Bot 的私有 `skills/` 目录下（不污染底层执行/盲审 worker 的全局 Skill 列表），与各自的 `SOUL.md` / `AGENTS.md` 配合使用；按当前编排阶段只读取对应的 1 份 `references/` 文件，勿一次全量加载。

### 显式调用示例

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
- 本仓库仅包含 Skill 规范文档，未配置自动化 CI；本地校验覆盖 YAML 元数据、Markdown 相对链接与锚点及去项目化扫描。变更记录见 [CHANGELOG.md](CHANGELOG.md)。

[MIT License](LICENSE)
