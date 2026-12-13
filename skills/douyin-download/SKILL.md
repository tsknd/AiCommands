---
name: douyin-download
description: 用本机已配置好的 DouK-Downloader(JoeanAmier/TikTokDownloader)批量下载/增量同步抖音博主作品或喜欢。当用户要下载抖音视频、同步某博主的新作品、更换或添加博主、或该工具运行报错需要排查时使用。
---

# 抖音批量下载(DouK-Downloader)

本机 `D:\Tools\DouK-Downloader` 已配置可用(V5.8,venv 用官方 Python 3.12,入口 `.venv\Scripts\python.exe`)。**不要重新安装、初始化或改动其源码结构。**

- 配置文件:`Volume\settings.json` — 存 Cookie 登录态与博主列表。⚠️ 含登录凭据:**严禁外传、提交 git、整段贴进对话/网页**
- 视频保存到 `D:\Videos\douyin\`;下载记录存 SQLite,**已下载的不会重复下载**
- 当前配置博主:「都灵的思考笔记」(sec_uid 在 accounts_urls 的 url 内),已下 47 个视频(截至 2026-09-30)

## 增量同步(最常用)

```bash
cd /d/Tools/DouK-Downloader && printf "Q\n" | PYTHONUTF8=1 .venv/Scripts/python.exe main.py
```

- `PYTHONUTF8=1` 必带:Windows 默认 GBK,中文输出/文件名会报编码错
- 自动执行来自 settings.json 的 `"run_command": "5 1 1 Q"`(启动时逐项喂给各级菜单),管道里的 Q 兜底退出
- 验证结果:`ls /d/Videos/douyin/ | wc -l`

### "5 1 1 Q" 对应的菜单(2026-11 按源码核对)

1. `5` 终端交互模式
2. `1` 批量下载账号作品(抖音)
3. `1` 读取 accounts_urls 里配置的账号
4. `Q` 退出

> ⚠️ run_command 持久化在 settings.json:目前**任何一次启动 main.py 都会自动走完这套下载流程**。想交互式使用其他功能,先把 `run_command` 清空(`""`)再启动。

## 换博主 / 加博主

编辑 `Volume\settings.json` 的 `accounts_urls` 数组,每条一个博主:

```json
{
    "mark": "备注,可空",
    "url": "https://www.douyin.com/user/<博主 sec_uid>",
    "tab": "post",
    "earliest": "",
    "latest": "",
    "enable": true
}
```

- `tab`:`post`=作品,`favorite`=喜欢
- `earliest`/`latest` 可选,过滤发布时间范围
- 改完直接跑「增量同步」命令;想重下以前下过的,用主菜单「删除作品下载记录」清掉对应记录

## 坑(动工具前必读)

1. **文档菜单编号与实际不符**:docs 按完整功能计数,但 V5.8 源码注释掉了「浏览器/扫码获取 Cookie」等选项,实际序号整体前移。**确认编号只看源码**:`src/application/TikTokDownloader.py` 的 `__function_menu`(主菜单)、`src/application/main_terminal.py` 的 `self.__function`(采集功能菜单)。
2. **`encipher_example.py` 是空模板**:不要复制/改名成 `encipher.py`,会破坏内置签名导致解析全部失败。保持原样不动。
3. **Cookie 失效**(下载 0 结果/报未登录):先清空 run_command → 启动 main.py → 主菜单「手动输入 Cookie (抖音)」或「从剪贴板读取 Cookie (抖音)」写入新 Cookie。
