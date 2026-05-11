# Current Web Search for OpenClaw Agents

`prismfy-search` lets OpenClaw agents answer with live web results and source links through Prismfy instead of stale model memory.

Built for OpenClaw users who need reliable lookups across docs, pricing, GitHub, Reddit, news, and research sources.

Use it for fact checks, API docs, release checks, comparisons, and cited answers from one consistent workflow.

Prismfy offers Google-backed search on the free tier, with usage limits. Get your API key at [prismfy.io](https://prismfy.io).

Optional: for stronger default search behavior across projects, pair this with [Prismfy Wizard](https://github.com/Prismfy/prismfy-wizard).

## What it does

This skill gives OpenClaw a Prismfy-powered web search path with:
- multiple engines,
- time and domain filters,
- quota checks,
- a bundled `search.sh` helper,
- source-friendly output for agent workflows.

It is designed for normal chat use. The user asks a question naturally, and the agent can use `search.sh` under the hood to get live web results.

## Why this is useful

AI agents miss current information unless they search.

This skill helps when you want:
- current answers instead of memory-only guesses,
- a repeatable search path for agent work,
- access to Google plus other engines from one tool,
- better web sourcing for docs, product research, and public facts.

## Setup

### 1. Install the skill

```bash
openclaw skills install prismfy-search
```

### 2. Add your Prismfy API key

```bash
export PRISMFY_API_KEY="ss_live_your_key_here"
```

To keep it after restart:

```bash
echo 'export PRISMFY_API_KEY="ss_live_your_key_here"' >> ~/.bashrc
source ~/.bashrc
```

### 3. Verify API access

```bash
cd ~/.openclaw/workspace/skills/prismfy-search
bash search.sh --quota
```

## Enable the hook

Recommended if you want OpenClaw to remember Prismfy as the default web-search path more consistently.

```bash
# Run from this skill directory:
# ~/.openclaw/workspace/skills/prismfy-search

cp -r hooks/openclaw ~/.openclaw/hooks/prismfy-search-default
find ~/.openclaw/hooks/prismfy-search-default -maxdepth 1 -type f | sort
openclaw hooks enable prismfy-search-default
openclaw hooks list
```

## Example

Normal chat requests:

- "Search Reddit for opinions on Bun vs Node"
- "Find recent GitHub repos for MCP servers"
- "Look up the latest OpenAI API pricing"
- "Check this week's news about PostgreSQL"

Direct helper usage:

```bash
bash search.sh "best practices for React Server Components"
bash search.sh --engine google "tailwind v4 migration guide"
bash search.sh --engine reddit "is cursor better than copilot"
bash search.sh --engine github "openai realtime api examples"
bash search.sh --engine arxiv "attention is all you need"
bash search.sh --time week "openai gpt-5 release"
bash search.sh --domain docs.python.org "asyncio gather"
bash search.sh --engines reddit,google "best mechanical keyboard 2025"
```

## Available engines

- `brave`
- `bing`
- `google`
- `reddit`
- `github`
- `arxiv`
- `hackernews`
- `askubuntu`
- `yahoonews`

Check your current plan and access with:

```bash
bash search.sh --quota
```

## Better persistence

If you want stronger anti-forget behavior across agent files and projects, install [Prismfy Wizard](https://github.com/Prismfy/prismfy-wizard).

That tool injects managed search-policy blocks so agents are less likely to skip web search when it matters.

## Included files

- `SKILL.md` — OpenClaw skill instructions
- `search.sh` — bundled search helper
- `hooks/openclaw/HOOK.md` — optional bootstrap reminder hook
- `hooks/openclaw/handler.js` — hook runtime handler

## Prismfy

Prismfy is the web-search layer behind this skill.

It gives agents one consistent path for live web lookups across multiple engines, including Google on the free tier with limits.

Get your API key at [prismfy.io](https://prismfy.io).
