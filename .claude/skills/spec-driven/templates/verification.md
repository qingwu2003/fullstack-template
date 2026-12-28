# Change Verification

> 本文件记录当前 Change 的验证过程、验证证据和最终结论。
>
> - Verification 必须基于已确认的业务 Spec、Design、Tasks 和验收条件。
> - 本文件是当前 Change 的唯一验证结果和验证证据汇总。
> - 不得将代码编译通过、单元测试通过或局部功能正常直接等同于整个业务变更验收通过。
> - 验证结果必须反映真实执行情况，未执行、被阻塞或失败的验证不得标记为通过。
> - Verification 由相关 Project 的专业 Skill 协作完成；独立测试工程的测试执行和报告由 `test-dev` 负责，跨 Project 验收由 `fullstack-dev` 协调。

---

## Metadata

- Change ID: `<change-id>`
- Status: `Not Run | Passed | Failed | Blocked`
- Created: `YYYY-MM-DD`
- Updated: `YYYY-MM-DD`
- Verified By: `<user-or-role>`
- Verification Date: `YYYY-MM-DD`

说明：

- `Not Run`：尚未完成必要验证，或尚未形成有效的整体验证结论。
- `Passed`：所有适用的必需验证项通过，满足验收条件。
- `Failed`：存在未解决的必需验证失败项，或未满足必要验收条件。
- `Blocked`：必要验证因环境、依赖、权限或待确认事项无法执行。
- 单项验证状态和整体 Verification 状态均使用 `Passed / Failed / Not Run / Blocked`。
- 本文件不设置 `in_progress` 状态。验证过程中的进度和已执行结果记录在各验证章节中。
- 整体 `Status` 按 §8.2 由单项结果与 Required 范围汇总得出，不等同于任一单项状态。
- Change 生命周期状态仍以 `proposal.md` 为准。

---

## 1. Verification Overview

### 1.1 Verification Objective

说明本次验证要确认的业务行为、技术实现和交付结果。

### 1.2 Verification Basis

| Source | Version / Date | Verification Purpose |
|---|---|---|
| Proposal | <version-or-date> | 变更目标和验收范围 |
| Spec Delta | <version-or-date> | 本次业务行为变化 |
| Design | <version-or-date> | 技术实现约束 |
| Tasks | <version-or-date> | 实际实施范围和任务完成情况 |

### 1.3 Verification Scope

| Scope | Required | Description |
|---|---|---|
| Business Requirements | yes / no | <scope> |
| Backend | yes / no | <scope> |
| Frontend | yes / no | <scope> |
| API Integration | yes / no | <scope> |
| End-to-End Flow | yes / no | <scope> |
| Regression | yes / no | <scope> |
| Data Migration | yes / no | <scope> |
| Security and Permissions | yes / no | <scope> |
| Engineering Bootstrap | yes / no | <scope>（涉及工程初始化任务时核对） |

要求：

- 只列出本次变更实际涉及的验证范围。
- `Required` 为 `yes` 的项目必须完成验证，或者明确记录阻塞及处理决定。
- 不适用的项目可以填写 `no`，并说明原因。
- 不得为了得到通过结论而将实际必需的验证范围改为不需要。

### 1.4 Verification Environment

- Environment: <environment>
- Backend Version: <version>
- Frontend Version: <version>
- Testing Version: <version-or-na>
- Database / Data Version: <version>
- Test Account / Role: <account-or-role>
- Test Data: <test-data>
- External Dependencies: <dependencies>

不适用的项目填写 `N/A`，不得虚构环境或版本信息。

### 1.5 Execution Records

| ID | Executed By | Project / Skill | Execution Date | Scope | Result |
|---|---|---|---|---|---|
| EXEC-001 | <executor> | <project / skill> | YYYY-MM-DD | <scope> | Passed / Failed / Not Run / Blocked |

说明：

- 不同 Project 或不同批次的验证可以分别记录。
- 记录实际执行者和执行时间。
- 结果必须与对应验证项及证据保持一致。
- 尚未执行的验证可以暂不填写执行记录。

---

## 2. Requirement Verification

逐项验证本次变更涉及的业务 Requirement 和对应 Scenario。

| Requirement ID | Scenario | Required | Expected Result | Actual Result | Status | Evidence |
|---|---|---|---|---|---|---|
| <requirement-id> | <scenario> | yes | <expected> | <actual> | Passed / Failed / Not Run / Blocked | <evidence> |

