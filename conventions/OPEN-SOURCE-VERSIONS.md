# OPEN-SOURCE-VERSIONS.md — 开源组件与版本说明

> 本文件记录本项目各工程使用或计划使用的开源组件、语言运行时、工具链及其版本基线，由项目负责人维护。
>
> 版本基线覆盖 backend / frontend / testing 三个工程；实际解析并生效的版本以各工程的构建配置和锁文件为准。
>
> 本文件是项目级"技术选型与版本基线"说明，不替代各工程的依赖配置与锁文件。
>
> 未填写或状态为「待确认」的条目，不代表任何已确认的技术选型；各 Skill 不得据此推断技术栈、框架或版本。

---

## 1. 文件职责与边界

本文件用于：

- 声明 `backend`、`frontend`、`testing` 三个 Project 选用的语言运行时、开源框架、组件库、测试工具及工程工具链版本。
- 记录版本基线的确认状态、配置位置和变更原因。

本文件不负责：

- 代替 Maven `pom.xml`、`package.json`、锁文件等实际依赖配置；实际解析并生效的版本以各工程的构建配置和锁文件为准。
- 记录私有依赖、内部业务模块或非开源组件的具体依赖细节；仅当某一私有组件是某项技术选型的唯一实现、不登记会导致选型缺失时，才可在对应类别行登记「选型事实」并注明「私有依赖」，不展开其内部实现。
- 定义业务规则、API 契约或工程架构。

| 事实内容 | 权威来源 |
|---|---|
| 选型范围与版本基线声明 | 本文件 |
| 实际依赖声明与解析版本 | 各工程构建配置与锁文件 |
| 模块划分、分层与模块内部结构 | `BACKEND-MODULES.md`、`BACKEND-ARCHITECTURE-TESTS.md`、各工程目录规范 |
| API 契约 | `API-FACTS.md` |

说明：`BACKEND-ARCHITECTURE-TESTS.md` 已约定 Java 后端架构测试默认使用 ArchUnit 并纳入 Maven 测试生命周期；其具体版本见 §4。

---

## 2. 使用规则

1. 具体组件与版本由项目负责人填写；填写前状态统一为 `待确认`。
2. 只有状态为 `已确认` 的条目，才能作为对应 Project 的技术选型依据。
3. 同一组件在不同 Project 中版本不同时，必须按 Project 分行记录，不得只写一个版本。
4. 版本号应写确切版本或明确的版本范围（如 `3.3.x`），不使用「最新版」等模糊描述。
5. 新增组件、升级主版本或调整版本基线时，应更新本文件并记录到 §7；涉及业务行为或接口契约变化的，按 `spec-driven` 走统一 Change。
6. 原型项目中的依赖与版本属于 `prototype-sync` 的 F 类（工程配置与依赖），不得直接作为本项目的选型依据，须按宿主技术方案单独评估。
7. 已废弃条目保留历史，将状态改为 `已废弃`，不得直接删除。
8. 每条记录应写明核实方式：实际以 `pom.xml`、`package.json`、锁文件或构建输出为准。

### 2.1 状态说明

| 状态 | 含义 |
|---|---|
| `待确认` | 仅列出候选或占位，尚未由项目负责人确认，不得作为实施依据 |
| `已确认` | 项目负责人确认的版本基线，实施必须遵守；核实方式中的工程文件路径在对应工程初始化后需按实际 `pom.xml` / `package.json` / 锁文件复核 |
| `待核实` | 已有描述或计划，但尚未在当前工程配置或构建输出中核实 |
| `已废弃` | 不再使用，不得作为新代码依据 |

---

## 3. 运行时与工具链

