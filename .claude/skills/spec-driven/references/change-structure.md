# Change Structure：目录、命名与状态

## 1. Change ID

格式：`<动词前缀>-<对象>-<要点>`，使用 kebab-case。

前缀建议：

- `add-`：新增
- `fix-`：修复
- `modify-`：修改
- `refactor-`：重构
- `remove-`：移除
- `migrate-`：迁移

命名规则：

- 名称应表达单一变更意图，例如 `add-user-invitation`。
- 一个 Change 只承载一个可以用一句话说清的变更意图；无法清晰表达时，应考虑拆分。
- 同一业务意图即使跨越 frontend、backend、testing，仍然使用一个 Change。
- 纯排期且尚未完成 Explore、没有明确提案内容的事项，记录在 `backlog.md`，不创建 Change。
- Change ID 在当前 Change 和历史归档中应保持唯一，不得与已有 Change 冲突。
- Change 建立后，原则上不因实施细节变化而改名；如果变更意图发生根本改变，应另建 Change。
- 不要将 Project 名称、技术框架、类名或数据库表名作为 Change ID 的主要组成部分，除非它们本身就是变更对象。

## 2. 目录结构

统一使用仓库根（协调根）下的 `spec-driven/` 管理业务变更。

```text
spec-driven/
├── backlog.md
├── specs/
│   └── <capability>/
│       └── spec.md
└── changes/
    ├── <change-id>/
    │   ├── proposal.md
    │   ├── specs/
    │   │   └── <capability>/
    │   │       └── spec.md
    │   ├── design.md
    │   ├── tasks.md
    │   ├── verification.md
    │   └── artifacts/             # 可选：截图、设计图、验证证据等
    └── archive/
        └── <YYYY-MM-DD-change-id>/
            ├── proposal.md
            ├── specs/
            ├── design.md
            ├── tasks.md
            ├── verification.md
            └── artifacts/         # 原 Change 存在时保留
```

目录规则：

- `spec-driven/specs/`：正式业务 Spec，记录已确认并归档的业务行为基线。
- `spec-driven/changes/`：当前未归档的 Change。
- `spec-driven/changes/<change-id>/`：单个 Change 的全部过程文档。
- `spec-driven/changes/archive/`：已完成归档的 Change，不是新的业务 Change 工作区。
- `spec-driven/backlog.md`：尚未形成明确 Change 提案的排期事项。
- `artifacts/`：可选目录，仅在需要保留截图、设计图、测试报告、关键日志等辅助证据时创建。

文件按变更档位和实际需要创建：

- `proposal.md`：说明变更背景、目标、范围、档位和影响。
- `specs/`：记录本次对正式业务 Spec 的增量或修改。
- `design.md`：记录实现设计、工程影响和关键决策。
- `tasks.md`：记录跨工程实施任务及其状态。
- `verification.md`：记录验证方案、实际结果和验收结论。

文件创建规则：

1. `proposal.md`、`tasks.md`、`verification.md` 是每个 Change 必须保留的文件。
2. 轻量档可以省略 Delta 或 Design，但不得省略上述三个文件。
3. 有业务行为变化时，即使属于轻量档，也必须有对应的 Delta。
4. 标准档和重大档根据实际变更创建相应文件。
5. 不得为了满足目录形式而生成没有实际内容的空文件。
6. 文件创建与生命周期状态推进是两件事，不能仅凭文件存在就认为相应阶段已经完成。

## 3. 生命周期状态

状态记录在 `proposal.md` 的头部。

```text
draft → confirmed → specified → planned → applying → archiving → archived
  └──────────────── 任一未归档状态 ─────────────────→ cancelled
```

其中 `specified` 可以根据轻量档是否存在业务行为变化而省略；`archived` 和 `cancelled` 是终态。

| 状态 | 含义 | 进入条件 |
|---|---|---|
| draft | 提案编写中 | Change 目录创建，开始编写 Proposal |
| confirmed | 范围已确认 | 用户确认 Proposal |
| specified | 验收基准已确认 | 用户确认 Delta；无业务行为变化且免 Delta 的轻量档可跳过 |
| planned | 设计与任务就绪 | 当前档位要求的 Design、实现要点和 Tasks 已完成，并通过适用的审核门禁 |
| applying | 实施中 | 第一个实施任务开始 |
| archiving | 归档进行中 | 归档前置检查通过，开始执行正式 Spec 合并和归档 |
| archived | 已归档 | 正式 Spec 合并完成，Change 目录移动至归档位置并完成封存 |
| cancelled | 已取消 | 用户决定取消；进入 archiving 后不得直接取消 |

不同档位的状态路径：

- 轻量档（无业务行为变化）：

  `draft → confirmed → planned → applying → archiving → archived`

- 轻量档（有业务行为变化）：

  `draft → confirmed → specified → planned → applying → archiving → archived`

- 标准档：

  `draft → confirmed → specified → planned → applying → archiving → archived`

