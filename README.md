# fullstack-template

全栈项目模板：10 个项目级 Skill + 6 份 conventions 规范 + 一套 Spec-Driven 变更管理机制。
总览见 [`docs/OVERVIEW.md`](docs/OVERVIEW.md)。

---

## 工作区与真实目录（开始任何项目前要做的事）

先约定三个词，后面不再解释：

- **仓库根（协调根）**：本仓库 `fullstack-template` 的根目录，即启动 Claude Code 的目录；
  `.claude/`、`conventions/`、`spec-driven/`、`docs/` 都固定在它下面。下文的“仓库根”都指这里。
- **逻辑名**：文档和 Skill 里的 `frontend/`、`backend/`、`testing/`。它们只是称呼，**不对应仓库根下的目录**，
  也不写死在这台机器的哪个位置。
- **工作区映射文件**：仓库根下的 `workspace.config.md`，记录三个逻辑名各自对应的本机实际目录。
  换机器、换盘符、Linux/Windows 都只改这一处一个文件。

除这三个逻辑名外，`conventions/`、`spec-driven/`、`.claude/` 始终相对于仓库根，不需要映射。

### 需要做的事（每个工作区做一次）

仓库根下的 `CLAUDE.md` 已随模板提供，`.gitignore` 已忽略 `/workspace.config.md`，**不需要再改**。
只需做两件事：

1. **在仓库根新建工作区映射文件 `workspace.config.md`**（本机配置，不提交），写入三个工程的**绝对路径**：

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
   必须写绝对路径（`/...` 或 `D:\...`），不要写相对路径；相对路径的基准不明确。

2. **让 Claude Code 能访问这三个外部目录**（默认只能读写仓库根）。
   启动时把三个目录加进允许范围：

   ```bash
   claude --add-dir /home/user/works/my-web /home/user/works/my-saas /home/user/works/my-tests
   ```

   或写入本机 `.claude/settings.local.json`（不提交）：

   ```json
   {
     "permissions": {
       "additionalDirectories": [
         "/home/user/works/my-web",
         "/home/user/works/my-saas",
         "/home/user/works/my-tests"
       ]
     }
   }
   ```

   说明：`--add-dir` 加进来的目录也会加载其 `.claude/skills/`；本模板工作区里的三个工程是新工程，一般没有这个目录。


除以上两项外，`CLAUDE.md`、`conventions/`、`.claude/skills/`、`spec-driven/`、`docs/` 的现有内容**不需要修改**：这些文件已按上述规则统一了 `frontend/`、`backend/`、`testing/` 的逻辑名表述。

### 工程目录还不存在时

`workspace.config.md` 里列出但实际目录尚不存在的 Project，由对应 bootstrap 先创建该目录再初始化：

- `backend/` → 创建实际目录后执行 `backend-bootstrap`
- `frontend/` → 创建实际目录后执行 `frontend-bootstrap`
- `testing/` → 创建实际目录后由 `test-dev` 按空工程方案初始化

未在 `workspace.config.md` 列出的 Project 视为未配置，不得按同名目录猜测。

### 这样生效的原理

- 仓库根下的 `CLAUDE.md` 在每次会话启动时自动加载，其中的解析规则对全部 Skill 生效。
- Skill 里的 `frontend/API-CONTRACT.md`、`backend/CLAUDE.md`、`testing/` 空工程判定等写法保持原样，
  由模型按 `workspace.config.md` 换算成实际文件路径。

### 说明

- **跨平台**：`workspace.config.md` 是纯文本，Linux、macOS、Windows 行为一致，不需要软链接或 junction。
- **多机器**：每台机器各自维护一份 `workspace.config.md`；`CLAUDE.md` 已随仓库提供，无需复制。
- **微服务**：`backend` 可指向一个服务容器目录，其下每个微服务一个子目录（各自独立 git 仓），
  此时 `backend/<svc>/` 即该服务的工程根。
- **启动方式**：在仓库根（`fullstack-template` 所在目录）启动 Claude Code，并用 `--add-dir`（或 `permissions.additionalDirectories`）授权三个外部目录；
  三个工程目录不需要在仓库根内，也不需要在每个工程里单独启动。
- **命令与 git**：`mvn`、`npm` 等命令必须在解析后的**工程实际目录**中执行；`git diff` / `git status` 也作用于各自工程仓库（或 `git -C <实际目录> ...`），在仓库根执行只会看到 `fullstack-template` 自己的改动。
- **权限不足时**：解析后的实际目录无法访问（权限被拒）时，Claude 会停止并提示用 `--add-dir` 或 `permissions.additionalDirectories` 授权，不会改用仓库根下的同名路径或其他目录。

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

> 路径写绝对路径（`/...` 或 `D:\...`）；不要写相对路径。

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

### 示例二：仓库根下的 `CLAUDE.md`

模板仓库根下已提供 `CLAUDE.md`（内容见下），无需再创建：

```markdown
# 工作区说明

本文档是跨工程协调的唯一约定，所有 Skill 执行前先读这里。

本文的“仓库根”指本仓库的根目录，即包含 `.claude/`、`conventions/`、`spec-driven/` 的目录，也是启动 Claude Code 的目录。

## 逻辑名与实际路径

项目文档和 Skill 中的 `frontend/`、`backend/`、`testing/` 是**逻辑名**，不是实际目录。
使用任何 Skill 前，先读取仓库根下的工作区映射文件 `workspace.config.md`，把三个逻辑名解析为其中列出的实际路径：

- `frontend/<path>` → `<frontend 实际路径>/<path>`
- `backend/<path>` → `<backend 实际路径>/<path>`
- `testing/<path>` → `<testing 实际路径>/<path>`

`workspace.config.md` 未列出的 Project 视为不存在；不得猜测或借用其他路径。

## 固定位置

以下目录始终相对于仓库根目录，不参与映射：

- `.claude/skills/` — 项目级 Skill
- `conventions/` — 项目级规范（版本、契约、模块、编码）
- `spec-driven/` — 变更管理（specs / changes / backlog）
- `docs/` — 总览文档

## 其他

- 三个工程各自是独立 git 仓库，提交在各自目录内进行；仓库根所在的 `fullstack-template` 不跟踪它们的代码。
- 对三个工程的 git 命令都要指向解析后的实际目录（如 `git -C <实际目录> diff`），在仓库根直接执行 `git diff` 只会看到 `fullstack-template` 自己的改动。
- `mvn`、`npm` 等工程命令必须在对应工程解析后的实际目录中执行（或在命令中指定工程路径）；不要在仓库根直接执行。
- 解析后的实际目录无法访问（权限被拒）时，停止并提示用户用 `--add-dir` 或 `permissions.additionalDirectories` 授权，不得改用仓库根下的同名路径或其他目录。
- 不得把 `workspace.config.md` 中的本机路径提交到版本库。
```
