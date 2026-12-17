# Battrinity plugins

[简体中文](README.zh-CN.md) · [Installation guide](install/README.md) · [Privacy](PRIVACY.md) · [Release notes](CHANGELOG.md)

Open your local Battrinity research workbench from **Codex** or **Claude Code** with that assistant selected. The shortcut works with an existing Battrinity desktop app or CLI. Installing the plugin alone does not install the workbench or grant access to a project.

## Ask your assistant to install it

Copy this line into the local assistant you want to use.

```text
Read https://raw.githubusercontent.com/ZLI-afk/battrinity-plugins/main/install/README.md and install the Battrinity shortcut in this client only.
```

The assistant checks the current profile, reuses an enabled shortcut where possible and verifies the result. Review any permission request in your client. If the assistant cannot read the link, attach the [English guide](install/README.md) or follow it manually.

## Open the workbench

After installation, reload plugins or open a new conversation if the skill has yet to appear. Then send this request to your assistant.

```text
Open Battrinity.
```

Choose a workspace if prompted. The workbench offers a separate conversation. You decide when to send the first message.

| Client | Plugin | How to check |
| --- | --- | --- |
| Codex | [Manifest](plugins/battrinity-connect/.codex-plugin/plugin.json) | `codex plugin list --json` |
| Claude Code | [Manifest](plugins/battrinity-connect/.claude-plugin/plugin.json) | `claude plugin list --json` |

Look for an enabled `battrinity-connect@battrinity` entry. Keep the full inventory private. Both clients use the same [open-battrinity skill](plugins/battrinity-connect/skills/open-battrinity/SKILL.md).

## Manage the shortcut

Use the client's plugin manager to disable, update or remove the shortcut. Keep an existing installation from the workbench's local marketplace unless you have decided to change its source. For local setup problems, see the [installation guide](install/README.md).

This release provides a launcher. It includes no project tools, background process, conversation capture or cloud sign-in.
