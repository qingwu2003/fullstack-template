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
