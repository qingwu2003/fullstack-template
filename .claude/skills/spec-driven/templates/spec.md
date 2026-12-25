# Business Spec

> 本文件用于描述一个业务 Capability 的正式业务规范，或一个 Change 对该 Capability 的规范增量（Delta）。
>
> - 正式 Spec 存放于 `spec-driven/specs/<capability-id>/spec.md`。
> - Change Delta 存放于 `spec-driven/changes/<change-id>/specs/<capability-id>/spec.md`。
> - 正式 Spec 定义当前已经确认生效的业务规则。
> - Change Delta 只描述当前 Change 相对于正式 Spec 基线的变化。
> - 本文件只定义业务行为和可观察结果，不规定具体技术实现。

---

## Metadata

### Formal Spec

仅正式 Spec 使用：

- Document Type: `formal`
- Capability ID: `<capability-id>`
- Capability Name: `<capability-name>`
- Status: `active`
- Version: `1.0`
- Created: `YYYY-MM-DD`
- Last Updated: `YYYY-MM-DD`
- Related Changes:
  - `<change-id>`

说明：

- 正式 Spec 的 Status 使用 `active`。
- Version 表示正式业务规范版本，首次建立时从 `1.0` 开始。
- Last Updated 表示最近一次正式规范更新日期。
- Related Changes 记录已经归档并合并到本 Spec 的 Change。
- 正式 Spec 不得记录尚未归档生效的 Change 作为已完成变更。

### Change Delta

仅 Change Delta 使用：

- Document Type: `delta`
- Capability ID: `<capability-id>`
- Capability Name: `<capability-name>`
- Change ID: `<change-id>`
- Status: `draft`
- Base Version: `<formal-spec-version>`
- Base Updated: `YYYY-MM-DD`
- Created: `YYYY-MM-DD`
- Last Updated: `YYYY-MM-DD`

说明：

- Delta 的 Status 使用 `draft`、`confirmed`、`merged`。
- `draft`：Delta 正在编写或修订。
- `confirmed`：Delta 已按当前 Change 的门禁要求确认，可以作为后续设计和实施依据。
- `merged`：Delta 已在归档时正确合并到正式 Spec。
- Base Version 和 Base Updated 必须记录编写 Delta 时实际读取的正式 Spec 版本及更新时间。
- Delta 状态不代表 Change 生命周期状态，Change 生命周期状态统一记录在对应 `proposal.md` 中。
- 正式 Spec 发生变化后，归档时必须重新读取最新正式 Spec，并检查 Delta 是否仍然成立。

---

## Purpose

说明该 Capability：

- 解决什么业务问题。
- 服务什么业务目标。
- 面向哪些业务角色或使用场景。
- 与其他业务能力的边界是什么。

## Scope

说明该 Capability 的业务范围。

### In Scope

- <业务范围>

### Out of Scope

- <不属于本 Capability 的业务范围>

---

## Actors

列出参与该 Capability 的业务角色、操作主体或外部系统。

| Actor | Description |
|---|---|
| <actor> | <角色说明> |

没有需要单独说明的角色时，可以省略本节。

---

## Requirements

### Requirement: <requirement-name>

**ID:** `<stable-requirement-id>`

描述系统必须满足的独立业务规则或行为要求。

#### Scenario: <scenario-name>

- **GIVEN**：描述场景成立的前置条件。
- **WHEN**：描述触发业务行为的操作或事件。
- **THEN**：描述系统必须产生的可观察结果。

#### Scenario: <scenario-name>

- **GIVEN**：
- **WHEN**：
- **THEN**：

---

### Requirement: <requirement-name>

**ID:** `<stable-requirement-id>`

描述另一项独立的业务规则或行为要求。

#### Scenario: <scenario-name>

- **GIVEN**：
- **WHEN**：
- **THEN**：

---

## Business Rules

记录需要集中说明的业务约束。

| Rule ID | Rule | Description |
|---|---|---|
| BR-001 | <rule-name> | <business-rule-description> |

如果规则已经完整体现在 Requirement 和 Scenario 中，不必重复记录。

## State and Lifecycle

仅当该 Capability 涉及明确的业务状态或生命周期时填写。

### States

| State | Description |
|---|---|
| <state> | <state-description> |

### Transitions

| Current State | Trigger | Target State | Conditions |
|---|---|---|---|
| <current> | <trigger> | <target> | <conditions> |

### Invalid Transitions

