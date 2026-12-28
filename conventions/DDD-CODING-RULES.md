# DDD-CODING-RULES.md

## 1. 核心原则

- 以业务需求和业务规则驱动领域模型设计，不从数据库表结构机械推导领域模型。
- Domain 表达业务规则，Application 组织用例，Infrastructure 实现技术能力，Interfaces 处理外部交互。
- 仅在存在明确业务职责或技术价值时引入额外对象、接口和抽象。
- Maven 模块划分、模块职责、模块间依赖及边界隔离遵循 `BACKEND-MODULES.md`。
- 本规范负责业务模块内部的 DDD 设计与编码约束，不重复定义 Maven 模块规范。
- 具体技术框架、持久化方案、依赖注入方式及工程配置，以当前 backend 工程的实际技术规范为准。
- 不为了形式上的 DDD 完整性机械创建 Aggregate、Domain Service、Factory、Repository、Port、DTO 或其他抽象。

---

## 2. Bounded Context

- Bounded Context 内部维护独立的领域模型和业务规则。
- 不同 Bounded Context 可以使用相同的业务术语，但必须明确各自的语义和模型边界。
- 不直接复用其他 Bounded Context 的 Domain Entity、Aggregate 或 Repository 来完成本上下文的业务操作；需要协作时，通过明确的业务契约获取所需信息或请求对方执行操作。
- 跨上下文协作的模块依赖、公开接口和通信方式遵循 `BACKEND-MODULES.md`；Application 负责组织本上下文的用例流程。
- 不因为两个业务对象名称相同，就默认共享同一个领域对象。
- 不得为了减少代码重复而将某个 Bounded Context 的领域模型直接抽取到公共技术模块。
- 跨上下文的数据传递应使用明确的契约，不直接暴露内部领域对象图。

---

## 3. Entity / Value Object

### 3.1 Entity

满足以下条件才定义 Entity：

- 有稳定的业务身份。
- 生命周期中需要识别“是不是同一个对象”。
- 业务上需要根据身份追踪其状态或行为变化。

Entity 分为聚合根和聚合内普通实体，命名后缀遵循 §13。

### 3.2 Value Object

满足以下条件才定义 Value Object：

- 没有独立业务身份。
- 完全由属性值定义。
- 默认不可变、按值比较。
- 其属性及组合关系具有明确的业务语义。

值对象以 `VO` 结尾，命名约定遵循 §13。

### 3.3 判断原则

    有独立业务身份？
    ├── 是 → Entity
    └── 否 → Value Object

不要因为数据库存在一张表或一个字段就创建 Entity / Value Object。

也不要因为一个对象没有数据库表，就认定它一定是 Value Object。对象的分类应由业务身份、生命周期和业务语义决定。

---

## 4. Aggregate / Aggregate Root

Aggregate 是**业务一致性边界**，不是对象关系集合。

设计 Aggregate 时优先考虑：

    业务行为
        ↓
    不变量
        ↓
    一致性边界
        ↓
    Aggregate

规则：

- Aggregate Root 是 Aggregate 的唯一外部入口。
- 外部代码不得绕过 Aggregate Root 直接修改 Aggregate 内部 Entity。
- Repository 默认只针对 Aggregate Root。
- 不为 Aggregate 内部 Entity 单独创建 Repository。
- 两个对象不需要强一致时，不要仅因为存在关联就放入同一个 Aggregate。
- 避免 Giant Aggregate。
- 聚合根以 `Aggregate` 结尾，聚合内普通实体以 `Entity` 结尾，命名约定遵循 §13。
- Aggregate Root 负责保护自身聚合范围内的不变量。
- 聚合内部对象的创建、修改和删除，应通过聚合根提供的业务行为完成。
- 不得将 Aggregate 设计成仅用于数据传递的对象，再将所有业务规则外移到 Application。

设计 Aggregate 时应重点评估：

- 哪些业务规则必须在一次操作中保持一致？
- 哪些对象具有独立生命周期？
- 哪些对象只在所属聚合范围内有意义？
- 聚合边界是否会导致过大的数据加载和持久化范围？
- 是否存在跨聚合强一致性要求？

