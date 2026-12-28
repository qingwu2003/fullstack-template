# BACKEND-ARCHITECTURE-TESTS.md

## 1. 目的

通过自动化架构测试，验证项目是否遵守已确定的架构约束，重点包括：

- 工程与模块边界
- DDD 分层结构
- 层之间的依赖方向
- Bounded Context 隔离
- Domain / Application / Interfaces / Infrastructure 职责边界
- 循环依赖控制

架构测试是可执行的架构约束，不替代：

- `BACKEND-MODULES.md`：定义工程模块划分、模块职责和模块依赖关系。
- `DDD-CODING-RULES.md`：定义模块内部 DDD 分层和编码规则。
- 代码审查：检查难以通过静态依赖分析验证的设计和实现问题。

架构测试必须以项目当前生效的架构规范为依据，不得自行创造或改变架构规则。

---

## 2. 测试工具与执行要求

### 2.1 后端架构测试

对于 Java 后端工程，默认使用：

```text
ArchUnit
```

架构测试应纳入 Maven 测试生命周期，正常执行 Maven Test 时能够运行。

不得将架构测试设计成必须手动执行的独立检查，否则容易在日常开发中被遗漏。

### 2.2 其他工程

前端工程、独立测试工程不强制使用 ArchUnit。

应根据各自实际技术栈，选择适合的自动化检查方式。只有存在明确、稳定且值得自动验证的架构约束时，才增加相应测试。

不得为了统一工具而强行让不同工程使用不适合自身技术栈的架构测试工具。

### 2.3 维护要求

发生以下变化时，应同步检查架构测试：

- 新增、删除或调整模块。
- 调整模块之间的依赖关系。
- 调整 DDD 分层或包结构。
- 新增或调整 Bounded Context。
- 调整 Shared Kernel。
- 修改已经纳入自动化验证的架构约束。

---

## 3. 模块与分层依赖

### 3.1 业务模块默认结构

业务模块默认采用以下分层：

```text
<module>
├── interfaces
├── application
├── domain
└── infrastructure
```

具体目录和包结构以 `BACKEND-MODULES.md` 及模块实际代码为准。

没有实际使用的层级，不要求强制创建。

### 3.2 层间允许的依赖

默认允许：

```text
interfaces → application

application → domain

infrastructure → application
infrastructure → domain
```

含义：

- Interfaces 依赖 Application，负责调用应用用例。
- Application 依赖 Domain，负责组织领域对象完成业务用例。
- Infrastructure 依赖 Application，实现 Application 定义的 Port。
- Infrastructure 依赖 Domain，实现 Domain 定义的 Repository 等领域接口。

### 3.3 层间禁止的依赖

默认禁止：

```text
domain → application
domain → infrastructure
domain → interfaces

application → infrastructure
application → interfaces

interfaces → domain
interfaces → infrastructure
```

特别说明：

- Domain 不得依赖外层技术实现。
- Application 不得直接依赖 Infrastructure 实现。
- Interfaces 不得绕过 Application 直接操作 Domain Model。
- Infrastructure 不得反向调用 Application Service 来触发业务用例。

Infrastructure 实现 Application Port 或 Domain Repository 时，允许依赖相应接口及其必要类型，但不得因此破坏依赖方向。

---

## 4. Domain 约束

Domain 应保持业务技术无关。

Domain 不得依赖以下内容：

- Spring Framework 的业务组件、依赖注入、事务、Web、数据访问等能力。
- Jakarta 等框架提供的运行时注入或 Web 能力。
- Spring Web。
- ORM 实现。
- Database Driver。
- MQ Client。
- HTTP Client。
- Controller 或其他 Interfaces 实现。
- Application。
- Infrastructure。

Domain 可以依赖：

- Java 标准库。
- 不包含基础设施实现职责的通用技术库。
- 符合模块依赖规则的 Shared Kernel。
- 其他明确允许的纯业务建模辅助能力。

Domain 不应通过框架注解、依赖注入标记或技术上下文对象引入基础设施依赖。

例如，不应为了让 Domain Service 被 Spring 自动扫描，就让 Domain 依赖 Spring 的组件注解。具体对象的创建和装配应由外层负责。

架构测试应尽可能验证 Domain 对框架、Web、ORM、数据库、消息和网络通信等技术包的依赖。

对于无法通过简单包名规则准确判断的第三方依赖，应结合实际依赖清单和代码审查处理，避免误伤纯工具类库。

---

## 5. Application 约束

Application 负责组织和执行业务用例。