验证要求：

1. 必须覆盖本次变更涉及的 Requirement。
2. 关键业务规则和异常场景不得遗漏。
3. Expected Result 必须来自已确认的 Spec。
4. Actual Result 必须来自真实执行结果。
5. 未执行的场景标记为 `Not Run`。
6. 因环境、依赖或权限问题无法执行的场景标记为 `Blocked`。
7. 发现实际行为与预期不一致时标记为 `Failed`。
8. 每项验证应关联对应证据。

---

## 3. Technical Verification

根据本次变更涉及的技术范围选择验证项。

### 3.1 Backend Verification

| Item | Required | Expected Result | Actual Result | Status | Evidence |
|---|---|---|---|---|---|
| Compilation | yes / no | <expected> | <actual> | Passed / Failed / Not Run / Blocked | <evidence> |
| Unit Tests | yes / no | <expected> | <actual> | Passed / Failed / Not Run / Blocked | <evidence> |
| Integration Tests | yes / no | <expected> | <actual> | Passed / Failed / Not Run / Blocked | <evidence> |
| Architecture Tests | yes / no | <expected> | <actual> | Passed / Failed / Not Run / Blocked | <evidence> |
| Data Integrity | yes / no | <expected> | <actual> | Passed / Failed / Not Run / Blocked | <evidence> |

根据实际变更选择适用项目，不要求每次变更都执行全部项目。

### 3.2 Frontend Verification

| Item | Required | Expected Result | Actual Result | Status | Evidence |
|---|---|---|---|---|---|
| Build | yes / no | <expected> | <actual> | Passed / Failed / Not Run / Blocked | <evidence> |
| Page Rendering | yes / no | <expected> | <actual> | Passed / Failed / Not Run / Blocked | <evidence> |
| Interaction | yes / no | <expected> | <actual> | Passed / Failed / Not Run / Blocked | <evidence> |
| Error Feedback | yes / no | <expected> | <actual> | Passed / Failed / Not Run / Blocked | <evidence> |
| Permission Display | yes / no | <expected> | <actual> | Passed / Failed / Not Run / Blocked | <evidence> |

根据实际变更选择适用项目。

### 3.3 API Contract Verification

仅当变更涉及 API 契约时填写。

| API / Contract | Verification Item | Expected Result | Actual Result | Status | Evidence |
|---|---|---|---|---|---|
| <api> | <contract-item> | <expected> | <actual> | Passed / Failed / Not Run / Blocked | <evidence> |

重点检查：

- 请求和响应结构是否符合正式 API 契约。
- 字段名称、类型、必填约束和语义是否一致。
- 错误响应及异常处理是否符合约定。
- 前后端是否存在契约不一致。
- API-FACTS 是否与 backend 实际实现一致。
- 前端 API-CONTRACT 是否与 API-FACTS 保持一致。

API 契约规则：

- `conventions/API-FACTS.md` 是唯一正式 API 契约事实源，由 backend 维护。
- 前端 `API-CONTRACT.md` 是消费方视图，不是独立事实源。
- 尚未实现和验证的接口行为不得登记为正式 API 事实。

### 3.4 Cross-Project Integration

仅当变更涉及多个 Project 时填写。

| Integration Flow | Required | Expected Result | Actual Result | Status | Evidence |
|---|---|---|---|---|---|
| <flow> | yes | <expected> | <actual> | Passed / Failed / Not Run / Blocked | <evidence> |

必须验证实际协作链路，不得仅凭各 Project 分别测试通过就认定联调完成。

---

## 4. End-to-End Verification

仅当变更涉及完整业务流程时填写。

### 4.1 Business Flow

描述需要验证的完整业务链路，并关联对应 Requirement。

### 4.2 Execution Steps

| Step | Operation | Expected Result | Actual Result | Status | Evidence |
|---|---|---|---|---|---|
| 1 | <operation> | <expected> | <actual> | Passed / Failed / Not Run / Blocked | <evidence> |
| 2 | <operation> | <expected> | <actual> | Passed / Failed / Not Run / Blocked | <evidence> |
| 3 | <operation> | <expected> | <actual> | Passed / Failed / Not Run / Blocked | <evidence> |

### 4.3 End-to-End Result

