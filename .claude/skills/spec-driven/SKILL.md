---
name: spec-driven
description: 统一业务变更生命周期管理 Skill。负责需求澄清、变更立项、业务行为规范、设计与任务门禁、跨工程实施协调、验证和归档。新增或修改业务功能、业务规则、用户流程、接口契约、数据规则、权限规则及跨 Project 变更时使用；按变更档位执行最小必要流程。
---

# Spec-Driven

## 1. 职责与边界

本 Skill 管理一项业务变更从提出到归档的生命周期，回答：

- 为什么改、改什么、不改什么；
- 系统业务行为应如何变化；
- 哪些工程受到影响、如何拆解任务；
- 如何判断实施结果符合已确认的行为；
- 如何把已确认的变化沉淀为正式规范。

本 Skill 不代替专业 Skill 实施工程工作，也不取代 `fullstack-dev` 的跨工程实施协调职责。

| Skill | 职责 | 典型产出 |
|---|---|---|
| `spec-driven` | 变更生命周期、业务行为基线、门禁、任务记录、验证记录、归档 | proposal / delta specs / tasks / verification |
| `fullstack-dev` | 识别跨工程影响、拆分与协调前后端及测试、组织联调和端到端验收 | 跨工程协调结果、依赖与联调结论 |
| `backend-bootstrap` | `backend/`（解析后实际目录）空工程或部分初始化的工程骨架初始化 | backend 父 POM、模块骨架、架构测试与 `backend/CLAUDE.md` |
| `ddd-design` | 后端领域建模与后端技术设计 | 后端设计内容，汇总到当前 Change 的 design.md |
| `ddd-coding` | 后端编码与后端测试 | backend Project 代码及测试 |
| `frontend-bootstrap` | `frontend/`（解析后实际目录）空工程或部分初始化的工程骨架初始化 | frontend Vite 工程骨架、`src/` 最小结构、`frontend/CLAUDE.md` |
| `feature-dev` | 前端功能设计与实现 | frontend Project 代码及测试 |
| `backend-integration` | 前后端 API 契约核对、接口接入和联调 | 接口接入与联调结果 |
| `prototype-sync` | 将已配置原型项目的增量变更同步到宿主前端实现（未配置原型关系时直接退出） | 原型及同步结果 |
| `test-dev` | 测试策略、测试用例、自动化测试、执行、缺陷验证和报告 | testing Project 测试资产与测试报告 |

具体 Skill 名称及其职责以项目实际安装的 Skill 为准。不得因本表而虚构不存在的 Skill。

### 1.1 与 fullstack-dev 的关系

- `spec-driven` 是业务变更的生命周期与规范管理入口。
- `fullstack-dev` 是跨工程开发协调入口；它可以调用本 Skill，但不复制 Proposal、Spec、Design、Tasks、Verify、Archive 的规则。
- `spec-driven` 负责 Change 的建立、阶段门禁、任务记录和状态管理。
- `fullstack-dev` 负责识别工程影响、组织实施顺序、协调专业 Skill、跟踪工程间依赖、组织联调和端到端验收。
- 各专业 Skill 对其负责的工程产物负责。
- 单一工程内的局部技术工作可直接调用对应专业 Skill；涉及业务行为变化时仍须建立 Change。
- 跨工程业务变更使用一个 Change，不得按 frontend/backend/testing 拆成多个业务 Change。
- 一个 Claude Code 会话协调三个 Project；本 Skill 不引入多 Agent 或多会话并行实施机制。

### 1.2 事实源边界

- `spec-driven/specs/`：已确认并归档的业务行为基线。
- `spec-driven/changes/<change-id>/specs/`：当前 Change 提出的业务行为差异，归档前不替代正式基线。
- `design.md`：本次变更的技术设计汇总；可以包含 frontend/backend/testing 各工程的设计决策，但必须标明所属 Project 和责任边界。
- 各 Project 自身的技术文档、工程配置和代码：各自工程事实源。
- `conventions/API-FACTS.md`：后端对外 API 契约的唯一事实源，由后端维护。
- 前端 `API-CONTRACT.md`：API-FACTS 的消费方视图，不是独立事实源，不得自行定义或修改后端 API 契约。
- 原型是页面布局、视觉和交互参考，不是业务规则事实源。原型与已确认 Spec 冲突时，先澄清并按需修改 Change。

API 契约变更必须遵守以下原则：

1. 在 Proposal / Spec 中明确提出契约变更及其影响。
2. 在 Design 中确定契约变更方案、兼容策略和前后端责任。
3. 后端负责实施 API 变更，并维护 `conventions/API-FACTS.md`。
4. 后端实现及契约验证完成后，更新 API-FACTS 中的正式事实。
5. 前端根据 API-FACTS 更新 `API-CONTRACT.md` 等消费方文档。
6. 前后端通过 `backend-integration` 完成契约核对和联调。

设计中的预期契约、尚未实施的接口和未经验证的行为，不得提前登记为 API-FACTS 中的已确认事实。

如果 API-FACTS 中相关内容尚未核实，应明确标记待核实，并以实际后端代码和验证结果确认，不得根据历史项目实现自行推断。

