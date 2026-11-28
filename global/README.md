# 全局规则

[AGENTS.md](AGENTS.md) 是跨 Pi、Claude Code、Codex 共用的个人全局指令。四个宿主位置指向同一个文件（硬链接），改任意一处即全部生效；改仓库里的这一份，本机全局也会同步变化。

| 宿主 | 位置 |
|---|---|
| Agent Skills 共享位 | `~/.agents/AGENTS.md` |
| Pi | `~/.pi/agent/AGENTS.md` |
| Codex | `~/.codex/AGENTS.md` |
| Claude Code | `~/.claude/CLAUDE.md` |

## 新机器安装

在仓库根目录执行，把已有文件替换成指向本仓库的硬链接：

```bat
mklink /H "%USERPROFILE%\.agents\AGENTS.md" "%CD%\global\AGENTS.md"
```

其余三处同理，把第一个参数换成表里对应路径。macOS / Linux 用 `ln -f global/AGENTS.md ~/.agents/AGENTS.md`。

Windows 硬链接要求同一磁盘分区。跨分区时复制文件，并用下面命令定期核对是否漂移：

```bash
md5sum global/AGENTS.md ~/.agents/AGENTS.md
```

Pi 的 `~/.pi/agent/APPEND_SYSTEM.md` 只保留占位注释，规则统一走本文件。

注意：git 拉取会整体替换文件、断掉硬链接，之后需重新建立链接并核对 md5。