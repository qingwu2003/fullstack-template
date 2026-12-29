# FRONTEND-MODULES.md — 前端工程目录结构与模块规范

> 本文件定义 `frontend/` 工程的目录组织、代码归属、模块边界、对外暴露和依赖方向规范。
>
> 本文件与后端 `BACKEND-MODULES.md` 处于同一层级：`BACKEND-MODULES.md` 约束 `backend/` 的 Maven 模块划分，本文件约束 `frontend/` 的业务域与目录划分。
>
> 本文件只定义「代码放在哪里、谁可以依赖谁、业务域如何对外暴露」，不重复定义页面实现、交互、表单、API 接入、权限、国际化等编码细节；这些细节以 `feature-dev`、`backend-integration` 等 Skill 为准。
>
> 各 Skill 应读取并遵守本文件，不得自行另立一套前端目录组织方式；发现目录归属不明确时，先按本文件判断现有业务域与公共层边界，仍不明确的反馈 `fullstack-dev` 确认，不得自行创造组织方式。

---

## 1. 目的与适用范围

本文件用于：

- 定义 `frontend/` 工程的顶层目录、公共层和业务域目录。
- 明确新增代码的归属判断规则。
- 约束业务域内部、业务域之间、业务域与公共层之间的依赖方向。
- 明确业务域对外暴露边界与公共能力抽取条件。
- 为 `feature-dev`、`backend-integration`、`prototype-sync` 等 Skill 提供前端工程的事实依据。

本文件适用于 `frontend/` 工程内的所有源码、类型、样式、静态资源和前端自身测试代码。

本文件不适用于：

- 后端工程（遵循 `BACKEND-MODULES.md`、`DDD-CODING-RULES.md`）。
- 独立测试工程 `testing/`（遵循 `test-dev` 及 `testing/` 自身规范）。
- 原型项目（原型不是本工程的实现依据）。

### 1.1 相关文档与职责分工

| 内容 | 权威来源 |
|---|---|
| 后端 Maven 模块与业务边界 | `conventions/BACKEND-MODULES.md` |
| 前端目录、业务域与依赖边界 | 本文件 |
| 前后端技术栈与组件版本 | `conventions/OPEN-SOURCE-VERSIONS.md`、各工程构建配置与锁文件 |
| 后端 API 契约唯一事实源 | `conventions/API-FACTS.md`（后端维护） |
| 前端 API 契约消费视图 | `frontend/API-CONTRACT.md`（由 API-FACTS 派生） |
| 前端页面、组件、状态、权限、国际化等实现规则 | `feature-dev` Skill |
| 前端 API 接入、错误处理、联调规则 | `backend-integration` Skill |
| 原型同步规则 | `prototype-sync` Skill |
| 测试策略与测试工程 | `test-dev` Skill |

---

## 2. 核心原则

1. **业务内聚**：前端以业务域为组织核心。页面、业务组件、API 模块、状态、类型、常量优先归属到对应业务域，不按页面/组件/API 三种技术类型平铺。
2. **公共能力下沉**：只有真正跨业务域复用的能力才进入公共层；不为了「看起来整齐」或「以后可能复用」提前抽取。
3. **依赖边界明确**：业务域内部可以组织自己的实现，对外只通过明确的公开入口暴露；公共层不得依赖业务域。
4. **职责单一**：`src/api/` 只做 HTTP 基础设施，业务接口归业务域；`src/utils/` 只放无状态、无副作用的通用函数。
5. **服务端数据不混入全局 Store**：接口返回数据的获取、缓存、刷新按项目选定的数据层机制管理，不默认塞进全局状态。
6. 目录规范是工程约束，不是目录清单；没有职责的目录不创建，空目录不保留。
7. 技术栈相关事实（框架、路由、状态库、UI 库等）以 `OPEN-SOURCE-VERSIONS.md` 和工程实际配置为准，本文件不写死框架名称。

---

## 3. 顶层结构

