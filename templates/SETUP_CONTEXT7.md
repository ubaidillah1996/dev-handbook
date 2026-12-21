# SETUP_CONTEXT7.md

> **For Kilo (VS Code agent) and any coding agent used in this repo.**
>
> Read this file BEFORE using Context7 MCP, or when the agent writes code against a fast-moving library (Next.js, Supabase, Prisma, shadcn, Vercel AI SDK, Playwright, etc.).
>
> Context7 = up-to-date documentation layer for AI coding agents. Prevents the agent from writing against outdated APIs.

---

## What is Context7?

**Context7** is an MCP server that pulls **current library documentation** into the agent's context.

**The problem it solves:**
- Model training data has a cutoff date.
- Fast-moving libraries (Next.js, Prisma, Supabase) change APIs frequently.
- Agents confidently write code against **old APIs** that no longer exist.
- The agent doesn't know it's wrong — it "sounds confident."

**The fix:**
- Agent asks Context7 for the current docs before writing code.
- Context7 returns snippets that answer the specific question (not the whole page).
- 34% cheaper and 37% fewer tokens than web search (per Context7 benchmark).
- Sources are from the library owners, scanned for malware and prompt injection.

---

## Which agent uses Context7?

- **Kilo (VS Code)** — primary. Install per project or user-level.
- **Claude Code (CLI)** — install user-level. Used for planning and code review.
- **Claude.ai (web chat)** — does NOT run MCP servers. Context7 not available there.

**Rule:** If Kilo is the builder, Kilo gets Context7. If Claude Code is doing review, Claude Code gets Context7 too.

---

## Prerequisites

| Requirement | Why | How to check |
|---|---|---|
| **Node.js 18+** | Runs `npx ctx7` for setup | `node -v` |
| **Context7 account** | API key | context7.com/dashboard |
| **Agent with MCP support** | Kilo Code / Claude Code / Cursor | — |

---

## Step 1 — Get API Key

1. Go to **https://context7.com/dashboard**
2. Sign up or log in (Google / GitHub / email)
3. Generate a **new API key**
4. Copy the key — you'll need it in Step 2

**Free tier:** 1000 API calls per month. Enough for personal projects.

**Why use an API key?**
- Higher rate limits than anonymous access.
- Documented limits.
- Keeps working when undocumented limits would apply.

**Without an API key**, Context7 works but with undocumented rate limits that can silently return empty results. The agent may then fall back to training data — exactly the problem Context7 solves. Always use an API key.

---

## Step 2 — Choose Setup Method

Three ways. Pick ONE per agent.

### Method A — Quick Setup (Auto-detect) — Recommended

```bash
npx ctx7 setup
```

What it does:
- Detects your agent (Kilo Code, Claude Code, Cursor, etc.)
- Configures MCP server
- Authenticates via OAuth (browser opens)
- Generates API key automatically
- Installs the skill that triggers Context7 automatically

Target specific agent:
```bash
npx ctx7 setup --claude     # Claude Code
npx ctx7 setup --cursor     # Cursor
```

Use existing API key:
```bash
npx ctx7 setup --api-key YOUR_API_KEY
```

OAuth-only mode (remote MCP):
```bash
npx ctx7 setup --oauth
```

---

### Method B — Kilo Code (VS Code) Manual

#### B1 — Via Kilo Code UI (easiest)

1. Open **Kilo Code** in VS Code
2. Click **Settings** (gear icon, top-right)
3. Go to **Settings → MCP Servers**
4. Click **Add Server**
5. Choose **HTTP Server** (Streamable HTTP Transport)
6. Fill in:
   - **URL:** `https://mcp.context7.com/mcp`
   - **Headers → Add Header:**
     - **Key:** `Authorization`
     - **Value:** `Bearer YOUR_API_KEY`
7. Click **Save**
8. Ensure the server toggle is **enabled**
9. Click **Refresh MCP Servers**

#### B2 — Via project config file (`.kilocode/mcp.json`)

