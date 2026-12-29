# Implementation Tasks

> 本文件将已确认的 Proposal、Spec 和 Design 转换为可执行、可追踪的实施任务。
>
> - 任务可以分配给 frontend、backend、testing 等 Project，但业务变更始终属于同一个 Change。
> - 本文件是当前 Change 的唯一任务清单和任务状态事实源。
> - 不在 Proposal、Design、Verification 或其他文档中维护重复的任务状态。
> - 任务由对应 Project 的专业 Skill 执行，跨 Project 的任务依赖和实施顺序由 `fullstack-dev` 协调。
> - 任务完成不代表 Change 验收通过，最终结果以 `verification.md` 为准。

---

## Metadata

- Change ID: `<change-id>`
- Status: `draft | confirmed`
- Created: `YYYY-MM-DD`
- Updated: `YYYY-MM-DD`
- Related Proposal: `spec-driven/changes/<change-id>/proposal.md`
- Related Design: `spec-driven/changes/<change-id>/design.md`（如存在；Design 已省略或并入 Proposal 时填对应 Proposal 章节）
- Related Specs:
  - `spec-driven/changes/<change-id>/specs/<capability-id>/spec.md`

说明：

- `draft`：任务清单正在编写或修订。
- `confirmed`：任务拆解已按当前 Change 的门禁要求确认。
- Status 只表示任务清单自身状态，不代表 Change 生命周期状态。
- Change 生命周期状态统一记录在 `proposal.md`。
- 任务进入实际执行后，具体进度以每项任务的 Status 为准，不需要修改本文件的 Metadata Status。

---

## 1. Implementation Overview

### 1.1 Objective

简要说明本次实施目标。

### 1.2 Affected Projects

| Project | Required | Responsibility |
|---|---|---|
| frontend | yes / no | <responsibility> |
| backend | yes / no | <responsibility> |
| testing | yes / no | <responsibility> |

说明：

- 仅列出本次 Change 涉及的 Project。
- `shared` 不是独立 Project；涉及共享内容时，必须明确具体文件及其所属 Project。
- 没有受影响的 Project 不需要创建对应任务。
- 若该 Project 的工程尚未初始化（为空或部分初始化），必须在 Tasks 中登记初始化任务：`Project` 填对应的 `backend` / `frontend` / `testing`，`Type` 填 `bootstrap`，责任 Skill 分别为 `backend-bootstrap` / `frontend-bootstrap` / `test-dev`（空工程方案）；初始化任务先于该工程的业务实施任务。

### 1.3 Implementation Strategy

说明本次实施的整体安排，包括：

- 主要实施阶段。
- 各 Project 的实施顺序。
- 关键任务之间的依赖。
- 跨 Project 联调安排。
- 关键验证节点。

### 1.4 Dependencies

说明 Project 之间的实施依赖和任务前后置关系。

---

## 2. Tasks

任务按实际实施顺序组织，必要时划分阶段。

每项任务必须具有唯一 Task ID，并明确 Project、责任 Skill、实施范围、依赖和完成条件。

### Phase 1: <phase-name>

#### Task 1.1: <task-name>

- **ID:** `T-001`
- **Project:** `backend`
- **Skill:** `ddd-coding`
- **Type:** implementation
- **Priority:** P0
- **Depends On:** None
- **Status:** `[ ]`
- **Related Requirements:** `<requirement-id>`
- **Related Design:** `<design-section>`

**Objective**

说明任务要完成什么。

**Implementation Scope**

- <implementation-item>
- <implementation-item>

**Constraints**

- <constraint>
- <constraint>

**Acceptance Criteria**

- [ ] <criterion>
- [ ] <criterion>

**Verification Evidence**

记录完成后需要提供的验证证据，例如：

- 代码或配置变更。
- 自动化测试结果。
- API 契约检查结果。
- 页面操作结果。
- 联调记录。
- 测试报告。

**Completion Notes**

任务完成后记录：

- 实际实现内容。
- 与原设计是否存在差异。
- 验证证据的位置或引用。
- 必要的补充说明。

---

#### Task 1.2: <task-name>

- **ID:** `T-002`
- **Project:** `frontend`
- **Skill:** `feature-dev`
- **Type:** implementation
- **Priority:** P1
- **Depends On:** T-001
- **Status:** `[ ]`
- **Related Requirements:** `<requirement-id>`
- **Related Design:** `<design-section>`