`frontend/` 工程的顶层结构（以下路径均相对前端的 Project 根目录，实际路径按工作区映射文件 `workspace.config.md` 解析）：

    frontend/
    ├── CLAUDE.md                     # 前端工程入口：技术栈、命令、目录速览，引用本文件
    ├── API-CONTRACT.md               # 前端 API 契约消费视图（API-FACTS 的派生）
    ├── package.json                  # 依赖声明（版本以 OPEN-SOURCE-VERSIONS.md 为依据）
    ├── <锁文件>                      # 锁定实际解析版本
    ├── <构建/类型/Lint/测试配置文件>  # 按选定技术栈
    ├── public/                       # 不参与构建处理的静态资源（favicon 等）
    ├── src/                          # 全部源码，目录组织见 §4
    └── tests/                        # 前端自身单元/组件测试，见 §11
        ├── fixtures/                 # 测试夹具（如有）
        └── support/                  # 测试辅助工具与别名注册（如有）

说明：

- 默认使用 `src/`；以脚手架实际约定为准。
- 前端工程根目录（即 Project 根）不存放业务代码；业务代码一律在 `src/` 内，测试代码在 `tests/` 内。
- 环境配置文件（如 `.env.*`）的位置和命名按技术栈约定；不得提交敏感密钥。

---

## 4. 目录结构与职责

`src/` 下的推荐结构（按需创建，不要求一次性建齐）：

    src/
    ├── main.*                        # 应用入口：挂载应用、注册全局插件
    ├── App.*                         # 根组件
    │
    ├── router/                       # 路由定义、守卫、布局与路由的映射
    ├── layouts/                      # 布局壳（基础布局、空白布局等），仅放布局结构
    │
    ├── modules/                      # 业务域（主体），见 §4.1
    │   └── <domain>/
    │       ├── index.*               # 业务域对外公开入口，见 §6.3
    │       ├── routes.*              # 集中式路由模式下的本域路由入口，见 §6.3
    │       ├── pages/                # 该业务域的页面（与路由对应）
    │       ├── components/           # 该业务域专用的业务组件
    │       ├── api/                  # 该业务域的接口定义与调用（按业务资源组织，必要时提供 index.* 聚合出口）
    │       ├── stores/               # 该业务域内的共享状态
    │       ├── composables/          # 该业务域复用的组合逻辑
    │       ├── types/                # 该业务域的类型定义
    │       ├── constants/            # 该业务域的常量
    │       ├── locales/              # 该业务域国际化资源（按需，默认语言见 §10）
    │       ├── styles/               # 本业务域共享样式（按需）
    │       ├── assets/               # 本业务域专属静态资源（图片、图标等）
    │       └── utils/                # 该业务域专用的工具函数
    │
    ├── components/                   # 跨业务域公共组件，见 §8
    │   ├── ui/                       # 基础 UI 组件（无业务语义）
    │   └── shared/                   # 跨业务域共享的业务型组件
    │
    ├── api/                          # HTTP 基础设施，见 §7
    │   ├── http.*                    # 统一 HTTP 客户端
    │   └── interceptors.*            # 拦截器：认证上下文、统一错误处理、追踪头等
    │
    ├── stores/                       # 全局状态（会话、用户、权限、主题等）
    ├── composables/                  # 跨业务域复用的组合逻辑
    ├── types/                        # 全局共享类型
    ├── constants/                    # 全局通用常量
    ├── utils/                        # 纯工具函数，见 §5.2
    ├── styles/                       # 全局样式、主题变量、设计令牌
    ├── assets/                       # 参与构建处理的静态资源（图片、字体、图标）
    ├── locales/                      # 公共词条、语言初始化、语言资源聚合入口，见 §10
    ├── config/                       # 全局运行时配置，见 §5.3
    └── directives/                   # 自定义指令（如权限指令），按需启用

约定：

