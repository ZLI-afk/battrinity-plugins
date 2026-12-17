---
name: open-battrinity
description: Open the local Battrinity research workbench with the current assistant selected when the user asks to open or launch Battrinity.
---

Use this shortcut only for an explicit request to open Battrinity. If the conversation is already in Battrinity, continue there unless the user requests another window.

Run the command for the current client on the user's computer. On macOS prefer the installed desktop app. Use the existing Battrinity CLI on other supported platforms or when the app is unavailable.

| Client | macOS desktop app | Local CLI |
| --- | --- | --- |
| Codex | `/usr/bin/open -b org.battrinity.workbench 'battrinity://open/codex-acp'` | `battrinity workbench --open --assistant codex-acp` |
| Claude Code | `/usr/bin/open -b org.battrinity.workbench 'battrinity://open/claude-acp'` | `battrinity workbench --open --assistant claude-acp` |

If you are in a remote shell, the client is unknown, or neither launcher is available, explain how to open the workbench locally. Leave workspace selection to the user. Never guess a folder, download software, change settings or request credentials to open a workspace.

Report only the observed result. A launch request does not confirm that the window appeared, that an assistant connected or that it has project access. Leave the current chat, project files and first message untouched.
