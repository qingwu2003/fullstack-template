# BACKEND-MODULES.md

## 1. Purpose

本文档定义项目的 Maven 模块划分、模块命名、模块依赖及模块边界规范。

核心原则：

- 模块划分以业务边界为核心，不以 Controller、Service、DAO 等技术类型作为顶层业务模块的划分依据。
- 业务模块原则上对应明确的 Bounded Context。
- 技术基础设施模块与业务模块分离，不将技术能力模块视为业务 Bounded Context。
- 模块边界优先服务于业务职责、模型自治和依赖治理，不为追求形式上的 DDD 完整性机械拆分模块。
- 新增业务功能时，优先判断其是否属于现有模块，不默认创建新模块。
- 模块依赖必须符合业务边界和分层架构，不得仅为代码复用或技术便利破坏模块自治。

本文档只定义模块规范，不维护当前项目的具体模块清单、模块职责清单或完整依赖图。

项目实际模块以 Maven `pom.xml` 和代码为准。具体领域设计与模块内部编码规则遵循 `DDD-CODING-RULES.md`，架构测试规则遵循 `BACKEND-ARCHITECTURE-TESTS.md`。

---

## 2. Module Types

项目模块分为业务模块和技术基础设施模块。架构测试模块（如独立设置，test scope）不属于业务模块或技术基础设施模块，按 `BACKEND-ARCHITECTURE-TESTS.md` 管理，不参与业务/技术模块命名与依赖分类。

### 2.1 Business Module

业务模块承载明确的业务能力，原则上对应一个 Bounded Context。

业务模块可以拥有自己的：

- Domain Model
- Aggregate
- Application Use Case
- Persistence Model
- 对外协作接口

业务模块应维护自身的领域模型与业务规则，不直接依赖其他业务模块的内部实现。

业务模块应明确自身的数据所有权、业务规则所有权及对外协作边界。

不同业务模块之间不得共享内部领域模型，也不得通过直接访问对方数据库或 Repository 的方式实现业务协作。

### 2.2 Technical Infrastructure Module

技术基础设施模块提供可复用的技术能力，不承载独立的业务 Bounded Context。

例如：

- Web 接入基础设施
- 文件存储
- AI 技术能力封装
- 消息通信
- 外部系统技术适配
- 技术装配与应用启动

技术模块的划分应以明确、稳定的技术职责为依据，不应将其作为无法归类的业务代码的容器。

技术基础设施模块应根据职责区分以下类型。

#### 2.2.1 Reusable Technical Capability Module

可复用技术能力模块提供明确的技术能力，例如：

- 文件存储能力
- AI 模型调用能力
- 消息发送能力
- 通用技术协议封装
- 与业务无关的基础技术组件

业务模块可以在符合依赖规则的前提下使用这些能力。

此类模块不应包含特定业务场景的领域规则，也不应持有业务模块的核心领域模型。

技术能力的接口应尽量保持稳定，避免将具体供应商、框架或基础设施实现细节泄漏到业务领域模型中。

#### 2.2.2 Inbound Adapter Module

入站接入模块负责外部请求进入应用的技术接入，例如：

- REST API 接入
- 消息监听接入
- RPC 接入
- 其他外部协议接入

入站接入模块负责协议解析、请求校验、边界转换及调用业务模块提供的 Application Use Case。

入站接入模块不应承载业务领域规则，不应直接访问业务模块的 Repository 或 DAO，也不应直接修改 Aggregate。

入站接入模块依赖业务模块提供的公开应用接口，不应被业务模块反向依赖。

如果入站适配器位于业务模块内部的 `interfaces` 层，则遵循业务模块内部的分层依赖规则，不要求额外拆分为独立 Maven 模块。

#### 2.2.3 Outbound Adapter Module

出站适配器负责业务模块与外部系统、技术设施之间的具体交互，例如：

- 文件存储服务适配
- AI 模型供应商适配
- 第三方支付系统适配
- 外部身份认证系统适配
- 消息中间件适配
- 第三方业务系统接口适配

