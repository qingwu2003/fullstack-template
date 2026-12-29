---
name: backend-bootstrap
description: 初始化本项目 `backend/` 的 Java/Maven DDD 工程骨架。当 `backend/` 不存在、为空或仅有目录、需要创建父 POM、应用装配模块、架构测试模块、基础依赖与 `backend/CLAUDE.md` 时使用。不负责业务领域建模、业务代码、数据库设计与业务 API 设计。
---

# Backend Bootstrap

## 1. 职责

在 `backend/` 下建立可构建、可执行架构测试的 Java/Maven DDD 工程骨架：

- 父 POM（BOM、依赖版本、公共插件）与已确认模块：应用装配模块、架构测试模块（独立 Maven 模块，test scope），及确认需要的业务模块。
- 基础包结构与 `backend/CLAUDE.md`（坐标、模块清单、命令）。
- ArchUnit 架构测试，并验证 `mvn test` / `mvn package` 真实通过。

不负责业务领域建模（`ddd-design`）、业务代码（`ddd-coding`）、数据库表结构与 SQL 设计、业务 API 契约设计；不修改仓库根 `conventions/` 既有规范（除非用户明确要求）。

## 2. 开始前必须读取

1. `conventions/OPEN-SOURCE-VERSIONS.md`（版本唯一来源）
2. `conventions/BACKEND-MODULES.md`（模块划分、分层、依赖方向）
3. `conventions/DDD-CODING-RULES.md`
4. `conventions/BACKEND-ARCHITECTURE-TESTS.md`
5. `backend/` 的实际目录（按工作区映射文件 `workspace.config.md`（位于仓库根目录；若存在）解析）现有内容，与仓库根目录下的 `CLAUDE.md`（若存在）

规则：只用 `OPEN-SOURCE-VERSIONS.md` 中 `已确认` 的版本；未确认项先询问用户并回填。规范以仓库根 `conventions/` 为准，不在 `backend/` 另建副本。

## 3. 初始化前确认

缺失且影响结构的先问，不得猜测：工程名称、`groupId` / 父 `artifactId`、基础包名、模块划分与命名（至少应用装配模块 + 架构测试模块；业务模块由 `ddd-design` 后续确定）、端口与环境约定；目标数据库类型与连接配置（§4 的 MySQL Connector/J 只是 agile-jdbc 传递依赖事实）、是否需要 Maven Wrapper。

## 4. 模块清单

    <assembly-module>             # 应用装配模块（BACKEND-MODULES.md §2.2.4）：启动类、装配与配置
    <architecture-tests-module>   # 架构测试模块（test scope，独立 Maven 模块，按 BACKEND-ARCHITECTURE-TESTS.md）
    <business-module>             # 仅当用户本次明确要求初始化时创建（BACKEND-MODULES.md §2.1）

`backend/` 解析后的工程根目录需要 `pom.xml`、`CLAUDE.md`；模块内目录与分层以 `BACKEND-MODULES.md` §5、`BACKEND-ARCHITECTURE-TESTS.md` 为准，本 Skill 不重复定义。只创建已确认模块需要的目录，不预建业务子包、聚合、实体或 Repository。基础包名由用户确认。

## 5. 依赖与配置

- 父 POM：`<java.version>`、Spring Boot BOM、公共插件（`maven-compiler-plugin`、`spring-boot-maven-plugin`、`maven-source-plugin` 等）版本取自 `OPEN-SOURCE-VERSIONS.md` §4。
- 子模块只声明本模块依赖，已被 BOM 管理的依赖不重复写版本；不引入未确认依赖。
- 持久化按已确认的 `org.agile:agile-jdbc` 及其传递依赖配置；目标数据库类型与连接配置以用户确认为准。
- 数据源配置落点：应用装配模块资源目录下 `application.yml`（或项目约定配置文件）的占位配置，不写真实凭据；真实凭据经环境变量或外部配置注入。
- 不照搬默认 `skipTests` 配置；验证时确保测试真实执行。

## 6. 架构测试

按 `conventions/BACKEND-ARCHITECTURE-TESTS.md` 在独立测试模块中初始化架构测试，并由 Maven 测试生命周期执行；不得为通过测试弱化规范约束；规范与实际结构冲突时报告冲突并请求确认。

## 7. 初始化流程

1. 读取 §2 文件，按仓库根 `workspace.config.md` 解析 `backend/` 的实际目录；实际目录不存在时先创建该目录，已有 `pom.xml` 按 §8 处理。
2. 确认 §3 信息，缺失关键项先问。
3. 检查所需版本均为 `已确认`。
4. 创建父 POM、模块目录与最小包结构、基础依赖与公共插件。
5. 创建架构测试与 `backend/CLAUDE.md`。
6. 在 `backend/` 的实际目录中执行 `mvn test` 与 `mvn package`，确认通过；失败则如实报告。

## 8. 已有工程

`backend/` 非空或已有 `pom.xml` 时先分析现有结构，不重建、不删代码、不擅自迁移；只补齐缺失且经确认的内容；结构与 `conventions/` 冲突时先报告再决定。

## 9. 原则与完成标准

- 不提前造业务（不猜 Aggregate/Entity/Repository/业务模块）；不提前过度架构（不引入 CQRS、Event Sourcing 等）。
- 版本只取 `OPEN-SOURCE-VERSIONS.md` 已确认条目；构建/测试必须实际执行，不虚报结果。
- 完成标准：`pom.xml` 与模块符合 `BACKEND-MODULES.md` / `OPEN-SOURCE-VERSIONS.md`；架构测试实际执行通过；`mvn test`、`mvn package` 通过；`backend/CLAUDE.md` 存在且与实际一致；未决事项已记录。
