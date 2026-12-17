# Install the Battrinity shortcut

Use this guide when the user asks to install Battrinity in the current client. Read it before taking action. The plugin adds the **open-battrinity** skill. Launching the workbench requires the Battrinity desktop app or CLI on the same computer.

## 1. Check the active client

Work in the user's **current local client and profile only**. If the requested client differs from the active one, the shell is remote, or local commands are unavailable, stop and give the user the matching manual steps. Do not guess a client, switch accounts or use elevated privileges.

Run the two checks in the matching row. Inspect only the relevant entries locally. Keep full inventories, paths, credentials and configuration out of chat.

| Client | Plugin inventory | Marketplace inventory |
| --- | --- | --- |
| Codex | `codex plugin list --json` | `codex plugin marketplace list --json` |
| Claude Code | `claude plugin list --json` | `claude plugin marketplace list --json` |

Look for `battrinity-connect@battrinity` and the `battrinity` marketplace.

- Reuse a compatible, enabled 1.x shortcut from this repository or the trusted local workbench. Skip installation and go to verification.
- If disabled, duplicated, incompatible, managed by policy, from an unknown source or in an uncertain state, leave it untouched. Explain what the user needs to review. Stop if the client already exposes conflicting Battrinity research tools.
- If a check fails, do not infer that the plugin is missing. Use the client's plugin manager to confirm its state before continuing.

## 2. Install only what is missing

For a fresh installation, run the pair of commands for the active client. When this GitHub marketplace is already registered, skip the first command. Use normal user scope and respect any approval or refusal. Stop on errors. Do not replace an existing marketplace, change model settings or enable any other plugin.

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

**Existing local workbench.** If the trusted local marketplace is already registered, keep it. The workbench can also install the shortcut offline when no marketplace exists. Use its assistant settings or run only the matching command with the installed Battrinity CLI. Never run both installation routes or download another CLI as a fallback.

| Client | Local installation |
| --- | --- |
| Codex | `battrinity install-plugin codex` |
| Claude Code | `battrinity install-plugin claude` |

## 3. Verify and stop

Repeat the matching plugin inventory check. Confirm exactly one enabled `battrinity-connect@battrinity` entry with a compatible version. Report the client, plugin version and enabled state. If the skill is missing from the current conversation, suggest reloading plugins or opening a new conversation. Do not reinstall to refresh a session.

Installation ends here. Leave any project, chat history and first message untouched. Never ask for credentials, authorize project access or claim a successful connection from the inventory alone.

When the user also requests a launch, use the installed **open-battrinity** skill. A user can ask for this separately with `Open Battrinity.`