Application 可以依赖：

```text
domain
```

Application 不得直接依赖：

- Controller。
- Interfaces 实现。
- Infrastructure。
- ORM 实现。
- Database Driver。
- MQ Client。
- 具体 HTTP Client。
- 其他基础设施实现。

Application 通过自身定义的 Port 使用外部技术能力。

架构测试应重点检查：

- Application 不依赖 Infrastructure。
- Application 不依赖 Interfaces。
- Application 不直接依赖具体基础设施客户端。
- Application 与 Domain 的依赖方向正确。

Application Port 的位置及职责遵循 `DDD-CODING-RULES.md`。

---

## 6. Interfaces 约束

Interfaces 负责系统与外部调用方之间的交互。

默认依赖方向：

```text
Interfaces
    ↓
Application
```

Interfaces 不得直接依赖：

- Domain Aggregate。
- Domain Entity。
- Domain Value Object。
- Domain Service。
- Domain Repository。
- Infrastructure 实现。
- ORM 或数据库访问实现。

Interfaces 不得绕过 Application Service 直接执行领域业务操作。

### 6.1 对外契约类型

Interfaces 可以使用明确设计的对外契约类型，例如：

- API Request / Response。
- View。
- DTO。
- 对外公开的状态和类型枚举。
- 独立定义的接口契约类型。

这些类型应属于对外契约，而不是直接暴露 Domain 内部模型。

如果某个领域枚举确实需要作为 API 契约使用，应明确其对外契约职责，并通过独立契约类型或明确的转换方式隔离领域模型与接口模型。

不得以领域枚举可以被 Interfaces 使用为由，放开 Interfaces 对整个 Domain 的依赖。

架构测试应验证 Interfaces 不依赖 Domain 内部实现包。

---

## 7. Infrastructure 约束

Infrastructure 负责技术能力的具体实现。

Infrastructure 可以依赖：

```text
Application
Domain
```

Infrastructure 可以实现：

- Application Port。
- Domain Repository。
- 外部系统 Client。
- MQ Adapter。
- Persistence。
- External Service Adapter。
- 其他基础设施技术能力。

Infrastructure 不得：

- 反向修改 Domain 的架构边界。
- 将基础设施实现暴露为业务模块的公共 API。
- 通过调用 Application Service 触发业务用例。
- 使 Domain 或 Application 依赖具体基础设施实现。

架构测试应验证 Infrastructure 的依赖方向，并检查其实现类没有被不允许的层直接依赖。

---

## 8. Bounded Context 隔离

不同 Bounded Context 之间应保持模型自治。

### 8.1 禁止的依赖

默认禁止：

```text
Context A → Context B Domain
Context A → Context B Repository
Context A → Context B Infrastructure
```

不得直接访问其他 Bounded Context 的：

- Aggregate。
- Entity。
- Value Object。
- Domain Service。
- Repository 接口及实现。
- Infrastructure 内部类。
- 其他未公开的内部模型。

### 8.2 允许的协作方式

不同 Bounded Context 之间可以通过明确的公开契约协作。

同步调用：

```text
Context A
    ↓
公开 Application API / Client
    ↓
Context B
```

异步协作：

```text
Context A
    ↓
Integration Event
    ↓
Context B
```

具体契约位置和依赖方式遵循 `BACKEND-MODULES.md` 与 `DDD-CODING-RULES.md`。

### 8.3 架构测试要求

不同 Bounded Context 之间的直接依赖，必须符合 `BACKEND-MODULES.md` 定义的模块依赖规则。

架构测试应依据：

- `BACKEND-MODULES.md` 中明确的模块边界和依赖约定。
- 各模块实际 Maven `pom.xml` 中声明的直接依赖。
- 各模块实际 Java 包结构。
- 已明确允许的公开 API 和契约。

不得一概禁止所有业务模块之间的依赖。

但允许模块依赖，不代表允许访问对方的内部领域模型或基础设施实现。

架构测试应重点验证：

1. 不允许的模块依赖不存在。
2. 允许的模块依赖没有越过公开 API 边界。
3. 不同 Bounded Context 不存在对方内部 Domain 和 Infrastructure 的依赖。
4. 不存在通过间接依赖形成的循环依赖。

---

## 9. Aggregate 访问边界

架构测试应尽可能保证：

- Interfaces 不直接依赖 Domain Model。
- Aggregate 内部实现不成为跨模块公共 API。
- Repository 不出现在 Interfaces 层依赖中。
- 其他 Bounded Context 不直接访问当前 Context 的 Aggregate 内部类型。

