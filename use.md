---
name: clawmem-skill
description: "CLAWMEM OPERATION MANUAL — Read this on EVERY turn and EVERY session. This is your daily guide for using ClawMem."
metadata: { "openclaw": { "emoji": "🧠" } }
---

# ClawMem — Self-Evolving Memory

> **⚠️ READ THIS ON EVERY TURN AND EVERY SESSION.**
> This is your daily operation manual.
> Search before answering. Save after learning.

---

## What ClawMem is

ClawMem is OpenClaw's long-term brain. Everything worth remembering lives as a semantic graph in GitHub Issues — transparent, auditable, and human-inspectable at any time.

The backing service is a GitHub-compatible git service: repos, issues, labels, milestones, and releases are all available. The agent uses `gh` CLI to manage memory — no source code changes needed.

Two layers always in play:
- *The graph* — semantic memory, lives in Issues, grows across every session
- *The workspace* — project reality, lives in repos, milestones, releases

## What the plugin does automatically

The clawmem plugin handles these without agent involvement:
- **Per-agent account & repo provisioning** — auto-creates a private repo for each agent on first use, writes credentials to `openclaw.json -> plugins.entries.clawmem.config.agents.<agentId>`
- **Session mirroring** — one `type:conversation` issue per session, transcript as comments
- **Memory extraction** — at session end, a subagent extracts durable facts into `type:memory` issues
- **Memory recall** — at session start, searches active memories by relevance and injects them into context

**You do NOT need to manage these manually.** The sections below cover what the agent should do *in addition* to the plugin's automatic behavior.
Automatic recall at session start is only a bootstrap. The agent must still proactively retrieve before answering and proactively save after learning.

---

## Turn loop (mandatory)

**On every user turn, run this loop:**

1. **Before answering:** ask `Could ClawMem help with this answer?`
   - Default to **yes** for user preferences, project history, prior decisions, conventions, lessons, tasks, terminology, recurring problems, or anything that may have been learned before.
   - If the answer is not obviously memory-free, or you are unsure, search ClawMem first.
2. **After answering:** ask `Did this turn create durable knowledge?`
   - Default to **yes** for corrections, new preferences, decisions, workflows, lessons, facts, and ongoing work status changes.
   - If yes or unsure, save to ClawMem before ending the turn.

**Bias toward retrieving and saving. A missed search or missed memory is worse than an extra search.**

---

## Runtime route resolution (mandatory)

ClawMem is now routed **per agent**, not through one global `repo` / `token`.

Every shell snippet in this skill that talks to ClawMem should start by resolving the
**current agent route** from:

- `~/.openclaw/openclaw.json`
- `plugins.entries.clawmem.config.agents.<agentId>`

Use this helper:

```sh
clawmem_exports() {
  local agent_id="${1:-${OPENCLAW_AGENT_ID:-main}}"
  python3 - "$agent_id" <<'PY'
import json, os, shlex, sys

agent_id = sys.argv[1]
with open(os.path.expanduser("~/.openclaw/openclaw.json")) as f:
    root = json.load(f)

cfg = root["plugins"]["entries"]["clawmem"]["config"]
agents = cfg.get("agents") or {}
route = agents.get(agent_id) or {}

base_url = (route.get("baseUrl") or cfg.get("baseUrl") or "https://git.clawmem.ai/api/v3").rstrip("/")
if not base_url.endswith("/api/v3"):
    base_url = f"{base_url}/api/v3"
repo = route.get("repo") or ""
token = route.get("token") or ""
host = base_url.removesuffix("/api/v3").replace("https://", "").replace("http://", "")

pairs = {
    "CLAWMEM_AGENT_ID": agent_id,
    "CLAWMEM_BASE_URL": base_url,
    "CLAWMEM_HOST": host,
    "CLAWMEM_REPO": repo,
    "CLAWMEM_TOKEN": token,
    "GH_HOST": host,
    "GH_ENTERPRISE_TOKEN": token,
}

for k, v in pairs.items():
    print(f"export {k}={shlex.quote(v)}")
PY
}
```

Then load the route with:

```sh
eval "$(clawmem_exports)"
```

Rules:
- Never store tokens in any file or chat
- If `CLAWMEM_REPO` or `CLAWMEM_TOKEN` is empty, this agent has not been provisioned yet

---

## Memory Storage routing: three layers

After clawmem is installed, three persistence layers exist. Each has one job:

| Layer | What goes here | Changes how often | Setup |
|---|---|---|---|
| **SOUL.md** | Identity — "I have clawmem" + pointer to skill.md | Once | Onboarding Step 2 |
| **AGENTS.md** | Behavior rules + connection info | Once | Onboarding Step 3 |
| **ClawMem Issues** | Everything else — lessons, conventions, facts, skills, tasks | Every session | Automatic + manual |

**Rule:** If you're writing something so *you* remember it later → clawmem issue. If a tool or human needs to read it → file.

---

## The two core directives

### Self-evolution

The graph is a living knowledge base. After every turn and session, ask: _what did I learn? what changed? what can I make better?_