| 类别 | 组件 | 版本 | 所属工程 | 状态 | 确认日期 | 配置位置 / 核实方式 | 备注 |
|---|---|---|---|---|---|---|---|
| 语言运行时 | Java（JDK） | 25（LTS） | backend | 已确认 | 2026-12-26 | backend 父 POM `<java.version>25</java.version>`；maven-compiler-plugin source/target；当前开发环境 `java -version` 为 25 | |
| 构建工具 | Apache Maven | 3.9.2 | backend | 待确认 | | 当前开发环境实测 3.9.2；工程内未以 Maven Wrapper 或 POM 锁定版本 | 是否以 Maven Wrapper 或团队约定锁定见 §8 |
| 语言运行时 | Node.js | 25.9.0 | frontend | 已确认 | 2026-12-26 | `package-lock.json`（lockfileVersion 3）；backend 构建配置 frontend-maven-plugin `nodeVersion=v25.9.0` | 已验证 |
| 包管理器 | npm | 11.12.1 | frontend | 已确认 | 2026-12-26 | `package-lock.json` lockfileVersion 3；backend 构建配置 frontend-maven-plugin `npmVersion=11.12.1` | |
| 语言 | JavaScript（ES2022，非 TypeScript） | ES2022 | frontend | 已确认 | 2026-12-26 | 前端 ESLint 配置（`ecmaVersion: latest`、`env.es2022`）；待 frontend 初始化后以实际 `.eslintrc.cjs` 与 `package-lock.json` 核实 | 前端不引入 TS |
| 语言运行时 | Node.js | 26.x（当前开发环境 v26.13.1，未在工程内显式锁定） | testing | 待核实 | | `package.json` 无 `engines` 字段；`@types/node` 声明 `^26.6.6`；当前开发环境 `node -v` 为 v26.13.1 | 与 frontend 的 25.9.0 不同；待确认是否统一为 26.x（见 §8），确定后在工程内以 `engines` / `.nvmrc` 锁定 |
| 包管理器 | npm | 11.20.0 | testing | 待核实 | | `package.json` 无 `packageManager` 字段；当前开发环境 `npm -v` 为 11.20.0；`package-lock.json` lockfileVersion 3 | |
| 语言 | TypeScript | 5.9.3 | testing | 已确认 | 2026-12-26 | `package.json` 声明 `^5.6.0`，锁文件解析 5.9.3；`tsconfig.json` target ES2022、module ESNext、strict | `noEmit: true`，仅类型检查 |

---

## 4. Backend（`backend/`）

> 取值来源：负责人确认的版本基线（初始化前取自规划/参考基线）；`backend/` 初始化后以实际父 POM `<properties>`、`<dependencyManagement>` 及模块 POM 复核，含由已登记私有持久化组件传递引入的开源依赖（见持久化各行）。
> 说明：仅由 Spring Boot BOM 管理、未在模块直接声明的条目按 BOM 管理版本记录；内部业务模块不在此表记录；私有依赖仅在作为技术选型唯一实现时按 §1 例外登记。