- 业务域内的 `api/`、`types/`、`constants/`、`utils/` 统一使用**目录形式**；需要聚合出口时以 `index.js` 暴露（不要求每个目录强制建 `index.*`），不使用 `api.js` 之类的平级文件形式。
- 组合逻辑目录使用选定技术栈对应的命名（按所选框架约定，如 `composables/` 或 `hooks/`），工程内只保留一种，不并存。
- `src/locales/` 默认创建（国际化初始化和公共词条入口，语言见 §10）；`composables/`、`constants/`、`directives/`、业务域 `locales/` 等无实际内容时不创建。
- `routes.*` 仅在集中式路由模式下按需创建，用于向 `src/router/` 提供本业务域的路由配置；采用文件路由时不要求创建。

### 4.1 业务域（`modules/<domain>/`）

- 业务域是前端代码组织的主体，对应一个相对独立的业务能力或页面集合。
- 业务域名称使用业务概念，尽量与后端模块命名（`BACKEND-MODULES.md` §3）可对照；不强制一一对应，但不得随意造名。
- 新增业务域前先确认：是否真的属于新业务能力、是否与现有域边界清晰、是否会被多个域依赖。属于已有域的，优先在已有域内扩展。
- 业务域内部子目录只在有实际代码时创建，不预先建齐。
- 业务域对外只暴露 `index.*` 中明确导出的业务能力，见 §6.3；`routes.*` 仅作为路由注册入口供 `src/router/` 汇总，不作为业务能力出口。

### 4.2 目录职责表

| 目录 | 职责 | 允许内容 | 禁止内容 |
|---|---|---|---|
| `src/router/` | 路由注册与守卫 | 路由定义、访问控制入口、布局映射 | 页面业务实现 |
| `src/layouts/` | 页面布局壳 | 布局结构、插槽、导航壳 | 具体业务规则 |
| `modules/<domain>/pages/` | 业务域页面 | 路由级页面组件 | 跨业务域通用组件 |
| `modules/<domain>/components/` | 业务域专用组件 | 该域业务组件 | 跨域公共组件、其他域私有实现 |
| `modules/<domain>/api/` | 业务域接口 | 本域接口定义、请求函数、请求/响应类型引用 | HTTP 客户端实现、业务规则、页面状态 |
| `modules/<domain>/stores/` | 业务域内跨页面状态 | 本域客户端状态 | 单页面临时状态、全局会话状态 |
| `modules/<domain>/composables/` | 业务域组合逻辑 | 域内复用 Hook/Composable | 页面级一次性逻辑 |
| `modules/<domain>/types/` | 业务域类型 | 本域业务类型、契约类型引用 | 全局公共类型 |
| `modules/<domain>/constants/` | 业务域常量 | 本域枚举/选项/映射常量 | 全局配置 |
| `modules/<domain>/locales/` | 业务域国际化资源 | 本域语言词条 | 公共语言词条 |
| `modules/<domain>/utils/` | 业务域专用工具 | 依赖本域语义的纯函数 | 跨域通用函数 |
| `modules/<domain>/styles/` | 业务域样式 | 本域共享样式、样式变量 | 全局主题与设计令牌 |
| `modules/<domain>/assets/` | 业务域静态资源 | 本域专属图片、图标等 | 跨域共享资源 |
| `src/components/ui/` | 基础 UI 组件 | Button、Modal、Input 等通用基础组件 | 业务规则、业务数据 |
| `src/components/shared/` | 跨业务域共享组件 | 用户选择器、信息卡片等跨域组件 | 依赖某个业务域的私有实现 |
| `src/api/` | HTTP 基础设施 | 统一 HTTP 客户端、拦截器、认证上下文、统一错误处理 | 具体业务接口定义 |
| `src/stores/` | 跨业务域全局状态 | 会话、用户、权限、主题等 | 页面/业务域局部状态、接口数据缓存 |
| `src/composables/` | 跨业务域组合逻辑 | 通用 Hook/Composable | 页面级逻辑 |
| `src/types/` | 全局共享类型 | 公共类型、通用契约类型 | 业务域私有类型 |
| `src/constants/` | 全局通用常量 | 与业务无关的通用常量 | 业务域常量 |
| `src/utils/` | 纯工具函数 | 无状态、无副作用的格式化/校验/通用函数 | 业务流程、API 请求、Store/路由逻辑 |
| `src/styles/` | 全局样式与主题 | 变量、主题、设计令牌、全局样式 | 页面级局部样式 |
| `src/assets/` | 构建处理的静态资源 | 图片、字体、图标 | 无需构建处理的文件（放 `public/`） |
| `src/locales/` | 国际化公共资源 | 公共词条、语言初始化、语言资源聚合入口 | 业务域私有词条（放域内） |
| `src/config/` | 全局运行时配置 | 应用名称、开关、运行时读取的配置 | 业务常量、敏感密钥 |
| `src/directives/` | 自定义指令 | 权限等指令 | 业务规则实现 |

