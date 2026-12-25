# Technical Design

> 本文件描述当前 Change 的技术实现方案。
>
> - Design 必须以已确认的 Proposal 和 Spec 为依据，不得自行改变业务需求。
> - 本文件关注系统如何实现业务要求，不重复编写业务规范。
> - Design 由相关专业 Skills 协作形成，跨 Project 的整体方案由 `fullstack-dev` 汇总。
> - 轻量变更可以省略 Design；标准变更根据复杂度决定设计深度；重大变更必须形成完整 Design。
> - 本文件中的设计状态和评审结果不替代 Proposal 中的 Change 生命周期状态。

---

## Metadata

- Change ID: `<change-id>`
- Status: `draft | confirmed`
- Level: `lightweight | standard | major`
- Created: `YYYY-MM-DD`
- Updated: `YYYY-MM-DD`
- Related Proposal: `spec-driven/changes/<change-id>/proposal.md`
- Related Specs:
  - `spec-driven/changes/<change-id>/specs/<capability-id>/spec.md`

说明：

- `draft`：设计正在编写或修订。
- `confirmed`：设计已按当前 Change 的门禁要求确认。
- Design Status 只表示设计文档自身状态，不代表 Change 生命周期状态。
- Change 生命周期状态统一记录在 `proposal.md`。
- 如果设计发生影响业务行为的变化，必须先回到 Proposal 和 Spec 更新相关内容，不能只修改 Design。

---

## 1. Design Overview

### 1.1 Objective

说明本次技术设计要解决的问题，以及需要实现的目标。

### 1.2 Design Scope

说明本次设计涉及的范围。

**Included:**

- <included-item>

**Excluded:**

- <excluded-item>

### 1.3 Affected Projects

| Project | Affected Scope | Responsibility |
|---|---|---|
| frontend | <scope> | <responsibility> |
| backend | <scope> | <responsibility> |
| testing | <scope> | <responsibility> |

要求：

- 仅列出实际受影响的 Project。
- 明确各 Project 的职责和交付边界。
- 不涉及的 Project 不必列出。
- `shared` 不是独立 Project；涉及共享内容时，必须明确具体文件归属及其所在 Project。

### 1.4 Design Basis

列出本次设计依据。

| Source | Version / Date | Purpose |
|---|---|---|
| Proposal | <version-or-date> | 变更目标和范围 |
| Spec Delta | <version-or-date> | 已确认的业务行为变化 |
| Existing Conventions | <version-or-date> | 工程规范和技术约束 |
| Existing Architecture | <version-or-date> | 当前系统架构和实现 |

---

## 2. Existing Architecture

说明与本次变更相关的现有架构和实现情况。

### 2.1 Existing Components

| Component / Module | Project | Current Responsibility | Relevance |
|---|---|---|---|
| <component> | <project> | <responsibility> | <relationship> |

### 2.2 Existing Flows

描述当前业务链路及其关键调用关系。

必要时使用 Mermaid 图表达。

### 2.3 Existing Data and Interfaces

说明与本次变更相关的现有数据对象、接口和外部依赖。

只记录实际核实过的内容，并注明相关事实来源。

### 2.4 Constraints

列出本次设计必须遵循的现有约束，包括但不限于：

- 项目架构和模块边界。
- 已有技术规范和编码约束。
- 现有 API 契约。
- 数据和权限边界。
- 部署环境及外部依赖。
- 兼容性要求。
- 现有系统的运行和运维约束。

不得将尚未核实的假设描述为现有架构事实。

---

## 3. Proposed Architecture

### 3.1 Overall Solution

描述整体实现方案，以及各部分之间的协作关系。

明确：

- 核心实现思路。
- 主要组件和模块。
- 各 Project 的职责。
- 关键业务链路如何实现。
- 与现有系统的关系。
- 需要新增或调整的能力。

### 3.2 Component Responsibilities

| Component / Module | Responsibility | Project | Change Type |
|---|---|---|---|
| <component> | <responsibility> | <project> | add / modify / reuse / remove |

明确职责归属，避免重复实现和跨模块职责混乱。

### 3.3 Interaction Flow

描述关键业务流程涉及的组件、调用关系和数据流转。

必要时使用 Mermaid 图表达。

跨 Project 的流程应明确：

- 前端发起的操作。
- 后端承担的业务处理。
- 外部系统参与的环节。
- 数据传递和状态变化。
- 异常处理及结果反馈。

### 3.4 Design Decisions

记录关键技术决策及其依据。