出站适配器通常属于消费方业务模块的 `infrastructure` 层，负责实现该模块定义的 Port 或其他协作接口。

是否将出站适配能力独立为 Maven 模块，应根据技术能力的复用范围、生命周期和依赖关系评估，不应仅因为存在外部系统调用就创建独立模块。

独立的出站适配模块不得绕过消费方业务模块的公开边界，也不得将外部系统的数据模型直接作为领域模型使用。

#### 2.2.4 Application Assembly Module

应用装配模块负责应用启动、Bean 装配、配置组合及业务模块组合。

其职责包括：

- 应用启动入口。
- 业务模块及技术模块的装配。
- 基础设施实现的配置和注册。
- 应用运行所需的技术配置。

应用装配模块通常依赖业务模块及技术基础设施模块，不应被业务模块反向依赖。

应用装配模块不应承载业务规则，也不应成为业务模块之间绕过公开接口直接访问内部实现的通道。

#### 2.2.5 Technical Module Dependency Rules

技术模块的依赖方向必须根据其职责确定，不得仅凭“技术模块”这一分类决定依赖关系。

基本规则：

- 可复用技术能力模块原则上不依赖具体业务模块。
- 入站接入模块依赖业务模块公开的 Application API。
- 出站适配器根据其实现的 Port 或公开契约确定依赖方向。
- 应用装配模块负责组合业务模块和技术模块，不参与业务规则处理。
- 技术模块如需依赖业务模块，必须有明确的架构理由，并评估是否可以通过依赖反转解决。
- 不得仅为方便 Bean 装配而随意建立反向依赖。
- 技术实现细节不得泄漏到业务领域模型中。

---

## 3. Module Naming

模块名称应体现明确的业务含义或技术职责。

业务模块推荐使用业务概念命名，例如：

    base-tenant
    base-identity
    base-organization
    base-billing
    med-record

其中，业务前缀应根据项目的业务领域和模块归属统一确定，不得仅为了缩短名称或复用代码而改变模块的业务含义。

技术模块应体现其明确的技术职责，例如：

    base-web
    base-storage
    base-ai
    base-messaging
    base-starter

避免使用职责模糊的名称：

    base-common
    base-service
    base-business
    base-manager
    base-core

只有当模块职责明确、边界经过确认时，才允许使用上述类型的名称。

模块命名应在整个项目中保持一致。

新增模块时，应检查是否与已有模块的命名规则冲突，避免同一业务概念使用不同前缀或不同命名方式。

---

## 4. Bounded Context

### 4.1 Context Boundary

一个业务模块原则上对应一个明确的 Bounded Context。

新增业务模块时，应评估：

- 是否存在独立的业务职责？
- 是否具有相对独立的领域模型和业务规则？
- 与现有 Context 是否存在明确边界？
- 是否需要独立维护数据及业务生命周期？
- 与其他 Context 的协作方式是否清晰？

不是每个功能、每张数据库表或每个 Aggregate 都需要独立模块。

如果新功能属于现有 Context 的业务职责，应优先在现有模块内实现。

技术基础设施模块不属于业务 Bounded Context，不应将其纳入业务领域模型的边界划分。

### 4.2 Model Isolation

不同 Bounded Context 拥有各自的领域模型。

禁止：

- 直接依赖其他 Context 的 Domain Entity 或 Aggregate。
- 直接修改其他 Context 的 Aggregate 内部状态。
- 直接访问其他 Context 的 Repository 或数据库表。
- 为了复用代码而将某个 Context 的领域模型移入公共模块。
- 将其他 Context 的 Persistence Model 直接作为本模块的领域模型。
- 通过技术基础设施模块绕过业务模块边界。

跨 Context 协作应通过明确的模块公开边界完成。

具体使用 Application API、Client、Port 或 Integration Event，由领域设计根据调用方向、业务语义和部署形态决定。

跨 Context 协作时，应明确：