Recommended for projects — can be committed to repo (without secrets).

1. Create `.kilocode/mcp.json` at project root
2. Paste:

```json
{
  "mcpServers": {
    "context7": {
      "type": "streamable-http",
      "url": "https://mcp.context7.com/mcp",
      "headers": {
        "Authorization": "Bearer ${CONTEXT7_API_KEY}"
      },
      "alwaysAllow": [],
      "disabled": false
    }
  }
}
```

3. Add `CONTEXT7_API_KEY=your_key_here` to `.env` (gitignored)
4. Open **Settings → MCP Servers** → click **Refresh MCP Servers**

**Note:** Kilo Code also reads `kilo.jsonc` at project root or `.kilo/kilo.jsonc`. `.kilo/kilo.jsonc` takes precedence. The `mcpServers` block is identical.

**Global config:** Kilo Code also reads `mcp_settings.json` (global) — useful if you want Context7 in every project without per-project config.

---

### Method C — Claude Code (CLI) Manual

#### C1 — Remote HTTP server (recommended)

```bash
claude mcp add --scope user \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --transport http context7 https://mcp.context7.com/mcp
```

#### C2 — Local stdio server

```bash
claude mcp add --scope user context7 -- \
  npx -y @upstash/context7-mcp --api-key YOUR_API_KEY
```

#### C3 — OAuth endpoint (no API key in config)

```bash
claude mcp add --scope user \
  --transport http context7 https://mcp.context7.com/mcp/oauth
```

Then in Claude Code:
1. Run `/mcp`
2. Select `context7`
3. Click **Authenticate**
4. Complete OAuth in browser

**Why `--scope user`:** Context7 is useful across all projects. User-level install = once, reuse everywhere.

---

## Step 3 — Verify Setup

After setup, restart the agent, then run:

```
/mcp
```

Expected: `context7` appears in the list, status **connected** (green).

**Test with a prompt:**
```
use context7 to show me how to set up middleware in Next.js 16
```

Expected behavior:
- Agent calls `resolve-library-id` for "Next.js"
- Gets back `/vercel/next.js`
- Calls `query-docs` for middleware setup
- Returns snippet based on current docs (not training data)

If the agent answers from memory without calling Context7, the setup is not working — see Troubleshooting.

---

## Available Tools

Context7 exposes **two MCP tools**:

| Tool | Input | Output |
|---|---|---|
| `resolve-library-id` | Library name (e.g., "Next.js", "Prisma") | Matching library ID(s) with snippet count and repo info |
| `query-docs` | Library ID + question | Relevant code snippets + doc excerpts |

**Flow:**
1. Agent calls `resolve-library-id` to pin down which library it's talking about
2. Agent calls `query-docs` with the resolved ID + the specific question
3. Agent writes code based on the returned snippets

This two-step flow is why Context7 works — it's not web search; it's a targeted query against current docs.

---

## How to Trigger Context7

### Automatic (via skill)

`npx ctx7 setup` installs a skill that triggers Context7 automatically when you ask about a library.

### Explicit (manual override)

Add `use context7` to your prompt:

```
use context7 for Prisma query examples with relations
use context7 for Supabase row-level security syntax
use context7 for Next.js app router setup
```

### With known library ID (skip resolution)

```
use context7 with /vercel/next.js for middleware setup
use context7 with /supabase/supabase for auth docs
```

### Force in `CLAUDE.md` / `AGENTS.md` (recommended)

Add these two lines to your agent's instruction file:

```markdown
Before writing code against any external library, resolve the library and pull the current docs first via Context7. Never assume you already know the API.
If the docs come back empty, stop and tell me. Don't write the code anyway.
```

**Why:** Agents sometimes decide they "already know" and skip lookup. The rules file forces the lookup.

**Why the second line matters:** When Context7 returns empty (rate limit, missing library), the agent may fall back to training data silently. The rule turns a silent wrong answer into a question you can answer.

---

## What Context7 Does NOT Do