---

## 5. 代码归属判断规则

新增代码前，按以下顺序判断归属：

1. **是否属于某个业务域？** 是 → 放进对应 `modules/<domain>/`，再按职责选择 `pages/`、`components/`、`api/`、`stores/`、`composables/`、`types/`、`constants/`、`locales/`、`styles/`、`assets/`、`utils/`。
2. **是否被多个业务域真实复用？** 是 → 才考虑放入公共层（`src/components/`、`src/composables/`、`src/utils/`、`src/types/`、`src/constants/`、`src/styles/`、`src/assets/` 等），并在实现说明中写清复用点；同一业务域内的跨页面复用留在该业务域内部（见 §5.1）。
3. **是否是请求后端的业务接口？** → 放入该业务域 `api/`，不得写在页面或组件里；HTTP 基础设施修改才涉及 `src/api/`。
4. **是否是跨页面共享的状态？** → 跨业务域放 `src/stores/`，业务域内放 `modules/<domain>/stores/`；仅页面内共享的留在页面或其局部组合逻辑中；组件临时状态留在组件内。
5. **是否是接口返回的服务端数据？** → 不默认进入 Store；按项目选定的数据获取与缓存机制管理（见 §9）。
6. **是否是路由页面？** → 放进对应业务域 `pages/`，并在 `router/` 注册。
7. **是否是纯工具、常量或配置？** → 通用工具放 `src/utils/`，通用常量放 `src/constants/`，运行时配置放 `src/config/`。

约束：

- 不得因为「以后可能复用」提前把单页面组件提升到 `src/components/`。
- 不得在页面或组件中直接调用底层 HTTP 库或手写请求。
- 不得把跨业务域共享的业务逻辑藏在某个业务域的私有目录里。
- 不得把后端接口路径、参数、响应处理散落在多个页面；业务接口统一归属业务域 `api/`。
- 不得仅因某段代码被第二个业务域引用就机械抽入 `src/utils/` 或 `src/components/`；先判断它是否是有业务语义的业务能力（见 §6.2）。

### 5.1 复用范围与公共能力抽取条件

按复用范围决定归属：

| 复用范围 | 归属 |
|---|---|
| 单个页面 | 页面内部（或页面同级私有组件） |
| 同一业务域多个页面 | 该业务域内部（`modules/<domain>/components/`、`composables/`、`utils/` 等） |
| 多个业务域 | 公共层，或明确的业务能力公开出口（见 §6.2、§6.3） |

抽取到全局公共层（`src/components/`、`src/composables/`、`src/utils/`、`src/types/`、`src/constants/`、`src/styles/`、`src/assets/` 等）前，至少满足：

- 存在**两个及以上不同业务域**的真实使用场景；同一业务域内的跨页面复用优先留在该业务域内部，不抽到全局公共层。
- 具有稳定、清晰的职责与接口。
- 抽取后不会引入业务域之间的新依赖或循环依赖。
- 符合项目已有公共代码组织方式。

不满足时，保留在原归属处。

### 5.2 `src/utils/` 收口规则

`src/utils/` 只允许存放：

- 无状态、无副作用的通用函数（格式化、日期计算、通用校验、纯数据转换等）。

不允许存放：