**Objective**

<description>

**Implementation Scope**

- <implementation-item>

**Constraints**

- <constraint>

**Acceptance Criteria**

- [ ] <criterion>

**Verification Evidence**

<evidence-required>

**Completion Notes**

<completion-notes>

---

### Phase 2: <phase-name>

#### Task 2.1: <task-name>

- **ID:** `T-003`
- **Project:** `testing`
- **Skill:** `test-dev`
- **Type:** testing
- **Priority:** P1
- **Depends On:** T-001
- **Status:** `[ ]`
- **Related Requirements:** `<requirement-id>`
- **Related Design:** `<design-section>`

**Objective**

<description>

**Implementation Scope**

- <test-scope>

**Constraints**

- <constraint>

**Acceptance Criteria**

- [ ] <criterion>

**Verification Evidence**

<evidence-required>

**Completion Notes**

<completion-notes>

---

### Task Type

根据任务实际性质选择：

| Type | Description |
|---|---|
| bootstrap | 工程骨架初始化（`backend-bootstrap` / `frontend-bootstrap` / `test-dev` 空工程方案），仅空或部分初始化的工程使用 |
| implementation | 功能或技术实现 |
| integration | 跨模块、跨 Project 或外部系统集成 |
| testing | 测试用例、自动化测试及测试执行准备 |
| documentation | 技术文档、接口事实或必要工程文档更新 |
| migration | 数据迁移、初始化或回填 |

### Priority

| Priority | Description |
|---|---|
| P0 | 关键任务，阻塞主要业务链路或后续任务 |
| P1 | 必须完成的常规任务 |
| P2 | 非关键任务，可按确认后的范围安排 |

### Task Status

| Status | Meaning |
|---|---|
| `[ ]` | 待开始 |
| `[!]` | 进行中 |
| `[?]` | 阻塞或等待确认（须写明原因与解除/后续动作） |
| `[x]` | 已完成 |
| `[-]` | 已取消或不适用，必须说明原因 |

规则：

- 任务开始执行时标记为 `[!]`。
- 满足任务全部完成条件并提供必要证据后，才能标记为 `[x]`。
- 任务受阻或等待用户确认时标记为 `[?]`，并记录原因和后续动作。
- 取消或跳过任务时，应在任务的 Completion Notes 中记录原因、依据和确认情况，不得直接删除任务。
- 任务状态变化必须及时更新，不得仅在阶段结束时集中补写。

---

## 3. Cross-Project Coordination

仅当变更涉及多个 Project 时填写。

### 3.1 API Contract Coordination

| Contract Item | Contract Source | Provider | Consumer | Status |
|---|---|---|---|---|
| <api-or-capability> | `conventions/API-FACTS.md` | backend | frontend | pending |

说明：

- `conventions/API-FACTS.md` 是 API 契约唯一正式事实源，由 backend 维护。
- 前端 `API-CONTRACT.md` 是 API-FACTS 的消费方视图。
- 预期契约可以在设计和任务中说明，但不能提前登记为正式 API 事实。
- API-FACTS 必须在 backend 完成实际实现并验证后更新。
- 不涉及 API 契约变化时填写 `None`。

### 3.2 Integration Dependencies

| Upstream Task | Downstream Task | Dependency | Coordination |
|---|---|---|---|
| T-001 | T-002 | <dependency> | <approach> |

### 3.3 Integration Checklist

- [ ] API 契约及其变更范围已明确。
- [ ] 提供方实现符合正式 API 契约。
- [ ] 必要的 API-FACTS 已更新。
- [ ] 消费方接入符合 API-FACTS。
- [ ] 前后端联调完成。
- [ ] 关键业务链路验证完成。

不涉及跨 Project 协作时，本节填写 `Not Applicable`。

---

## 4. Blockers and Decisions

### 4.1 Blockers

| ID | Blocker | Impacted Tasks | Required Action | Status |
|---|---|---|---|---|
| B-001 | <blocker> | T-001 | <action> | open |

记录影响任务执行的问题。

处理规则：