如果多个对象必须始终保持强一致，应重新检查 Aggregate 边界，而不是默认通过跨聚合调用解决。

---

## 5. Domain Model

Domain Model 负责表达业务概念、业务行为和业务规则。

优先将业务规则放入：

1. Aggregate / Entity
2. Value Object
3. Domain Service

禁止把 Domain Model 做成纯数据容器，再把所有业务规则放到 Application Service。

### 5.1 Application 与 Domain 的职责边界

以下事项通常由 Application Service 协调，不应强行塞进 Domain：

- 跨 Aggregate 的数据加载、调用顺序和用例流程编排。
- 外部数据的获取与传递，例如加载其他业务信息后，将必要的业务事实传入领域行为。
- 调用外部系统或技术能力。
- 事务边界控制。
- 用例执行前的认证、授权及访问条件检查。
- 外部能力是否可用等技术前置检查。

但需要注意：

- 跨 Aggregate 不代表领域规则必须由 Application 判断。
- 如果判断属于核心业务决策，应由相应的 Aggregate、Value Object 或适当的 Domain Service 承担。
- Application 负责加载数据、协调调用和组织流程，不应代替 Domain 执行本应由领域模型负责的业务决策。
- 租户状态等业务条件，应根据业务语义判断：用例执行前的访问限制可以由 Application 检查；属于领域不变量或状态迁移约束的规则，应由相应领域模型负责。

### 5.2 领域规则归属判断

- 单个 Aggregate 自身的不变量和状态迁移规则，由 Aggregate Root 负责保护，不得整体外移到 Application。
- 规则依赖其他 Aggregate 的状态时，Application 可以负责加载相关数据，并将必要的业务事实传入领域行为。
- 如果规则本身属于领域决策，应由相应的 Aggregate、Value Object 或适当的 Domain Service 承担。
- 如果只是用例流程前置条件、授权检查或外部能力是否可用，可以由 Application 协调判断，不必强行放入 Domain。
- 不得为了避免贫血模型而把所有跨聚合判断机械地放进 Domain Service。
- 不得为了减少 Application Service 代码而让 Domain 直接调用 Repository、外部 API 或基础设施服务。

优先：

    ApplicationService
        ↓
    Aggregate.businessOperation()

而不是：

    ApplicationService
        ↓
    读取 Entity
        ↓
    判断业务规则
        ↓
    修改 Entity

### 5.3 Domain 技术无关性

Domain 应尽量保持技术无关。

原则上：

- 不依赖 Web、HTTP、数据库、ORM、消息中间件等基础设施。
- 不依赖具体外部系统客户端。
- 不依赖 Application 或 Interfaces。
- 不直接执行网络、文件、数据库等外部 I/O。
- 不直接承担事务管理和用例流程编排。
- 不将框架类型作为领域模型的组成部分。

如果项目确实需要允许 Domain 使用特定框架注解或技术能力，必须在项目技术规范和 `BACKEND-ARCHITECTURE-TESTS.md` 中明确允许范围，不得默认扩大 Domain 的技术依赖。

---

## 6. Use Case / Application Service

Application Service 按 **Use Case** 组织，而不是按数据库表组织。

推荐的用例命名：

    CreateOrder
    CancelOrder
    ConfirmOrder
    AssignEmployee

对应的应用服务可以是：

    OrderApplicationService
    EmployeeApplicationService

Application Service 负责：

- 编排 Use Case。
- 加载和调用 Aggregate。
- 协调多个 Aggregate。
- 调用 Application Port。
- 控制事务边界。
- 将领域结果转换为用例输出。
- 处理用例级别的流程和异常。

不要创建：

    OrderCRUDService
    OrderManager
    OrderTableService
    OrderManagementService

核心业务规则不要集中在 Application Service。

### 6.1 规模与组织约束

- Application Service 按业务能力和 Use Case 组织，不按数据库表机械拆分。
- 一个 Application Service 可以包含相关的多个 Use Case，也可以协调多个 Aggregate。
- 不得将多个业务能力无差别地堆叠到一个 Mega Service。
- 跨 Aggregate 的编排应由职责明确的 Application Service 承担。
- 是否拆分服务类，以业务能力、用例内聚性和代码复杂度为依据。
- 不要求每个 Aggregate 都有一个专属 Application Service。
- 不要求每个 Use Case 都有独立的 Service 类。
- 命名应体现业务能力或用例职责，避免使用含义模糊的 `Manager`、`CRUDService`、`TableService` 等名称。

