# Discy Second Brain — Antigravity Plugin

Discy Second Brain connects Google Antigravity to your [Discy](https://discyhabit.com) workspace so the agent can use your notes, tasks, habits, projects, and goals as a second brain.

Before you start non-trivial work, Antigravity looks up related context you already wrote in Discy. After finishing work, it drafts a clean Markdown note you can save. Once a week, it runs a structured review of what moved and what to focus on next.

The plugin bundles five skills, standing safety rules, and one remote MCP server reference. It runs no local code, installs no packages, and has no hooks.

## Skills

| Skill | What it does |
| --- | --- |
| `brain-recall` | Before non-trivial work, searches your Discy workspace for related context and cites what it used. |
| `brain-capture` | After work, distils decisions and lessons into a note draft. Nothing is saved to Discy automatically. |
| `brain-weekly-review` | Produces Outcome / Output / Actions / Lessons / One Thing Tomorrow from your tasks, goals, projects, and notes. |
| `brain-reflections` | Reads your Kaizen / Reflect entries, only after you grant the separate optional permission. |
| `brain-appointments` | Views, reschedules, or deletes an existing appointment when the appointments rollout is enabled for the client, with explicit confirmation each time. |

## Install

### Via Antigravity CLI (direct from GitHub)

```bash
agy plugin install https://github.com/canhanmvp/discy-antigravity-plugin
```

### Local development / testing

Copy this folder into `~/.gemini/config/plugins/discy-second-brain/` and validate with:

```bash
agy plugin validate --strict
```

## Requirements

- A Discy account (sign up at [app.discyhabit.com](https://app.discyhabit.com)). MCP access follows your Discy plan.
- Sign in through OAuth the first time Antigravity calls a Discy tool.

## What it connects to

The plugin declares one remote Streamable HTTP MCP server: `https://mcp.discyhabit.com/agent`, operated by the Discy developer. It uses OAuth 2.0 with PKCE and RFC 7591 Dynamic Client Registration (DCR). You see Discy's own consent screen, which lists the permissions requested:

- `workspace.read` (default): search and read titles and supported fields of your Tasks, Projects, Goals, Habits, ordinary Notes, and Board metadata.
- `kaizen.read` (optional): read Kaizen / Reflect entries. Diary and mood logs are never included.
- `appointments.write` (optional, verified client rollout only): read, edit, or delete existing appointments after you confirm the exact change. Standard DCR clients are read-only by default.

Password Vault entries are never returned. The plugin cannot create or edit notes, tasks, projects, goals, or Boards. Search is bounded and may be incomplete.

## Data and privacy

When a skill runs, Antigravity sends your search query or the item ID to the Discy MCP server and receives the matching items from your own account. Discy does not receive your conversation beyond those tool arguments. Access tokens expire, and you can disconnect at any time from Discy settings or by removing the plugin in Antigravity.

Privacy policy: <https://discyhabit.com/privacy>. Terms: <https://discyhabit.com/terms>.

## Support

Email support@discyhabit.com or visit <https://discyhabit.com/support>.

## License

MIT, see [LICENSE](LICENSE).
