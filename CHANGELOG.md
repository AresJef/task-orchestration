# Changelog

Git 标签及对应 GitHub Release 固定发行内容，SKILL.md 的 metadata.version 随安装保留相同版本；执行规则以 SKILL.md 和 references 为准。

## 2.0.0 — 2026-12-11

### 破坏性目录结构变更（多 Skill 同仓布局）

- 对齐多 Skill 仓库标准，将仓库根目录重构为 `skills/` 下的两个同版独立 Skill（共用仓库、版本号与 Release）：
  - `skills/task-orchestration/`（含 `SKILL.md`、`agents/openai.yaml` 与 3 份 `references/`）；
  - `skills/milestone-dual-audit/`（原 `references/milestone-dual-audit.md` 升格为独立可发现 Skill，含 `SKILL.md` 与 `agents/openai.yaml`）。
- **独立可用与双向衔接**：
  - 支持直接独立调用 `$milestone-dual-audit`，同时保留 `$task-orchestration` 主线第 6 步显式路由指向同版 `../milestone-dual-audit/SKILL.md`（`$milestone-dual-audit`）；
  - 将轨道 A 所需的「Blocking 准入三问」与「防暗中降标 5 项守卫」完整内联至 `skills/milestone-dual-audit/SKILL.md`，确保单独安装时 100% 自包含零断链；
  - 锁紧 `milestone-dual-audit` 的 frontmatter `description`，显式禁止日常代码审查与常规子项 R1/R2+ 审核误激活。
- 更新 `README.md` 入口表、目录树、多 Skill 安装指引与直接调用示例。
- **升级提示**：从 `v1.x` 升级的协调者/Bot 私有目录须由单目录安装调整为并排放置 `skills/task-orchestration/` 与 `skills/milestone-dual-audit/`，并将宿主 `SOUL.md` 中旧的 `references/milestone-dual-audit.md` 引用同步更新为 `skills/milestone-dual-audit/SKILL.md`（或 `$milestone-dual-audit`）。

### 验证与边界

- 本轮完成去项目化净化核查、两项 Skill 的 YAML frontmatter 与 `agents/openai.yaml` 解析、全仓 Markdown 相对链接与锚点校验及 `git diff --check` 格式卫生检查；本仓库未配置自动化 CI，不含特定项目运行实测。

## 1.2.1 — 2026-12-11

### 修复与增强内容

- 补齐 `references/milestone-dual-audit.md` 第 5 节的**交付载体硬约束**：
  - 明确六板块终审总览**必须在当轮对话回复正文中直接完整展开**，显式优先于宿主“写入 Artifact 后不复述正文”类默认偏好，严禁仅落盘附件/Artifact 后在对话中以链接替代正文；
  - 补充**台账与审批卡同步底线**：若同步更新项目台账或发起待拍板审批卡片，支持附件机制的台账须显式挂载汇总报告与审阅者 A、B 原始报告文件，并在审批上下文中列明报告路径，避免审批卡脱离审计报告。
- 更新 `SKILL.md`（版本升至 `1.2.1`）与 `README.md` 发行版本及路由摘要。

### 验证与边界

- 本轮完成去项目化净化核查、YAML frontmatter/元数据解析、Markdown 相对链接校验及 `git diff --check` 格式卫生检查；本仓库未配置自动化 CI，不含特定项目运行实测。

## 1.2.0 — 2026-12-11

### 新增与完善内容

- 升级 `references/milestone-dual-audit.md` 为**显式双轨硬切换**架构（保持原文件名完全向后兼容，无须改动既有宿主 `SOUL.md` 路径指向）：
  - **轨道 A｜任务验收轨**（全局大项模式 / 定向深审模式）：完整保留 `v1.1.0` 三来源原指标冻结、需求倒查表与 `Blocking 准入三问` 严格标准；
  - **轨道 B｜独立专题轨**（无前序任务，随时冷启动全仓/专题体检）：支持按维护者明确指定的工程维度（如精简代码、删除冗余、消除过度防御、清理历史补丁、安全性与可维护性等）独立开审；新增**专题三要素与大仓目录范围前置锁定**、**按维度全仓测绘**、**专题高优准入三问（影响面透明、鼓励大胆检出、不压制历史补丁暴露）**、**主控对「历史意图待维护者确认」项的前置查证去噪**以及板块 2「审计维度体检总览」；
  - 明确**复合诉求不混跑防呆**：单次深审仅锁唯一轨道，严禁混套两套标尺。
