# Spec Format：业务规范格式

## 1. 目的与适用范围

本文档定义正式业务 Spec 和 Change Delta 的统一编写格式。

Spec 用于描述系统应该具备的业务能力、业务规则和可观察行为，是需求分析、设计、开发和测试共同遵循的业务基准。

Spec 不用于描述具体代码实现，也不替代 Project 自身的技术架构文档。

适用范围：

- 正式业务规范：`spec-driven/specs/<capability>/spec.md`
- Change 业务差异：`spec-driven/changes/<change-id>/specs/<capability>/spec.md`

两者采用相同的 Requirement 和 Scenario 表达方式，但所处生命周期和效力不同：

- 正式 Spec：记录已经确认并归档的业务行为基线。
- Change Delta：记录当前 Change 相对于正式 Spec 的业务行为变化。
- Delta 在 Change 归档前不具备正式业务基线效力。
- Change 完成验证并归档后，确认的 Delta 才能合并到正式 Spec。

## 2. 编写原则

### 2.1 描述业务行为，而不是实现方式

Spec 应说明：

- 谁在什么条件下执行什么操作。
- 系统应该产生什么结果。
- 哪些条件允许或禁止该行为。
- 异常情况下系统应该如何处理。
- 哪些结果可以被用户、外部系统或测试观察和验证。

避免将具体技术实现写成业务要求。

不推荐：

- 使用 Redis 缓存用户权限。
- 通过某个 Controller 接口完成审批。
- 使用某张数据库表记录订单状态。

推荐：

- 用户只能查看其被授权访问的业务资源。
- 订单提交后进入待审核状态。
- 审核不通过时，系统必须记录拒绝原因。

具体技术实现应放在 Design 或 Project 技术文档中。

### 2.2 一个 Requirement 表达一个明确行为

Requirement 应具有清晰、独立的业务含义。

- 使用稳定、可读的 Requirement ID。
- 一个 Requirement 不要混合多个无关业务规则。
- 相关场景可以放在同一个 Requirement 下。
- 不同角色、不同状态或不同业务条件下的行为，应明确区分。
- 可以独立验收的行为，优先拆分为独立 Requirement。
- 不要为了减少 Requirement 数量，将大量不同业务规则堆积在一个 Requirement 中。

Requirement ID 在同一个 Capability 内保持稳定。

- 修改既有 Requirement 时原则上保留原 ID。
- 新增 Requirement 时分配新 ID。
- 删除的 ID 不得重新分配给无关业务行为。
- Requirement 拆分或合并时，应明确记录 ID 的保留、废止和引用关系。

### 2.3 场景必须可验证

场景应描述明确的前置条件、触发动作和预期结果。

避免使用：

- 正常处理。
- 合理提示。
- 适当限制。
- 快速响应。
- 确保安全。

这类没有明确判断标准的描述。

如果性能、安全性或其他质量要求属于本次业务验收范围，应给出可验证的指标或判断条件；无法确定时，明确标记待确认事项。

### 2.4 明确边界和异常行为

Spec 不应只描述正常流程，还应根据实际业务需要覆盖：

- 权限不足。
- 资源不存在或不可访问。
- 状态不允许执行操作。
- 重复提交或重复操作。
- 并发操作。
- 外部依赖失败。
- 数据缺失或数据不一致。
- 操作被取消或中断。
- 失败后的重试、恢复或补偿行为。

不要求每个 Requirement 都机械罗列所有异常，只描述与该业务行为相关的情况。

对于可能影响数据正确性、业务一致性、权限安全或资金结果的边界，不能仅因发生概率较低而省略。

### 2.5 业务规则保持唯一和一致

- 同一业务规则原则上只在一个合适的 Capability 中定义。
- 其他 Capability 可以引用该规则，不应复制一套可能产生分歧的定义。
- 引用其他 Capability 时，应使用明确的 Capability 和 Requirement ID。
- 发现不同 Capability 之间存在规则冲突时，应先解决冲突，不得在局部 Spec 中自行创造例外。
- 正式 Spec 与当前代码不一致时，应先核实原因，不得直接将代码行为认定为正式业务规则。