| 类别 | 组件 | 版本 | 用途 | 状态 | 确认日期 | 配置位置 / 核实方式 | 备注 |
|---|---|---|---|---|---|---|---|
| 基础框架 / BOM | Spring Boot（`spring-boot-dependencies` BOM） | 4.0.3 | 统一 Spring 生态依赖版本 | 已确认 | 2026-12-26 | backend 父 POM `<spring-boot.version>`；`dependencyManagement` import | |
| Web / 接口层 | `spring-boot-starter-web` | 4.0.3（BOM 管理） | REST Web 接口 | 已确认 | 2026-12-26 | 后端 Web/接口模块 POM | 由 Spring Boot BOM 管理 |
| Web / 接口层 | `spring-boot-starter` | 4.0.3（BOM 管理） | Spring Boot 基础 starter | 已确认 | 2026-12-26 | 应用装配模块 POM 及业务模块 POM | 由 Spring Boot BOM 管理 |
| 接口文档 / 契约生成 | springdoc-openapi-starter-webmvc-ui | 3.0.2 | OpenAPI / Swagger UI | 已确认 | 2026-12-26 | backend 父 POM `<springdoc-openapi.version>`；后端模块 POM 引用 | |
| 持久化 / 数据库访问 | agile-jdbc（`org.agile:agile-jdbc`，私有依赖） | 1.0.22 | 统一持久化基础设施：BaseDAO、SqlParam、`@Table` / `@Column`、`Jdbc<Aggregate>Repository`（不引入 JPA / MyBatis 等开源 ORM；其传递依赖 Druid / MySQL Connector/J 见下两行） | 已确认 | 2026-12-26 | backend 父 POM `<org.agile.version>`；后端模块 POM 引用 | 属私有依赖，不属开源组件，仅登记选型事实 |
| 持久化 / 连接池 | Druid（`com.alibaba:druid`，经 `agile-jdbc` 传递依赖） | 1.2.22 | 数据库连接池 | 已确认 | 2026-12-26 | `agile-jdbc` 1.0.22 POM 传递依赖；后端数据源配置 | |
| 持久化 / 数据库驱动 | MySQL Connector/J（`mysql:mysql-connector-java`，经 `agile-jdbc` 传递依赖） | 8.0.26 | MySQL JDBC 驱动 | 已确认 | 2026-12-26 | `agile-jdbc` 1.0.22 POM 传递依赖；后端数据源 `com.mysql.cj.jdbc.Driver` | 该驱动为 agile-jdbc 的传递依赖事实；**目标数据库类型仍待确认**（见 §8）；PostgreSQL 驱动在其 POM 中已注释 |
| 数据库迁移 | （未采用 Flyway / Liquibase） | — | 不引入迁移工具；SQL 脚本由后端工程随变更维护 | 已确认 | 2026-12-26 | 后端工程 SQL 脚本；脚本位置以 Change 或后端工程约定为准 | 与 `spec-driven` 变更记录配合 |
| 缓存 / 消息 / 中间件客户端 | （未采用） | — | — | — | | 本项目未直接引入 Redis / MQ 客户端 | |
| 认证与授权 | JJWT（`io.jsonwebtoken:jjwt-api` / `jjwt-impl` / `jjwt-jackson`） | 0.13.0 | JWT 签发与校验 | 已确认 | 2026-12-26 | backend 父 POM `<jsonwebtoken.version>`；后端模块 POM 引用（impl/jackson 为 runtime） | |
| 认证与授权 | jBCrypt（`org.mindrot:jbcrypt`） | 0.4 | 密码哈希 | 已确认 | 2026-12-26 | backend 父 POM `<jbcrypt.version>`；后端模块 POM 引用 | |
| 序列化 / 对象映射 | Lombok（`org.projectlombok:lombok`） | 1.18.42 | 编译期样板代码生成（provided） | 已确认 | 2026-12-26 | backend 父 POM `<lombok.version>`；模块 POM + maven-compiler-plugin annotationProcessorPaths | JSON 序列化由 Spring Boot BOM 管理的 Jackson 提供，未单独声明 |
| 通用工具库 / 文档处理 | Apache PDFBox（`org.apache.pdfbox:pdfbox`） | 3.0.8 | PDF 文本抽取、图片检测、页图渲染 | 已确认 | 2026-12-26 | backend 父 POM `<pdfbox.version>`；后端模块 POM 引用 | |
| 通用工具库 / 文档处理 | Apache POI（`org.apache.poi:poi-ooxml`） | 5.5.1 | Word / Office 文档解析 | 已确认 | 2026-12-26 | backend 父 POM `<poi.version>`；后端模块 POM 引用 | |
| 通用工具库 / 文档处理 | openhtmltopdf-pdfbox | 1.1.97 | HTML → PDF 渲染 | 已确认 | 2026-12-26 | backend 父 POM `<dependencyManagement>` 直接声明；后端模块 POM 引用 | |
| 通用工具库 / 文档处理 | xdocreport（`fr.opensagres.poi.xwpf.converter.pdf`） | 2.2.0 | .docx → PDF 转换 | 已确认 | 2026-12-26 | backend 父 POM `<dependencyManagement>` 直接声明；后端模块 POM 引用 | |
| 通用工具库 / 对象存储 | Aliyun OSS SDK（`com.aliyun.oss:aliyun-sdk-oss`） | 3.18.5 | 阿里云对象存储 | 已确认 | 2026-12-26 | backend 父 POM `<aliyun-sdk-oss.version>`；后端模块 POM 引用 | |
| AI / LLM | LangChain4j（`langchain4j`、`langchain4j-open-ai`、`langchain4j-http-client-jdk`） | 1.17.2 | LLM 调用与 OpenAI 兼容 Provider | 已确认 | 2026-12-26 | backend 父 POM `<langchain4j.version>`；后端模块 POM 引用 | |
| AI / 工作流 | LangGraph4j（`org.bsc.langgraph4j:langgraph4j-core`） | 1.8.20 | 图工作流编排 | 已确认 | 2026-12-26 | backend 父 POM `<langgraph4j.version>`；后端模块 POM 引用 | |
| 单元测试 | JUnit Jupiter（`org.junit.jupiter:junit-jupiter`） | 5.9.1 | 单元测试（test） | 已确认 | 2026-12-26 | backend 父 POM `<dependencyManagement>` 显式版本；后端模块 POM 引用 | 显式版本优先于 Spring Boot BOM |
| Mock / 断言 | Mockito（`mockito-core`、`mockito-junit-jupiter`） | 4.8.1 | Mock 与 JUnit 5 集成（test） | 已确认 | 2026-12-26 | backend 父 POM `<dependencyManagement>` 显式版本；后端模块 POM 引用 | |
| 集成测试 / 测试容器 | （未采用） | — | — | — | | 本项目未引入 Testcontainers 等依赖 | |
| 架构测试 | ArchUnit（`com.tngtech.archunit:archunit-junit5`） | 1.3.2 | 架构约束自动化测试（test） | 已确认 | 2026-12-26 | backend 父 POM `<archunit.version>`；架构测试模块引用 | 对应 `BACKEND-ARCHITECTURE-TESTS.md` |
| 构建插件 | spring-boot-maven-plugin | 4.0.3 | 应用打包 | 已确认 | 2026-12-26 | backend 父 POM `<spring-boot.version>`；后端启动模块引用 | |
| 构建插件 | maven-compiler-plugin | 3.14.0 | 编译（JDK 23+ 注解处理 `-proc:full`、`-parameters`） | 已确认 | 2026-12-26 | backend 父 POM `<build><plugins>` 固定 3.14.0 | 保证 Lombok 在 JDK 25 生效 |
| 构建插件 | maven-source-plugin | 3.3.1 | 生成 sources jar | 已确认 | 2026-12-26 | backend 父 POM `<build><plugins>` | |
| 构建插件 | frontend-maven-plugin | 2.0.2 | 构建期安装 Node/npm 并构建前端 | 已确认 | 2026-12-26 | 后端模块 POM；`nodeVersion=v25.9.0`、`npmVersion=11.12.1` | |
| 构建插件 | maven-surefire-plugin、maven-resources-plugin | 未显式锁定 | 测试执行 / 资源复制 | 待核实 | | backend 父 POM 与模块 POM 未声明版本（由 Maven 默认生命周期提供） | 建议后续在父 POM 锁定版本 |
| 代码质量 / 格式化 | （未采用） | — | — | — | | 本项目未引入 Spotless / Checkstyle 等依赖 | |