- 重大档：

  `draft → confirmed → specified → planned → applying → archiving → archived`

状态管理规则：

1. 状态原则上只向前推进，或转为 `cancelled`。
2. 每次状态更新必须对应真实发生的事件，并记录必要的确认依据。
3. 状态变更应记录时间、变更原因和必要的用户确认依据。
4. 不得因为文件创建、内容填写或任务列出，就提前更新状态。
5. `confirmed` 表示 Proposal 已确认，不代表后续 Spec、Design 和 Tasks 已确认。
6. `specified` 表示业务验收基准已确认，不代表技术设计已经完成。
7. `planned` 表示当前档位要求的设计和任务已就绪，不代表实施已经开始。
8. `applying` 表示实际实施已经开始，不代表所有任务均已完成。
9. `archiving` 只能在归档前置检查通过后进入，不得提前用于表示准备归档。
10. 实施过程中允许迭代 Design、Delta 和 Tasks，不因此自动倒退生命周期状态。
11. 修改已确认内容时，必须记录修改原因、影响范围及必要的用户重新确认；不得因为生命周期状态已经推进就跳过门禁。
12. `archived` 和 `cancelled` 是终态，不再修改已封存或已取消的 Change。
13. 已归档 Change 发生新的需求或问题，应建立新 Change，不得直接修改历史归档。

取消规则：

- 只有用户明确决定取消，才能进入 `cancelled`。
- 取消前应记录取消原因、已完成工作、未完成事项和相关影响。
- 取消的 Change 不得合并 Delta 到正式 Spec。
- 取消的 Change 保留在当前 Change 目录中，不移动到成功归档目录。
- 已进入 `archiving` 的 Change 必须先处理归档流程中的实际状态；如确需终止，应按归档规则处理，不得直接标记为 `cancelled`。

## 4. 任务状态

`tasks.md` 使用以下状态标记：

- `[ ]` 待开始
- `[!]` 进行中，必须附上当前进展、原因或等待事项
- `[?]` 阻塞或等待确认，必须说明原因、影响和解除/后续动作
- `[x]` 已完成，且完成条件和验证方式已经真实满足
- `[-]` 已取消或不适用，必须说明原因

任务管理规则：

1. 任务不得预先标记为完成。
2. 新发现的实施任务应先登记，再开始执行。
3. 任务完成必须有实际结果作为依据，不能仅凭代码已修改或命令已执行判断。
4. 被跳过、取消或不再需要的任务，应使用 `[-]` 并说明原因，不得直接标记为完成。
5. 被阻塞的任务使用 `[?]`，说明阻塞原因、影响和解除条件。
6. 任务开始执行时标记为 `[!]`，完成后才能标记为 `[x]`。
7. 跨工程任务应明确所属工程，避免任务归属和执行状态不清晰。
8. 任务状态只反映实施进度，不替代实际测试、验收和验证结论。
9. 任务完成不代表 Change 可以直接归档，仍须通过 Verify 和 Archive 阶段。
10. 任务状态标记应与 `templates/tasks.md` 保持一致。

## 5. 并行 Change

允许多个 Change 同时存在，但同一时刻只推进一个 Change 的 Apply，避免单会话内交叉实施造成状态混乱。

并行规则：

- 多个 Change 可以分别进行 Explore、Proposal、Spec、Design 和 Tasks 准备。
- 同一时刻只允许一个 Change 进入实际 Apply；当前 Change 暂停后，才推进另一个 Change 的 Apply。
- 不得将不同 Change 的任务混在一起执行，任务记录必须始终归属于对应 Change。
- 多个 Change 可能修改同一 capability，归档时必须检查它们之间的依赖和语义关系。

如果两个 Change 修改同一 capability：

- **不同 Requirement**：可以分别推进，但归档时必须基于最新正式 Spec 逐项合并，并检查合并后的整体业务规则是否一致。
- **同一 Requirement**：后归档的 Change 必须基于已经更新的正式 Spec 重新审查和修订 Delta，不能直接覆盖先归档的内容。
- **存在语义冲突**：如果无法可靠判断两个 Change 的关系或合并结果，应暂停归档，向用户报告并等待决策。
- **存在依赖关系**：明确先后顺序，依赖 Change 未完成时，不得假设其预期行为已经成为正式基线。

并行 Change 的 Proposal、Spec、Design 和 Tasks 可以分别准备，但不得在归档时忽略彼此的影响。

## 6. 新建还是更新

| 情形 | 处理 |
|---|---|
| 同一意图的细化、范围收窄、实施发现驱动的修正 | 更新既有 Change，并记录修订 |
| 变更意图改变，或范围扩展为另一项独立工作，且原 Change 可以独立收尾 | 新建 Change |
| 无法判断是否属于同一意图 | 向用户说明差异，由用户决定 |

判断原则：