- **Internal company libraries** — not indexed. Write those docs yourself.
- **Frameworks that shipped last week** — may lag behind a release.
- **Obscure libraries** — index can lag behind popular ones.
- **Does not replace fundamentals** — you still need to understand the code to verify it.

**Good fit:** popular libraries that move fast (Next.js, Supabase, Prisma, Vercel AI SDK, shadcn, Playwright).

**Not a good fit:** your company's internal library, brand-new frameworks, one-off scripts.

---

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| Server not connecting | Config file not loaded | Kilo: **Refresh MCP Servers**. Claude Code: restart session, run `/mcp` |
| 401 / 403 | API key wrong or missing | Check `Authorization: Bearer YOUR_API_KEY` header |
| OAuth not working | Using `/mcp` instead of `/mcp/oauth` | Switch URL to `https://mcp.context7.com/mcp/oauth` for remote HTTP |
| Tools not triggered | Skill not installed | Run `npx ctx7 setup` or invoke `use context7` explicitly |
| API calls exhausted | Free tier 1000/month | Wait for reset, upgrade plan, or add fallback rule in `AGENTS.md` |
| Empty response | Rate limit hit, or library not indexed | Agent should stop and ask you (per `AGENTS.md` rule) |
| Agent answers from memory | Agent decided it "already knows" | Add the two-line rule to `AGENTS.md` / `CLAUDE.md` |

---

## Security Notes

- **API key is a secret.** Never commit it to `.mcp.json`. Use `${CONTEXT7_API_KEY}` syntax, put the real value in shell env or `.env` (gitignored).
- **OAuth preferred.** If your agent supports it, use `https://mcp.context7.com/mcp/oauth` — no key in config.
- **Scanned for malware and prompt injection.** Context7 scans every snippet before it reaches your agent. Still, don't blindly trust returned code — review it.
- **Read-only.** Context7 does not modify your repo, database, or infrastructure. Safe to keep enabled.

---

## Rules for Kilo

When Kilo starts a task that involves an external library:

1. **Read `SETUP_MCP.md` first** (task → MCP mapping).
2. **If the task touches a fast-moving library** (Next.js, Supabase, Prisma, Vercel AI SDK, shadcn, Playwright), **use Context7** before writing code.
3. **Resolve library ID first**, then query docs with the specific question. Don't skip resolution.
4. **If docs come back empty** — stop and ask the supervisor. Do not fall back to training data silently.
5. **Never assume you already know the API.** Even if you "remember" the library, check.
6. **Commit the `.kilocode/mcp.json` without the API key.** Use `${CONTEXT7_API_KEY}` in config, real key in `.env`.
7. **Update `TASKS.md`** when Context7 is installed, with date.

---

## Quick Setup Checklist

For a new project with Kilo Code:

- [ ] Node.js 18+ installed
- [ ] Context7 account created, API key copied
- [ ] `.kilocode/mcp.json` created (or UI setup done)
- [ ] `Authorization: Bearer ${CONTEXT7_API_KEY}` in config
- [ ] `CONTEXT7_API_KEY` in `.env` (gitignored)
- [ ] Kilo Code: **Refresh MCP Servers**
- [ ] Run `/mcp` — `context7` shows **connected**
- [ ] Test prompt: `use context7 for Next.js middleware setup`
- [ ] Add two-line rule to `AGENTS.md`:
  - Before writing code against any external library, resolve and pull current docs via Context7.
  - If docs come back empty, stop and ask.
- [ ] Commit `.kilocode/mcp.json`
- [ ] Update `SETUP_MCP.md` if needed

---

## References

- Context7 — https://context7.com
- Dashboard (API keys) — https://context7.com/dashboard
- MCP spec — https://modelcontextprotocol.io
- Local stdio package — https://github.com/upstash/context7
- Kilo Code MCP docs — check Kilo Code settings → MCP Servers
- Claude Code MCP docs — https://docs.anthropic.com/en/docs/claude-code/mcp

---

*Last updated: Day 5.*