# Claude Code 个人 Skill

Skill = 带 frontmatter 触发描述的指令包,Claude **按需自动加载**(区别于 `commands/` 的手动 `/调用`)。

安装位置:`~/.claude/skills/<skill 名>/SKILL.md`(Windows 下 `C:\Users\<你>\.claude\skills\`;本机因 ccswitch 重定向配置目录,实际是 `D:\ClaudeData\skills\`)。

## Skills

### `douyin-download` — 抖音博主作品批量下载/增量同步

- **文件**:`douyin-download/SKILL.md`
- **作用**:封装本机已配置的 DouK-Downloader(JoeanAmier/TikTokDownloader V5.8,`D:\Tools\DouK-Downloader`):
  - 一条增量同步命令(SQLite 记录去重,已下不重复;`PYTHONUTF8=1` 防编码错)
  - 自动执行原理:settings.json 的 `run_command: "5 1 1 Q"` 启动时逐项喂菜单
  - 换/加博主:`Volume\settings.json` 的 `accounts_urls` 条目格式(`tab: post/favorite`)
  - 坑:V5.8 实际菜单编号与文档不符(以源码 `__function_menu` 为准);`encipher_example.py` 勿复制成 `encipher.py`
- **触发**:自然语言(「增量同步抖音」「下载 xx 博主的作品」)或显式 `/douyin-download`
- ⚠️ 该工具配置含 Cookie 登录态,只在本机使用,勿外传

## 安装

```bash
# git bash / Linux / macOS(在仓库根目录执行)
mkdir -p ~/.claude/skills && cp -r skills/douyin-download ~/.claude/skills/

# Windows PowerShell
New-Item -ItemType Directory -Force $HOME\.claude\skills | Out-Null
Copy-Item -Recurse skills\douyin-download $HOME\.claude\skills\
```

装完**新开会话**才生效(当前会话不会热加载)。

> 维护:本目录是镜像,线上生效的是 `D:\ClaudeData\skills\` 下那份 —— 改技能内容时两处同步。