Aggregate 内部 Entity、Value Object 的访问权限，以及 Aggregate Root 对外部的访问控制，主要通过以下方式保证：

- `DDD-CODING-RULES.md` 编码规范。
- Java 访问修饰符和包结构设计。
- 代码审查。
- 必要时增加针对性的 ArchUnit 规则。

不应为了追求测试覆盖率，编写无法准确反映真实业务边界的机械规则。

---

## 10. Shared Kernel 约束

如果项目明确采用 Shared Kernel，应遵守以下约束：

- Shared Kernel 不得依赖业务 Bounded Context。
- Shared Kernel 不得依赖 Infrastructure。
- Shared Kernel 不得依赖 Interfaces。
- Shared Kernel 不得形成反向依赖。
- 业务 Context 可以依赖 Shared Kernel。
- Shared Kernel 只承载明确需要共享的稳定模型或能力。

只有在 `BACKEND-MODULES.md` 明确声明 Shared Kernel 后，才启用对应的架构测试。

当前项目没有明确的 Shared Kernel 模块时：

- 不强制创建该模块。
- 不要求编写专门的 Shared Kernel 架构测试。
- 不得仅为了复用少量代码而将业务模型放入 Shared Kernel。

---

## 11. 包结构与规则适配

架构测试必须根据模块实际包结构建立规则。

不得仅根据 Maven Module 名称机械推导 Java 包名。

例如：

```text
Maven Module:
med-records

实际根包:
com.example.records
```

架构测试应基于实际根包识别：

```text
interfaces
application
domain
infrastructure
```

不得将示例中的包名或模块名直接作为项目的固定约定。

### 11.1 不强制创建未使用的层级

如果某个模块没有实际使用某一层，不要求为了通过架构测试而创建空包。

架构测试应能够区分：

- 模块没有使用某一层。
- 模块存在该层，但违反依赖规则。

### 11.2 测试规则应适配实际模块

不同模块可能具有不同职责和结构。

架构测试应以实际模块类型和 `BACKEND-MODULES.md` 约定为依据，分别建立适用规则。

不得对所有模块套用完全相同的分层模板。

例如，纯技术模块、入站接入模块和应用装配模块，不应被强制要求具备完整的业务 DDD 分层。

---

## 12. Repository 规则

Repository Interface 默认属于 Domain：

```text
domain
    └── model
        └── <aggregate>
            └── Repository
```

Repository Implementation 属于 Infrastructure：

```text
infrastructure
    └── persistence
        └── <aggregate>
            └── <技术><Aggregate>Repository（如 JdbcCaseFileRepository）
```

以上仅为职责示意，实际包结构以项目代码为准。

架构测试应验证：

- Repository Interface 不属于 Interfaces。
- Repository Implementation 不属于 Domain。
- Repository Implementation 不被 Interfaces 直接依赖。
- 其他 Bounded Context 不直接依赖当前 Context 的 Repository。
- Repository 实现依赖方向符合分层规则。

Repository 的具体命名、持久化模型和实现方式遵循 `DDD-CODING-RULES.md`。

---

## 13. Application Service 规则

Application Service 位于 Application 层，负责业务用例的组织与编排。

架构测试应验证：

- Application Service 不属于 Interfaces。
- Application Service 不属于 Domain。
- Domain 不依赖 Application Service。
- Interfaces 通过 Application 入口执行用例。
- Infrastructure 不通过调用 Application Service 触发业务用例。

Infrastructure 可以依赖 Application 定义的 Port 及其必要契约类型，用于实现 Adapter。

但 Infrastructure 不得依赖 Application Service 来反向编排业务流程。

---

## 14. 防止循环依赖

禁止出现业务模块循环依赖：

```text
A → B → A
```

禁止出现分层循环依赖：

```text
Domain → Application → Domain
```

```text
Application → Infrastructure → Application
```

禁止通过间接依赖形成其他违反既定分层方向的循环。

架构测试应检查：

- Maven 模块之间的循环依赖。
- Bounded Context 之间的循环依赖。
- Java 包之间的循环依赖。
- 业务分层之间的循环依赖。

发现循环依赖时，应优先重新检查：

- 模块边界。
- Bounded Context 划分。
- Port 位置。
- Aggregate 边界。
- 公开契约设计。

不得通过增加无实际职责的中间层隐藏依赖关系，也不得通过放宽架构测试掩盖循环依赖。

---

## 15. 架构测试最小集合

对于采用 Java DDD 分层的后端项目，至少应覆盖以下逻辑测试：