- 调用方与提供方。
- 数据及业务规则的所有权。
- 请求和响应的数据契约。
- 事务边界及一致性要求。
- 失败处理与重试机制。
- 是否需要异步协作。

不得仅为了实现模块间调用而共享领域模型。

---

## 5. Module Internal Structure

业务模块默认采用以下分层与子包结构：

    <business-module>/
    ├── interfaces/                     # 入站适配器；按领域分子包，模块级异常处理器可位于根
    ├── application/
    │   ├── service/                    # Application Service / Use Case
    │   ├── dto/                        # 用例输入 / 输出对象
    │   ├── port/                       # Application Port 及其契约类型
    │   └── exception/                  # ApplicationException
    ├── domain/
    │   ├── model/<aggregate>/          # 聚合根、实体、值对象、枚举等
    │   ├── service/                    # Domain Service
    │   └── exception/                  # DomainException
    └── infrastructure/
        ├── persistence/<aggregate>/    # DO、Repository 实现
        ├── persistence/                # DAO 等持久化访问组件
        └── <integration-target>/       # Port 实现及外部系统、技术能力适配

各层职责：

| Layer | Responsibility |
|---|---|
| `interfaces` | 入站适配器，例如 REST Controller、消息监听器等 |
| `application` | Use Case、Application Service、事务及流程编排 |
| `domain` | 领域模型、业务规则、Aggregate、Value Object、Domain Service 等 |
| `infrastructure` | 持久化实现、外部系统适配、技术 Client、消息发布等 |

### 5.1 Package Organization

子包组织原则：

- Domain Model 与 Infrastructure Persistence 按聚合分包，保持聚合模型与持久化实现的对应关系。
- Application 按职责组织，不要求所有模块采用完全相同的子包结构。
- Interfaces 按领域组织入站适配器；模块只有一个领域时可以不再分包。
- Infrastructure 按持久化、外部系统或技术能力等明确职责组织。
- 外部系统适配代码应按对接目标或技术能力分包，避免将不同外部系统的实现混在一起。
- 只有实际需要时才创建目录和类，不为了满足目录结构而引入没有业务价值的抽象。

### 5.2 Repository and Port Organization

模块内部的接口与实现应根据职责组织。

默认约定：

- 面向 Aggregate 的 Repository 接口属于 Domain 层。
- 需要由 Application 使用的外部能力抽象，通常定义为 Application Port。
- Infrastructure 负责实现 Domain Repository 和 Application Port。
- DAO 属于 Infrastructure，负责具体持久化访问。
- Interfaces 通过 Application 层执行 Use Case，不直接访问 Repository 或 DAO。

Repository、Port、Adapter 的具体职责、定义位置、实现方式及命名规则遵循 `DDD-CODING-RULES.md`。

不得仅为了目录结构统一而机械创建 Port、Repository 或 Adapter。

### 5.3 Persistence Organization

持久化相关代码应根据职责组织：

- Persistence Model、DO 等持久化对象属于 Infrastructure。
- DAO 负责具体数据库访问。
- Repository 实现负责完成领域模型与持久化模型之间的转换及持久化操作。
- 不同 Aggregate 的持久化实现原则上按聚合分包。
- 不属于特定 Aggregate 的公共持久化组件，可以根据实际职责放在 `persistence` 根包或适当子包。

不得将 DAO、DO 或数据库访问实现放入 Domain 或 Application 层。

具体持久化模型、DAO、Repository 实现及对象转换规则遵循 `DDD-CODING-RULES.md`。

### 5.4 Structure Flexibility

以上结构是默认组织方式，不要求每个模块必须创建全部目录。

允许根据模块实际复杂度调整子包结构，但不得破坏分层职责和依赖方向。

小型模块可以采用更精简的目录结构；复杂模块可以根据领域职责增加子包。

具体类的包路径、命名、Port 与 Adapter 的组织方式遵循 `DDD-CODING-RULES.md`。

---

## 6. Module Dependency Direction

### 6.1 Internal Layer Dependencies