---

## 5. Frontend（`frontend/`）

> 取值来源：负责人确认的版本基线（初始化前取自规划/参考基线）；`frontend/` 初始化后以实际 `package.json`（声明范围）与 `package-lock.json`（lockfileVersion 3 解析版本）复核。版本列为基线解析版本，备注为声明范围。

| 类别 | 组件 | 版本 | 用途 | 状态 | 确认日期 | 配置位置 / 核实方式 | 备注 |
|---|---|---|---|---|---|---|---|
| 构建工具 | Vite | 7.3.7 | 开发服务器与生产构建 | 已确认 | 2026-12-26 | `package.json` / `package-lock.json` | 声明 `^7.3.1` |
| 构建工具 | @vitejs/plugin-vue | 6.0.10 | Vite Vue 插件 | 已确认 | 2026-12-26 | 同上 | 声明 `^6.0.2` |
| 构建工具 | unplugin-auto-import | 0.16.7 | 自动导入 Vue / Router / Pinia API | 已确认 | 2026-12-26 | 同上；`vite.config.js` | 声明 `^0.16.6` |
| 构建工具 | unplugin-vue-components | 0.25.2 | 组件自动注册（Element Plus Resolver） | 已确认 | 2026-12-26 | 同上；`vite.config.js` | 声明 `^0.25.2` |
| 构建工具 | terser | 5.51.2 | 构建压缩 | 已确认 | 2026-12-26 | 同上 | 声明 `^5.24.0` |
| 前端框架 | Vue | 3.5.44 | 视图框架 | 已确认 | 2026-12-26 | `package.json` / `package-lock.json` | 声明 `^3.5.25` |
| 路由 | Vue Router | 4.6.4 | 路由 | 已确认 | 2026-12-26 | 同上 | 声明 `^4.2.4` |
| 状态管理 | Pinia | 3.0.4 | 全局状态 | 已确认 | 2026-12-26 | 同上 | 声明 `^3.0.4` |
| 状态管理 | pinia-plugin-persistedstate | 4.7.1 | 状态持久化 | 已确认 | 2026-12-26 | 同上 | 声明 `^4.7.1` |
| HTTP 请求 | Axios | 1.20.0 | 统一请求封装（仅 `src/api/` 使用） | 已确认 | 2026-12-26 | 同上；`src/api/http.*`、`.eslintrc.cjs` 禁止规则 | 声明 `^1.5.0` |
| UI 组件库 | Element Plus | 2.14.7 | UI 组件库 | 已确认 | 2026-12-26 | 同上；`vite.config.js` ElementPlusResolver | 声明 `^2.10.5` |
| 图标 / 字体 / 资源 | @element-plus/icons-vue | 2.3.2 | Element Plus 图标 | 已确认 | 2026-12-26 | 同上 | 声明 `^2.1.0` |
| 样式方案 | sass-embedded | 1.106.1 | Sass 编译（Element Plus 按需样式） | 已确认 | 2026-12-26 | 同上；`vite.config.js` | 声明 `^1.97.3` |
| 国际化 | vue-i18n | 11.4.14 | 国际化（默认启用；默认语言 zh-CN 简体中文与 en 英文） | 已确认 | 2026-12-26 | 同上 | 声明 `^11.4.14` |
| 通用工具库 | dayjs | 1.11.23 | 日期时间处理 | 已确认 | 2026-12-26 | 同上 | 声明 `^1.11.13` |
| 通用工具库 | marked | 18.1.3 | Markdown 渲染 | 已确认 | 2026-12-26 | 同上 | 声明 `^18.1.3` |
| 通用工具库 | DOMPurify（dompurify） | 3.4.17 | HTML 消毒（配合 Markdown 渲染） | 已确认 | 2026-12-26 | 同上 | 声明 `^3.4.17` |
| 通用工具库 | cross-env | 7.0.3 | 跨平台脚本环境变量 | 已确认 | 2026-12-26 | 同上（`dependencies`） | 声明 `^7.0.3` |
| 表单 / 校验 | （独立校验库未采用） | — | 表单校验使用 Element Plus 表单能力 | — | | 本项目未引入 vee-validate / zod 等 | |
| 图表 / 业务组件 | （未采用） | — | — | — | | 本项目未引入 ECharts 等图表库 | |
| 单元 / 组件测试 | node:test（Node 内置测试运行器） | 随 Node 25.9.0 | 前端单元测试（`npm run test`） | 已确认 | 2026-12-26 | `package.json` scripts.test；测试文件模式 `tests/**/*.test.js`（按 FRONTEND-MODULES.md §11 的目录组织） | 无第三方测试框架依赖 |
| E2E 测试 | （前端工程未采用） | — | E2E 由独立 `testing/` 工程负责 | — | | 本项目未引入 Playwright / Cypress 等 | |
| Lint / 格式化 | ESLint | 8.57.1 | 代码检查 | 已确认 | 2026-12-26 | `package.json` / `package-lock.json`；`.eslintrc.cjs` | 声明 `^8.46.0` |
| Lint / 格式化 | eslint-plugin-vue | 9.33.0 | Vue ESLint 规则 | 已确认 | 2026-12-26 | 同上 | 声明 `^9.16.1` |
| Lint / 格式化 | @vue/eslint-config-prettier | 8.0.0 | ESLint-Prettier 集成配置 | 已确认 | 2026-12-26 | 同上 | 声明 `^8.0.0` |
| Lint / 格式化 | @rushstack/eslint-patch | 1.16.1 | 启用 ESLint 插件补丁 | 已确认 | 2026-12-26 | 同上 | 声明 `^1.3.2` |
| Lint / 格式化 | Prettier | 3.9.10 | 代码格式化 | 已确认 | 2026-12-26 | 同上；`.prettierrc.json` | 声明 `^3.0.0` |

