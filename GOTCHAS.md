# MCP gotchas — the ones that cost real hours

Battle-tested notes from running a multi-server MCP setup (Supabase, Linear,
Sentry, Vercel, Context7, Playwright + more) across Claude Code and Claude Desktop.
These are the non-obvious failure modes — the kind you only learn by hitting them.

## 1. Use `"type": "http"`, NOT `"streamable-http"`

The MCP spec (2025-11-25) renamed the HTTP+SSE transport to **streamable-http**. But
the Claude Code config validator **rejects** `"type": "streamable-http"` —
`/doctor` reports `[Failed to parse] mcpServers.<name>: Does not adhere to schema`.
Internally `"http"` *is* streamable-http (the names are aliased server-side), the
validator just hasn't caught up. **Always write `"type": "http"`** regardless of what
the upstream server's docs say (`streamable-http`, `http+sse`, `mcp-streamable` — all
map to `"http"`). Run `/doctor` after every MCP config change as the cheapest gate.

## 2. `serve` ignores `--vault`/`--data` CLI args — configure via `env`

For servers that take a data path (e.g. a notes-RAG server with multiple vaults),
the CLI args often only affect the CLI subcommands, **not** the long-running `serve`
that the MCP host spawns. Running N instances each with a different `--data` arg can
silently make them all read the SAME default store. The fix is the **`env` block**,
which `serve` reads at spawn:

```jsonc
"my-rag-personal": {
  "command": "uvx",
  "args": ["my-rag-server", "serve"],
  "env": { "RAG_VAULT": "/path/to/personal", "RAG_DATA": "/path/to/personal-store" }
}
```

Restart the MCP host after editing `env` — servers read it at spawn time; a running
`serve` keeps its old env.

## 3. Mid-session config edits don't take effect — restart

The MCP host snapshots server config at session start and respawns servers with the
OLD args/env. If you edit a server's config (or a plugin's bundled `.mcp.json`)
mid-session, the change is invisible until you **restart** the host. Symptom: you
"fixed" the config but the server still misbehaves.

## 4. Newly-installed servers ship noisy / unconfigured defaults — audit on install

Two real examples on first install:
- A server defaulted `web_dashboard_open_on_launch: true` → popped a browser tab on
  **every** spawn (once per session AND once per background agent iteration).
- A code-intel server needs `--project <abs-path> --context <client>` at spawn or it
  indexes nothing ("Active Project: None") and sits idle for days.

**On install, audit BOTH** (a) the server's args for missing project/context flags,
AND (b) its global config file for auto-open / auto-launch defaults — before declaring
it "installed and working."

## 5. Keys belong in `env`/exports, never committed

`.gitignore` your `*.local.json` and `.env`. In the committed example config, use
`${ENV_VAR}` and document the export. A leaked service-role key (which bypasses RLS)
or API token in git history is a security incident — and git history is forever even
after a "fix" commit.

## 6. Linear/Supabase/etc. have TWO layers — MCP and plugin

Many services expose both a native MCP server (`mcp__<svc>__*`) and a plugin
(`plugin_<svc>_<svc>__*`). When the native MCP disconnects mid-session, the **plugin
layer is usually still up** — check it before declaring the service unavailable.
Decision order: native MCP → plugin tool → CLI (`gh`, `supabase`) → defer.

## 7. Region-pinned services need the right host

Sentry (and similar) are region-split: EU projects use `de.sentry.io`, US use
`us.sentry.io`. Point the MCP server at the host matching the project's region or
auth fails confusingly.

---

These cost hours each the first time. Now they cost a `/doctor` run.
