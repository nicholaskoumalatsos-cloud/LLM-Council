# LLM Council — Claude Code Setup

This document captures the **full Claude Code on the Web setup** for the
`LLM-Council` project so you can hand it to someone else and they can
recreate the same working environment.

The repository itself is currently empty (no code committed yet) — what
makes this setup useful is the **Claude Code harness configuration**:
the MCP integrations, skills, and execution environment wired into the
session.

---

## 1. How the session runs

| Setting | Value |
|---|---|
| Host | Claude Code on the Web (managed remote container) |
| Container | Ephemeral, isolated, reclaimed after inactivity |
| Repo cloning | Fresh clone on every session start |
| Primary repo | `nicholaskoumalatsos-cloud/LLM-Council` |
| Working branch | `claude/export-llm-setup-Is3CU` |
| Model | `claude-opus-4-7[1m]` (Opus 4.7, 1M context) |
| OS | Linux 6.18.5 |
| GitHub access | Restricted to `nicholaskoumalatsos-cloud/llm-council` |
| `gh` CLI | Not available — use `mcp__github__*` tools instead |

Docs: <https://code.claude.com/docs/en/claude-code-on-the-web>

---

## 2. MCP servers connected

Each row is a Model Context Protocol server attached to the session.
To recreate the setup, connect the same integration in Claude Code on
the Web (Settings → Integrations) for the new account.

| Integration | What it does | Tool prefix |
|---|---|---|
| **GitHub** | Read/write repos, PRs, issues, CI | `mcp__github__*` |
| **Supabase** | Manage Postgres projects, migrations, edge fns | `mcp__d4fb3e46__*` |
| **Vercel** | Deployments, projects, logs, domains | `mcp__0d54dcf7__*` |
| **Slack** | Send/read messages, canvases, search | `mcp__f20ae3a0__*` |
| **Gmail** | Drafts, labels, threads, search | `mcp__c98eaa44__*` |
| **Google Calendar** | Events, calendars, scheduling | `mcp__7ed7badb__*` |
| **Google Drive** | File search, read, create, copy | `mcp__7d45dd3c__*` |
| **Calendly** | Event types, availability, bookings | `mcp__c314f0c0__*` |
| **Canva** | Designs, brand templates, exports | `mcp__770cfbf8__*` |
| **Klaviyo** | Campaigns, flows, profiles, templates | `mcp__46ccdd7f__*` |
| **QuickBooks Online** | Accounting, sales, payroll, catalog | `mcp__7619d241__*` |
| **Zapier (Email/Gmail)** | Outbound email via Zapier | `mcp__30c3acea__*` |
| **Auth helper** | OAuth flow completion | `mcp__2768be29__*` |

Each MCP server is OAuth-scoped to **the connected user's account** —
when the recipient re-connects them, the tokens will represent _their_
Gmail/Calendly/Supabase/etc., not yours.

---

## 3. Skills available

Skills are reusable prompt + tool bundles invoked via `/skill-name`:

| Skill | When to use |
|---|---|
| `session-start-hook` | Author a SessionStart hook for the repo |
| `update-config` | Edit `settings.json` — permissions, hooks, env |
| `keybindings-help` | Customize `~/.claude/keybindings.json` |
| `simplify` | Review changed code for reuse/quality, then fix |
| `fewer-permission-prompts` | Allowlist common read-only tools |
| `loop` | Run a prompt/slash command on an interval |
| `claude-api` | Build/migrate Anthropic SDK apps |
| `init` | Generate a `CLAUDE.md` for the codebase |
| `review` | Review a pull request |
| `security-review` | Security review of pending branch changes |

---

## 4. Git workflow rules baked into the session

- All work goes on branch `claude/export-llm-setup-Is3CU`.
- Push with `git push -u origin <branch>` (retry up to 4× on network
  errors with exponential backoff: 2s → 4s → 8s → 16s).
- After pushing, **always** open a draft PR if one doesn't exist.
- Never push to `main` / `master` without explicit permission.
- Never use destructive git commands (`reset --hard`, `push --force`,
  `clean -f`, `branch -D`) unless asked.
- Never skip hooks (`--no-verify`) or amend published commits.

---

## 5. To recreate this setup for someone else

1. Have them create a Claude Code on the Web account.
2. In their workspace, **clone or fork** the
   `nicholaskoumalatsos-cloud/LLM-Council` repo (or whichever repo
   they want this council to live in).
3. Connect each integration in section 2 under
   **Settings → Integrations**. They'll OAuth into their own accounts.
4. (Optional) Install the same skills from section 3 — most ship with
   Claude Code by default; custom ones can be added per the
   [skills docs](https://code.claude.com/docs/en/claude-code-on-the-web).
5. Open a session against the cloned repo. The harness will recreate
   the same execution environment automatically.

---

## 6. What's _not_ portable

- **OAuth tokens** — each recipient must re-authenticate.
- **Repository contents** — this repo is empty; nothing to copy.
- **Account-scoped data** — Klaviyo lists, QuickBooks ledgers, Calendly
  event types, Slack channels, etc. all belong to the connected
  account.

---

_Generated 2026-05-16 from session running on `claude-opus-4-7[1m]`._