- 业务流程、业务规则、业务枚举映射（归属对应业务域 `utils/` 或 `constants/`）。
- API 请求（归属业务域 `api/`）。
- Store、路由相关逻辑。
- 依赖页面上下文或组件实例的代码。

拿不准时优先放在业务域内；确有跨域复用价值时再提升到 `src/utils/`。

### 5.3 配置与常量归属

| 类型 | 位置 | 说明 |
|---|---|---|
| 全局运行时配置 | `src/config/` | 应用级开关、功能配置，由应用统一读取 |
| 构建时环境变量 | 构建工具约定（如 `.env.*` + 环境变量注入） | 由构建工具管理，不写死在源码 |
| 全局通用常量 | `src/constants/` | 与业务无关的通用常量（如分页默认值、通用正则） |
| 业务域常量 | `modules/<domain>/constants/` | 枚举、选项、状态映射等随业务变化的常量 |

- 前端配置与环境变量中不得包含密钥、令牌等敏感信息；敏感配置由后端管理。
- 不强制创建空的 `constants/`，但有对应内容时必须归位，不散落在页面或全局 `utils/`。

### 5.4 `src/components/` 分类

- `src/components/ui/`：基础 UI 组件，与业务无关，不得包含业务规则、业务字段或业务数据依赖。
- `src/components/shared/`：跨业务域共享的业务型组件（如用户选择器、医生信息卡片），可以包含通用展示逻辑，但不得依赖某个业务域的私有实现或私有状态。
- 业务组件优先留在所属业务域，不因「看起来以后会复用」提前抽到 `shared/`。
- 基础 UI 与共享业务组件在未出现真实内容前不创建目录。

---

## 6. 依赖方向与模块边界

### 6.1 允许的依赖方向

    应用入口
     ├──▶ router ──▶ modules/<domain>/routes.*     （集中式路由注册；文件路由按框架约定）
     ├──▶ layouts                                  （页面布局壳）
     └──▶ 公共层

    modules/<domain> 内部允许的依赖：
      pages        ──▶ domain api / domain stores / composables / components / types
      components   ──▶ domain api / domain stores / composables / types
      composables  ──▶ domain api / domain stores / types
      domain stores ──▶ domain api
      domain api   ──▶ src/api (HTTP 基础设施) / domain types
      src/api      ──▶ HTTP client / transport

    modules/<domain> ──▶ 公共层：components/{ui,shared} / composables / utils / types / constants / styles / assets / locales / config / directives
    公共层 ──✗──▶ modules/<domain>（任何业务域）

    modules/A ──▶ modules/B/index.*（仅限公开入口，见 §6.3）

上图仅为**示意**，实际依赖关系以本节文字规则为准。图示不表示固定的调用链或分层调用顺序：页面可以直接调用本域 API，也可以依赖 Store、Composable 和组件；Store 可以依赖本域 API，但 API 不得依赖 Store。

具体规则：

- 页面可以同时依赖本域的 API、Store、Composable、组件、类型，以及公共层。
- 业务组件可以依赖本域的 API、Store、Composable、类型，以及公共层（`ui/`、`shared/`、通用工具等），不强制经过某个固定层级。
- Composable 可以依赖本域 API、Store、类型和公共层。
- 业务域 Store 可以依赖本域 API、类型和公共层；**业务域 API 不得依赖 Store、页面或组件**。
- 业务域 API 只依赖 `src/api/` 的 HTTP 基础设施和类型，不得反向依赖页面、组件或 Store。
- `src/api/` 只做 HTTP 基础设施，不依赖任何业务域。
- 公共层可以依赖框架、UI 库、设计令牌、工具库，但不得依赖任何业务域。
- `src/components/shared/` 中的共享业务组件可以依赖公共层能力，不得依赖具体业务域的私有实现。
- 业务组件之间可以组合和复用，但不得形成循环依赖；组件应优先保持职责独立，不得通过相互引用形成隐式业务调用链。

### 6.2 业务域之间的依赖

