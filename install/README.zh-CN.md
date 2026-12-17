# 安装 Battrinity 快捷入口

给助手发送的指令默认使用英文。[英文执行指南](README.md)适用于本机 Codex 和 Claude Code。插件只负责打开已有的 Battrinity 工作台。使用它还需要本机桌面应用或命令行。

```text
Read https://raw.githubusercontent.com/ZLI-afk/battrinity-plugins/main/install/README.md and install the Battrinity shortcut in this client only.
```

## 1. 先检查当前助手

只为当前助手的当前用户安装。在远程沙箱或另一台电脑上运行命令，无法配置本机桌面。无法执行命令时，可在本机终端按下表手动核对。

| 当前助手 | 查看已装插件 | 查看插件市场 |
| --- | --- | --- |
| Codex | `codex plugin list --json` | `codex plugin marketplace list --json` |
| Claude Code | `claude plugin list --json` | `claude plugin marketplace list --json` |

只核对 `battrinity-connect@battrinity` 和 `battrinity` 市场。保留完整列表和配置的隐私。来自这个仓库或可信工作台的兼容 1.x 插件已启用时，直接进入第 3 步。停用、重复、来源不明、版本不兼容、权限受限、已有冲突的科研工具或无法确认状态时，先停下来核对。不要覆盖已有来源、切换账号或更改模型设置。

## 2. 只选一种方式

**首次从 GitHub 安装**时，只运行当前助手对应的两条命令。已登记本仓库的市场时，跳过第一条。按宿主提示确认。如有错误或拒绝，停止操作。

**Codex**

```sh
codex plugin marketplace add https://github.com/ZLI-afk/battrinity-plugins.git
codex plugin add battrinity-connect@battrinity
```

**Claude Code**

```sh
claude plugin marketplace add https://github.com/ZLI-afk/battrinity-plugins.git
claude plugin install battrinity-connect@battrinity
```

**已登记工作台自带的本机市场**时，保留原来源。尚未登记任何同名市场时也可以离线安装。打开「助手设置」，展开目标助手，点「安装到…」。已安装本机 Battrinity 命令行时也可只运行对应的一条命令。不要重复执行两种安装方式。

| 当前助手 | 从本机工作台安装 |
| --- | --- |
| Codex | `battrinity install-plugin codex` |
| Claude Code | `battrinity install-plugin claude` |

## 3. 验证

重新查看插件列表，确认只有一个已启用的兼容版本。工作台内可点「重新检测」。若当前会话还未加载技能，请刷新插件或新开对话。安装不授予课题权限，不会读取课题或代发消息。

需要打开工作台时，再向助手发送 `Open Battrinity.`。如需选择工作区，请在本机界面操作。
