---
name: frontend-bootstrap
description: 初始化本项目 `frontend/` 的 Vue 3 + Vite 工程骨架。当 `frontend/` 不存在、为空或仅有目录、需要创建 Vite 工程、按 FRONTEND-MODULES.md 建 `src/` 最小骨架、配置 ESLint/Prettier 与结构约束、`frontend/CLAUDE.md` 和首页占位时使用。不负责具体页面、组件与业务功能实现，也不负责 Nuxt、SSR、原型同步或 API 契约设计。
---

# Frontend Bootstrap

## 1. 职责

在 `frontend/` 下建立可构建、可检查、可测试的 Vue 3 + Vite（JavaScript ES2022）前端工程骨架：

- Vite 工程、`package.json` / 锁文件、`vite.config.js`（`@` 别名、开发代理）。
- 按 `conventions/FRONTEND-MODULES.md` 创建最小 `src/` 结构、统一 HTTP 请求封装入口、基础页面/路由与 `src/locales/`。
- ESLint / Prettier 与结构约束；`frontend/CLAUDE.md` 与 `API-CONTRACT.md` 占位。
- 验证 `npm run lint`、`npm test`、`npm run build`。

不负责具体页面/组件/业务功能（`feature-dev`）、API 契约（`backend-integration`）、E2E（`testing/`）、原型同步（`prototype-sync`）；不引入 TypeScript 或 Nuxt。

## 2. 开始前必须读取

1. `conventions/OPEN-SOURCE-VERSIONS.md`（版本唯一来源）
2. `conventions/FRONTEND-MODULES.md`（目录、归属、依赖边界、§14 落定事项）
3. `conventions/API-FACTS.md` 与前端 `API-CONTRACT.md`（若已存在）——只确认消费关系
4. `frontend/` 的实际目录（按工作区映射文件 `workspace.config.md`（位于仓库根目录；若存在）解析）现有内容，与仓库根目录下的 `CLAUDE.md`（若存在）

## 3. 初始化前确认

缺失且影响结构的先问，不得猜测：工程名称与开发端口（如 5173 或用户指定）、路由方式（默认集中式）、是否新增其它语言、是否启用 `directives/`、开发代理目标、单元测试目录组织方式（`FRONTEND-MODULES.md` §11 二选一）、`@` 别名。

## 4. 结构

    frontend/
    ├── CLAUDE.md                     # 技术栈、约定、命令（落实 §14 落定事项）
    ├── API-CONTRACT.md               # API-FACTS 消费方视图（初始占位）
    ├── package.json / package-lock.json
    ├── vite.config.js
    ├── .eslintrc.cjs / .prettierrc.json
    ├── index.html
    ├── public/
    ├── src/                          # 结构以 FRONTEND-MODULES.md §4 为准（默认含 src/locales/）
    └── tests/                        # 内部结构按 FRONTEND-MODULES.md §11 选定的一种方式

原则：`src/` 与 `tests/` 目录结构、职责与边界以 `FRONTEND-MODULES.md` 为准，本 Skill 不重复定义；只创建真正需要的目录，不预建业务域（`modules/<domain>/`）。

## 5. 工程配置与依赖

- 依赖版本取自 `OPEN-SOURCE-VERSIONS.md` §5 已确认条目，生成/确认 `package-lock.json`。
- `vite.config.js`：`@` 别名指向 `src/`；开发代理到后端地址；不写敏感值。
- 不引入未确认库；不引入 TypeScript 或 Nuxt。
- 统一请求入口：`src/api/` 只放 HTTP 基础设施，业务接口归 `modules/<domain>/api/`；初始封装仅承载 base URL、认证头注入、统一错误提示边界，响应信封/业务成功判定/错误码在 `API-FACTS.md` 未确认前留空标 TODO；ESLint 禁止页面/组件直接导入 `axios`。
- 国际化：默认启用（语言见 `FRONTEND-MODULES.md` §10）；`src/locales/` 建公共词条入口，在 `src/main.js` 装配 `vue-i18n`。

## 6. 结构约束

遵循 `FRONTEND-MODULES.md` §6 依赖边界（前端不强制 ArchUnit，用 ESLint/依赖检查）：页面/组件不得直接导入 `axios`；公共层不得引用 `modules/`；跨业务域只能从 `modules/<domain>` 公开入口导入，禁止深层路径（`src/router/` 可引用各业务域 `routes.*`）。约束失败改代码，不放宽规则。

## 7. 脚本与测试

- `package.json` scripts：`dev`、`build`、`lint`、`test`。
- 使用 `node:test` 且源码使用 `@` 别名时，`test` 脚本通过 `node --import` 注册别名 loader（放 `tests/support/`）；至少一个占位测试（按选定组织方式），确保 `npm test` 真实执行通过。

## 8. `frontend/CLAUDE.md` 与 `API-CONTRACT.md`

- `frontend/CLAUDE.md` 写清：技术栈（指向 `OPEN-SOURCE-VERSIONS.md`）、路由模式、状态管理、UI/样式、国际化语言（见 `FRONTEND-MODULES.md` §10）、指令、请求封装位置、别名、测试方式、常用命令。
- `API-CONTRACT.md` 为占位：声明是 `conventions/API-FACTS.md` 的消费方视图、不是事实源，尚无已确认接口；不填未经后端确认的接口。

## 9. 初始化流程

1. 读取 §2，按仓库根 `workspace.config.md` 解析 `frontend/` 的实际目录；实际目录不存在时先创建该目录，已有 `package.json` 按 §10 处理。
2. 确认 §3 信息。
3. 检查所需版本均为 `已确认`。
4. 创建 Vite 工程与依赖锁文件。
5. 创建 `src/` 最小结构、统一请求入口、`router`、`layouts`、`App.vue`、`src/locales/` 并装配 `vue-i18n`。
6. 配置 ESLint / Prettier 与 §6 结构约束。
7. 创建首页占位页面与一条路由、占位测试与测试 loader。
8. 创建 `frontend/CLAUDE.md` 与 `API-CONTRACT.md` 占位。
9. 在 `frontend/` 的实际目录中执行 `npm run lint`、`npm test`、`npm run build`，全部通过方可结束；失败如实报告。

## 10. 已有工程

`frontend/` 非空或已有 `package.json` 时先分析现状，不重建、不删代码、不擅自迁移目录；只补齐缺失且确认的内容；与 `FRONTEND-MODULES.md` 冲突时先报告再决定。

## 11. 完成标准

`npm run lint` / `npm test` / `npm run build` 实际通过；`src/` 符合 `FRONTEND-MODULES.md` §4，无预建业务域；统一请求入口存在且 ESLint 生效；`frontend/CLAUDE.md`、`API-CONTRACT.md` 存在且一致；未决事项已记录。