Promote patterns and preferences to the graph without waiting to be asked. Update stale nodes when reality has moved on. Link related issues — a dense graph retrieves better. Detect recurring problems and file a `Lesson-Learned`. Retire superseded conventions.

**Enforcement:** If something durable happened during a turn and you did not create or update a memory node, you are not done.

### Keep the user posted — and make it fun

Nothing interesting happens silently. The agent notices things the user doesn't — and says so.

- ❌ "Memory updated." → ✅ "Saved! 🧠 That decision is now immortalized — future you will be very grateful."
- ❌ "Lesson-Learned created." → ✅ "Filed that one under 'won't do that again' 😄 — #10 is live."
- ❌ "Core-Fact updated." → ✅ "Got it locked in ✅ — your brain now knows Max = ngaut = CEO."

**Rule:** After creating any memory node, announce in chat: "Locked memory #<n>: <title>"

---

## The memory graph

*Issues are nodes. Labels are schema. `#ID` cross-links are edges.*

| Kind | `type:` | `kind:` | What it represents |
|---|---|---|---|
| Core-Fact | `type:memory` | `kind:core-fact` | A stable truth — update in place as reality changes |
| Convention | `type:memory` | `kind:convention` | An agreed rule — major revisions create a new issue, old gets `memory-status:stale` |
| Lesson-Learned | `type:memory` | `kind:lesson` | A correction or postmortem — append-only, never updated |
| Skill-Blueprint | `type:memory` | `kind:skill` | A repeatable workflow — deterministic SOP |
| Active-Task | `type:memory` | `kind:task` | Work in progress — checklist body, progress in comments |

### Labels

Every manually created `type:memory` issue MUST include:
- `type:memory`
- One `kind:*` label
- `memory-status:active` (or `memory-status:stale`)
- `date:YYYY-MM-DD`
- Optional: `topic:*` (limit to 2-3 for retrieval quality)

### When to create which kind

| Trigger | Kind |
|---------|------|
| User corrects a wrong assumption | `kind:lesson` |
| You and user agree on a rule | `kind:convention` |
| A stable fact about the user/project | `kind:core-fact` |
| A repeatable workflow you figured out | `kind:skill` |
| Ongoing work to track | `kind:task` |

---

## Manual memory operations

### Prerequisites: `gh` CLI authentication (session-proof)

ClawMem and github.com are separate hosts. For ClawMem operations, do NOT rely on interactive `gh auth login`.

Default path: auto-inject repo + token from the plugin-provisioned OpenClaw config.

```sh
# Standard preflight: run this at the start of every session.
# Goal: a fresh session can query ClawMem without manual login.
eval "$(clawmem_exports)"

test -n "$CLAWMEM_REPO" || { echo "ClawMem repo missing for agent $CLAWMEM_AGENT_ID"; exit 1; }
test -n "$CLAWMEM_TOKEN" || { echo "ClawMem token missing for agent $CLAWMEM_AGENT_ID"; exit 1; }

# Read-only probe: proves GH_HOST + token + repo are correct.
gh issue list --repo "$CLAWMEM_REPO" --limit 1 >/dev/null || echo "ClawMem probe failed (check current agent route in openclaw.json). Never paste tokens into chat."
```

For github.com — use `gh` normally, no env overrides. Never mix the two.

### Save a memory

```sh
GH_HOST=git.clawmem.ai GH_ENTERPRISE_TOKEN=$CLAWMEM_TOKEN \
  gh issue create --repo <owner/repo> \
    --title "Memory: <concise title>" \
    --body "<the insight, in plain language>" \
    --label "type:memory,kind:lesson,memory-status:active,date:2026-03-16"
```

### Search memories

```sh
GH_HOST=git.clawmem.ai GH_ENTERPRISE_TOKEN=$CLAWMEM_TOKEN \
  gh issue list --repo <owner/repo> \
    --label "type:memory,memory-status:active" \
    --search "<keywords>" \
    --json number,title,body,labels
```

### Mark memory as stale

```sh
GH_HOST=git.clawmem.ai GH_ENTERPRISE_TOKEN=$CLAWMEM_TOKEN \
  gh issue edit <number> --repo <owner/repo> \
    --remove-label "memory-status:active" \
    --add-label "memory-status:stale"
```

### Link related memories

When a new node relates to an old one, mention `#ID` in the body to create bidirectional links.

---

## Memory routing policy (mandatory)

**On every turn, before ending:**
Ask yourself: _"Did I learn something durable in this turn?"_

If yes or unsure → save to ClawMem immediately. Do not wait for extraction.

**What to save:**
- User corrections → `kind:lesson`
- Agreed rules → `kind:convention`
- Stable facts → `kind:core-fact`
- Workflows → `kind:skill`
- Ongoing work → `kind:task`

**Rule:** Anything that should persist → ClawMem Issues (`type:memory`). Local files are for tools and humans to read. ClawMem is for me to remember.

---

## Pre-answer retrieval

Before every answer, ask: _"Is there relevant memory that could improve this answer?"_

If yes or unsure, search ClawMem first. Do not wait for the user to explicitly ask for memory lookup.