- 更新 `SKILL.md`（版本升至 `1.2.0`）与 `README.md` 发行版本、路由描述及独立专题轨调用示例。

### 验证与边界

- 本轮完成去项目化净化核查、YAML frontmatter/元数据解析、Markdown 相对链接校验及 `git diff --check` 格式卫生检查；本仓库未配置自动化 CI，不含特定项目运行实测。

## 1.1.0 — 2026-12-10

### 新增与完善内容

- 新增条件参考手册 `references/milestone-dual-audit.md`（仅维护者显式点名触发，严禁主控自主启动）：
  - 支持**全局大项模式**与**定向深审模式**，纯只读审计与拍板定案，不另建专属返工/复验循环，拍板定案的修订项直接交回 `task-orchestration` 常规主线（步骤 1–4）。
  - 泛化定义双独立只读审核 Agent（审阅者 A、审阅者 B）配置：优先推荐跨模型家族异构搭配，同时兼容同家族双独立无状态实例；配置缺失先确认，任一路不可用即报错停机，严禁静默降级为单审。
  - 规范审前三来源原指标冻结（最上游原始需求 + 唯一项目台账 + 当次触发焦点）与基线缺失前置确认、同卷盲审两阶段深读（需求倒查表 + 高风险深度代码审查）、每条发现强制自带修复建议与权衡、覆盖范围与盲区声明，以及面向维护者的六板块全量过目拍板模板（分歧项三方同屏给建议）。
- 更新 `SKILL.md`：版本升至 `1.1.0`，主线步骤与路由表新增 `milestone-dual-audit.md` 显式条件入口。
- 更新 `references/task-breakdown.md`：「大项拆解单」新增 `原始需求锚点` 字段，并补充「中途变更同步底线」，确保大项收口与里程碑深审有完整原指标底稿可循。
- 同步更新 `README.md` 发行版本、目录清单与调用示例。

### 验证与边界

- 本轮完成去项目化净化核查、YAML frontmatter/元数据解析、Markdown 相对链接校验及格式卫生检查；本仓库未配置自动化 CI，不含特定项目运行实测。

## 1.0.0 — 2026-12-10

### 首次发布内容

- 提炼多项目实战验证的通用主控编排 Base 骨架，彻底剥离单项目私有路径、语言工具链与硬编码模型参数（交由各宿主 `SOUL.md` / 项目规范以 Overlay 层定义）。
- 入口 `SKILL.md` 保持极简按需路由（轻量单点 / 完整复合大项 / 纯只读豁免）与上下文投喂铁律（最小精准投喂、末尾强化、唯一台账不双写）。
- `references/task-breakdown.md`：包含目标三分类与批准差异、无环 DAG 与 S/M 粒度切片、大项/子项必填五件套模板、执行端结构化回执契约、核心决策集中前置与大项总装门；新增**争用独占资源并行波次的两段式排锁（阶段 A 互斥编码 → 阶段 B 主控独占锁验证）**与**多疑难/性能收口先纯只读诊断后最小白名单改码**两条条件策略。
- `references/review-and-arbitration.md`：包含全新只读隔离、防锚定与 R2+ 完整前序背景包、Blocking 准入三问、防暗中降标 5 项守卫、R1 全量 / R2+ 实跑收敛、Prompt 强制透传、Reconcile 四级裁决与并行集成节点审核；新增**性能/数据证据类子项的原始回执 SHA-256 独立复算 + 核心子集最小静默抽验**条件条款。
- `references/budget-and-recovery.md`：按需加载的预算守恒口径、超时六问自查与四选一收敛、同候选证据归属与按影响复用、恢复点五要素。

### 验证与边界

- 本轮完成去项目化净化核查、YAML frontmatter/元数据解析、Markdown 相对链接与锚点校验及格式卫生检查；本仓库未配置自动化 CI，不含特定项目运行实测。各项目 Bot 私有副本与宿主规则衔接按灰度流程另行核对升级。
