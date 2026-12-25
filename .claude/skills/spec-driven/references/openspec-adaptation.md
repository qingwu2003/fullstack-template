# OpenSpec 与项目 Spec-Driven 工作流的关系

## 1. 文档目的

本文说明项目 Spec-Driven 工作流与 OpenSpec 的关系，以及项目在借鉴 OpenSpec 时采用的结构、概念和适配原则。

本项目不是直接照搬 OpenSpec 的默认工作流，而是以项目自身的 DDD 规范、工程结构和实际研发流程为基础，吸收 OpenSpec 中适合的规范管理机制，并结合 Claude Code Skills 进行工程化扩展。

核心原则：

- 业务规范与技术实现分离。
- 以 Change 管理业务变更。
- 以正式 Spec 维护当前有效的业务规范。
- 通过 Delta 描述单次变更。
- 通过 Design 和 Tasks 组织技术设计与实施。
- 通过 Verification 验证实际交付结果。
- 通过 Archive 完成变更归档。

## 2. 继承与适配关系

| 设计内容 | OpenSpec 参考 | 本项目处理方式 |
|---|---|---|
| Spec 管理 | Capability-oriented Specs | 保留，按业务能力组织正式规范 |
| Change 管理 | Change-based workflow | 保留，以独立 Change 管理一次业务变更 |
| Delta 机制 | ADDED / MODIFIED / REMOVED | 保留，用于描述规范增量 |
| Scenario | GIVEN / WHEN / THEN | 保留，用于描述可验证业务行为 |
| Change 目录 | changes/<change-id>/ | 保留核心思想，扩展项目所需文件 |
| Archive | Change archive | 保留，增加归档检查和正式 Spec 合并规则 |
| Proposal | OpenSpec 提案机制 | 扩展，增加范围、影响、风险和决策记录 |
| Design | 技术设计 | 扩展，单独管理技术实现方案 |
| Tasks | 实施任务 | 扩展，增加 Project 归属、依赖和执行状态 |
| Verification | 验证记录 | 扩展，增加测试证据、联调和验收结论 |
| Backlog | 非默认核心机制 | 项目扩展，用于管理尚未进入 Explore 的排期事项 |
| Skills 调度 | 非 OpenSpec 核心机制 | 由 spec-driven Skill 统一调度 ddd-design、ddd-coding 等专业 Skills |

## 3. 目录结构

本项目采用以下结构：

    spec-driven/
    ├── backlog.md
    ├── specs/
    │   └── <capability>/
    │       └── spec.md
    ├── changes/
    │   ├── <change-id>/
    │   │   ├── proposal.md
    │   │   ├── specs/
    │   │   │   └── <capability>/
    │   │   │       └── spec.md
    │   │   ├── design.md
    │   │   ├── tasks.md
    │   │   └── verification.md
    │   └── archive/
    │       └── <YYYY-MM-DD-change-id>/

说明：

- `specs/` 保存当前有效的正式业务规范。
- `changes/` 保存正在进行的业务变更。
- `changes/<change-id>/specs/` 保存当前 Change 的规范增量。
- `changes/archive/` 保存已经完成归档的 Change。
- `backlog.md` 保存尚未进入正式 Explore 阶段的待处理事项。

目录中的文件按变更复杂度选择性使用，但不得因此省略必要的业务确认、实施记录和验证证据。

## 4. 核心概念

### 4.1 Capability

Capability 是一个相对独立的业务能力，用于组织正式业务 Spec。

Capability 应从业务职责和业务行为出发划分，而不是按照以下技术维度拆分：

- 前端页面。
- 后端模块。
- API 接口。
- 数据库表。
- 具体技术框架。

一个 Capability 可以由多个 Project 共同实现。

### 4.2 Spec

Spec 描述 Capability 当前有效的业务规则和可观察行为。

Spec 应回答：

- 系统需要提供什么业务能力？
- 在什么条件下触发？
- 系统应产生什么结果？
- 有哪些业务约束和异常情况？
- 不同角色可以执行什么操作？

Spec 不负责规定具体的技术实现方式。

### 4.3 Change

Change 是一次业务变更的完整管理单元。

一个 Change 可以影响：

- 一个或多个 Capability。
- frontend、backend、testing 中的一个或多个 Project。
- 一个或多个 API 契约。
- 多个业务流程和相关技术组件。

跨 Project 业务变更仍然使用一个 Change，不按照 Project 分别建立业务 Change。

### 4.4 Delta

Delta 描述本次 Change 对正式 Spec 产生的增量。

仅允许使用以下三种类型：

- `ADDED`：新增业务规范。
- `MODIFIED`：修改已有业务规范。
- `REMOVED`：删除已有业务规范。

Delta 应表达变更后的完整业务含义，而不是简单记录修改说明。

### 4.5 Archive

Archive 是 Change 生命周期的最终阶段。

归档时需要：

1. 确认实施任务完成情况。
2. 确认 Verification 结果。
3. 检查遗留问题和未完成事项。
4. 将已确认的 Delta 合并到正式 Spec。
5. 保存完整 Change 历史记录。

取消的 Change 必须保留取消原因，不得伪装成正常交付归档。

## 5. 与原生 OpenSpec 的差异

本项目保留 OpenSpec 的规范增量思想，但不要求完全遵循其默认命令、文件布局或阶段组织方式。

主要差异如下：

### 5.1 增加 Proposal 阶段

在正式编写 Spec 之前，先明确：

- 业务背景。
- 变更目标。
- 范围边界。
- 影响 Capability。
- 影响 Project。
- 依赖和风险。
- 待确认问题。

避免需求尚未澄清就直接编写规范或进入实施。

### 5.2 增加独立 Design

OpenSpec 风格的业务 Spec 不能代替技术设计。