业务域之间**禁止直接引用对方的内部实现**。确需使用其他业务域能力时：

- 只能通过对方业务域的公开入口 `modules/<domain>/index.*` 访问。
- 对方应通过公开入口暴露稳定的 Facade、查询接口、共享业务组件或类型。
- 不得直接引用对方 `pages/`、私有 `components/`、`stores/`、`api/`、内部 `utils/` 等内部路径。
- 不得为了消除域间依赖，把有业务语义的能力机械抽入 `src/utils/`、`src/components/shared/` 等通用公共层。
- 跨业务域调用不得形成循环依赖（A → B 且 B → A）；确需双向协作时，应重新评估边界或由 `fullstack-dev` 协调。

### 6.3 业务域对外暴露边界

**业务域公开入口只负责对外提供稳定的业务能力，不等于所有内部代码的统一出口。**

公开入口 `modules/<domain>/index.*`：

- 可以导出：Facade 函数、查询/服务接口、可共享业务组件、公开类型。
- 集中式路由模式下，业务域通过 `routes.*` 提供路由配置，由 `src/router/` 统一汇总注册；文件路由模式遵循框架约定，不要求创建 `routes.*`。
- `routes.*` 是路由注册入口，与 `index.*` 业务能力公开入口分离，不通过 `index.*` 导出路由配置。
- `src/router/` 作为应用组合入口，可以引用各业务域的 `routes.*`，但不得引用业务域内部其他实现。
- 不得为了统一导出而把所有页面、内部 API、Store、工具函数全部导出。
- 公开入口不得反向依赖调用方业务域，也不得因导出页面组件而引入不必要的模块加载关系或循环依赖。
- 其他业务域只能从 `@/modules/<domain>`（或其约定别名）导入，禁止深层路径导入。
- 示例：

    // 不推荐：直接引用其他域内部实现
    import PatientCard from '@/modules/patient/components/PatientCard.vue'

    // 推荐：通过公开入口
    import { PatientCard } from '@/modules/patient'

- 不一定每个业务域都立即建立 `index.*`；但一旦被其他业务域引用，必须先通过 `index.*` 暴露所需能力。
- 后续可引入 ESLint 规则或依赖检查脚本约束跨域深层引用，并与本文件保持一致。

### 6.4 禁止项汇总

- 公共层不得引用 `src/modules/`（任何业务域）。公共层范围：UI 公共层 `components/`；逻辑公共层 `composables/`、`utils/`；数据公共层 `types/`、`constants/`；展示公共层 `styles/`、`assets/`；配置与国际化公共层 `config/`、`locales/`；以及 `directives/`（如存在）。
- 页面或组件不得直接调用 HTTP 客户端（如 `fetch`、axios 实例）或绕过统一请求封装。
- 业务域 `api/` 不得实现复杂业务规则、维护页面状态或把多个无关接口包装成万能方法。
- `router/` 只做路由定义、守卫和布局映射，不写业务实现。
- `src/utils/` 不得依赖状态管理、路由、接口或任何业务域。
- 不得在多个业务域重复实现同一接口或同一业务组件；确需共享时按 §5.1 与 §6.2 处理。
- 不得在组件中硬编码权限码或绕过统一权限判断（权限实现遵循 `feature-dev`）。
- 不得出现循环依赖：业务域之间、公共层与业务域之间、业务域内部模块之间。
- 不得在页面中通过多个接口扇出拼接业务对象（接口缺口反馈 `backend-integration`）。

### 6.5 自动化约束

前端不强制使用 ArchUnit；如引入目录或依赖约束的检查工具（ESLint `no-restricted-imports`、依赖分析脚本等），规则应与本文件一致，并纳入前端常规检查与构建命令。

---

## 7. API 模块组织

分层职责：

| 位置 | 职责 |
|---|---|
| `src/api/` | 统一 HTTP 客户端、拦截器、认证上下文、统一错误处理、请求/响应通用处理等基础设施 |
| `modules/<domain>/api/` | 本业务域的接口定义与调用函数（按业务资源组织） |
| `modules/<domain>/types/` | 本业务域接口相关的类型（或引用契约生成类型） |