---

## 6. Testing（`testing/`）

> 取值来源：负责人确认的版本基线（初始化前取自规划/参考基线）；`testing/` 初始化后以实际 `package.json`（声明范围）与 `package-lock.json`（lockfileVersion 3 解析版本）复核。版本列为基线解析版本，备注为声明范围。
>
> 本节的框架与库版本均已确认；testing 的 Node/npm 运行时版本记录在 §3，状态为待核实/待确认（见 §8）。

| 类别 | 组件 | 版本 | 用途 | 状态 | 确认日期 | 配置位置 / 核实方式 | 备注 |
|---|---|---|---|---|---|---|---|
| API 测试框架 | @playwright/test（含 `playwright` / `playwright-core`） | 1.65.0 | E2E 浏览器自动化 + API 测试（`request` 上下文） | 已确认 | 2026-12-26 | `package.json` / `package-lock.json`；`playwright.config.ts` projects（e2e-*、api-tests、tenant-isolation）；`lib/client.ts` 使用 `request.newContext` | 声明 `^1.65.0`；同一套框架覆盖 API 与 UI |
| 断言库 | Playwright 内置 `expect` | 随 @playwright/test 1.65.0 | 断言 | 已确认 | 2026-12-26 | 各处 `import { expect } from '@playwright/test'` | 未引入独立断言库（如 chai / jest） |
| 浏览器自动化 / E2E | Playwright Test（Desktop Chrome device、storageState 多角色项目） | 1.65.0 | 浏览器 E2E、多角色认证态复用 | 已确认 | 2026-12-26 | `playwright.config.ts` `projects`、`devices['Desktop Chrome']`、`.auth/*.json` | 浏览器驱动随 Playwright 安装 |
| 测试数据 / 夹具管理 | 自建 `fixtures/`（含 `global-setup.ts`、`auth-setup.ts`）+ 手工解析 `.env` | — | 全局初始化、多角色登录态、环境变量 | 已确认 | 2026-12-26 | `fixtures/`、`playwright.config.ts` 顶部手工读 `.env` | 无 dotenv 等第三方库；测试数据自清理 |
| HTTP 客户端（API 测试） | Playwright `request` API（`@playwright/test` 内置） | 1.65.0 | 直连后端 API 探针（`API_BASE_URL`） | 已确认 | 2026-12-26 | `lib/client.ts` | 未使用 axios / supertest 等 |
| 报告 / 日志 | Playwright 内置 reporter（list / html / json） | 随 @playwright/test 1.65.0 | 测试报告 | 已确认 | 2026-12-26 | `playwright.config.ts` `reporter`；`reports/html`、`reports/test-results.json` | 无 Allure 等第三方报告库 |
| Lint / 格式化 | （未采用） | — | — | — | | 本项目未引入 ESLint / Prettier 依赖，仅有 `tsconfig.json` 严格类型检查 | 如需可后续引入 |
| 类型检查 / 编译 | TypeScript | 5.9.3 | 测试代码类型检查（`noEmit`） | 已确认 | 2026-12-26 | `package.json` devDependencies；`tsconfig.json` | 声明 `^5.6.0` |
| 类型定义 | @types/node | 26.6.6 | Node 内置模块类型（`node:fs` 等） | 已确认 | 2026-12-26 | `package.json` devDependencies（含传递依赖 `undici-types` 8.9.0） | 声明 `^26.6.6` |

