# Battrinity 插件

[English](README.md) · [中文安装说明](install/README.zh-CN.md) · [隐私说明](PRIVACY.md) · [版本记录](CHANGELOG.md)

在 **Codex** 或 **Claude Code** 里打开本机的 Battrinity 研究工作台，并预选当前助手。打开工作台需要已安装的 Battrinity 桌面应用或命令行。插件只提供快捷入口，不会安装主程序，也不会授予课题权限。

## 把这一句发给本机助手

```text
Read https://raw.githubusercontent.com/ZLI-afk/battrinity-plugins/main/install/README.md and install the Battrinity shortcut in this client only.
```

助手会读取[默认英文指南](install/README.md)，核对当前客户端和已有插件。安装需要确认时，请在宿主界面处理。如果助手读不到网址，可把指南作为附件发送，或按[中文说明](install/README.zh-CN.md)操作。

## 打开工作台

如果当前会话还没加载技能，请刷新插件或新开一个会话，再向助手发送下面这句话。

```text
Open Battrinity.
```

按提示选择工作区。工作台内的对话单独保存，由你决定何时发送第一条消息。已在工作台安装过兼容版本时可直接复用。

## 核对和管理插件

在宿主的插件管理中查找 `battrinity-connect@battrinity`，确认已启用。也可以在本机用 `codex plugin list --json` 或 `claude plugin list --json` 核对。请保留完整列表和配置的隐私。

两个客户端使用同一个 [open-battrinity 技能](plugins/battrinity-connect/skills/open-battrinity/SKILL.md)。可在宿主中停用、更新或移除。当前版本没有常驻进程、对话采集、云端登录或课题工具。