规则：

- `src/api/` 只保留一份 HTTP 基础设施，不定义具体业务接口，不随业务增长变成接口仓库。
- 业务接口按业务域归属 `modules/<domain>/api/`，例如 `modules/patient/api/patient.js`、`modules/patient/api/medical-record.js`；复杂业务域可继续按资源拆分子目录，简单业务域使用 `modules/<domain>/api/index.js`。
- 函数命名体现业务动作（如 `listOrders`、`createOrder`、`getOrderDetail`），与契约路径和业务语义对应。
- 请求参数、响应类型优先由契约生成或声明在 `modules/<domain>/types/`，作为 API 模块出入参类型。
- 数据转换只在 API 模块与页面之间的明确边界做必要转换，不得擅自改变字段语义。
- `frontend/API-CONTRACT.md` 是前端对 `conventions/API-FACTS.md` 的消费方视图，位置固定为前端工程的 Project 根目录（即 `frontend/` 解析后的实际目录）；它是派生视图，不得独立定义或修改后端契约。

API 接入细节、错误处理、认证上下文、分页与文件等特殊请求，遵循 `backend-integration` Skill。

---

## 8. 组件组织

- **页面组件**：放在 `modules/<domain>/pages/`，负责路由级页面装配。
- **业务组件**：放在 `modules/<domain>/components/`，只服务本业务域；需要被其他域使用时通过 `index.*` 暴露。
- **基础 UI 组件**：放在 `src/components/ui/`，无业务语义、无业务规则。
- **跨业务域共享组件**：放在 `src/components/shared/`，可含通用展示逻辑，不得依赖某个业务域私有实现。
- **页面私有组件**：只服务单个页面的组件保留在页面文件内或页面同级子目录，不提升为公共组件。
- 复杂页面拆分为子组件或组合逻辑，避免单文件堆积全部逻辑。
- 修改公共组件必须检查所有现有使用方。

---

## 9. 状态管理组织

按状态性质与作用域划分归属：

| 状态类型 | 归属 |
|---|---|
| 组件临时状态（输入、展开收起、局部 loading 等） | 组件内部 |
| 页面交互状态（筛选条件、分页游标等） | 页面或其局部 Composable/Hook |
| 业务域内跨页面状态 | `modules/<domain>/stores/` |
| 全局会话、用户、权限、主题状态 | `src/stores/` |
| 服务端业务数据（接口返回数据、请求状态、缓存、失效刷新） | 按项目选定的数据获取与缓存机制管理，不默认放入全局 Store |

规则：

- 服务端数据缓存、请求状态、失效刷新与客户端交互状态是不同问题，不混为一谈。
- 不得把所有接口返回的数据塞进全局 Store；仅当确需在多个页面/业务域共享同一份服务端状态时，才按项目约定纳入 Store，并明确失效与刷新策略。
- 不得为了复用少量状态引入新的状态管理库；新增依赖遵循 `OPEN-SOURCE-VERSIONS.md`。

---

## 10. 样式、资源与国际化

- 全局样式、主题变量、设计令牌放 `src/styles/`；业务域共享样式放 `modules/<domain>/styles/`；页面或组件局部样式就近放置。
- 优先使用项目组件库与设计系统，不随意引入新 UI 库（新增依赖遵循 `OPEN-SOURCE-VERSIONS.md`）。
- 不大量硬编码颜色、尺寸、主题值；不写污染全局的 CSS 选择器。
- 全局共享资源放 `src/assets/`，业务域专属资源放 `modules/<domain>/assets/`；无需构建处理的放 `public/`。
- 项目默认启用国际化，默认语言为简体中文（zh-CN）与英文（en）。语言资源可**按业务域拆分**：公共词条放 `src/locales/`，业务域词条放 `modules/<domain>/locales/`（按域拆分的命名空间文件也放在业务域 `locales/` 内，`src/locales/` 只做公共词条与聚合入口），避免单个语言文件无限膨胀；词条命名与目录归属保持与业务域一致；不硬编码用户可见文案。