| ID | Decision | Reason | Alternatives | Status |
|---|---|---|---|---|
| D-001 | <decision> | <reason> | <alternatives> | confirmed / pending |

要求：

- 记录会影响架构、模块边界、数据、接口、安全或后续扩展的关键决策。
- 说明选择当前方案的原因。
- 对重要替代方案说明不采用的原因。
- 尚未确定的决策标记为 `pending`，不得按已确认方案推进受其影响的工作。

---

## 4. Domain Design

仅当变更涉及后端领域模型或业务规则实现时填写。

### 4.1 Bounded Context and Module

说明涉及的限界上下文、模块及其职责。

### 4.2 Domain Model

说明相关 Entity、Aggregate、Value Object、Domain Service、Domain Event 等领域概念。

| Domain Element | Responsibility | Module | Notes |
|---|---|---|---|
| <element> | <responsibility> | <module> | <notes> |

不要求机械地为每项业务创建领域对象，应依据实际业务复杂度设计。

### 4.3 Aggregate and Consistency

说明：

- 聚合边界。
- 聚合内部的一致性要求。
- 跨聚合协作方式。
- 事务边界。
- 并发和一致性处理。

### 4.4 Domain Rules

说明领域层需要保证的核心业务不变量。

这些规则必须来源于已确认的 Spec，不得在 Design 中自行增加业务规则。

### 4.5 Application Flow

说明应用层如何组织用例、协调领域对象和外部依赖。

具体设计遵循项目现有 DDD 规范。

### 4.6 Infrastructure and External Ports

仅当涉及外部依赖或基础设施适配时填写。

说明：

- 需要接入的外部能力。
- Application Port 或 Domain Repository 的职责。
- Infrastructure 实现和适配方式。
- 外部依赖失败时的处理边界。

---

## 5. Data Design

仅当变更涉及数据结构、数据关系或数据处理规则时填写。

### 5.1 Data Model

说明涉及的数据对象及其关系。

必要时使用 ER 图或其他图示表达。

### 5.2 Data Changes

| Data Object | Change Type | Description | Migration Required |
|---|---|---|---|
| <object> | add / modify / remove | <description> | yes / no |

### 5.3 Data Integrity

说明：

- 唯一性约束。
- 数据完整性。
- 关联关系。
- 并发写入约束。
- 数据一致性。
- 数据访问和隔离要求。

### 5.4 Data Migration

说明历史数据迁移、初始化、回填和兼容处理方案。

涉及迁移时，应明确：

- 迁移范围。
- 执行方式。
- 执行顺序。
- 数据校验方式。
- 失败处理和恢复方式。
- 是否支持重复执行。

不涉及数据迁移时填写 `None`。

---

## 6. API and Integration Design

仅当变更涉及 API 或系统集成时填写。

### 6.1 API Contract

说明涉及的接口及其契约变化。

| API / Business Capability | Change Type | Contract Source | Provider | Consumer |
|---|---|---|---|---|
| <api-or-capability> | add / modify / remove | `conventions/API-FACTS.md` | <provider> | <consumer> |

API 契约规则：

1. `conventions/API-FACTS.md` 是 API 契约唯一正式事实源，由 backend 负责维护。
2. 前端 `API-CONTRACT.md` 是 API-FACTS 的消费方视图，不是独立事实源。
3. Design 可以描述预期接口契约和实现方案，但不得将尚未实现、验证的接口行为登记为正式 API 事实。
4. API-FACTS 只有在 backend 完成实际实现并验证后才能更新。
5. 前后端接口实现和调用必须以正式 API-FACTS 为依据。
6. 如果本次变更不涉及 API 契约变化，应明确填写 `None`。

### 6.2 Request and Response

说明关键请求参数、响应结构、字段语义和校验约束。

本节用于说明设计方案，不维护第二份正式 API 契约。

具体接口定义以 `conventions/API-FACTS.md` 为准；尚未实现的预期契约应明确标记为设计内容。

### 6.3 Authentication and Authorization

说明：

- 身份识别方式。
- 操作权限判断。
- 资源访问控制。
- 租户及数据范围控制。
- 权限校验责任归属。
- 未授权和越权访问的处理方式。

### 6.4 Error Handling

说明：

- 接口错误。
- 业务异常。
- 参数校验错误。
- 权限错误。
- 外部依赖异常。
- 超时和网络异常。

明确错误处理责任和结果传递方式。

### 6.5 Integration Flow

描述前后端或外部系统之间的交互过程。

涉及多个系统时，明确：

