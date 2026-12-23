# task-orchestration

当前发行：[v2.5.0](https://github.com/AresJef/task-orchestration/releases/tag/v2.5.0)。三个 Skill 同版，版本见各自 `SKILL.md` 的 `metadata.version`。

这三个 Skill 供 Git 项目与非 Git 控制平面的多 Agent 主控按阶段调用。先看手里有什么，再选入口。

## 选择入口

| 显示名与入口文件 | 适用场景与互斥边界 | 使用示例 |
| --- | --- | --- |
| [Solution Dual Planning](skills/solution-dual-planning/SKILL.md) | **事前规划**。无待审成稿，聊清后直接确认简报，模糊时先有界深挖。可选后置单路独立红队 | 使用 `$solution-dual-planning`，沿用已确认的范围，把之前试选的实现列为可挑战参考，双盲比较方案。 |
| [Task Orchestration](skills/task-orchestration/SKILL.md) | **事中编排交付**：大项→子项拆解、契约冻结、隔离执行、R1/R2+ 独立盲审裁决与并行集成收口 | 使用 `$task-orchestration`，先为本次跨模块重构产出大项→子项拆解单、文件白名单与总验收标准，确认后再派发执行。 |
| [Milestone Dual Audit](skills/milestone-dual-audit/SKILL.md) | **事后/专题双盲审计**：轨道 A 验里程碑闭环，或轨道 B 对既有代码库/已成稿方案做独立专题双盲体检（与 `$solution-dual-planning` 严格互斥） | 使用 `$milestone-dual-audit`（轨道 A 验里程碑闭环，或轨道 B 独立专题全仓体检），完成双盲深审并在对话正文直出六板块供我拍板。 |

Git 项目在独立工作树或隔离克隆中执行，以 commit 和 tree 标识候选。非 Git 目录在隔离暂存区执行，用规范清单 SHA-256 和快照差异复核候选，落盘前核对原目录基线，发现漂移即停。

「可独立调用」指可以直接调用 `$solution-dual-planning` 或 `$milestone-dual-audit`，不必先加载 `$task-orchestration`；未装同版主入口时，两份双盲 Skill 可独立归档，需实施时向宿主交付移交包；需自动联动立项请成套安装三个 Skill，不要混用版本。

## Base 与 Overlay 协作方式

本套件仅沉淀跨项目通用的**公共基线层（Base）**；各宿主项目通过自己的 `SOUL.md`、`AGENTS.md` 或项目规则文件定义**项目特化层（Overlay）**：

- **本套件（Base）负责**：双盲规划（复用讨论或深挖、冻结基线与简报、双路只读规划、可选独立红队）、任务编排（拆解、派工、独立盲审、裁决与恢复）及双轨深审。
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

- [双盲方案规划](skills/solution-dual-planning/SKILL.md) 仅显式点名或复杂、多路线、难逆架构经一句提议获批后启动。初始明确简单单点禁用。两路按同一简报独立出案，主控核验后在正文列出六板块供拍板。
- [skills/task-orchestration/SKILL.md](skills/task-orchestration/SKILL.md)：主控编排极简入口、模式判定、按需路由表（含步骤 0 双盲规划、步骤 6 双盲深审与复合意图互斥判别）与上下文投喂铁律。
  - [references/task-breakdown.md](skills/task-orchestration/references/task-breakdown.md)：目标三分类、默认单线串行与并行/自动选型切分范式、DAG 切片、阶段 A/B 独占锁排锁、多疑难项先只读诊断后改码、大项/子项五件套模板（含审后双基线 `B0`/`C1`）、结构化回执契约、强制先确认拆解单（含一键切换执行形态与执行前干净会话切换）、大项总装门与复合大项收尾确认门（主干合入前显式点选转入轨道 A 双盲深审与精确路径清理闸门）。
  - [references/review-and-arbitration.md](skills/task-orchestration/references/review-and-arbitration.md)：只读隔离、防锚定与 R2+ 背景包、Blocking 准入三问、防暗中降标 5 项守卫、性能回执 SHA-256 独立复算与最小静默抽验、Prompt 强制透传与 Reconcile 四级裁决。
  - [references/budget-and-recovery.md](skills/task-orchestration/references/budget-and-recovery.md)：条件读取——预算守恒口径、超时六问自查、同候选证据归属与按影响复用、恢复点五要素。
- [skills/milestone-dual-audit/SKILL.md](skills/milestone-dual-audit/SKILL.md)：独立显式触发 Skill（仅显式点名或在复合大项收尾确认门亲手点选触发，严禁自主启动）——显式双轨硬切换（轨道 A 任务验收轨，支持仓外/非主干交付证据绑定；轨道 B 独立专题轨，严禁混跑）、双独立只读盲审、六板块正文直出拍板（含直白表达与按权重分层举例、板块 5 缺省从严分桶、动态推荐、跨问冲突暂停、净修集为零拦截与先持久化验读再清临时副本）；纯只读审计仅定案“修什么”，新修补回同版 `$task-orchestration` 步骤 1 或按选择移交宿主，未合入候选零修订交回宿主常规交付流。
- `agents/openai.yaml`：可选的 OpenAI 界面元数据，流程不依赖它。

## 安装与使用

### 方式一：通过 Skill 安装器安装

把下面这句话发给支持从 GitHub 安装 Skill 的宿主。

> 请用 `$skill-installer` 从 [AresJef/task-orchestration](https://github.com/AresJef/task-orchestration) 的 `v2.5.0` 标签安装 `skills/` 下的 `solution-dual-planning`、`task-orchestration` 和 `milestone-dual-audit`。

如果只需要单独的双盲方案规划或双盲深度审计能力，也可以只安装 `skills/solution-dual-planning` 或 `skills/milestone-dual-audit`。

### 方式二：放置为协调者 / Bot 私有 Skill（推荐多 Agent Bot 使用）

将 `skills/solution-dual-planning/`、`skills/task-orchestration/` 与 `skills/milestone-dual-audit/` 并排放置到对应协调者 Bot 的私有 `skills/` 目录下（不污染底层执行/盲审 worker 的全局 Skill 列表），与各自的 `SOUL.md` / `AGENTS.md` 配合使用；按当前编排阶段只读取对应的 1 份 `references/` 文件，勿一次全量加载。

### 显式调用示例

**模糊需求先深挖再规划**

```text
使用 $solution-dual-planning 规划跨设备同步。先问清哪些数据允许离机，再按回答确认留存和费用上限，内部怎么排队留给两路比较。
```

**聊清后直接转规划**

```text
使用 $solution-dual-planning 继续刚才的重构讨论。旧接口必须兼容，拆成三个服务只是参考。确认简报后给我六板块对比。
```

前序自由讨论或交互式需求追问可先停在外部边界。规划时独立澄清最多 5 题，有依赖或超量则原地深挖，最多 4 轮、每轮最多 5 题，问清即停。可用“R2 升硬，选 1”把参考改为底线并选常规双盲。

合法进入后，快速摸底、澄清重判或深挖收口发现任务简单，都须展示最新简报并推荐选 3 退出。退出免填模型参数并取消红队预选，显式改选 1/2 仍须配齐模型并冻结简报。宿主允许编排且已装同版主入口才回步骤 1，否则交回标注「未经双盲验证」的需求简报。退出不授权实施，也不能绕过双盲直跑红队。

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