本项目增加独立 Design 文件，用于描述：

- 现有架构和约束。
- 技术实现方案。
- 领域模型和模块职责。
- 数据设计。
- API 契约。
- 前后端协作。
- 安全和权限设计。
- 测试与部署方案。

### 5.3 扩展 Tasks

Tasks 不只是简单的任务列表，还需要明确：

- 任务所属 Project。
- 任务类型。
- 任务依赖。
- 实施范围。
- 验收条件。
- 验证证据。
- 实际执行状态。

### 5.4 增加 Verification

实施完成后，必须单独记录验证过程。

Verification 重点关注：

- Requirement 是否满足。
- 技术实现是否正确。
- API 契约是否一致。
- 跨 Project 联调是否完成。
- 完整业务链路是否通过。
- 回归测试是否覆盖。
- 是否存在未解决问题。

不得将任务完成直接视为业务验收通过。

### 5.5 增加 Backlog

Backlog 仅用于记录尚未进入 Explore 阶段的事项。

一旦事项开始正式分析并形成 Change，就不应继续将其作为普通 Backlog 项目重复维护。

Backlog 不代替 Change，也不承担 Change 的状态管理。

## 6. Change 生命周期

本项目采用以下生命周期：

    Explore
      ↓
    Proposal
      ↓
    Spec
      ↓
    Design
      ↓
    Tasks
      ↓
    Apply
      ↓
    Verify
      ↓
    Archive

各阶段具体职责、输入、输出、完成条件和回退规则，以 `references/workflow.md` 为准。

Change 状态以 `references/change-structure.md` 定义为准。

不同复杂度的变更可以裁剪流程，但必须保留与风险相匹配的确认和验证机制。

## 7. 与 DDD Skills 的协作关系

Spec-Driven 不代替 DDD 设计和编码。

职责划分如下：

| Skill | Responsibility |
|---|---|
| spec-driven | 管理业务变更生命周期和规范 |
| ddd-design | 负责后端领域设计和技术设计协作 |
| ddd-coding | 负责后端领域实现和编码约束 |
| feature-dev | 负责前端功能开发 |
| backend-integration | 负责 API 契约接入和前后端联调 |
| prototype-sync | 负责原型与页面实现之间的同步 |
| test-dev | 负责测试策略、测试用例、自动化测试和验证执行 |
| fullstack-dev | 负责跨 Project 需求拆分、协作调度和整体交付协调 |

Spec-Driven 负责决定什么时候进入相应阶段，以及各阶段需要什么输出；专业 Skill 负责其职责范围内的具体工作。

不得在 spec-driven 中重复实现专业 Skill 的领域设计、编码、测试或项目协调规则。

## 8. 与多 Project 工程结构的关系

本项目包含 frontend、backend、testing 等独立 Project。

Spec-Driven 采用统一的业务规范管理方式：

- 正式业务 Spec 统一存放在根目录 `spec-driven/specs/`。
- 业务 Change 统一存放在根目录 `spec-driven/changes/`。
- 一个跨 Project 的业务需求使用一个 Change。
- 每个 Project 独立维护自己的代码、配置和技术文档。
- 各 Project 的专业 Skill 负责对应工程的实现。
- API 契约使用项目确定的唯一事实源。

不得为 frontend、backend、testing 分别建立互相独立的业务 Spec 和 Change 生命周期。

## 9. 事实源与冲突处理

项目中存在多种文档和工程信息，必须明确其事实源边界。

| 内容 | 事实源 |
|---|---|
| 当前业务规则 | `spec-driven/specs/` |
| 当前 Change 的业务增量 | 对应 Change 的 `specs/` |
| 本次技术实现方案 | 对应 Change 的 `design.md` |
| 本次实施任务及进度 | 对应 Change 的 `tasks.md` |
| 本次验证结果 | 对应 Change 的 `verification.md` |
| 工程架构和编码约束 | `conventions/` 及各 Project 的技术文档 |
| 实际实现行为 | 各 Project 当前代码 |
| API 契约 | 项目明确指定的唯一 API 契约事实源 |
| 页面视觉和交互参考 | 原型及相关设计资料 |

发现事实源之间存在冲突时：

1. 不得自行选择一个版本继续实施。
2. 判断冲突涉及业务规则、技术设计还是工程实现。
3. 业务规则冲突返回 Spec 阶段澄清。
4. 技术方案冲突返回 Design 阶段评审。
5. 工程实现与规范不一致时，判断是实现缺陷还是规范需要变更。
6. 需要改变已确认业务行为时，必须更新对应 Change，不得直接修改代码绕过规范。

## 10. 使用原则

1. 本项目的 Spec-Driven 是对 OpenSpec 思想的工程化适配，不是 OpenSpec 原生工作流的完整复刻。
2. 不依赖 OpenSpec 命令才能运行本工作流。
3. 不机械复制 OpenSpec 的目录、文件或阶段定义。
4. 不将业务 Spec 写成技术设计文档。
5. 不将 Project 划分等同于 Capability 划分。
6. 不为同一业务变更创建多套互相独立的 Change。
7. 不在 Change 未完成归档前提前合并 Delta。
8. 不允许专业 Skill 绕过已确认的 Spec 和 Design 擅自改变业务行为。
9. 不允许为了追求流程完整而给简单修改增加不必要的文档负担。
10. 本文与 `SKILL.md`、`workflow.md`、`change-structure.md` 存在定义差异时，应先统一相关文档，再执行变更。

## 11. 参考资料

OpenSpec 官方资料：

- GitHub: https://github.com/Fission-AI/OpenSpec
- Documentation: https://openspec.dev/

本项目的具体工作规则以当前仓库中的 Spec-Driven Skill 文档为准。