## 3. 正式 Spec 文件结构

正式 Spec 使用以下结构：

```markdown
# <Capability Name>

> Capability ID: `<capability-id>`
> Status: `active`
> Version: `<version>`
> Last Updated: `<YYYY-MM-DD>`

## 1. Purpose

说明该业务能力解决什么问题，以及它的业务边界。

## 2. Scope

### 2.1 In Scope

- 本 Capability 覆盖的业务行为。

### 2.2 Out of Scope

- 明确不属于本 Capability 的内容。

## 3. Actors

| Actor | Description |
|---|---|
| `<actor>` | `<角色说明>` |

## 4. Requirements

### Requirement: <Requirement Name>

ID: `<capability-id>.<requirement-id>`

#### Description

描述该 Requirement 的业务规则和预期行为。

#### Scenarios

##### Scenario: <Scenario Name>

- GIVEN <前置条件>
- WHEN <触发动作>
- THEN <预期结果>
- AND <其他预期结果>

##### Scenario: <Scenario Name>

- GIVEN <前置条件>
- WHEN <触发动作>
- THEN <预期结果>

## 5. Business Rules

记录多个 Requirement 共同遵循的业务规则，避免重复定义。

## 6. Constraints

记录影响业务行为的约束，例如：

- 业务时间限制。
- 数据范围限制。
- 外部业务依赖。
- 合规或组织约束。

## 7. Open Questions

记录尚未明确、需要用户或业务方确认的问题。

没有待确认事项时填写：无。
```

以上结构是推荐模板，不要求所有章节都必须存在。

对于简单 Capability，可以省略没有实际内容的章节；但 Purpose、Requirements 以及必要的业务场景不能省略。

正式 Spec 的状态说明：

- `active`：当前有效的正式业务规范。
- 如果某个 Capability 已整体废止，应按正式基线变更流程处理，不得仅通过修改状态掩盖其业务规则变化。
- 正式 Spec 不使用 Change 的 `draft`、`confirmed`、`applying` 等生命周期状态。

版本管理规则：

- 正式 Spec 合并归档后的有效变化，应更新 Version 和 Last Updated。
- 版本号采用项目统一约定；如果项目尚未定义，保持简单、连续、可追溯即可。
- 版本变化应能够关联到导致变化的 Change ID。
- 不要求每次文字修正都提升版本；仅对正式业务内容变化进行版本更新。

## 4. Requirement 编写规范

### 4.1 Requirement 格式

每个 Requirement 至少包含：

- 名称：表达业务行为。
- ID：在 Capability 内唯一。
- Description：说明核心业务规则。
- Scenarios：说明可以验证的具体场景。

示例：

```markdown
### Requirement: 用户邀请

ID: `user-management.invitation`

#### Description

具有用户管理权限的管理员可以邀请新用户加入当前组织。

邀请必须关联明确的组织和被邀请人。被邀请人完成有效身份验证后，才能接受邀请并加入组织。

#### Scenarios

##### Scenario: 管理员成功发起邀请

- GIVEN 管理员具有当前组织的用户邀请权限
- AND 被邀请人尚未加入当前组织
- WHEN 管理员提交有效的邀请信息
- THEN 系统创建邀请记录
- AND 邀请记录关联当前组织和被邀请人
- AND 系统返回邀请创建结果

##### Scenario: 无邀请权限的用户发起邀请

- GIVEN 当前用户不具有用户邀请权限
- WHEN 当前用户提交邀请请求
- THEN 系统拒绝该操作
- AND 不创建邀请记录
```

### 4.2 Scenario 书写规则

Scenario 使用 GIVEN、WHEN、THEN 描述：

- GIVEN：操作发生前的业务条件。
- WHEN：用户或外部系统触发的动作。
- THEN：系统必须产生的结果。
- AND：补充同一阶段的其他条件或结果。

一个 Scenario 应聚焦一个可独立验证的业务结果。

如果多个场景仅有一个条件不同，可以在同一 Requirement 下分别描述，不要将多个条件压缩成难以阅读的复杂表达式。

Scenario 命名应表达具体业务结果，避免使用“正常情况”“异常情况”“其他情况”等模糊名称。

