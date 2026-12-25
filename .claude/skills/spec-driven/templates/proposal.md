# Proposal: <Change Title>

> Change ID: `<change-id>`
> Status: `draft`
> Level: `<lightweight / standard / major>`
> Created: `<YYYY-MM-DD>`
> Updated: `<YYYY-MM-DD>`

## 1. Background

### 1.1 Problem

描述当前存在的问题、业务痛点或需要实现的目标。

### 1.2 Context

说明需求来源、业务背景、现有系统情况及相关约束。

### 1.3 Current Behavior

描述当前系统的实际行为。

如果涉及多个 Project，应分别说明相关现状。

### 1.4 Investigation Findings

记录 Explore 阶段的主要调查结论。

包括但不限于：

- 已确认的现有业务规则。
- 相关正式 Spec 和历史 Change。
- 涉及 Project 的现有实现及可复用能力。
- 相关架构、技术规范和工程约束。
- 已发现的业务、技术和工程冲突。
- 已识别的风险、假设和待确认事项。

调查结论应区分已确认事实、推测和待确认事项。

Explore 不单独生成阶段文档，调查结果统一记录在本 Proposal 中。

## 2. Goals

明确本次 Change 希望达到的目标。

- <目标一>
- <目标二>

目标应当能够通过后续 Spec 和 Verification 判断是否达成。

## 3. Scope

### 3.1 In Scope

本次 Change 包含的工作：

- <范围一>
- <范围二>

### 3.2 Out of Scope

本次 Change 明确不处理的内容：

- <范围一>
- <范围二>

### 3.3 Affected Capabilities

| Capability | 影响说明 |
|---|---|
| `<capability-id>` | <影响说明> |

### 3.4 Affected Projects

| Project | 影响说明 | 是否需要实施 |
|---|---|---|
| frontend | <影响说明> | <是/否> |
| backend | <影响说明> | <是/否> |
| testing | <影响说明> | <是/否> |

说明：

- Project 仅包括 frontend、backend、testing。
- 不涉及的 Project 填写「否」，并说明无需实施的原因。
- 同一业务意图涉及多个 Project 时，仍由当前一个 Change 统一管理。
- 不得为了区分 Project 而拆分同一业务 Change。

## 4. Proposed Solution

简要描述拟采用的解决方向。

本章节说明总体思路，不替代后续 Spec 和 Design。

未经确认的方案应标记为候选方案或待讨论方案，不得直接视为已确定的实施约束。

### 4.1 Business Changes

说明业务行为方面的主要变化。

具体业务规则和验收场景在后续 Spec / Delta 中定义。

### 4.2 Engineering Changes

说明可能涉及的工程调整，例如：

- 前端页面和交互。
- 后端领域逻辑和应用服务。
- API 契约及接口接入。
- 数据结构和数据迁移。
- 自动化测试和端到端验证。
- 部署、配置和运行环境。

仅列出本次实际涉及的内容。

### 4.3 API Contract Impact

说明是否涉及 API 契约变化。

- 是否涉及 API 契约变化：<是 / 否 / 待确认>
- 影响范围：<相关接口或业务能力>
- 预期变化：<简要描述>
- 后端实现和验证要求：<说明>
- 前端消费方视图同步要求：<说明>

API 契约规则：

- `conventions/API-FACTS.md` 是 API 契约唯一正式事实源。
- API-FACTS 由 backend 负责维护。
- 本 Proposal 可以描述预期契约变化，但不能将尚未实现和验证的接口登记为正式事实。
- 前端 `API-CONTRACT.md` 是 API-FACTS 的消费方视图，不是独立事实源。
- 具体契约设计、实施和同步安排在后续 Design 和 Tasks 中明确。

不涉及 API 契约变化时填写：不涉及。

## 5. Dependencies

说明本次变更依赖的条件和外部因素。

| Dependency | Description | Status |
|---|---|---|
| <依赖项> | <说明> | <已满足 / 待满足 / 不适用> |

依赖项可以包括：

