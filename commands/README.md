# Claude Code Slash 命令

复制到 `~/.claude/commands/` 即可用(Windows 下 `C:\Users\<你>\.claude\commands\`)。

## 命令

### `/hc` — 交接压缩(智能判断)

- **文件**:`hc.md`
- **作用**:敲 `/hc` 后,先判断本次会话**是否需要压缩**:
  - 不需要(短会话 / 纯讨论)→ 只回一句理由,不落盘。
  - 需要(长会话 / 做过改动 / 到收尾)→ 按「工作·文件 / 进度 / 待办 / 决策 / 踩坑」5 项生成结构化交接摘要,**按会话写入 `~/.claude/handoff/<项目名>/<会话短id>.md`(同会话覆盖、跨会话隔离;会话短id 取自环境变量 `CLAUDE_CODE_SESSION_ID` 前 8 位)**,最后按去向给收尾提示(双路由):
  - **继续本会话** → 现在运行 `/compact` 释放上下文(信息已落盘,可放心压缩);
  - **就此开新会话** → 无需 compact,直接开新会话,第一句引用 `~/.claude/handoff/<项目名>/<sid>.md`(多会话交错时点名文件,别依赖「最新」)。
- **说明**:`handoff/**/*.md` 只是落盘存档,Claude Code **不会自动加载**,不影响任何会话上下文;`/compact` 压缩读的是对话里的摘要,不读这些文件。落盘只为事后回看 / 跨会话恢复。
- **背景**:`/compact` 无法每次自动带约束(`PreCompact` hook 不支持注入文本、自定义命令也触发不了内置压缩),所以用这个命令把交接清单固化下来。

## 安装

```bash
# git bash / Linux / macOS(在仓库根目录执行)
cp commands/hc.md ~/.claude/commands/

# Windows PowerShell
Copy-Item commands/hc.md $HOME\.claude\commands\
```

装完在 Claude Code 里敲 `/hc`。改完命令内容后,**新开会话**才生效(当前会话不会热加载)。