### 4.3 角色与权限

涉及权限的 Requirement 必须明确：

- 操作主体。
- 目标资源。
- 所需权限或授权条件。
- 授权范围。
- 无权限时的预期行为。

不要只写“管理员可以操作”或“普通用户不能操作”，而应说明管理员和普通用户的业务边界。

如果权限规则由独立的权限 Capability 统一定义，其他 Capability 可以引用该规则，但不得自行创造与其冲突的权限定义。

涉及多租户、组织、部门、资源归属或委托授权时，还应明确：

- 当前操作主体所属的业务范围。
- 目标资源的归属范围。
- 是否允许跨范围访问。
- 授权关系变化后，已有访问权限如何处理。

具体权限模型和技术实现放在 Design 中。

### 4.4 状态与状态转换

涉及业务状态的 Requirement 应明确：

- 状态的业务含义。
- 状态转换的触发条件。
- 允许的状态转换。
- 禁止的状态转换。
- 转换失败时的预期结果。
- 是否存在撤销、取消、重试或恢复行为。

必要时可以使用状态转换表：

| 当前状态 | 触发动作 | 目标状态 | 条件 |
|---|---|---|---|
| 待处理 | 确认 | 已确认 | 操作者具有确认权限 |
| 待处理 | 拒绝 | 已拒绝 | 必须填写拒绝原因 |
| 已确认 | 取消 | 不允许 | 当前业务规则禁止 |

状态名称和转换规则必须与实际业务保持一致，不得仅根据代码中的枚举值推导业务含义。

如果状态转换存在特殊条件，应通过 Scenario 进一步说明。

### 4.5 并发与重复操作

涉及并发、重复提交或重复执行的业务行为时，应根据业务需要明确：

- 重复操作是否允许。
- 重复请求是否产生重复业务结果。
- 并发冲突时以什么结果为准。
- 操作失败后是否允许重试。
- 重试是否会产生重复副作用。
- 是否需要保持业务结果的一致性。

Spec 描述业务期望，例如“同一业务请求不得重复创建有效订单”。

具体通过幂等键、锁、事务或其他技术方式实现，应放在 Design 中。

### 4.6 异常与恢复

对于外部依赖、异步任务或跨系统业务流程，应根据实际业务明确：

- 外部依赖失败时业务如何处理。
- 部分成功时如何识别和处理。
- 任务中断后是否允许恢复。
- 是否需要人工介入。
- 重试或补偿是否改变原有业务状态。
- 失败结果是否需要向用户或外部系统反馈。

不得仅写“系统自动重试”或“失败后恢复”，而不说明业务结果和边界。

## 5. Change Delta 格式

Change Delta 使用正式 Spec 相同的 Requirement 和 Scenario 表达方式，但通过 ADDED、MODIFIED、REMOVED 表示相对正式基线的变化。

推荐结构：

```markdown
# <Capability Name> Delta

> Capability ID: `<capability-id>`
> Change: `<change-id>`
> Status: `draft`
> Base Version: `<正式 Spec 版本>`
> Base Updated: `<正式 Spec 最后更新时间>`

## ADDED Requirements

### Requirement: <New Requirement Name>

ID: `<capability-id>.<requirement-id>`

#### Description

说明新增的业务行为。

#### Scenarios

##### Scenario: <Scenario Name>

- GIVEN <前置条件>
- WHEN <触发动作>
- THEN <预期结果>

## MODIFIED Requirements

### Requirement: <Existing Requirement Name>

ID: `<capability-id>.<requirement-id>`

#### Description

说明修改后的完整业务规则。

#### Scenarios

##### Scenario: <Scenario Name>

- GIVEN <前置条件>
- WHEN <触发动作>
- THEN <修改后的预期结果>

## REMOVED Requirements

### Requirement: <Removed Requirement Name>

ID: `<capability-id>.<requirement-id>`

#### Reason

说明移除原因，以及该行为不再适用的业务依据。

## REMOVED Scenarios

### Scenario: <Removed Scenario Name>

Requirement ID: `<capability-id>.<requirement-id>`

#### Reason

说明移除原因，以及该场景不再适用的业务依据。
```