业务模块内部默认遵循以下依赖方向：

    interfaces
        ↓
    application
        ↓
    domain

    infrastructure
        ↓
    application / domain

其中：

- `interfaces` 依赖 `application`。
- `application` 依赖 `domain`。
- `infrastructure` 实现 `application` 或 `domain` 定义的抽象。
- `domain` 不依赖 `application`、`interfaces` 或 `infrastructure`。

核心约束：

- `domain` 不依赖 `application`。
- `domain` 不依赖 `interfaces`。
- `domain` 不依赖 `infrastructure`。
- `domain` 不依赖具体技术实现。
- `application` 不依赖 `infrastructure`。
- `interfaces` 只通过 Application 层执行 Use Case，不依赖 `domain`，不直接访问 Repository。
- `interfaces` 不依赖 `infrastructure`。
- `interfaces` 不直接修改 Aggregate。
- `infrastructure` 可以实现 Domain 或 Application 定义的抽象。
- `infrastructure` 不得反向调用 Application Service 来完成业务编排。
- 不得为了调用方便而破坏分层依赖方向。

Infrastructure 实现 Application Port 或 Domain Repository 时，应通过接口完成依赖反转，不应让业务层依赖具体技术实现。

Infrastructure 可以依赖实现接口所必需的业务契约类型，但不得因此获得修改业务规则或绕过 Application Use Case 的权限。

上述依赖关系是默认分层规则，不代表每个 Use Case 都必须创建 Domain Service，也不代表所有业务操作都必须经过相同的调用路径。具体业务行为由领域设计决定。

Repository、Port 和 Adapter 所在的层与子包见 §5；其设计与命名规则遵循 `DDD-CODING-RULES.md`。

### 6.2 Cross-Module Dependencies

模块之间默认采用单向依赖。

规则：

- 只允许依赖完成当前业务所必需的模块。
- 优先通过被依赖模块明确公开的 Application API 或其他约定的公开接口协作。
- 不得访问其他模块的内部实现类。
- 不得跨模块直接访问对方的 Repository、DAO 或数据库表。
- 不得通过公共模块绕过模块边界。
- 不得建立循环 Maven 依赖。
- 不得仅为复用一个类而引入不必要的模块依赖。
- 不得将技术基础设施模块作为跨业务模块共享内部领域模型的通道。

模块依赖应以 Maven 的直接依赖声明为准。依赖图中的关系应与实际 `pom.xml` 保持一致。

跨模块协作应优先使用稳定、明确的公开契约，不得依赖其他模块的内部包结构或实现细节。

### 6.3 Dependency Inversion

依赖反转用于使高层业务逻辑依赖抽象，而不是依赖具体技术实现。

它不意味着所有跨模块调用都必须定义 Port，也不意味着可以随意改变 Maven 模块依赖方向。

规则：

- 如果消费方可以直接依赖提供方公开且稳定的契约，且符合模块依赖约束，可以直接调用，不必额外定义 Port。
- 如果 Application 需要依赖某项抽象能力，由 Application 定义 Port；Domain 仅定义 Repository 接口，不定义 Domain Port（遵循 `DDD-CODING-RULES.md`）。
- Port 的实现通常由消费方模块的 Infrastructure 提供，并在允许的模块依赖方向下调用必要的外部能力。
- 如果 Port 的实现需要调用其他业务模块，应评估模块依赖方向、公开 API 及是否存在循环依赖。
- 不得仅通过引入 Port 就认定跨模块依赖问题已经解决。
- 不得为了让 Port 的定义方和实现方位于同一模块而引入循环依赖。
- 不得将依赖反转作为随意跨越业务模块边界的理由。

Port 的定义、实现及命名规则遵循 `DDD-CODING-RULES.md`。

### 6.4 Technical Module Dependencies

技术基础设施模块应根据实际职责确定依赖方向。

规则：

