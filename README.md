# claude-mcp-recipes

**Battle-tested MCP server setups for a real Claude Code / Claude Desktop dev loop — plus the gotchas that cost hours.**

Most MCP guides show you a `hello_world` server. This is the opposite: the actual
multi-server config that drives a production development workflow — **Supabase**
(DB + migrations), **Linear** (issues as source of truth), **Sentry** (error
monitoring), **Vercel** (deploys + logs), **Context7** (live library docs), and
**Playwright** (browser E2E) — sanitized of keys, with the hard-won operational
notes that don't appear in any README.

## What's here

| File | What it is |
|---|---|
| `mcp.example.json` | A ready-to-adapt multi-server config (6 servers). Copy → fill `${ENV_VARS}` → drop in. |
| `GOTCHAS.md` | The 7 non-obvious failure modes (the `streamable-http`→`http` schema bug, `env`-vs-`--args` binding, mid-session-edit invisibility, noisy install defaults, …). |

## Use it

1. Copy the servers you want from `mcp.example.json` into your config:
   - **Claude Code**: `.mcp.json` (project) or `~/.claude.json` (user), or `claude mcp add -s user …`
   - **Claude Desktop**: `claude_desktop_config.json`
   - **Cursor**: `.cursor/mcp.json`
2. Replace every `${ENV_VAR}` with an exported env var (or use a gitignored
   `*.local.json`). **Never commit real keys.**
3. Run `/doctor` (Claude Code) to validate — it's the cheapest gate and catches the
   #1 gotcha immediately.

## The single most-common mistake

```jsonc
// ❌ rejected by the Claude Code validator, even though it's the spec name
{ "type": "streamable-http", "url": "https://mcp.vercel.com" }

// ✅ same transport, schema-accepted
{ "type": "http", "url": "https://mcp.vercel.com" }
```

See `GOTCHAS.md` for the other six.

## Why these six

They're the servers that close the dev loop end-to-end: read/write your DB
(Supabase), track work (Linear), see what's breaking in prod (Sentry), ship and read
logs (Vercel), get correct API docs instead of hallucinated ones (Context7), and
drive a real browser for E2E (Playwright). Each entry in `mcp.example.json` carries a
one-line note on why it's there and the one thing to watch.

## License

MIT.