---

## 11. 测试文件位置

- 前端自身的单元测试与组件测试统一放在 `frontend/tests/` 下，不再并存目录内 `__tests__/`。工程内只采用以下一种组织方式，并写入 `frontend/CLAUDE.md`：
  - 按 `tests/unit/` 镜像 `src/` 结构；
  - 或按业务域分目录（如 `tests/<domain>/`）。
- 测试夹具与工具放 `tests/fixtures/`、`tests/support/`，不混入生产源码；不要求这些子目录全部存在，按实际测试需要创建（但若测试脚本使用 `@/` 别名 loader，`tests/support/` 为必需目录）。
- 前端 E2E 测试由独立 `testing/` 工程负责；前端工程不重复建设 E2E 套件，除非项目规范明确约定。
- 测试代码可以按需访问被测模块的内部实现（如 `modules/<domain>/` 下的内部路径），用于单元/组件验证；生产代码的跨业务域依赖约束（§6.2、§6.3）不适用于测试代码，但测试代码不得改变生产模块的依赖边界或导出内部实现。
- 测试框架与命令以 `OPEN-SOURCE-VERSIONS.md` 和 `package.json` 为准，不假设固定框架。

---

## 12. 命名约定

- 文件与目录命名在选定技术栈后统一一种风格（组件文件按框架惯例，其他文件统一 kebab-case 或统一 camelCase），并在 `frontend/CLAUDE.md` 中写明，工程内不得混用。
- 业务域目录：kebab-case，业务概念命名（如 `order`、`user-center`）。
- API 模块：与业务资源/业务域同名（如 `modules/order/api/order.js`）。
- Store：按业务域命名（如 `useOrderStore`、`orderStore`）。
- Composable/Hook：`use` 前缀（如 `useOrderList`）。
- 类型：契约类型与业务类型区分，避免 `any` 泛滥。
- 常量：大写下划线或项目统一约定。

---

## 13. 新增与变更规则

以下属于结构性变更，实施前应确认并更新本文件：

- 新增或拆分业务域（`modules/<domain>/`）。
- 新增顶层职责目录（如新增 `src/xxx/`）。
- 调整依赖方向、公共层边界或模块对外暴露规则。
- 将业务域组件提升为跨域共享组件并形成多个域依赖。
- 更换框架级目录约定（如文件路由、`composables/` 与 `hooks/` 命名切换）。

不需要修改本文件的变更：

- 在已有业务域内新增页面、组件、API 模块、类型、常量、工具。
- 在已有公共目录内新增符合条件的公共组件或工具。
- 业务域内新增子目录、局部样式、文案、类型补充。

变更影响多个业务域或涉及工程架构时，按 `spec-driven` 的统一变更流程管理。

---

## 14. 技术栈落定事项

技术栈以 `conventions/OPEN-SOURCE-VERSIONS.md` §3、§5 为唯一来源；本文件只记录初始化时需要在 `frontend/CLAUDE.md` 落定的事项，不维护技术栈清单。以下内容在初始化时于 `frontend/CLAUDE.md` 一次性写明：

- 文件扩展名与组件文件命名风格（随 `OPEN-SOURCE-VERSIONS.md` 确认的前端框架与语言约定）。
- 路由方式（集中式路由 / 文件路由）及别名（如 `@/`）。
- 服务端数据获取/缓存机制：默认不引入独立缓存库，由页面或组合逻辑按需管理；如需引入缓存库，先在 `OPEN-SOURCE-VERSIONS.md` §5 走确认流程并登记。
- 国际化默认启用，默认语言与词条落点见 §10；确认是否新增其它语言。
- 是否启用自定义指令目录 `directives/`。
- 测试目录结构（§11 二选一，初始化时确认）与命令（`OPEN-SOURCE-VERSIONS.md` 已确认的测试运行器）。