Delta 元信息说明：

- `Capability ID`：本次变化所属 Capability。
- `Change`：所属 Change ID。
- `Status`：Delta 文档状态，不替代 Change 生命周期状态。
- `Base Version`：编写 Delta 时所依据的正式 Spec 版本。
- `Base Updated`：编写 Delta 时所依据的正式 Spec 更新时间。

如果 Capability 尚无正式 Spec，应明确标记为首次建立基线，不得伪造基线版本。

Delta 的 `Status` 仅用于说明文档状态：

- `draft`：编写中，尚未确认。
- `confirmed`：已通过相应的用户审核，作为本次变更的业务验收基准。
- `merged`：已在归档过程中合并到正式 Spec。

Change 是否处于 `specified`、`applying` 或 `archived`，以 `proposal.md` 中的生命周期状态为准。

### 5.1 ADDED

新增正式基线中不存在的 Requirement。

要求：

- 分配新的 Requirement ID。
- 描述完整业务行为。
- 提供必要的场景和边界条件。
- 检查是否与现有 Requirement 重复或冲突。

### 5.2 MODIFIED

修改正式基线中已经存在的 Requirement。

要求：

- 保留原 Requirement ID。
- 写出修改后的完整 Requirement，不要只写修改片段。
- 保留未改变的原有业务规则和有效场景。
- 明确本次修改与原有行为的差异。
- 检查是否影响其他 Capability 或 Project。
- 不得因为局部修改而无意删除原有业务行为。

MODIFIED 表达的是修改后的完整业务定义，而不是变更说明。

例如，原 Requirement 包含三个有效 Scenario，本次只修改其中一个场景，应在修改后的 Requirement 中保留另外两个仍然有效的 Scenario。

### 5.3 REMOVED

删除正式基线中已经存在的 Requirement 或 Scenario。

要求：

- 使用原 Requirement ID 或 Scenario 名称进行追溯。
- 说明移除原因。
- 说明是否存在替代行为。
- 评估对其他 Requirement、Capability 和 Project 的影响。

删除粒度：

- 整个 Requirement 不再成立时，使用 REMOVED Requirements。
- 只有某个 Scenario 不再成立，而 Requirement 仍然有效时，使用 REMOVED Scenarios，并在对应 Requirement 的 MODIFIED 内容中体现剩余有效行为。
- 仅修改 Scenario 的预期结果时，应根据实际变化使用 MODIFIED，而不是 REMOVED。

不得为了删除一个场景而误删整个 Requirement。

## 6. Requirement ID 管理

Requirement ID 应稳定、唯一且具有可读性。

建议格式：

`<capability-id>.<requirement-name>`

例如：

- `user-management.invitation`
- `user-management.member-removal`
- `order-management.order-cancellation`

命名规则：

- 使用 kebab-case。
- 使用稳定的业务含义命名。
- 避免使用类名、方法名、表名、页面名称或临时技术术语。
- 同一个 Capability 内不得出现重复 ID。
- ID 应尽量简短，但不能因过度简化而失去业务辨识度。

管理规则：

1. ID 在同一 Capability 内唯一。
2. Requirement 修改时原则上保留原 ID。
3. Requirement 删除后，不得将原 ID 分配给无关的新 Requirement。
4. Requirement 拆分时，保留最能代表原业务含义的 ID，其余分配新 ID。
5. Requirement 合并时，确定一个保留 ID，并记录其他 ID 的废止关系。
6. Capability 更名或迁移时，应评估 ID 引用影响，不能机械批量修改。
7. Requirement ID 发生变化时，应保留旧 ID 与新 ID 的对应关系，确保历史 Change、测试和设计引用仍可追溯。

## 7. 多 Project 业务规范

同一业务能力可能由 frontend、backend、testing 三个 Project 共同实现，但业务 Spec 只维护一份。

Spec 描述业务要求，不按 Project 分割。

必要时可以在 Design 或 Tasks 中说明工程映射：