- 其他业务能力或已有功能。
- 其他 Change 的实施结果。
- 外部系统或第三方服务。
- 测试环境、数据和账号。
- 部署、配置和基础设施条件。
- 用户或业务方提供的资料和决策。

如果依赖尚未满足，应明确其对实施顺序和进度的影响。

## 6. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| <风险> | <影响> | <应对措施> |

重点识别与本次变更有关的：

- 业务规则和业务流程风险。
- 架构和工程实现风险。
- 权限、安全和数据隔离风险。
- 数据迁移和数据一致性风险。
- API 兼容性风险。
- 外部依赖和运行环境风险。
- 部署、回滚和故障恢复风险。

仅记录实际相关的风险，不需要机械填写所有类别。

## 7. Acceptance Overview

简要说明本次变更最终需要满足的验收目标。

- <验收目标一>
- <验收目标二>

具体业务验收条件在 Spec / Delta 中定义，具体验证方式和实际结果在 Verification 中记录。

本章节只描述验收目标，不代替详细业务场景、测试用例和验证证据。

## 8. Open Questions

记录尚未明确、需要用户或业务方确认的问题。

| Question | Impact | Decision |
|---|---|---|
| <问题> | <影响> | <待确认> |

没有待确认事项时填写：无。

注意：

- 未确认事项不得作为已确定的业务规则或技术约束。
- 影响当前阶段继续推进的关键问题，应暂停相关工作。
- 决策完成后，应更新对应内容，并在 Decisions 中记录决策依据。

## 9. Decisions

记录与本次 Change 有关的重要决策。

| Date | Decision | Rationale |
|---|---|---|
| <YYYY-MM-DD> | <决策内容> | <决策依据> |

决策可以包括：

- 业务规则确认。
- 变更范围调整。
- 技术方案选择。
- 架构和接口设计决策。
- 风险接受和处理方式。
- 变更档位调整。
- 用户对阶段审核结果的确认。

未经确认的候选方案不得记录为正式决策。

## 10. Review and Confirmation

记录本次 Change 各阶段的重要审核和用户确认情况。

### 10.1 Review Records

| Stage | Reviewer | Date | Result | Findings / Reference |
|---|---|---|---|---|
| <阶段> | <审核者> | <YYYY-MM-DD> | <Pass / Conditional Pass / Fail / Pending Confirmation> | <审核结论或记录位置> |

### 10.2 User Confirmations

| Stage / Item | Confirmation Content | Date | Result |
|---|---|---|---|
| <阶段或事项> | <确认内容> | <YYYY-MM-DD> | <已确认 / 未确认> |

说明：

- 只记录实际发生的审核和确认。
- 不要求所有阶段都必须存在用户确认记录，具体以 Change 档位和工作流门禁为准。
- 重大档位的 Proposal、Spec、Design、Tasks 必须分别满足对应的用户确认要求。
- 标准档位按照工作流规定执行 Proposal 和 Delta Spec 的阶段确认。
- 轻量档位按照轻量流程执行，不得人为增加不必要的确认门禁。
- Conditional Pass 必须记录后续处理要求，不能替代关键事项确认。

## 11. Lifecycle History

记录 Change 生命周期状态的实际变化。

| Date | From | To | Reason |
|---|---|---|---|
| <YYYY-MM-DD> | <原状态> | <新状态> | <状态变化依据> |

状态定义和流转规则以 `references/change-structure.md` 为准。

状态包括：

- `draft`
- `confirmed`
- `specified`
- `planned`
- `applying`
- `archiving`
- `archived`
- `cancelled`

说明：

- Proposal 创建时状态为 `draft`。
- 仅在实际满足对应状态的进入条件后更新状态。
- 状态变化必须记录真实日期和原因。
- 不得仅因为文件已创建或审核记录已填写，就提前推进状态。
- `archived` 和 `cancelled` 为终态。
- 终态 Change 不得继续推进正常生命周期。

## 12. Revision History

| Version | Date | Changes | Confirmation |
|---|---|---|---|
| v0.1 | <YYYY-MM-DD> | 初始提案 | 待确认 |