- 存在阻塞时，将受影响任务标记为 `[?]`。
- 明确阻塞原因、影响范围和解除条件。
- 等待用户确认的事项必须记录确认要求。
- 阻塞解除后，更新任务状态并继续执行。

### 4.2 Decisions

| ID | Decision | Reason | Related Tasks | Status |
|---|---|---|---|---|
| D-001 | <decision> | <reason> | T-001 | confirmed / pending |

记录实施过程中需要明确的技术决策。

涉及业务规则变化时，必须返回 Spec 阶段更新相关规范。

涉及技术方案变化时，必须重新评估 Design。

不得只修改任务描述掩盖业务或技术设计变化。

---

## 5. Implementation Progress

本节用于记录实施过程中的阶段性情况，不建立第二套任务状态。

### 5.1 Progress Summary

简要说明：

- 已完成的主要工作。
- 当前正在推进的工作。
- 尚未开始的主要工作。
- 当前阻塞和风险。

具体任务状态以第 2 章任务明细为准。

### 5.2 Implementation Deviations

记录实际实施与已确认设计之间的差异。

| ID | Original Design | Actual Implementation | Reason | Impact | Handling |
|---|---|---|---|---|---|
| DEV-001 | <original> | <actual> | <reason> | <impact> | <handling> |

规则：

- 不影响业务行为且属于设计允许范围内的实现调整，可以记录实际差异及原因。
- 影响业务行为的变化必须返回 Spec 阶段。
- 影响技术架构、模块边界、数据、API 或安全设计的变化必须重新评估 Design。
- 未经确认的重大设计变化不得直接实施。

### 5.3 Deferred or Cancelled Tasks

记录延期、取消或跳过的任务及其原因。

| Task ID | Handling | Reason | Confirmation |
|---|---|---|---|
| T-001 | deferred / cancelled / skipped | <reason> | <confirmation> |

说明：

- 不得直接删除已建立的任务。
- 必须记录处理原因及对业务验收范围的影响。
- 如果延期或取消导致验收条件无法满足，必须在 Verification 中明确记录。
- 影响原定业务范围的调整必须经过相应确认。

---

## 6. Handover to Verification

### 6.1 Implementation Completion Checklist

- [ ] 所有必需实施任务已完成。
- [ ] 任务完成状态与实际实现一致。
- [ ] 代码和配置变更已保存。
- [ ] 必要的工程内自动化测试已执行。
- [ ] 跨 Project 依赖已处理。
- [ ] 必要的 API 契约事实已同步。
- [ ] 联调所需环境和数据已准备。
- [ ] 未完成任务和已知问题已明确记录。
- [ ] 实际实现与已确认 Proposal、Spec 和 Design 的差异已记录。

### 6.2 Handover Notes

说明交付 Verification 阶段的必要信息：

- 本次实际完成的实施范围。
- 需要重点验证的业务场景。
- 已知问题及其影响。
- 尚未完成或延期的事项。
- 验证环境、数据和账号要求。
- 相关代码、测试和证据位置。

### 6.3 Handover Status

- **Status:** ready / blocked
- **Reason:** <reason-if-blocked>
- **Date:** YYYY-MM-DD

说明：

- `ready` 表示必需实施任务已完成，可以进入正式验证。
- `blocked` 表示仍有阻塞事项，不具备完整验证条件。
- 如果存在经确认的非关键延期事项，应明确记录其影响和处理决定。
- Handover Status 不代表 Change 已验收通过。

---

## Writing Rules

任务拆分、依赖与状态管理以 `.claude/skills/spec-driven/references/workflow.md` §5（Tasks）与 `.claude/skills/spec-driven/references/change-structure.md`（任务状态 `[-]` 等）为准。模板使用固定约定：

- 每项任务有唯一 Task ID，明确 Project、责任 Skill、目标、范围、依赖与验收条件。
- `Project` 取值 `frontend` / `backend` / `testing`；仓库根级共享内容用 `shared` 并写明实际文件归属及其所属 Project。
- 多 Project 变更使用同一份 Tasks，不按 Project 拆分任务清单。
- 任务状态只在本文件维护；状态定义见 Task Status 表；只有完成条件并提供证据后才标 `[x]`；取消/跳过/延期保留任务并说明原因。
- 任务完成不等于 Change 验收通过，最终结果以 `verification.md` 为准。