### 6.2 Application Service 不应承担的职责

- 不应直接实现核心领域业务规则。
- 不应绕过 Aggregate Root 修改聚合内部状态。
- 不应直接操作 DAO 或 ORM 对象。
- 不应直接依赖具体外部系统客户端。
- 不应将 Domain Model 变成只读写属性的贫血对象。
- 不应将跨模块内部实现作为用例协作方式。

---

## 7. Domain Service / Factory

### 7.1 Domain Service

只有业务规则：

- 属于 Domain；
- 不自然属于某个 Entity / Aggregate 或 Value Object；

才创建 Domain Service。

Domain Service 应具有明确的领域业务含义。

不要把以下职责包装成 Domain Service：

- CRUD 操作。
- Repository 调用。
- 数据库访问。
- 外部 API 调用。
- 技术能力调用。
- 完整的 Use Case 流程编排。
- Application Service 的简单转发。

Domain Service 应保持无状态或避免持有跨请求的可变业务状态。

Domain Service 的依赖方式遵循项目统一的依赖注入规范，不得通过手工实例化绕过项目的依赖管理机制。

禁止为了适配测试而改变生产代码的依赖设计。测试应通过适当的依赖注入、替身或 Mock 验证 Domain Service 的行为。

### 7.2 Factory

默认使用：

- Constructor
- Static Factory Method

只有创建过程存在明显复杂业务规则，或需要集中管理复杂对象创建逻辑时，才创建独立 Factory。

不要为每个 Aggregate 默认创建 Factory。

Factory 负责创建对象，不应承担与创建无关的业务流程编排、持久化或外部系统调用。

---

## 8. Repository

Repository 表达 Domain 对 Aggregate 持久化能力的需求。

默认位置：

    domain.model.<aggregate>.<Aggregate>Repository

规则：

- Repository 面向 Aggregate Root。
- Domain Repository 不依赖 ORM / Database。
- Infrastructure 实现 Repository。
- 不为每张数据库表机械创建 Repository。
- Repository 应以领域语言表达持久化需求，而不是暴露底层数据库操作细节。
- Repository 不应成为业务规则的承载位置。
- Repository 不应直接承担跨 Aggregate 的业务流程编排。
- Repository 的查询方法应服务于明确的领域或用例需求，不机械复制 DAO 的全部查询能力。

### 8.1 Repository 命名约定

| 角色 | 命名 | 示例 |
|---|---|---|
| Repository 接口 | `XxxRepository` | `TenantRepository`、`UserRepository` |
| Repository 实现 | `<技术>XxxRepository`（技术前缀 + `Repository`） | `JdbcTenantRepository`、`JdbcUserRepository` |

规则：

- 接口以 `Repository` 结尾，是 DDD 一等概念，不加 `Port` 后缀。
- 实现以技术前缀 + `Repository` 命名，不使用 `Impl` 后缀。
- 技术前缀应体现实际持久化实现方式。
- 不得为了命名统一而在技术实现方式不同的情况下使用误导性名称。
- 具体实现技术和命名以 backend 工程实际持久化规范为准。

Repository 是 DDD 中独立于 Port 的概念。接口和实现应保持明确的职责区分。

### 8.2 持久化层职责

Infrastructure 负责具体持久化实现。

通常包括：

- Persistence Model / DO 等持久化对象。
- DAO 或其他数据库访问组件。
- Repository 实现。
- Domain Model 与 Persistence Model 之间的映射。
- 数据库事务所需的技术实现。

规则：

- 持久化实现只存在于 Infrastructure。
- Application、Domain 和 Interfaces 不得直接依赖 DAO。
- Domain Repository 接口由 Infrastructure 实现。
- 不得将数据库表结构直接暴露为领域模型。
- 不得将 Persistence Model 直接作为 API Model。
- 不得为了每张数据库表都存在一个对应类而机械创建 DAO 或 Repository。
- 持久化对象与领域对象之间的映射应由 Infrastructure 负责。
- 数据库字段、索引、唯一约束及事务行为应符合领域规则和数据一致性要求。

