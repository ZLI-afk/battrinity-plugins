# Privacy

The Battrinity shortcut contains plugin manifests and a Markdown skill. You can [inspect the full skill](plugins/battrinity-connect/skills/open-battrinity/SKILL.md) before installing.

- **Installation.** Your client downloads the marketplace from GitHub and records its source and the installed plugin in your user profile. GitHub and the client process those requests under their own policies. The local workbench also offers an offline installation route.
- **Using the shortcut.** When requested, your assistant asks the operating system or the existing Battrinity CLI to open a workbench with the current client selected. The launch instruction carries a client identifier. It contains no project identifier, message or credential.
- **Scope.** This plugin declares no MCP server, hooks, background worker or credential store. It provides no access to project files and captures no conversations. Your client may process prompts according to its own settings. Access you grant separately in the workbench is managed there.
- **Removal.** Disable or uninstall the shortcut in the client. Removing a shortcut leaves your research records and separately configured integrations in place.

When asking for help, share only the client version, plugin version and a redacted error. Keep project names, file paths, access codes, raw settings and full plugin inventories private.