## 2. 何时使用与变更分档

### 2.1 不建立 Change 的情形

纯提问、技术调研、方案比较、代码解释，且用户没有要求修改工程内容时，直接回答，不建立 Change。

不改变业务行为的独立技术调研也不需要建立 Change。

### 2.2 触碰工程内容时的分档

| 档位 | 典型情形 |
|---|---|
| 轻量 | 文案/样式调整、简单缺陷修复、低风险局部调整、确认不改变业务行为的技术重构 |
| 标准 | 新增或修改业务功能、页面业务流程、接口、字段、业务规则、单工程内权限或数据行为 |
| 重大 | 跨 Project/跨工程业务变更、核心业务流程或状态机变化、全局权限/身份/数据隔离模型变化、计费/支付/资金规则、重大数据迁移、关键架构边界调整 |

分档按业务影响与变更风险判断，不按文件数量、代码行数或涉及工程数量机械判断。

跨 Project 变更通常至少为重大档；若只是多个工程中互不影响的低风险文案同步，应说明理由后再判断。

拿不准时按高一档。

所有触碰业务代码或改变可观察业务行为的工作，都必须在 `spec-driven/changes/` 留下 Change 记录。

纯技术重构可走轻量档，并在 Proposal 中明确：

- 本次变更不改变业务行为。
- 不改变对外 API 契约。
- 不改变数据语义、权限语义和用户可观察行为。

如果实施过程中发现上述条件不成立，应重新评估变更档位和所需阶段。

### 2.3 各档最小阶段线

- 轻量：Explore（可简化）→ 精简 Proposal → 必要的 Delta Spec（无业务行为变化可免）→ 少量 Tasks → Apply → 最小 Verify → 汇报/归档。
- 标准：Explore → Proposal → Delta Specs → 必要的 Design → Tasks → Apply → Verify → 用户确认后归档。
- 重大：Explore → Proposal → Spec → Design → Tasks → Apply → Verify → Archive；Proposal、Spec、Design、Tasks 分阶段确认。

不得为形式完整而补造无信息量的文档。

档位允许裁剪文档内容，不允许省略真实验证和必要的用户门禁。

标准档可以根据实际影响裁剪 Design，但必须说明是否需要后端设计、前端设计、测试设计或跨工程协调。

重大档必须形成完整 Design，并明确所有受影响工程的设计决策和实施边界。

## 3. 工作流

完整阶段细则见 `references/workflow.md`。运行时先读取该文件，并按当前档位执行。

```text
Explore → Proposal → Spec → Design → Tasks → Apply → Verify → Archive
```

阶段简述：

1. Explore：调查需求涉及的业务现状、正式 Spec、相关 Project、代码与历史变更。
2. Proposal：建立 Change，明确意图、范围、非目标、档位和影响面。
3. Spec：以 ADDED / MODIFIED / REMOVED 表达可观察的业务行为变化。
4. Design：调用受影响工程对应的专业 Skill，形成跨工程设计汇总。
5. Tasks：拆成可独立实施和验证的任务，明确所属 Project、依赖、责任 Skill、完成条件和验证方式。
6. Apply：按依赖顺序调用专业 Skill 实施；任务状态反映真实进度。空或部分初始化的工程先完成工程初始化（`backend-bootstrap` / `frontend-bootstrap` / `test-dev` 空工程方案），初始化属于工程准备，不改变业务行为。
7. Verify：逐条核对 Spec、任务、代码、测试和端到端业务链路。
8. Archive：将 Delta 合并到正式 Spec，封存 Change。

各阶段的具体输入、输出、文件要求、确认方式和状态管理，以 `references/workflow.md` 及对应模板为准。

不得绕过当前档位要求的阶段门禁，直接进入后续阶段。

## 4. Skill 调用与工程调度

### 4.1 调用原则

读取某个 Skill 的文件不等于调用该 Skill。需要其完整工作流时，必须通过 Claude Code Skill 调用机制调用对应 Skill，并遵循其完整流程。

按影响范围选择专业 Skill：

- backend：需要领域建模/后端技术设计时调用 `ddd-design`；后端实施调用 `ddd-coding`；`backend/` 解析后的实际目录为空或部分初始化时调用 `backend-bootstrap`。
- frontend：前端页面、交互和功能实施调用 `feature-dev`；涉及原型同步时调用 `prototype-sync`；`frontend/` 解析后的实际目录为空或部分初始化时调用 `frontend-bootstrap`。
- frontend ↔ backend API：调用 `backend-integration` 核对契约、接入和联调。
- testing：测试策略、用例、自动化、执行与缺陷验证调用 `test-dev`；`testing/` 解析后的实际目录为空或部分初始化时由 `test-dev` 按空工程方案先行初始化测试工程骨架。
- 多 Project 协调：由 `fullstack-dev` 负责识别依赖、组织顺序、跟踪联调与端到端验收。

如果某个 Skill 不存在、不可调用或职责不匹配，停止该专业环节并向用户说明，不得假装已经调用。

### 4.2 跨 Project 任务规则