- 调用方向。
- 数据交换内容。
- 调用顺序。
- 超时和重试。
- 幂等要求。
- 异常恢复。

---

## 7. Frontend Design

仅当变更涉及前端功能或交互时填写。

### 7.1 Page and Component Structure

说明涉及的页面、组件及其职责。

| Page / Component | Responsibility | Change Type |
|---|---|---|
| <component> | <responsibility> | add / modify / reuse / remove |

### 7.2 Interaction Design

说明：

- 页面状态。
- 用户操作。
- 操作反馈。
- 加载状态。
- 空状态。
- 错误状态。
- 异常交互。
- 权限不足时的展示行为。

### 7.3 Data Flow

说明前端数据获取、状态管理和提交过程。

明确：

- 数据来源。
- API 调用关系。
- 页面状态更新。
- 表单校验。
- 数据缓存或刷新策略（如适用）。

### 7.4 Prototype Reference

记录相关原型或页面参考。

| Reference | Location | Purpose |
|---|---|---|
| <reference> | <path-or-url> | <purpose> |

原型用于辅助理解页面结构和交互，不作为业务规则的事实来源。

原型与已确认 Spec 不一致时，应先澄清并更新相关文档，不得直接以原型覆盖 Spec。

---

## 8. Security and Permission Design

仅当变更涉及安全、权限或数据访问控制时填写。

说明：

### 8.1 Identity and Subject Boundary

说明身份识别、主体类型和主体边界。

### 8.2 Operation Authorization

说明操作权限的判断方式和责任归属。

### 8.3 Resource Access Control

说明资源访问控制及数据范围限制。

### 8.4 Tenant and Data Isolation

说明租户隔离、数据归属和跨租户访问约束。

### 8.5 Sensitive Data Protection

说明敏感数据的访问、传输、存储和展示保护要求。

### 8.6 Security Audit

说明需要记录的安全审计行为及审计要求。

### 8.7 Security Risks

说明越权访问、数据泄露、重放、伪造等与本次变更相关的安全风险及防护措施。

---

## 9. Failure and Recovery Design

说明关键异常场景及其处理方式。

| Failure Scenario | Impact | Handling | Recovery |
|---|---|---|---|
| <scenario> | <impact> | <handling> | <recovery> |

涉及异步任务、外部服务、消息传递或跨系统操作时，应明确：

- 超时处理。
- 失败重试。
- 幂等策略。
- 重复消息处理。
- 补偿机制。
- 人工介入条件。
- 数据恢复方式。

不能只描述异常发生时的处理，还应说明如何恢复到可接受的业务状态。

---

## 10. Testing Design

说明本次变更需要验证的内容。

测试设计应覆盖已确认的业务要求、关键技术约束和可能受影响的已有功能。

### 10.1 Test Scope

| Test Level | Verification Scope | Responsible Project |
|---|---|---|
| Unit | <scope> | <project> |
| Integration | <scope> | <project> |
| API | <scope> | <project> |
| E2E | <scope> | testing |

根据实际变更选择测试层级，不要求每次变更都覆盖全部层级。

### 10.2 Critical Scenarios

列出必须验证的关键业务场景。

| Scenario | Related Requirement | Expected Result | Test Level |
|---|---|---|---|
| <scenario> | <requirement-id> | <expected-result> | <test-level> |

### 10.3 Regression Scope

说明可能受到影响的已有功能和回归范围。

### 10.4 Test Data and Environment

说明：

- 测试数据要求。
- 测试环境要求。
- 外部依赖要求。
- 数据初始化和清理要求。
- 特殊权限或角色要求。

### 10.5 Testing Responsibility

明确测试工作的职责：

- frontend：负责前端相关验证及必要的工程内测试。
- backend：负责后端相关验证及必要的工程内测试。
- testing：负责独立测试工程中的测试策略、测试用例、自动化测试、执行和测试报告。
- fullstack-dev：负责跨 Project 测试协作、联调和端到端验收协调。

具体测试任务和执行状态在 `tasks.md` 与 `verification.md` 中记录。

---

## 11. Cross-Project Dependencies and Implementation Sequence

仅当变更涉及多个 Project 协作时填写。

### 11.1 Project Dependencies

| Source Project | Target Project | Dependency | Required Output |
|---|---|---|---|
| <project> | <project> | <dependency> | <output> |

说明各 Project 之间的依赖关系。

### 11.2 Implementation Sequence

说明建议的实施顺序及其原因。

例如：