---

## 7. 版本变更记录

| 日期 | Project | 组件 | 原版本 | 新版本 | 变更原因 | 确认人 | 关联 Change |
|---|---|---|---|---|---|---|---|
| 2026-12-26 | backend / frontend / testing | 全量开源组件与运行时基线 | — | 见 §3–§6 | 初始化 backend / frontend / testing 三个工程的开源组件与运行时版本基线 | 用户 | — |
| 2026-12-26 | backend | 持久化 / 数据库访问选型 | 未采用开源 ORM | agile-jdbc 1.0.22（传递依赖 Druid 1.2.22、MySQL Connector/J 8.0.26） | 统一后端持久化方案为 agile-jdbc（不引入开源 ORM） | 用户 | — |
| 2026-12-26 | frontend | 国际化基线 | — | 默认启用 vue-i18n，默认语言 zh-CN 简体中文与 en 英文 | 项目决定默认启用国际化，默认支持简体中文和英文 | 用户 | — |

> 已确认结论（非待确认事项，不列入 §8）：后端持久化统一使用 `org.agile:agile-jdbc` 1.0.22（私有依赖），不引入 JPA / MyBatis 等开源 ORM；前端单元测试仅使用 Node 内置 `node:test`，未引入第三方断言库。

---

## 8. 待确认 / 待核实事项

| 事项 | 影响范围 | 负责人 | 状态 |
|---|---|---|---|
| `testing/` 未在工程内锁定 Node / npm 版本（当前开发环境实测 Node 26.13.1、npm 11.20.0） | testing | | 待核实 |
| 后端 maven-surefire-plugin、maven-resources-plugin 版本未显式声明 | backend | | 待核实 |
| 目标数据库类型未在工程内确认：agile-jdbc 传递依赖为 MySQL Connector/J（PostgreSQL 驱动在其 POM 中已注释）；如不使用 MySQL / PostGIS 空间类型需另行评估驱动选型 | backend | | 待确认 |
| testing 的 Node.js 是否与 frontend 统一为 26.x（当前 testing 实测 v26.13.1，frontend 锁定 25.9.0） | testing / frontend | | 待确认 |
| 后端 Maven 版本未在工程内锁定（当前开发环境实测 3.9.2）；是否以 Maven Wrapper 或团队约定锁定 | backend | | 待确认 |