- 一个业务 Change 覆盖所有受影响 Project。
- 每项任务必须标明 `Project`（取值与 `shared` 使用规则见 `.claude/skills/spec-driven/templates/tasks.md` Writing Rules），不得用 `shared` 隐藏实际属于某个 Project 的工程任务。
- 任务还应标明责任 Skill、前置依赖、产出、完成条件和验证方式。
- API 契约变更必须明确契约事实源、变更内容、兼容策略及前后端同步任务。
- API 契约事实源固定为 `conventions/API-FACTS.md`，不得在不同 Change 中重新选择或建立并行事实源。
- 后端负责维护 API-FACTS；前端负责消费和核对契约，不得自行修改后端契约事实。
- API-FACTS 的正式事实应在后端实现并完成必要验证后更新；尚未实现的预期契约保留在当前 Change 的设计和任务中。
- 测试从需求和设计阶段参与；不能把测试全部推迟到开发完成后。
- 联调和端到端验收必须覆盖真实业务链路；单元测试或编译通过不能替代。
- 原型只提供界面和交互参考；业务规则以已确认 Spec 为准。
- 不允许为了让任务“看起来完整”而重复建立同一业务需求的前后端 Spec。

## 5. 用户门禁

| 档位 | 门禁 |
|---|---|
| 轻量 | 开工前一句话确认；完成后汇报 |
| 标准 | Proposal 与 Delta Spec 分阶段确认；Design 非必需（需要时按工作流不额外增加确认门禁）；归档前确认 |
| 重大 | Proposal、Spec、Design、Tasks 四阶段逐一确认；归档前确认 |

一个阶段的批准不自动延伸到其他阶段。

用户明确授权直接实施时，仅在授权范围内执行；新出现的重大范围变化、不可逆数据操作、关键架构决策或原门禁未覆盖事项仍须先确认。

用户确认某一阶段，表示同意该阶段明确列出的范围和决策，不代表同意尚未提出的实现细节或后续范围扩展。

如果用户要求调整已经确认的内容，应判断是否影响已批准的阶段产物；存在实质影响时，应重新提交受影响的内容确认。

## 6. 运行约束

- 新建 Change 前检查同名目录；已存在时判断是继续既有 Change 还是新建，不能覆盖。
- 同一时刻只推进一个 Change 的 Apply；允许存在多个未实施或待处理 Change。
- 单一 Claude Code 会话协调 frontend/backend/testing；不得自行创建多 Agent 或并行会话。
- 不擅自扩大范围、不做无关重构、不虚报 Skill 调用、联调、测试或验收结果。
- Git commit 由用户负责；本 Skill 不执行 commit。
- 实施中发现超范围问题，先登记并向用户说明；经用户同意后另建 Change 或 backlog 项。
- 代码、Spec、Design 或任务状态不一致时，以实际文件和代码状态核实，不凭文档推断已完成。
- 不得将尚未实施的设计内容标记为已完成。
- 不得将未执行的测试标记为通过。
- 不得将尚未完成的联调或端到端验收标记为通过。
- 不得为了关闭 Change 而跳过未完成任务或未解决的阻塞。

## 7. 上下文恢复

多会话或上下文压缩后，不依赖对话记忆恢复工作：

1. 读取项目入口说明（如仓库根目录下的 `CLAUDE.md`）、工作区映射文件 `workspace.config.md`（位于仓库根目录；若存在，用于把 `frontend/`、`backend/`、`testing/` 逻辑名解析为实际路径）和本 Skill。
2. 检查 `spec-driven/changes/` 中进行中的 Change。
3. 读取相关 Change 的 Proposal、Delta Specs、Design、Tasks、Verification。
4. 检查相关 Project 的实际代码状态、工作区差异和必要的工程说明。
5. 对涉及 API 的变更，检查 `conventions/API-FACTS.md` 及相关消费方契约文档。
6. 向用户汇报 Change、当前阶段、已完成/未完成任务、阻塞与待决策事项，然后等待指令。

若任务状态与实际代码不一致，先核对实际文件、测试结果和 Git diff，再报告差异；不得直接把任务勾为完成。

恢复工作时，不得仅凭历史对话或任务勾选状态认定某项工作已经完成。

## 8. 完成与归档原则

Change 只有在满足当前档位要求后才能归档。

归档前至少确认：

- 本次变更范围与已确认 Proposal 一致。
- Delta Spec 已完整表达业务行为变化。
- 必要的设计决策已落实。
- 必须完成的任务均有真实结果。
- 必要的测试和验证已经执行。
- API 契约变更已同步到 `conventions/API-FACTS.md`。
- 前端消费方契约文档已按需同步。
- 跨工程变更已完成必要联调和端到端验收。
- 未解决的问题、已知限制和后续工作已明确记录。

归档时：

1. 将已确认的 Delta 合并到正式 Spec。
2. 检查合并后的正式 Spec 是否准确反映当前业务行为。
3. 保留 Change 的 Proposal、Design、Tasks、Verification 等变更记录。
4. 更新 Change 状态并按项目模板完成归档。
5. 不得将未实施、未验证或用户尚未确认的内容合并为正式事实。

归档意味着本次变更生命周期结束，不代表所有后续优化工作都已完成。