- 可复用技术能力模块原则上不依赖业务模块。
- 入站接入模块可以依赖业务模块公开的 Application API。
- 出站适配器可以依赖其实现所需的公开契约，但不得依赖无关业务模块的内部实现。
- 应用装配模块可以依赖需要组合的业务模块和技术模块。
- 业务模块不得为了获取技术能力而依赖应用装配模块。
- 业务领域模型不得直接依赖 Web、数据库、消息中间件、AI 供应商等具体技术实现。
- 技术模块不得成为业务模块之间循环依赖或间接访问内部实现的通道。

---

## 7. Public Module API

模块对外公开的 API 应保持明确、稳定，并体现业务职责或技术能力。

业务模块的公开边界通常包括：

- 对外提供的 Application API。
- 明确约定的跨模块 Port。
- 必要的 Client 或 Integration Event 契约。

技术基础设施模块的公开边界通常包括：

- 技术能力接口。
- 必要的配置契约。
- 对外提供的技术适配能力。

规则：

- 只有明确需要跨模块使用的类型才应作为公开契约。
- 不得将内部 Domain Model、Persistence Entity、DAO 或 Repository 实现作为跨模块 API。
- 不得因为其他模块暂时需要某个内部类，就直接扩大公开边界。
- 跨模块调用应通过明确的契约传递必要的数据，不直接暴露内部对象图。
- 公开 API 的变化应评估对所有直接调用方的影响。
- 不得将内部实现包视为默认公开 API。
- 不得通过公共 DTO 或工具类绕过业务模块的公开契约。

公开 API 的具体设计、DTO 转换和领域模型暴露规则遵循 `DDD-CODING-RULES.md`。

涉及跨模块 API 契约变化时，应纳入统一的 Spec-Driven 变更流程，并同步评估所有调用方。

---

## 8. Shared Module

公共模块必须谨慎创建。

只有真正跨多个模块、职责稳定且具有明确复用价值的内容，才考虑提取为共享模块。

禁止将以下内容简单放入公共模块：

- Utils
- Helper
- DTO
- Domain Entity
- Aggregate
- Repository
- Business Service
- Database Entity
- External Client
- 无明确职责的业务逻辑

创建公共模块前，应判断：

1. 是否确实存在稳定的共享概念或技术能力？
2. 该内容是否应该属于某个现有业务 Context？
3. 是否可以通过普通模块依赖解决？
4. 提取后是否会导致模块边界模糊或形成反向依赖？
5. 公共模块的变化是否会迫使大量业务模块同时修改？
6. 是否会导致多个业务模块对共享内容产生不同的解释或修改诉求？

不要为了减少少量重复代码而创建 Shared Kernel。

Shared Kernel 是经过明确评估、由多个 Bounded Context 共同维护的共享领域模型，不等同于普通公共技术模块。

创建 Shared Kernel 前，必须明确共享模型的范围、所有权、变更协作机制及对各 Context 的影响。

不得将某个 Context 的领域模型仅为了代码复用而移入公共模块。

技术基础设施模块可以提供稳定的共享技术能力，但不得借此承载业务领域模型或业务规则。

---

## 9. Adding a New Module

新增模块前必须完成模块边界评估。

重点确认：

1. 是否存在独立且明确的业务职责或技术职责？
2. 如果是业务模块，是否需要独立的 Bounded Context？
3. 如果是技术模块，是否具有稳定、明确的技术能力边界？
4. 与现有模块的职责是否重叠？
5. 依赖方向是否合理，是否可能形成循环依赖？
6. 是否有明确的公开 API 或跨模块协作契约？
7. 是否需要相应的架构测试覆盖？
8. 是否可以通过扩展现有模块而不是新增模块实现？

如果只是为现有业务增加功能，优先扩展已有模块。

如果新增模块会改变 Bounded Context 边界、模块依赖方向或跨模块通信约定，应先完成 DDD 设计并确认方案。

新增技术模块时，应明确其技术职责、复用范围、依赖对象及是否需要独立部署或装配。

如果新增模块遵循现有规范，则不需要仅因模块数量变化而修改本文档。

---

## 10. Changing Module Boundaries

以下操作属于架构级变更：