说明：

- 完整业务链路是否真正跑通。
- 是否涉及人工介入。
- 是否使用模拟依赖或测试替代服务。
- 是否存在尚未验证的环节。
- 实际结果是否满足已确认的业务验收条件。

不能将使用模拟依赖验证的结果描述为真实生产环境验证结果。

---

## 5. Regression Verification

仅当本次变更可能影响已有功能时填写。

| Existing Capability | Regression Scope | Expected Result | Actual Result | Status | Evidence |
|---|---|---|---|---|---|
| <capability> | <scope> | <expected> | <actual> | Passed / Failed / Not Run / Blocked | <evidence> |

说明：

- 选择可能受到本次变更影响的已有功能。
- 记录实际执行的回归测试。
- 未执行的回归项必须明确标记。
- 不得将未覆盖的功能描述为回归通过。
- 不要求对完全不受影响的功能进行无差别全量回归。

---

## 6. Defects and Issues

### 6.1 Findings

| ID | Description | Severity | Impact | Status |
|---|---|---|---|---|
| F-001 | <description> | Critical / High / Medium / Low | <impact> | Open / Fixed / Accepted |

Severity 定义：

- `Critical`：导致核心业务不可用、严重安全问题或关键数据完整性问题。
- `High`：严重影响重要业务流程或主要功能。
- `Medium`：影响部分功能，但存在可接受的替代处理方式。
- `Low`：影响较小，不影响主要业务流程。

### 6.2 Resolution and Retest

记录缺陷修复情况及重新验证结果。

| Finding ID | Resolution | Retest Scope | Retest Result | Evidence |
|---|---|---|---|---|
| F-001 | <resolution> | <scope> | Passed / Failed / Not Run / Blocked | <evidence> |

要求：

- 缺陷修复后必须重新执行对应验证。
- 只有重新验证通过，才能将对应 Finding 标记为 `Fixed`。
- 仅修改代码但未重新验证，不得认定缺陷已修复。
- 修复引入的其他影响应纳入回归验证。

### 6.3 Accepted Issues

记录经过必要确认、决定接受但暂不处理的问题。

| Finding ID | Acceptance Reason | Impact | Compensating Measure | Confirmed By |
|---|---|---|---|---|
| F-001 | <reason> | <impact> | <measure> | <user-or-role> |

注意：

- 接受问题不等于对应验证通过。
- 接受问题不改变原始验证结果。
- 关键业务正确性、安全和数据完整性问题不得仅凭用户接受而绕过归档门禁。
- 是否允许带着遗留问题归档，必须依据 `.claude/skills/spec-driven/references/archive-rules.md` 判断。

### 6.4 Known Limitations

列出尚未解决但已明确知晓的限制。

| ID | Limitation | Impact | Workaround | Follow-up |
|---|---|---|---|---|
| L-001 | <limitation> | <impact> | <workaround> | <follow-up> |

没有已知限制时填写 `None`。

---

## 7. Evidence

记录验证过程中产生的可核验材料。

| Evidence ID | Type | Location / Reference | Related Verification | Description |
|---|---|---|---|---|
| E-001 | test-report / screenshot / log / API-record / build-output / manual-record / data-check | <path-or-reference> | <verification-item> | <description> |

证据必须能够对应具体验证项。

可以引用：

- 自动化测试报告。
- 编译和构建日志。
- API 请求及响应记录。
- 页面截图或操作记录。
- 数据核验结果。
- 实际业务流程执行记录。
- 安全和权限测试记录。
- 数据迁移执行及核验记录。

要求：

1. 证据应注明来源和对应验证项。
2. 证据应能够支持实际验证结论。
3. 不得使用无法核验的口头结论代替必要证据。
4. 不得将计划执行的测试或预期输出当作已经产生的证据。
5. 涉及敏感信息时，应使用脱敏后的证据。

---

## 8. Verification Summary

### 8.1 Result Statistics

统计本次实际记录的验证项。

| Status | Count |
|---|---:|
| Passed | <count> |
| Failed | <count> |
| Not Run | <count> |
| Blocked | <count> |

统计范围应包含所有适用的验证项，不得通过删除失败项或调整统计范围美化结果。

不适用的验证项不计入统计。

### 8.2 Overall Verification Status

选择一个整体验证结论：