| Requirement | frontend | backend | testing |
|---|---|---|---|
| 用户邀请 | 邀请页面及交互 | 邀请业务处理 | 邀请流程验证 |
| 邀请权限 | 按权限控制页面操作 | 执行权限校验 | 权限边界验证 |

该表仅用于说明实施责任，不构成新的业务规范。

管理原则：

- 一个 Requirement 可以由多个 Project 共同实现。
- 不要求每个 Requirement 都必须涉及全部 Project。
- Project 的实现边界由各自工程规范和 Design 决定。
- 不得因为 Project 不同而维护多份互相独立的业务规则。
- 每条 Requirement 都应能够追溯到相应的实施任务和验证结果。

## 8. Open Questions 管理

Open Questions 用于记录尚未得到明确结论的问题。

每项问题建议包含：

- 问题描述。
- 影响的 Requirement。
- 当前已知信息。
- 需要确认的决策。
- 未确认时对设计或实施的影响。

规则：

- 关键业务规则未确认时，不得将相关 Spec 标记为已确认。
- 不得自行将推测写成正式业务规则。
- 用户确认后，将结论更新到对应 Requirement 或 Business Rules。
- 已解决的问题应从 Open Questions 中移除，必要时在 Change 决策记录中保留依据。
- 不影响当前业务行为定义的非关键问题，可以保留为待确认事项，但必须明确其影响范围。

## 9. Spec 与其他文档的边界

| 文档 | 负责描述 | 不负责描述 |
|---|---|---|
| Proposal | 为什么变更、目标和范围 | 完整业务规则 |
| Spec / Delta | 业务规则、业务行为、验收场景 | 代码实现细节、正式 API 契约定义 |
| Design | 领域设计、架构方案、工程实现决策 | 替代业务规范 |
| API-FACTS | 已实现并验证的正式 API 契约事实，由 backend 维护 | 替代业务 Spec |
| API-CONTRACT | 前端对 API-FACTS 的消费方视图 | 独立定义或修改正式 API 契约 |
| Tasks | 实施任务、工程归属、依赖和完成状态 | 重新定义业务规则 |
| Verification | 验证方案、实际结果、缺陷和验收结论 | 虚构测试结果 |
| Project 技术文档 | 工程架构、编码规范、接口实现约束 | 取代跨 Project 业务基线 |

API 契约相关规则：

- Spec 可以描述业务所需的接口能力、输入输出的业务含义和业务结果。
- Spec 不负责定义正式 API 路径、HTTP 方法、请求字段、响应结构等接口契约事实。
- 预期 API 契约变更应在 Proposal 或 Design 中记录。
- `conventions/API-FACTS.md` 是 API 契约唯一正式事实源，由 backend 维护。
- 后端完成接口实现并通过必要验证后，才能更新 API-FACTS。
- frontend 的 `API-CONTRACT.md` 是消费方视图，不是独立事实源。

## 10. 最终检查

Spec 或 Delta 完成后，至少检查：

- [ ] Capability 的业务边界清晰。
- [ ] Requirement 的业务意图明确。
- [ ] Requirement ID 唯一且稳定。
- [ ] 关键角色、权限和资源范围明确。
- [ ] 业务状态及状态转换没有歧义。
- [ ] 关键正常场景和异常场景已覆盖。
- [ ] 适用的并发、重复操作和恢复场景已覆盖。
- [ ] 场景具备可验证的预期结果。
- [ ] 没有将技术实现细节误写成业务要求。
- [ ] Delta 正确区分 ADDED、MODIFIED、REMOVED。
- [ ] MODIFIED Requirement 保留原 ID 并描述完整修改后行为。
- [ ] MODIFIED 未遗漏仍然有效的原有业务规则和场景。
- [ ] REMOVED 的删除粒度正确，没有误删整个 Requirement。
- [ ] Delta 的基线版本与正式 Spec 一致。
- [ ] 没有与其他 Capability 的正式规则冲突。
- [ ] 未确认的问题已明确标记。
- [ ] API 契约事实与业务 Spec 的边界清楚。
- [ ] 跨 Project 的业务要求保持统一，没有重复维护不同版本。
- [ ] 每条 Requirement 均可追溯到实施任务和验证场景。