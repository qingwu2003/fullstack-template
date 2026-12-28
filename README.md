# fullstack-template

全栈项目模板：10 个项目级 Skill + 6 份 conventions 规范 + 一套 Spec-Driven 变更管理机制。
总览见 [`docs/OVERVIEW.md`](docs/OVERVIEW.md)。

---

## 工作区与真实目录（开始任何项目前要做的事）

文档和 Skill 里的 `frontend/`、`backend/`、`testing/` 是**逻辑名**，不写死在这台机器的哪个位置。
三个工程的实际目录由本机的一份映射文件决定：换机器、换盘符、Linux/Windows 都只改这一处。
`conventions/`、`spec-driven/`、`.claude/` 始终相对于本仓库根目录，不需要映射。

### 需要做的事（每个工作区做一次）

1. **在仓库根新建 `workspace.config.md`**（本机配置，不提交），写入三个工程的实际路径：

   ```markdown
   # Workspace 映射（本机配置，不提交）

   | Project  | 实际路径 |
   |---|---|
   | frontend | /home/user/works/my-web |
   | backend  | /home/user/works/my-saas |
   | testing  | /home/user/works/my-tests |

   未列出的 Project 视为不存在。
   ```

   Windows 示例：`D:\work\my-web`、`D:\work\my-saas`、`D:\work\my-tests`。

2. **在仓库根新建 `CLAUDE.md`**，写明解析规则：

   > 本文档中的 `frontend/`、`backend/`、`testing/` 是逻辑名，实际路径以 `workspace.config.md` 为准。
   > 使用任何 Skill 前先读取 `workspace.config.md`，并将文档中的这三个逻辑名解析为其对应的实际路径；
   > 未列出的 Project 视为不存在。

3. **把 `workspace.config.md` 加入 `.gitignore`**（本机路径不进版本库）。

除以上新增文件外，`conventions/`、`.claude/skills/`、`spec-driven/`、`docs/` 的现有内容**不需要修改**。

### 这样生效的原理

- `CLAUDE.md` 在仓库根，每次会话启动时自动加载，其中的解析规则对全部 Skill 生效。
- Skill 里的 `frontend/API-CONTRACT.md`、`backend/CLAUDE.md`、`testing/` 空工程判定等写法保持原样，
  由模型按 `workspace.config.md` 换算成实际文件路径。

### 说明

- **跨平台**：`workspace.config.md` 是纯文本，Linux、macOS、Windows 行为一致，不需要软链接或 junction。
- **多机器**：每台机器各自维护一份 `workspace.config.md`，随仓库复制 `CLAUDE.md` 即可。
- **微服务**：`backend` 可指向一个服务容器目录，其下每个微服务一个子目录（各自独立 git 仓），
  此时 `backend/<svc>/` 即该服务的工程根。
- **启动方式**：在仓库根（`fullstack-template` 所在目录）启动 Claude Code；
  三个工程目录不需要在仓库根内，也不需要在每个工程里单独启动。

---

## 附录：两个文件的完整示例

### 示例一：`workspace.config.md`

```markdown
# Workspace 映射（本机配置，不提交）

| Project  | 实际路径 |
|---|---|
| frontend | /home/user/works/my-web |
| backend  | /home/user/works/my-saas |
| testing  | /home/user/works/my-tests |

未列出的 Project 视为不存在。
```

Windows 上改为：

```markdown
# Workspace 映射（本机配置，不提交）

| Project  | 实际路径 |
|---|---|
| frontend | D:\work\my-web |
| backend  | D:\work\my-saas |
| testing  | D:\work\my-tests |

未列出的 Project 视为不存在。
```

### 示例二：根目录 `CLAUDE.md`

```markdown
# 工作区说明

本文档是跨工程协调的唯一约定，所有 Skill 执行前先读这里。

## 逻辑名与实际路径

文档和 Skill 中的 `frontend/`、`backend/`、`testing/` 是**逻辑名**，不是实际目录。
使用任何 Skill 前，先读取本仓库根的 `workspace.config.md`，把三个逻辑名解析为其中列出的实际路径：

- `frontend/<path>` → `<frontend 实际路径>/<path>`
- `backend/<path>` → `<backend 实际路径>/<path>`
- `testing/<path>` → `<testing 实际路径>/<path>`

`workspace.config.md` 未列出的 Project 视为不存在；不得猜测或借用其他路径。

## 固定位置

以下目录始终相对于本仓库根目录，不参与映射：

- `.claude/skills/` — 项目级 Skill
- `conventions/` — 项目级规范（版本、契约、模块、编码）
- `spec-driven/` — 变更管理（specs / changes / backlog）
- `docs/` — 总览文档

## 其他

- 三个工程各自是独立 git 仓库，提交在各自目录内进行；本仓库不跟踪它们的代码。
- 不得把 `workspace.config.md` 中的本机路径提交到版本库。
```