- `Passed`：所有适用的必需验证项通过，满足验收条件。
- `Failed`：存在未解决的必需验证失败项，或未满足必要验收条件。
- `Not Run`：尚未完成必要验证，或缺少形成整体结论所需的验证结果。
- `Blocked`：必要验证因环境、依赖、权限或待确认事项无法执行。

判定规则：

1. 任何必需验证项失败，整体结果不得为 `Passed`。
2. 必需验证项尚未执行，不得判定为 `Passed`。
3. 必需验证项被阻塞，且尚未解除阻塞，不得判定为 `Passed`。
4. 非必需验证项未执行，应记录原因和影响，不自动阻止整体通过。
5. 只有所有适用的必需验证项通过，并满足验收条件，才能判定为 `Passed`。
6. 接受遗留问题不改变对应验证项的原始结果，是否允许归档另行依据归档规则判断。

### 8.3 Acceptance Checklist

- [ ] 所有必需业务 Requirement 已验证。
- [ ] 关键业务规则和异常场景已覆盖。
- [ ] 必要的后端验证已完成。
- [ ] 必要的前端验证已完成。
- [ ] 必要的 API 契约验证已完成。
- [ ] 必要的跨 Project 联调已完成。
- [ ] 必要的端到端业务链路已验证。
- [ ] 必要的回归验证已完成。
- [ ] 必要的数据迁移和数据完整性验证已完成。
- [ ] 必要的安全和权限验证已完成。
- [ ] 缺陷修复已经重新验证。
- [ ] 已知问题和限制已明确记录。
- [ ] 验证证据完整且可核验。

不适用的项目应在 Verification Scope 中明确说明，不得仅通过不勾选来隐藏未完成项。

### 8.4 Final Conclusion

说明：

1. 本次变更实际完成了什么。
2. 哪些业务需求和技术验证已经通过。
3. 哪些验证未通过、未执行或被阻塞。
4. 是否存在已知问题和限制。
5. 是否满足当前验收条件。
6. 是否具备进入归档审核的条件。

### 8.5 Verification Review

记录验证结果审核情况。

| Date | Reviewer | Result | Findings | Required Actions |
|---|---|---|---|---|
| YYYY-MM-DD | <reviewer> | Pass / Conditional Pass / Fail / Pending Confirmation | <findings> | <actions> |

审核结果定义：

- `Pass`：验证结果和证据满足审核要求。
- `Conditional Pass`：满足明确条件后可以继续，但不能绕过关键业务、安全、数据完整性和验收门禁。
- `Fail`：验证结果或证据存在必须修正的问题。
- `Pending Confirmation`：存在需要用户确认的事项，受影响的工作必须暂停。

注意：

- Review Result 与 Overall Verification Status 是两个不同维度。
- `Conditional Pass` 不代表整体验证状态为 `Passed`。
- 审核通过不能将 `Failed`、`Not Run` 或 `Blocked` 的验证项改写为 `Passed`。

### 8.6 User Confirmation

仅当当前 Change 的验收流程要求用户确认时填写。

- Confirmation Required: yes / no
- Confirmed By: <user-or-role>
- Confirmed At: YYYY-MM-DD
- Decision: approved / rejected / pending
- Notes: <confirmation-notes>

用户确认与技术验证结果分开记录。

用户接受遗留问题不代表相关验证项通过，也不自动意味着满足归档条件。

---

## Writing Rules

验证过程、状态与归档要求以 `.claude/skills/spec-driven/references/workflow.md` §7、`.claude/skills/spec-driven/references/archive-rules.md`、`.claude/skills/spec-driven/references/review-checklist.md` §8 为准。模板使用固定约定：

- 每项验证区分预期结果与实际结果；状态只用 `Passed / Failed / Not Run / Blocked`；未执行标 `Not Run`，被环境阻塞标 `Blocked`。
- 整体 `Status` 按 §8.2 由单项结果与 Required 范围汇总，不等同于任一单项状态；Review Result 与 Overall Verification Status 分别记录。
- 编译通过 ≠ 功能正确；单元测试通过 ≠ 完整业务链路通过；用户接受遗留问题 ≠ 验证通过。
- 已验证内容保留证据与执行范围；缺陷修复后重新执行对应验证。
- 测试策略/自动化/报告由 `test-dev` 负责；跨 Project 联调与端到端验收由 `fullstack-dev` 协调。