### 8.3 Repository 实现约束

- Repository 实现负责领域模型与持久化模型之间的转换。
- Repository 应保持与 Aggregate 边界一致，不得绕过 Aggregate Root 修改内部 Entity。
- 对聚合内子对象的持久化，应由所属 Aggregate 的 Repository 统一负责。
- 对聚合内集合采用覆盖式更新、增量更新或其他持久化策略，应根据业务语义、数据规模、审计要求和并发控制要求决定。
- 不得仅根据数据库是否存在 `deleted`、`tenant_id` 等字段推断业务删除语义或数据隔离规则。
- 物理删除、逻辑删除及历史记录保留策略，应由业务语义和数据治理要求决定。
- 租户隔离、数据范围及数据权限必须遵循项目统一的数据安全和访问控制规范。
- 不得为了简化持久化实现而破坏业务数据的唯一性、隔离性或审计要求。

具体 DAO、ORM、Repository 实现、数据源配置和事务技术约定，以 backend 工程实际技术规范为准。

---

## 9. Port / Adapter

Port / Adapter 用于隔离 Application 与外部系统或可替换的技术能力。

### 9.1 Port

规则：

- 当用例需要调用外部系统或可替换的技术能力时，才引入 Port。
- Port 接口统一定义在 Application 层的 `application.port` 包下。
- 本项目约定不定义 Domain Port。
- Port 应体现 Application 所需要的能力，而不是复制外部系统的完整 API。
- Port 方法应使用当前业务上下文能够理解的契约类型。
- Port 不应暴露具体技术框架、供应商 SDK 或基础设施实现类型。
- 不为每个方法、类或技术调用机械创建 Port。

### 9.2 Adapter

规则：

- Adapter 放在 Infrastructure。
- Adapter 负责将具体技术实现适配到 Application 定义的 Port。
- Adapter 可以封装外部系统客户端、技术 SDK、协议转换及必要的数据映射。
- Adapter 不应承担本应由 Application 或 Domain 负责的业务决策。
- 不得将外部系统的数据模型直接泄漏到 Domain。
- Adapter 的具体组织方式遵循 `BACKEND-MODULES.md` 中的模块内部结构约定。

### 9.3 Port / Adapter 与 Repository 的关系

- Repository 是 DDD 中的独立概念，不因其具有接口和实现就统一改名为 Port / Adapter。
- Domain Repository 接口属于 Domain，由 Infrastructure 实现。
- Application Port 属于 Application，由 Infrastructure 实现。
- 两者都可以实现依赖反转，但职责不同。
- 不得为了统一接口命名而混淆 Repository 和 Port。

### 9.4 空实现与降级实现

只有在确实需要空行为、可选能力或明确降级策略时，才创建空实现。

规则：

- 空实现应实现对应的 Port。
- 空实现属于 Infrastructure。
- 空实现应具有明确的使用条件和选择机制。
- 必需业务能力不得通过空实现静默返回成功。
- 不得伪造业务处理结果。
- 不得将真实执行失败伪装成空实现成功。
- 使用空实现时，应明确其对业务结果、数据完整性和用户体验的影响。
- 真实实现与空实现同时存在时，必须通过项目统一的依赖注入配置明确选择，避免实现冲突。

### 9.5 技术能力模块的契约

共享技术能力模块可能不具备业务模块的 Application 层，因此其技术能力接口不强制采用 `application.port` 组织方式。

此类模块应根据自身结构定义明确的技术能力契约。

规则：

- 契约应使用技术中性、业务中性的词汇。
- 不得将特定业务模块的领域概念引入共享技术能力契约。
- 依赖方向必须符合 `BACKEND-MODULES.md`。
- 契约应保持小而稳定，避免形成无法治理的公共接口集合。
- 如果契约逐渐包含明确的业务语义，应重新评估其归属，优先由消费方业务模块定义自己的 Application Port。

---

## 10. Domain Event / Integration Event

### 10.1 Domain Event

Domain Event 表示当前 Bounded Context 内发生的领域事实。

规则：