- 创建新的 Bounded Context。
- 合并两个或多个 Context。
- 拆分现有 Context。
- 改变模块职责边界。
- 修改模块依赖方向。
- 引入新的跨模块通信方式。
- 建立或扩大 Shared Kernel。
- 将业务能力从业务模块迁移到技术基础设施模块，或反向迁移。
- 改变模块的数据所有权或持久化边界。
- 将原本模块内部的能力调整为独立 Maven 模块。

进行上述变更前，应先分析：

- 业务边界是否发生变化。
- 对现有模块和公开 API 的影响。
- 对数据所有权及事务边界的影响。
- 对模块依赖图和架构测试的影响。
- 是否需要迁移代码、数据或调用方式。
- 对现有调用方和相关业务流程的影响。
- 是否涉及 API 契约或外部系统集成变化。

重大架构变更应先完成设计并确认方案，再实施修改。

不得仅为了消除局部代码重复或简化一次调用而随意调整模块边界。

涉及多个工程或多个业务模块的变更，应通过统一的 Spec-Driven 变更流程管理，避免不同模块分别维护互相矛盾的变更记录。

---

## 11. Architecture Verification

模块依赖和边界约束必须通过自动化架构测试进行验证。

架构测试至少应关注：

- 模块之间是否存在禁止的依赖。
- 是否存在循环依赖。
- Domain 是否依赖 Infrastructure 或 Interfaces。
- Application 是否依赖 Infrastructure。
- Interfaces 是否绕过 Application 直接访问 Domain 或 Repository。
- 跨模块调用是否遵守公开边界。
- 技术模块是否被错误地纳入业务 Bounded Context 集合。
- 新增模块是否纳入适用的架构约束。
- 是否存在通过公共模块绕过模块边界的情况。

具体测试规则及 ArchUnit 实现遵循 `BACKEND-ARCHITECTURE-TESTS.md`。

架构测试应验证实际的架构约束，不应机械要求每个模块具备相同的目录、类或抽象。

新增模块时，应同步评估现有架构测试是否能够覆盖该模块；必要时修改测试配置或测试规则。

架构测试应以实际 Maven 模块、包结构和依赖关系为基础，不得仅根据文档中的示例目录或模块名称推断项目结构。

---

## 12. Relationship with Other Rules

本文档只负责 Maven 模块划分、模块命名、模块边界和模块间依赖规范。

其他规则的权威来源如下：

| Topic | Authoritative Document |
|---|---|
| Maven 模块划分与模块依赖 | `BACKEND-MODULES.md` |
| Bounded Context 的模块边界 | `BACKEND-MODULES.md` |
| 模块内部子包结构 | `BACKEND-MODULES.md` §5 |
| Domain Model、Aggregate、Entity、Value Object | `DDD-CODING-RULES.md` |
| Repository、Port、Adapter 的设计与命名 | `DDD-CODING-RULES.md` |
| Application、Domain、Infrastructure 的具体编码约定 | `DDD-CODING-RULES.md` |
| DTO、Persistence、异常分层及编码规则 | `DDD-CODING-RULES.md` |
| ArchUnit 与自动化架构测试 | `BACKEND-ARCHITECTURE-TESTS.md` |
| API 契约定义及维护 | `API-FACTS.md` |
| API 契约变更管理 | 统一 Spec-Driven 工作流 |
| 具体任务的执行流程 | 对应的 `.claude/skills/` 下的 Skill |

当模块规范发生变化时，修改本文档，并同步检查受影响的架构测试。

当领域设计或编码规则发生变化时，修改 `DDD-CODING-RULES.md`，不要在本文档重复维护相同的规则。

当 API 契约发生变化时，应遵循 `API-FACTS.md` 和统一 Spec-Driven 工作流。API 契约由后端维护，前端通过 `backend-integration` 核对和消费，不得自行维护另一份契约正本。

新增业务模块或技术模块时，按照本文档执行即可，不要求在本文档登记具体模块名称、职责、聚合或依赖清单。