- 不因任务数量增加就拆分 Change。
- 不因涉及多个 Project 就拆分 Change。
- 不把多个可以独立验收的业务意图强行合并。
- 一个 Change 可以包含多个 Project 的实施任务，但应有统一的业务目标和验收基准。
- 拆分后必须明确各 Change 的依赖关系和实施顺序。
- 不得通过拆分 Change 绕过原本需要的用户审核或风险评估。

## 7. 正式 Specs 与 Delta

正式业务 Spec 与 Change Delta 的职责必须严格区分。

### 7.1 正式 Spec

`spec-driven/specs/<capability>/spec.md` 是已经确认并归档的业务行为基线。

它描述当前有效的业务规则、业务行为和验收要求，不记录尚未实施或尚未归档的变更。

正式 Spec 的更新只能通过已完成验证并进入归档流程的 Change 完成，不得在普通实施过程中直接修改正式基线。

### 7.2 Change Delta

`spec-driven/changes/<change-id>/specs/` 只描述本次 Change 相对于正式基线的差异。

Delta 在 Change 归档前不具备正式基线效力。只有 Change 完成验证并通过归档流程后，确认的 Delta 才能合并进正式 Spec。

Delta 应遵循以下规则：

- ADDED：新增业务 Requirement 或 Scenario。
- MODIFIED：修改现有 Requirement 或 Scenario，必须能够追溯到原有条目。
- REMOVED：移除现有 Requirement 或 Scenario，必须明确移除对象和原因。
- 不得将技术实现方案、代码结构或接口实现细节混入业务 Delta。
- 一个 Change 可以涉及多个 capability，但每个 capability 应分别维护对应的 Delta 文件。
- 不涉及业务行为变化的纯技术重构或工程治理，可以不创建业务 Delta，但必须保留相应设计、任务和验证记录。

### 7.3 API 契约与业务 Spec 的关系

API 契约和业务 Spec 是不同层次的规范，不得混为一谈。

- `conventions/API-FACTS.md` 是 API 契约唯一正式事实源，由 backend 维护。
- API-FACTS 记录已经实现并验证的实际接口契约，不是业务 Spec 的一部分。
- Change 可以同时涉及业务 Spec Delta 和 API 契约变更，也可以只涉及其中一项。
- 设计阶段可以记录预期 API 契约变更，但不能提前把预期内容登记为 API-FACTS 正式事实。
- 后端完成接口实现并通过必要验证后，才能更新 API-FACTS。
- frontend 的 `API-CONTRACT.md` 是 API-FACTS 的消费方视图，不是独立事实源。
- 前端不得自行定义或修改与 API-FACTS 冲突的正式契约。
- 归档时必须核对 API-FACTS 是否已经根据实际实现和验证结果更新；涉及前端接口消费的，还应核对 API-CONTRACT 是否同步。

### 7.4 Capability 划分

Capability 按业务能力或业务问题组织，不按 Project、代码模块、页面、API 或数据库表机械划分。

- 一个 capability 可以跨多个 Project。
- 一个 Project 也可以实现多个 capability。
- Capability 的划分应让业务规则变化的影响范围清晰。
- 避免将大量无关业务规则放入同一个 Spec，导致局部变化牵动大量无关内容。
- 不为每个页面、接口或数据库表单独创建 capability，除非它们确实代表独立的业务能力。
- Capability 命名应体现业务含义，保持稳定，不随代码目录或技术架构调整而频繁变化。

### 7.5 Spec 与代码不一致

实施过程中发现代码与正式 Spec 不一致时，必须先核实原因：

- 代码实现错误：按照正式 Spec 修正代码。
- 正式 Spec 已过时或存在错误：提出勘误，经用户确认后，通过受控变更更新正式基线。
- 业务实际情况不明确：暂停相关实施，向用户说明并确认。
- 代码存在未经确认的历史行为：不能直接把历史实现当作正式业务规则。

不得为了让当前代码通过检查而自行修改正式 Spec，也不得把未经确认的实现行为直接当作业务规则。

## 8. Backlog

`spec-driven/backlog.md` 只记录尚未形成明确变更提案、尚未完成 Explore 的纯排期事项。

条目建议包含：

- 事项：简要描述待处理内容。
- 已知背景/素材：已有需求描述、问题记录或相关资料。
- 暂缓原因：为什么暂时不启动。
- 开工条件：满足什么条件后进入 Explore。

管理规则：

1. 有明确问题分析和提案内容的待办，应建立 `draft` Change。
2. 没有明确提案内容、仅用于排期的事项，不创建 Change 目录。
3. 开工时先完成 Explore，再建立 Change。
4. Change 建立后，应删除对应的 Backlog 条目，避免双份登记。
5. Backlog 不用于记录实施任务、缺陷列表或 Change 的执行进度。
6. Backlog 条目不代表已经确认的业务需求，不得直接作为实施依据。
7. Backlog 中的事项进入 Explore 后，应重新核实背景、范围和优先级，不得假设原有描述已经完整或准确。