- Domain 可以产生 Domain Event。
- Domain Event 应表达已经发生的业务事实，而不是命令或未来计划。
- Domain Event 不得直接操作 MQ、HTTP 或其他外部基础设施。
- Domain Event 应使用领域语言命名。
- 不要为了每个领域行为都产生事件而机械引入 Domain Event。

### 10.2 Integration Event

Integration Event 用于跨 Bounded Context 或跨系统传递业务事实。

必须考虑：

- Schema。
- Version。
- Idempotency。
- 事件发布与业务事务之间的一致性。
- 消费方兼容性。
- 失败重试和重复消费处理。

Integration Event 应作为明确的外部协作契约，不应直接暴露内部 Domain Model。

通常由 Application 层组织领域事件到集成事件的转换，由 Infrastructure 负责消息发布、序列化和传输。

当多个服务需要共享事件契约时，可以根据实际部署和模块边界将契约抽取为独立的契约模块。

不要因为使用 Event 就默认引入 MQ 或 Outbox。

### 10.3 Domain Event 与 Integration Event 的边界

- Domain Event 表达当前上下文内部的领域事实。
- Integration Event 表达需要向外部上下文传递的业务事实。
- 不得默认将 Domain Event 直接作为 Integration Event 发布。
- 需要对外发布时，应由 Application 层完成必要的转换和契约适配。
- 不得将内部领域对象图直接序列化为外部事件契约。

---

## 11. Cross Aggregate

Aggregate 之间不得直接修改彼此内部状态。

优先通过以下方式协作：

- Aggregate ID。
- Application Service。
- Domain Service。
- Domain Event。
- 明确的跨上下文业务契约。

### 11.1 职责边界

- Application Service 负责跨 Aggregate 的用例编排，包括加载聚合、调用顺序、事务控制及外部 Port 调用。
- Domain Service 仅在存在真正的领域规则、且该规则不自然归属于某个 Aggregate 或 Value Object 时使用。
- Domain Service 不负责 Repository 调用、持久化、外部 API 调用或完整的 Use Case 流程编排。
- 不得仅因为某个业务规则涉及多个 Aggregate，就自动创建 Domain Service。
- 不得通过直接修改其他 Aggregate 内部状态实现跨聚合协作。

### 11.2 跨 Aggregate 业务规则

规则依赖其他 Aggregate 状态时：

1. Application 负责加载所需的 Aggregate 或业务事实。
2. 领域决策由适当的 Aggregate、Value Object 或 Domain Service 执行。
3. Application 根据领域行为结果组织用例流程。
4. 不得为了执行领域决策而将所有规则集中在 Application Service。

如果多个对象必须始终保持强一致，应重新检查 Aggregate 边界。

如果跨 Aggregate 操作无法通过单一事务满足业务一致性要求，应明确一致性策略，不得默认认为多个事务或外部调用可以实现原子回滚。

---

## 12. DTO / Persistence

Domain Model 不直接暴露给外部 API。

Persistence Model 不直接作为 API Model。

### 12.1 对象边界

默认对象边界：

    View（接口层请求对象）
        ↓
    Interfaces：协议校验与输入转换
        ↓
    DTO（Application 层输入）
        ↓
    Application Service
        ↓
    Domain Model
        ↓
    DTO（Application 层输出）
        ↓
    Interfaces：输出转换
        ↓
    View（接口层响应对象）

各类对象职责：

| 对象 | 所属职责 | 说明 |
|---|---|---|
| View | Interfaces | 面向外部协议的请求和响应对象 |
| DTO | Application | 用例输入、输出及应用层数据传递 |
| Domain Model | Domain | 表达业务概念、状态和业务行为 |
| Persistence Model / DO | Infrastructure | 表达持久化结构 |
| External Model | Infrastructure | 外部系统或第三方 SDK 的数据结构 |

### 12.2 转换原则

- Interfaces 负责外部协议对象与 Application 输入输出对象之间的转换。
- Application 负责组织领域模型与用例输入输出之间的转换。
- Infrastructure 负责 Domain Model 与 Persistence Model 之间的转换。
- 不同层的对象不能仅因为字段相似就默认共用。
- 不得将外部 API 对象或 Persistence Model 直接作为 Domain Model。
- 不得为了分层完整而机械创建大量 DTO、View 或转换类。
- 对象转换应明确责任归属，避免在多个层重复进行相同转换。
- 转换方式可以使用手工映射或项目统一的映射工具，具体以 backend 工程规范为准。