说明不允许发生的状态转换，以及系统应如何处理。

## Permissions and Access Rules

仅当该 Capability 涉及权限、角色、数据范围或访问控制时填写。

| Actor / Role | Action | Conditions | Expected Result |
|---|---|---|---|
| <actor> | <action> | <conditions> | <result> |

需要区分：

- 谁可以发起操作。
- 谁可以查看或访问资源。
- 操作对象和数据范围受到什么限制。
- 不满足权限条件时系统如何响应。

不要在这里定义具体的权限框架、注解、过滤器或代码实现。

## Exceptions and Boundary Conditions

记录正常流程之外的重要业务情况。

| Situation | Expected Behavior |
|---|---|
| <exception> | <expected-behavior> |

## Data and Business Constraints

仅记录影响业务行为的数据约束，例如：

- 必填条件。
- 唯一性要求。
- 数据关联约束。
- 数据保留或删除规则。
- 数据可见范围。
- 数据完整性要求。
- 并发、重复操作和幂等约束（如适用）。

不要在这里规定数据库表结构、字段类型、索引或存储实现。

## External Dependencies

记录影响本 Capability 业务行为的外部系统或服务。

| Dependency | Purpose | Failure Impact | Expected Handling |
|---|---|---|---|
| <dependency> | <purpose> | <impact> | <handling> |

## API and Integration Boundaries

仅当该 Capability 涉及对外接口或系统集成时填写。

描述：

- 需要提供或消费的业务能力。
- 接口承担的业务职责。
- 输入和输出所表达的业务含义。
- 与外部系统之间的业务交互关系。
- 外部依赖不可用时的业务处理规则。

本节不定义具体 API 契约。

以下内容不属于业务 Spec 的定义范围：

- API 路径。
- HTTP 方法。
- 请求字段和响应字段结构。
- HTTP 状态码。
- 具体接口认证技术。
- 序列化格式和技术协议。

API 契约的唯一正式事实源为 `conventions/API-FACTS.md`，由 backend 负责维护。

前端 `API-CONTRACT.md` 是 API-FACTS 的消费方视图，不是独立事实源。

Spec 可以描述预期的业务接口能力，但不能将尚未实现和验证的接口行为登记为正式 API 事实。

## Acceptance Criteria

列出该 Capability 的整体验收条件。

- [ ] <acceptance-criterion>
- [ ] <acceptance-criterion>

验收条件应能够通过测试、业务操作或可核验的证据确认。

验收条件应与 Requirement 和 Scenario 保持一致，不得引入未经确认的新业务规则。

## Open Questions

记录尚未确认的业务问题。

| ID | Question | Impact | Owner | Status |
|---|---|---|---|---|
| Q-001 | <question> | <impact> | <owner> | open |

没有待确认问题时填写 `None`。

未确认的问题不得作为已生效的业务规则。

## Change History

仅正式 Spec 使用。

| Date | Change ID | Summary |
|---|---|---|
| YYYY-MM-DD | <change-id> | <change-summary> |

只记录已经归档并正式合并到当前 Spec 的 Change。

---

# Change Delta Format

本节仅适用于 Change Delta。

Delta 只记录本次 Change 对正式 Spec 产生的业务规范变化，不重复复制未发生变化的 Requirement。

Delta 中每项变更必须标记以下类型之一：

## ADDED

新增业务 Requirement。

格式：

### ADDED Requirement: <requirement-name>

**ID:** `<new-requirement-id>`

描述新增的完整业务行为。

#### Scenario: <scenario-name>

- **GIVEN**：
- **WHEN**：
- **THEN**：

要求：

- 使用新的 Requirement ID。
- Requirement 和 Scenario 内容完整。
- 不得与当前正式 Spec 中已有的 Requirement ID 冲突。
- 新增内容必须经过必要的业务确认。

## MODIFIED

修改已有业务 Requirement。

格式：

### MODIFIED Requirement: <requirement-name>

**ID:** `<existing-requirement-id>`

**Modification Reason:** <修改原因>

描述修改后的完整业务行为。

#### Scenario: <scenario-name>

- **GIVEN**：
- **WHEN**：
- **THEN**：

要求：

- 保留原 Requirement ID。
- 必须描述修改后的完整业务行为，不能只写局部差异或修改说明。
- 保留未改变且仍然有效的原有业务规则和 Scenario。
- 删除或调整的原有行为必须能够明确识别。
- 不得因为修改某个 Scenario 而意外丢失整个 Requirement 的其他规则。
- 修改内容必须经过必要的业务确认。