1. 明确后端业务能力和接口约束。
2. 实现后端能力。
3. 更新并核实正式 API 契约。
4. 完成前端接口接入。
5. 完成跨工程联调。
6. 完成独立测试和端到端验证。

以上仅为示例，实际顺序应根据本次变更的依赖关系确定，不得机械套用。

### 11.3 Integration Checkpoints

说明跨 Project 协作中的关键检查点。

| Checkpoint | Preconditions | Expected Result |
|---|---|---|
| <checkpoint> | <preconditions> | <expected-result> |

---

## 12. Deployment and Compatibility

仅当变更涉及部署、配置、数据迁移或兼容性时填写。

### 12.1 Configuration Changes

| Configuration | Change Type | Description | Project |
|---|---|---|---|
| <configuration> | add / modify / remove | <description> | <project> |

### 12.2 Deployment Sequence

说明各 Project 的部署顺序及依赖关系。

### 12.3 Compatibility

说明：

- 新旧版本之间的兼容性要求。
- 前后端版本兼容要求。
- 数据兼容要求。
- 外部系统兼容要求。
- 是否需要灰度或分阶段发布。

### 12.4 Rollback

说明：

- 回滚触发条件。
- 回滚操作方式。
- 数据恢复或补偿要求。
- 回滚后的兼容性处理。
- 无法直接回滚时的替代方案。

---

## 13. Risks and Open Questions

### 13.1 Risks

| ID | Risk | Impact | Mitigation |
|---|---|---|---|
| R-001 | <risk> | <impact> | <mitigation> |

### 13.2 Open Questions

| ID | Question | Impact | Status |
|---|---|---|---|
| Q-001 | <question> | <impact> | open |

没有待确认问题时填写 `None`。

未解决且影响关键设计决策的问题，不得被当作已确认设计继续实施。

---

## 14. Design Review and Confirmation

### 14.1 Review Records

| Date | Reviewer | Result | Findings | Required Actions |
|---|---|---|---|---|
| YYYY-MM-DD | <reviewer> | Pass / Conditional Pass / Fail / Pending Confirmation | <findings> | <actions> |

审核结果定义：

- `Pass`：设计审核通过。
- `Conditional Pass`：满足条件后可以继续，前提是不存在关键业务、安全、架构或数据完整性门禁问题。
- `Fail`：设计存在必须修正的问题。
- `Pending Confirmation`：存在需要用户确认的事项，受影响的工作必须暂停。

### 14.2 User Confirmation

仅在当前 Change 档位和工作流要求用户确认 Design 时填写。

- Confirmation Required: yes / no
- Confirmed By: <user-or-role>
- Confirmed At: YYYY-MM-DD
- Confirmation Scope: <confirmed-scope>

说明：

- 用户确认与技术审核是两件不同的事情。
- 重大变更必须完成 Design 用户确认后才能进入后续任务确认。
- 标准变更按工作流和实际门禁要求执行。
- 轻量变更可以省略 Design，不得人为增加额外确认门禁。

---

## Writing Rules

1. Design 必须以已确认的 Proposal 和 Spec 为依据。
2. 只描述本次变更需要的设计内容，不为填满模板而增加无关章节。
3. 不得将技术实现细节写入业务 Spec，也不得在 Design 中重新定义业务规则。
4. 优先复用现有架构、模块和技术能力，不擅自引入新框架或基础设施。
5. 明确 frontend、backend、testing 三个 Project 的职责和交付边界。
6. `shared` 不是独立 Project；共享内容必须明确具体文件及其归属。
7. API 契约以 `conventions/API-FACTS.md` 为唯一正式事实源，由 backend 维护；前端 `API-CONTRACT.md` 只是消费方视图。
8. 尚未实现和验证的预期 API 契约不得提前登记为正式 API 事实。
9. 涉及跨 Project 协作时，必须说明依赖关系、接口约束、实施顺序和联调方式。
10. 涉及数据、权限、安全和异常处理时，必须给出可执行的设计约束。
11. 设计存在未确认事项时，应明确记录，不得以假设代替决策。
12. 设计发生业务行为变化时，必须先更新 Proposal 和 Spec，并重新经过相应确认门禁。
13. Design Status、Review Result 和 Proposal 中的 Change 生命周期状态相互独立，不得混用。
14. 设计评审通过后，才能依据设计拆分实施任务；轻量变更可以按工作流要求裁剪设计内容。
15. Design 的具体产物由相关专业 Skills 负责，跨 Project 的整体设计由 `fullstack-dev` 汇总协调。