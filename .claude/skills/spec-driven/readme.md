# spec-driven 与 OpenSpec 的关系：裁剪结果归纳

本 Skill 的 spec 机制借鉴 OpenSpec（Fission-AI）的 delta 规范流程，按本项目（Java + DDD 多租户 SaaS）做了裁剪与扩展。本文记录取舍结果与理由，供后续演进时对照，避免无意偏离或重复发明。

## 1. 保留的骨架（OpenSpec 核心机制原样继承）

| OpenSpec 原生机制 | 本项目的落地 |
|---|---|
| `openspec/specs/<capability>/spec.md` 正式规范 | `spec-driven/specs/<capability>/spec.md`，`## Purpose` + `## Requirements` 结构不变 |
| delta 三操作 `ADDED / MODIFIED / REMOVED Requirements` | 完整保留，含「改名必须 REMOVED+ADDED 组合、禁用 MODIFIED 改名」的防归档阻塞规则 |
| Requirement 单一 SHALL、Scenario 用 GIVEN/WHEN/THEN、可观察可验收 | 保留并加严：一条陈述只含一个 SHALL、「这个行为坏了最心疼哪个场景」自检、禁止实现细节（类名/SQL/表结构）入 spec |
| `changes/<id>/` 进行中 + `archive/<日期-id>/` 归档、归档时 delta 合并进 specs | 目录布局与合并语义照搬；MODIFIED 整块替换、未列出的旧 Scenario 视为有意废弃 |
| 规范不预先全量编写、随变更增量生长 | 显式继承 |

## 2. 裁剪掉的部分

1. **CLI 整个拿掉**——没有 `openspec validate/archive` 命令，验证改为质量检查清单（无残留 delta 头、Requirement 名称唯一、MODIFIED 整块替换核对），归档改为本 Skill 内按序执行的手工程序；
2. **`project.md` 拿掉**——项目约定不进 spec 体系，改由 CLAUDE.md 的「知识分流」四件套承担（CLAUDE.md 管怎么工作、DDD-CODING-RULES.md 管怎么设计、ddd-coding/SKILL.md 管代码怎么写、ARCHITECTURE-TESTS.md 管自动检查）；
3. **英文单语制拿掉**——说明文字中文化，只保留 SHALL/MUST/ADDED 等结构关键字英文（便于一致检索）；
4. **全量流程强制拿掉**——OpenSpec 每个变更都是同一套 artifact，本项目引入三档分级（轻量可免 delta specs），不为小变更补造没有信息量的文档。

## 3. 项目私有扩展（OpenSpec 没有的）

1. **三档分级 + 分档门禁**：轻量（一句话确认）/ 标准（proposal + delta specs 确认）/ 重大（proposal / specs / design / tasks 四阶段逐一确认），拿不准按高一档；
2. **Skill 调度定位**：spec-driven 只管「改什么 / 为什么 / 怎么验证 / 怎么沉淀」，设计调 `ddd-design`、编码调 `ddd-coding`，三 Skill 分工固定——这是把 spec 机制嵌进项目 DDD 工作流的适配层；
3. **verification.md**：OpenSpec 的 change 只有 proposal / tasks / design / specs，本项目增加四态（Passed / Failed / Not Run / Blocked）验证记录；Failed 须落实修复（后续 Passed）或经用户明确接受才能归档；
4. **backlog.md 纯排期队列**：无提案内容、未 Explore 的工作不占 change 目录，开工时才立 change；
5. **勘误机制**：归档内容冻结、仅接受勘误（如归档后发现引用路径需迁移的勘误），而不是「重新开 change 改历史」；
6. **归档防重放规则**：中断恢复时「已合并且过检的不重放、多 capability 逐份判定、不确定先对正式 spec 核对」，源自真实归档中断的教训；
7. **SaaS 维度检查表**：Constraints / Out of scope 不合并进正式 spec，但影响行为的约束必须在 Spec 阶段转为 Requirement/Scenario，且租户隔离、状态机、并发幂等、异常失败等维度强制逐项自查。

## 4. 一句话总结

机制层（delta、归档合并、Requirement 格式）几乎原封不动继承 OpenSpec；裁掉的是工具形态（CLI、project.md、全量流程）与单语制；加的是分层门禁、DDD skill 调度、验证四态和勘误/防重放等从实战中长出的规则。