### 12.3 简单参数例外

简单用例不强制创建专用 View 或 DTO。

满足以下条件时，可以直接使用基本类型、包装类型、字符串、枚举或已有值对象：

- 参数数量较少。
- 无复杂嵌套结构。
- 参数语义明确。
- 不需要整体校验或整体传递。
- 没有明确的扩展需求。

参数较多、具有明确业务含义、需要整体校验或有独立扩展需求时，再创建专用 View / DTO。

### 12.4 Domain Model 与 Persistence Model

Domain Model 与 Persistence Model 不要求一一对应。

规则：

- Domain Model 应根据业务语义设计。
- Persistence Model 应根据持久化需求设计。
- 两者之间的字段映射由 Infrastructure 负责。
- 允许字段命名、字段结构和数据类型存在合理差异。
- 不得为了数据库字段映射方便而改变领域模型的业务语义。
- 不得将数据库主键、技术字段或 ORM 特有类型无条件暴露到 Domain。
- 类型转换应明确处理空值、默认值、精度和数据有效性。
- 映射过程中不得静默丢失有业务意义的数据。

---

## 13. 类命名与跨层对象约定

### 13.1 类命名规范

以下为项目默认命名约定，具体技术实现类可以根据 backend 工程实际规范调整。

| 所属层 | 类别 | 统一后缀 / 命名 | 示例 | 说明 |
|---|---|---|---|---|
| Interfaces | 请求 / 响应对象 | `View` | `CreateCaseView`、`CaseDetailView` | 面向外部接口协议 |
| Application | 输入 / 输出对象 | `DTO` | `CreateCaseDTO`、`CaseDetailDTO` | 用例输入输出对象 |
| Application | 应用服务 | `ApplicationService` | `OrganizeCaseApplicationService` | 编排用例、定义事务边界 |
| Application | Port 接口 | `Port` | `TranslationPort`、`AIModelPort` | 定义用例需要的外部能力 |
| Application | 集成事件契约 | `IntegrationEvent` | `CaseOrganizedIntegrationEvent` | 跨上下文消息契约 |
| Domain | 聚合根 | `Aggregate` | `CaseFileAggregate`、`MedicalRecordAggregate` | Aggregate 的唯一外部入口 |
| Domain | 聚合内普通实体 | `Entity` | `ReviewedSegmentEntity`、`TranslatedSegmentEntity` | 聚合内非根实体 |
| Domain | 值对象 | `VO` | `PatientIdVO`、`MoneyVO` | 按值定义的领域对象 |
| Domain | 领域服务 | `DomainService` | `CaseAssessmentDomainService` | 仅在确有需要时创建 |
| Domain | 领域事件 | `Event` | `CaseOrganizedEvent` | 表达当前上下文内的领域事实 |
| Domain | 仓储接口 | `Repository` | `CaseFileRepository` | 面向 Aggregate Root 的持久化抽象 |
| Infrastructure | 持久化对象 | `DO` | `MedicalRecordDO` | 对应数据库或持久化结构 |
| Infrastructure | 仓储实现 | 技术前缀 + `Repository` | `JdbcCaseFileRepository` | 实现 Domain Repository |
| Infrastructure | DAO | `DAO` | `CaseFileDAO` | 数据访问组件 |
| Infrastructure | 外部系统客户端 | `Client` | `TranslationClient` | 封装外部系统 API 调用 |
| Infrastructure | Port 适配器实现 | `Adapter` | `TranslationAdapter`、`AIModelAdapter` | 实现 Application 定义的 Port |
| Infrastructure | Port 空实现 | `Empty` + 端口名 + `Adapter` | `EmptyTranslationAdapter` | 仅用于明确的空行为或降级场景 |
| 任意层 | 枚举 | 不强制添加 `Enum` | `CaseStatus` | 优先使用领域含义命名 |
| 任意层 | 异常 | `Exception` | `CaseNotFoundException` | 表达明确的异常语义 |
| 任意层 | 工厂 | `Factory` | `CaseFileFactory` | 仅在存在实际创建职责时引入 |