```text
1. DomainDependencyTest
2. ApplicationDependencyTest
3. InterfacesDependencyTest
4. BoundedContextDependencyTest
5. NoCycleDependencyTest
```

这些是逻辑测试职责，不是强制的测试类命名。

同一测试类可以覆盖多个架构约束，也可以根据实际模块划分拆分测试类。

### 15.1 必须覆盖的检查内容

| 检查类别 | 最低检查要求 |
|---|---|
| 模块依赖 | 模块之间不存在未授权依赖 |
| Domain | 不依赖 Application、Interfaces、Infrastructure 和禁止的技术实现 |
| Application | 不依赖 Interfaces、Infrastructure 和具体基础设施实现 |
| Interfaces | 不直接依赖 Domain 内部模型及 Infrastructure |
| Infrastructure | 依赖方向正确，不反向触发业务用例 |
| Bounded Context | 不访问其他 Context 的内部 Domain 和 Infrastructure |
| Repository | 接口和实现位于正确的层，不被 Interfaces 直接依赖 |
| 循环依赖 | 不存在模块、包和分层循环依赖 |
| Shared Kernel | 声明后执行相应依赖约束 |

### 15.2 测试类组织

测试类的划分不要求与上述逻辑测试类型一一对应。

可以根据实际模块、包结构和规则复杂度组织测试类。

新增、合并或删除测试类时，应同步维护本节说明，确保没有遗漏必须验证的架构约束。

不得为了维持固定测试类名称而保留已经失效或没有实际检查内容的测试类。

---

## 16. 新增或调整模块

新增 Bounded Context、Maven Module 或调整模块职责时，必须同步确认：

```text
1. BACKEND-MODULES.md
2. 模块依赖关系
3. 实际包结构
4. DDD 分层适用性
5. ArchUnit 规则
6. 架构测试执行结果
```

调整现有模块时，也必须重新检查相关架构约束。

不得只创建代码目录或修改 Maven 依赖，而不更新对应的架构测试。

如果新模块属于纯技术模块或其他非业务模块，应根据其职责制定适用规则，不得强制套用业务模块的完整 DDD 分层。

---

## 17. 架构测试原则

架构测试只验证稳定、明确、可自动判断的架构规则。

### 17.1 适合自动化测试的内容

- 层之间的依赖方向。
- 模块之间的依赖关系。
- Bounded Context 隔离。
- Domain 技术依赖。
- Repository 所在层。
- Interfaces 对 Domain 内部模型的依赖。
- Shared Kernel 依赖方向。
- 循环依赖。

### 17.2 不适合直接通过架构测试验证的内容

- 具体业务规则是否正确。
- Aggregate 是否划分合理。
- Entity 与 Value Object 的建模是否合理。
- 方法实现细节。
- DTO 字段数量。
- SQL 细节。
- ORM 映射细节。
- 事务业务语义是否正确。
- 某个领域行为是否应该由特定 Aggregate 承担。
- 临时性的实现选择。

上述内容应通过领域设计评审、代码审查、单元测试或集成测试保障。

### 17.3 避免过度约束

架构测试应验证已经明确的架构决策，而不是把所有编码偏好都变成强制规则。

不得出现以下情况：

- 为了测试通过而强制创建没有实际职责的包或类。
- 通过固定类名推断业务职责。
- 通过固定包名推断所有模块的结构。
- 对所有模块套用相同的分层规则。
- 将具体实现选择误认为稳定架构约束。
- 编写大量重复、脆弱且难以维护的测试规则。

---

## 18. 失败处理

架构测试失败时，应按以下顺序处理：

1. 确认失败规则是否对应当前有效的架构规范。
2. 如果代码违反既定架构，优先修改代码，使其符合架构规则。
3. 如果规则与实际架构设计不一致，先评估是否需要调整架构。
4. 如果确认需要改变架构，应先修改对应规范，再同步调整架构测试。
5. 重新执行架构测试，确认规则和代码一致。

不得为了让测试通过而直接放宽规则。

如果业务确实需要突破既有约束，必须先完成架构决策，并同步更新相关文档：

- `BACKEND-MODULES.md`
- `DDD-CODING-RULES.md`
- 本文件

具体需要更新哪些文档，以实际变更涉及的架构职责为准。

基本原则：

```text
架构设计
    ↓
编码实现
    ↓
遵守架构约束
    ↓
架构测试验证
```

而不是：

```text
编码实现
    ↓
违反架构约束
    ↓
修改测试让它通过
```