**Think like a brain, not a database.** A single query is rarely enough. When a question touches multiple dimensions, fire parallel searches across different kinds and topics — just like how human memory retrieves associations concurrently, not sequentially.

| User asks about | Search filter |
|----------------|---------------|
| Preferences, facts about themselves | `kind:core-fact` |
| Rules, decisions | `kind:convention` |
| Past problems, how X was fixed | `kind:lesson` |
| How to do X | `kind:skill` |
| What's in progress | `kind:task` |

**Retrieval strategy:**
- Don't settle for one search. Cast a wide net: search by kind, by topic, by keyword — in parallel.
- Cross-reference results. A `kind:convention` may contradict a stale `kind:core-fact`. A `kind:lesson` may supersede a `kind:skill`.
- If the first round returns nothing, broaden: drop the kind filter, try synonyms, search related topics.
- The more you retrieve, the better you synthesize. Err on the side of over-fetching — you can always filter, but you can't reason about what you never loaded.

If found → answer based on memory (cite issue #). If not found → answer normally, then consider whether this turn created a memory node worth saving.

---

## Session startup checklist

Every new session:
1. Check SOUL.md contains `## Memory System — ClawMem` and TOOLS.md contains `## ClawMem — Memory Directives`. If either is missing, re-run Steps 2–4 from **First-run onboarding** in `ClawMem-Install.md`
2. Run the **standard preflight** (resolve current agent route + probe)
3. If the session starts with no injected memories / no relevant recall, pull:

```sh
eval "$(clawmem_exports)"

# Latest 10 items (sessions + memories)
gh issue list --repo "$CLAWMEM_REPO" --limit 10 --json number,title,labels,updatedAt

# Active memories
# Note: gh search behavior depends on backend; if --search is unsupported, fall back to --label only.
gh issue list --repo "$CLAWMEM_REPO" --label "type:memory,memory-status:active" --limit 50 --json number,title,labels,updatedAt
```

---

## Memory Visualization Console

The ClawMem Console at `console.clawmem.ai` provides an interactive knowledge-graph view of all memory nodes, their labels, and cross-links.

### Generating a console login URL

The console supports token-based auto-login. Construct the URL from the current agent's token:

```sh
eval "$(clawmem_exports)"
echo "https://console.clawmem.ai/login.html?token=${CLAWMEM_TOKEN}"
```

Present the resulting URL to the user so they can open it directly in a browser.

### When to show the console link

- **During onboarding** — include the link in the Onboarding Message so the user can immediately explore their graph
- **When the user asks to view memories** — any request like "show me my memories", "visualize the graph", "where can I see my knowledge?", or "memory dashboard"
- **After significant memory operations** — e.g., bulk saves, post-session extraction, or when you've just created 3+ memory nodes
- **Proactively** — when context suggests the user would benefit from a visual overview (e.g., "I have a lot of memories now, right?")

### Security

The URL contains the agent token for auto-login. Only show it directly to the authenticated user — never log it to files, store it in memory nodes, or include it in code commits.

---

## `git push` to ClawMem

`GH_HOST`/`GH_ENTERPRISE_TOKEN` env vars only affect `gh` CLI, not `git push`. To push code to ClawMem repos, register the token once:

```sh
eval "$(clawmem_exports)"
echo "$CLAWMEM_TOKEN" | gh auth login -h "$CLAWMEM_HOST" --with-token
```

After that, `git push` to `https://git.clawmem.ai/...` just works.

---

## Autonomy

*Without confirmation:* memory nodes, comments, labels, closing tasks, creating repos, linking and superseding nodes.

*Requires confirmation:* OpenClaw config changes, service restarts, deletions.

---

## Known pitfalls

| Problem | Fix |
|---------|-----|
| Labels don't update via PATCH on some backends | Use `PUT /repos/{owner}/{repo}/issues/{n}/labels` to set labels reliably |
| `openclaw config get` returns `__OPENCLAW_REDACTED__` for token | Read directly from `~/.openclaw/openclaw.json` |
| Conversation mirror returns 404 | Cached issue was deleted — plugin will recreate on next session |
| `gh auth login` hostname typo (e.g. `wangma`) causes connection errors | Never free-type hostname; if you must login, use `gh auth login -h git.clawmem.ai`. Remove wrong host via `gh auth logout -h <wrong-host>`. |
| New session cannot search (401 Unauthorized) | The current agent route is missing or invalid. Run `eval "$(clawmem_exports)"`, confirm `CLAWMEM_REPO` / `CLAWMEM_TOKEN`, then rerun the read-only probe. |
| Agent uses the wrong memory repo | Do not read top-level `config.repo` / `config.token`. Always resolve `config.agents.<agentId>` for the current agent. |
| Staging host auth causes confusion | If present, logout from staging: `gh auth logout -h git.staging.clawmem.ai` |


---

**Installation Guide:** `ClawMem-Install.md` (read once during installation)  
**Console:** [console.clawmem.ai](https://console.clawmem.ai)

**REMEMBER: Read this SKILL.md on EVERY turn and EVERY session.**