### 13.2 跨层对象创建规则

1. 不强制为每个方法创建输入、输出对象。
2. 参数较少、无嵌套结构、语义明确且不需要整体校验或扩展时，可以直接使用基本类型、包装类型、字符串、枚举或已有值对象。
3. 参数较多、具有明确业务含义、需要整体校验或有独立扩展需求时，再创建专用 View / DTO。
4. 接口层对象统一使用 View，Application 层对象统一使用 DTO；是否区分输入与输出，根据实际用例需要决定。
5. 不要求每个 Application Service 方法都返回 DTO；可以根据用例需要返回 DTO、明确的业务值或 `void`。
6. Domain Model 按领域角色使用后缀：聚合根 `Aggregate`、聚合内普通实体 `Entity`、值对象 `VO`。
7. 数据库映射对象可以使用项目约定的统一后缀，例如 `DO`，不得在同一项目中无规则混用不同命名体系。
8. 不为满足命名规范而创建没有实际职责的类、接口、包装对象或目录。

### 13.3 Port / Adapter 补充规则

1. Application 层需要的 Port 接口统一放在 `application.port` 包下，以 `Port` 结尾。
2. Port 空实现以 `Empty` 加端口名（去掉 `Port`）加 `Adapter` 命名。
3. Port 空实现与真实 Adapter 同属 Infrastructure。
4. 空实现不得对必需业务能力静默返回成功，不得伪造业务处理结果。
5. 真实 Adapter 与空实现同时存在时，必须通过项目统一的依赖注入配置明确选择，避免实现冲突。
6. 不需要隔离外部依赖的场景，不强制创建 Port 和 Adapter。
7. Repository 是独立的 DDD 概念，不因其具有接口和实现就统一改名为 Port / Adapter。

### 13.4 事件补充规则

1. Domain Event 放在 Domain 层，只表达领域事实，不依赖消息中间件。
2. Integration Event 作为跨上下文的消息契约，由 Application 组织其业务语义和转换。
3. Infrastructure 负责消息发布、序列化和传输。
4. 不得直接把 Domain Event 当作 Integration Event 发布；需要对外发布时，通过 Application 层进行转换。
5. 多个服务需要共享契约时，可以根据模块边界和部署形态抽取独立契约模块。

---

## 14. Exception

异常应表达明确的业务语义、用例语义或技术故障，不同层之间不得混淆。

### 14.1 异常分类

| 层 | 异常职责 | 示例 |
|---|---|---|
| Domain | 表达领域规则被违反 | 订单已取消，不能再次取消；金额不能为负 |
| Application | 表达用例执行条件失败或应用流程无法继续 | 资源不存在、用例前置条件不满足 |
| Infrastructure | 表达数据库、网络、外部系统等技术故障 | 数据库访问失败、远程服务不可用 |
| Interfaces | 将内部异常映射为统一的外部错误响应 | HTTP 状态码、业务错误码 |

### 14.2 基本规则

- Domain 不依赖 Spring、JDBC、HTTP 等基础设施异常类型。
- Application 不得将领域规则违规重新包装成含义不清的应用异常。
- Infrastructure 不得将技术故障伪装成 DomainException。
- Infrastructure 的技术故障应按照项目约定转换为明确的技术异常或基础设施故障异常。
- Application 只在需要恢复、转换或继续协调流程时捕获异常，不得为了统一异常类型而无差别捕获。
- Interfaces 负责统一异常映射，不向外暴露内部异常栈。
- 具体异常类、错误码和转换规则遵循项目已有实现，避免重复定义同一语义的异常体系。

### 14.3 技术故障处理

Infrastructure 捕获技术异常时，只在有必要转换异常语义、补充上下文或统一技术异常时进行转换。

转换后的异常应明确表示技术故障，不得伪装成领域规则违规或普通用例前置条件失败。

如果 Infrastructure 无法依赖某个异常类型，应在当前允许的依赖方向内完成异常转换，不得通过反向模块依赖绕过架构约束。

Application 是否捕获技术异常，应根据用例是否需要恢复、降级或执行补偿操作决定。