## REMOVED

删除已有业务 Requirement 或 Scenario。

### 删除整个 Requirement

格式：

### REMOVED Requirement: <requirement-name>

**ID:** `<existing-requirement-id>`

**Removal Reason:** <删除原因>

说明：

- 被删除的 Requirement 必须存在于 Delta 所依据的正式 Spec 基线中。
- 必须说明删除原因。
- 必须检查其他业务规则是否依赖该 Requirement。
- 如存在替代行为，应在对应 ADDED 或 MODIFIED 中说明。

### 仅删除 Scenario

格式：

### REMOVED Scenario: <requirement-name> / <scenario-name>

**Requirement ID:** `<existing-requirement-id>`

**Scenario:** `<existing-scenario-name>`

**Removal Reason:** <删除原因>

说明：

- 被删除的 Scenario 必须存在于正式 Spec 基线中。
- 仅删除指定 Scenario，不删除所属 Requirement。
- 其他仍然有效的 Scenario 必须保留。
- 如有替代场景，应在对应 ADDED 或 MODIFIED 中说明。

## Delta 示例结构

以下仅展示结构，不代表实际业务内容：

```markdown
# Business Spec Delta

## Metadata

- Document Type: `delta`
- Capability ID: `user-management`
- Capability Name: 用户管理
- Change ID: `add-user-invitation`
- Status: `draft`
- Base Version: `1.0`
- Base Updated: `2026-12-01`
- Created: `2026-12-18`
- Last Updated: `2026-12-18`

## ADDED

### ADDED Requirement: 用户邀请

**ID:** `user-invitation`

#### Scenario: 管理员邀请用户

- **GIVEN**：管理员具有邀请用户的权限。
- **WHEN**：管理员发起邀请。
- **THEN**：系统创建待接受的邀请记录。

## MODIFIED

### MODIFIED Requirement: 用户管理

**ID:** `user-management`

**Modification Reason:** <修改原因>

描述修改后的完整业务行为。

#### Scenario: <场景名称>

- **GIVEN**：
- **WHEN**：
- **THEN**：

## REMOVED

### REMOVED Scenario: 用户管理 / 旧邀请流程

**Requirement ID:** `user-management`

**Scenario:** `旧邀请流程`

**Removal Reason:** <删除原因>
```

---

# Writing Rules

1. 一个 Requirement 描述一项相对独立的业务规则或行为要求。
2. Requirement 必须具有明确、可验证的业务含义。
3. Scenario 使用 GIVEN / WHEN / THEN 描述具体业务场景。
4. 同时覆盖正常流程、异常流程和重要边界条件。
5. 涉及权限、状态、数据范围和业务约束时，不得仅用概括性描述代替具体规则。
6. 涉及并发、重复操作、幂等和失败恢复时，应按业务需要明确预期行为。
7. 使用业务语言描述行为，不将 Controller、Service、DAO、数据库表、接口路径等实现细节写入业务规范。
8. API 契约以 `conventions/API-FACTS.md` 为唯一正式事实源，不得在 Spec 中建立第二套正式契约。
9. 不确定的内容放入 Open Questions，不得将推测写成已确认规则。
10. Requirement ID 使用稳定、可读的标识，一经建立应保持稳定；修改已有 Requirement 时不得随意更换 ID。
11. 正式 Spec 反映当前已确认并生效的业务规则；Change Delta 只描述本次变更相对于正式 Spec 基线的变化。
12. Delta 必须记录 Base Version 和 Base Updated。
13. MODIFIED 必须保留原 Requirement ID，并描述修改后的完整业务行为。
14. REMOVED 必须明确删除对象，可以是整个 Requirement，也可以是单个 Scenario。
15. 跨 Project 的同一业务变化应维护在同一份 Capability Spec Delta 中，不按 Project 拆分业务规范。
16. Requirement 的工程实现归属、模块划分和任务分工在 Design 和 Tasks 中定义，不在业务 Spec 中定义。
17. Change 未完成归档前，不得提前将其 Delta 合并到正式 Spec。
18. 归档时必须重新读取最新正式 Spec，检查 Delta 与当前基线的冲突后再执行合并。
19. 正式 Spec 的版本和更新时间只在正式归档合并时更新。
20. Delta 的状态只表示 Delta 文档状态，Change 生命周期状态以对应 `proposal.md` 为准。