Interfaces 应依据明确的异常语义映射外部错误响应，不应把所有应用异常一律映射为同一种错误响应。

典型处理流程：

    Infrastructure
        ↓
    捕获必要的技术异常
        ↓
    转换为明确的技术故障异常
        ↓
    Application 按用例需要决定是否捕获、转换或继续抛出
        ↓
    Interfaces 统一映射外部错误响应

禁止：

    Infrastructure SQLException
        ↓
    直接作为领域异常抛出

    Infrastructure 持久化失败
        ↓
    throw DomainException("PERSIST_ERROR")

    Domain
        ↓
    依赖 Spring / JDBC / HTTP 异常

    Application
        ↓
    无差别捕获所有异常并伪装成业务失败

---

## 15. CQRS / Command / Query / Outbox

默认不强制引入：

    CQRS    = OFF
    Command = OFF
    Query   = OFF
    Outbox  = OFF

只有存在明确业务或技术需求时才引入。

不要因为项目使用 DDD，就自动增加：

    Command
    CommandHandler
    Query
    QueryHandler
    ReadModel
    Outbox

是否采用 CQRS、独立读模型、Outbox 或其他模式，应根据实际业务复杂度、一致性要求、性能需求和部署形态决定。

不得为了形式上的架构完整性增加不必要的技术复杂度。

---

## 16. Shared Kernel

- Shared Kernel 仅用于确实需要由多个 Bounded Context 共同维护的少量领域模型。
- 共享内容必须有明确的共同语义、维护责任和变更协调机制。
- 不将 Shared Kernel 作为跨上下文复用领域模型的默认方案。
- 不得将普通技术工具、DTO、基础类或公共代码集合称为 Shared Kernel。
- Shared Kernel 是否需要独立 Maven 模块，以及模块依赖如何组织，遵循 `BACKEND-MODULES.md`。
- Shared Kernel 的变更应评估所有相关 Bounded Context 的影响。

---

## 17. Anti-Patterns

禁止或避免以下 DDD 设计反模式：

    Table → Entity → Service → DAO

    One Table = One Aggregate

    Every Entity = Aggregate Root

    Everything = Domain Service

    Everything = Application Service

    Giant Aggregate

    Anemic Domain Model = 纯数据容器

    DDD = CQRS + Event + Outbox

    common/ = 所有无法归类的代码

    Repository = DAO 的简单包装

    Port = 所有接口的统一名称

    Domain = 数据对象 + Getter / Setter

    Application Service = 全部业务规则的集中处理器

模块循环依赖、跨模块直接访问内部实现、绕过模块公开接口等问题，遵循 `BACKEND-MODULES.md`，本节不重复定义。

---

## 18. 设计决策优先级

先遵守 `BACKEND-MODULES.md` 已确定的模块边界和依赖约束，再在当前模块内部进行 DDD 设计。

模块内部的设计顺序：

1. 明确业务用例与业务规则。
2. 识别领域概念及其业务职责。
3. 识别 Entity、Value Object 和 Aggregate。
4. 确定聚合的一致性边界及业务不变量。
5. 划分 Domain、Application、Infrastructure 和 Interfaces 的职责。
6. 根据实际需要设计 Repository、Port、Adapter 和持久化方案。
7. 明确事务、一致性、异常处理和外部协作策略。
8. 评估设计是否符合模块边界和架构约束。

遇到现有模块边界无法承载新需求的情况，应先提出边界调整方案，不得通过跨模块直接访问内部对象来绕过约束。

遇到业务规则不明确、Aggregate 边界不清晰或跨上下文协作方式不明确的情况，应先澄清业务语义并完成领域设计，不得直接通过编码掩盖设计问题。

具体模块划分和模块间依赖遵循 `BACKEND-MODULES.md`；架构约束的自动化验证遵循 `BACKEND-ARCHITECTURE-TESTS.md`。

具体 API 契约遵循 `API-FACTS.md`，不得在领域编码规范中另行维护 API 契约正本。

具体技术框架、持久化方案、依赖注入、分页及工程配置等实现约束，以 backend 工程自身的技术规范为准，不在本规范中固化特定技术实现。