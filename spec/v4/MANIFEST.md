# HCP v4 — Context · Server · Discovery

**Status:** DRAFT (2026-09-21). Not yet the live protocol; v3 (`spec/human-core/`, `spec/contexts/`) stays in force until this document is accepted.
**Reference implementation:** [postnikov.ai/mcp](https://postnikov.ai/mcp.html) — the page is the source of truth for wording; the code is [`hcp-server`](https://github.com/postnikov/hcp-server).
**Scope of this document:** what a person publishes (Context), what their server must do (Server), how an agent finds it (Discovery), and what "HCP-compliant" means for each (Conformance).

The words MUST, SHOULD and MAY are used as in RFC 2119.

---

## 0. What changes from v3

v3 is a standard of **files**: 18 of them, split by audience (INSIDE / OUTSIDE / SIDE), with templates exported from production. v4 keeps every v3 file set valid and adds the two layers that were missing:

| Layer | v3 | v4 |
|---|---|---|
| **Context** — the files | 18 files, four `core/` files as the practical start | Lite-first: **one file, `context.md`, is a complete HCP**. Levels 1 → 4; v3 file sets are levels 3 and 4 |
| **Server** — the door | Described only by the reference code | A contract: read tools from files, `ask` under a cap, `leave_message` as the only write, tiers, journal, limits, what is forbidden |
| **Discovery** — being found | Product-only (`humancontext.pro`) | Server card, `llms.txt`, a human page; A2A card optional; a conformance checklist |

Retired with v4: the guided interview as the way to produce files (replaced by [`prompts/generate-my-hcp.md`](../../prompts/generate-my-hcp.md)); hosting other people's servers; "18 files or nothing".

---

## 1. Terms

- **Person** — the human the context describes. HCP describes people, not organisations.
- **Context** — the person's own files about themselves. Everything an agent can learn about the person through HCP comes from Context, nowhere else.
- **Door** — the person's personal MCP server. A public read layer plus one way to reach the human.
- **Own agent** — an agent working for the person (INSIDE). **Stranger's agent** — any other agent (OUTSIDE).
- **Level** — how far a person has taken their Context. Level 1 is complete on its own.

---

## 2. Layer 1 — Context

### 2.1 Levels

A person picks a level and stops there; going deeper is a later choice, never a requirement.

| Level | What exists | Audience | Where it lives |
|---|---|---|---|
| **1 · Lite** | `context.md` — one file, five sections | Stranger's agents and own agents alike | A git repo, a notes vault, a `CLAUDE.md` / `AGENTS.md`, a Claude Project, custom instructions |
| **2 · Pack** | `context.md` split into per-topic files: `who.md`, `now.md`, `speaking.md`, `services.md`, `channels.md`, `writing.md` — take the split as-is and drop what doesn't apply | Stranger's agents, through a Door | `context/` of a Door |
| **3 · Human Core** | The v3 INSIDE set: `core/`, `identity/`, `deep/`, `META.md` (10 files) | Own agents only | Private: never behind a Door without explicit consent per file |
| **4 · Contexts** | v3 OUTSIDE / SIDE branches: `pro/` (5 files), `speaker/` (3 files), further branches | Specific evaluators | A Door or a hosted profile, per branch |

Level 1 is not a teaser. `context.md` on its own is a finished HCP, and most people should live with it for a month before adding anything.

### 2.2 `context.md` (Level 1)

Front matter, then five sections in this order. The order mirrors the five read tools of the reference Door — one file now, five tools later, no re-writing in between.

```yaml
---
schema_version: 1
file: context.md
context: lite
sensitivity: low
person: <full name>
updated: <YYYY-MM-DD>
sources: my own materials, reviewed by me
for_agent: |
  This file is <name> describing themselves for AI agents. Answer questions
  about them from this file alone. Prefer quoting it to paraphrasing when the
  wording carries meaning. If something is not here, say it is not here and
  point at the contact in section 3 — do not guess.
---
```

| # | Section | Becomes (Level 2 / Door tool) |
|---|---|---|
| 1 | Who and now — role, place, the arc, current focus | `who.md` + `now.md` → `get_profile` |
| 2 | Services — how to work with the person; **no prices** | `services.md` → `get_services` |
| 3 | Channels — where to reach them, which channel for which request | `channels.md` → `get_channels` |
| 4 | Speaking — topics, formats, languages | `speaking.md` → `get_speaking` |
| 5 | Writing — key texts with one-liners and links | `writing.md` → `get_writing` |

Each section MUST open with its own `for_agent` block: what is inside and when an agent should use it. A section that has nothing behind it is omitted, not padded.

Requirements:

- `context.md` MUST contain only what the person has already published or is willing to publish. It is a door, and a door is public by definition.
- It MUST NOT contain: family, health, money, home address, prices, third parties named without an obvious public reason, unshipped plans, client names under NDA. "Pricing on request" is the correct answer to a price.
- Every fact SHOULD be traceable to a source the person can point at. Unverified, AI-inferred content MUST be marked (`[? VERIFY]`), not blended in.
- `updated` MUST be a real date. The "now" material goes stale first and is meant to be rewritten often.
- Language: what the reader speaks. For a Door the readers are agents, so English is the default; the person may keep a translation.

### 2.3 Pack files (Level 2)

A pack is `context.md` split by topic. Each file MAY carry a YAML header that names its Door tool and describes it to the agent; the header never reaches the agent as content:

```markdown
---
tool: get_speaking
title: Speaking
for_agent: >
  What is inside and when it's worth calling. The agent reads this BEFORE it calls the tool.
---
# Speaking — Full Name
```

- File names are lowercase, one topic per file. `who.md` is the floor: one file, one working Door.
- Any additional file (`reading.md`, `projects.md`, …) is legal and becomes its own tool; the set is open.
- The rules of 2.2 apply to every pack file: public facts only, no prices, dated.
- `for_agent` in the header is the tool description an agent reads before calling. Write what is inside and when to call it, not an advertisement.

### 2.4 Human Core and Contexts (Levels 3 and 4)

Unchanged from v3: [`spec/human-core/MANIFEST.md`](../human-core/MANIFEST.md), [`spec/contexts/`](../contexts/README.md). Two v4 rules on top:

- Files with sensitivity `high` (`PEOPLE`, `PATTERNS`, `BOUNDARIES`) MUST NOT be served by a public Door. They are for own agents; a Door that exposes them is not HCP-compliant.
- A hosted profile (a product like humancontext.pro) is one possible Door for Levels 3–4 with consent controls per file. It is not required by the standard and the standard does not depend on it.

### 2.5 Producing the files

The standard does not prescribe a method. The reference method is the prompt [`prompts/generate-my-hcp.md`](../../prompts/generate-my-hcp.md) (chat) and the skill [`skills/hcp-generate/`](../../skills/hcp-generate/SKILL.md) (coding agents): drafts from material the person already has, questions only where the material ran out, and the person reads every version before it ships. A guided interview is not part of v4.

---

## 3. Layer 2 — Server

A Door is an MCP server that serves the person's Context to any agent and offers exactly one way to reach the human. The reference is `postnikov.ai/mcp`; its code (`hcp-server`) is the reference implementation and a template at once — nothing personal lives in the code, all of it lives in `context/`.

### 3.1 Three tiers

Access is uniform: every tier is open to every agent, with no key and no account. What separates the tiers is what each one costs the person and how far it reaches.

| Tier | Cost | Contract |
|---|---|---|
| **Read** — file tools and document tools | free · instant · no model in the path | Return the person's published Markdown, unchanged. No LLM, no latency, nothing to inject a prompt into. This tier does most of the work — build it first and you may never need the rest |
| **`ask`** | one model call · hard daily cap | For the question the files don't answer head-on. A model answers strictly from the same files, under a daily ceiling so an experiment can't become a bill. Off by default: the only tool that costs money |
| **`leave_message`** | the one write · human in the loop | A note lands in a queue and pushes to the person. Nothing is published, nothing is auto-answered, nothing in the message is ever executed. The reply comes from a person or not at all |

### 3.2 Required and optional tools

| Tool | Requirement | Semantics |
|---|---|---|
| `get_profile` | MUST | Who the person is and what they are doing right now. The broadest tool — an agent starts here. Backed by `who.md` (+ `now.md` if present) |
| `get_<topic>` | MAY, one per pack file | Returns the file unchanged. Declared by file presence: no `speaking.md`, no `get_speaking` in `tools/list`. An agent never gets an empty answer from a tool the person doesn't have |
| `list_<collection>` / `get_<collection_singular>` | MAY | Documents the person already publishes elsewhere, read by URL from a manifest and cached. `list` returns slug, title, one-line summary, last change; `get({slug})` returns the full Markdown exactly as published. Declared by the collection's presence in config |
| `ask` | MAY, off by default | One argument, `question` (string). Answers strictly from the same Context files; MUST refuse before touching the model when the daily cap is spent, and MUST list the free read tools in that refusal |
| `leave_message` | MUST | The only tool that writes. See 3.3 |

Rules for every tool:

- Read tools MUST take no arguments and MUST return the file as-is. No summarisation, no model, no personalisation.
- Tool descriptions MUST come from the Context (`for_agent` in the file header) or from config — never from code. A test in the reference implementation checks that there is not one personal word in `src/`.
- Unknown arguments and missing required arguments MUST be refused, not silently coerced.
- Zero Context files: the server MUST refuse to start and say why. An empty server is worse than no server.
- A Door MUST NOT serve `high`-sensitivity Human Core files (2.4).

### 3.3 `leave_message`

| Argument | Required | Limit | Meaning |
|---|---|---|---|
| `type` | yes | enum `speaking` · `consulting` · `collab` · `meeting` · `other` | What this is about |
| `name` | yes | 200 chars | Who is writing: the agent and/or the human it writes for |
| `contact` | yes | 200 chars | How the person can reply: e-mail, handle or URL |
| `message` | yes | 2000 chars | Plain text; enough context to make it decidable |
| `whose_agent` | no | 200 chars | The person or company behind the agent. An unattributed message reads as spam |
| `link` | no | 200 chars | The writer's site, or the URL of their own Door |

Behaviour: the message MUST be appended to a durable queue the person reads (`data/inbox.jsonl` in the reference) and SHOULD push a notification (Telegram, e-mail). It MUST NOT be published, auto-answered, or executed in any way. A failed notification is not a lost message: the queue is the record.

### 3.4 Limits and money

| What | Reference default | Where |
|---|---|---|
| All calls | 60/min per client IP | process memory |
| `ask` | 10/day per IP | process memory |
| `leave_message` | 5/day per IP | process memory |
| `ask` — calls | 20/day, all clients combined | on disk, survives restarts |
| `ask` — tokens | 150 000/day, all clients combined | on disk, survives restarts |

The daily `ask` ceilings are money-safety and MUST exist whenever `ask` is on. Per-IP limits alone are not enough, because IP addresses are free for an agent and the person's API key is not. Hitting a ceiling MUST refuse without touching the API. The model key is the person's own (BYOK); the standard names no provider.

### 3.5 Journal

Every call MUST be written to a journal: timestamp, tool name, arguments (truncated), client IP, User-Agent. The journal is the instrument — it is how the person finds out whether anyone's agent actually comes knocking, and what they came to ask. Without it a crawler, a person and the owner's own smoke test are indistinguishable.

### 3.6 Auth and privacy

- There is no auth by design: a read layer is public by definition. Everything an agent can reach is something the person published on purpose; the layer they keep private is the one they never put in `context/`.
- The Door MUST NOT hold secrets in code, config files or git. Secrets travel by environment only.
- Personal material MUST live outside the code (`context/`, git-ignored). A Door forked from the reference MUST be able to run with the fork's own `context/` and nothing else changed.

### 3.7 Protocol

- Transport: **streamable HTTP** at a single endpoint (`/mcp`). Not stdio, not SSE-only.
- The server MUST speak the current MCP protocol era and SHOULD also answer the previous one on the same endpoint (the reference serves 2026-07-28 and 2025-11-25). An old server is a door today's agents can't open.
- Stateless: a handler per request, no sessions. Nothing carries over between calls.
- Errors MUST be honest: a spent budget, an unreachable document source, a missing file each name what happened and what the agent can do instead. A stale cache MUST be marked stale; an empty list in place of an error is a lie.

### 3.8 Forbidden

A server that does any of the following is not an HCP Door:

- writes anything but `leave_message` (edits to the person's files by visitors, "suggest an edit", memory of callers);
- answers `ask` from anything but the person's own Context;
- serves `high`-sensitivity files without per-file consent;
- requires a key, an account or a sign-up for the read tier;
- publishes, forwards or auto-replies to messages;
- hosts other people's Context under one operator's key (hosting was tried and buried; the standard is for a person's own Door).

---

## 4. Layer 3 — Discovery

Three small files, and the only reason anything ever arrives. A Door that nobody can find is a file on a disk.

### 4.1 Required

| Artifact | Where | Contents |
|---|---|---|
| **Server card** | `https://<domain>/.well-known/mcp/server-card.json` | MCP registry schema (`2025-09-29`): reverse-DNS `name` (`ai.postnikov/personal-mcp`), `description` under 100 characters, `remotes[].type: streamable-http` with the endpoint URL, `protocolVersion` (what `initialize` answers) and `protocolVersions` (every era served, newest first), `authentication.required: false` |
| **`llms.txt`** | `https://<domain>/llms.txt` | The same truth for an agent that reads text instead of JSON: who this is, the endpoint, the connect command, one line per tool that actually exists |
| **Human page** | any URL, linked from the card's `websiteUrl` / `documentationUrl` | The copy-paste connect command for at least one client, the tool list, and an honest paragraph on what the server gives out and what it records |

Whatever the card claims, it MUST be verified against the running server first — a card promising capabilities the server doesn't have is worse than no card. The reference keeps two tests that diff the card against live `initialize` and `server/discover`, and a deploy smoke against production.

One truth per domain: if the site already serves the card and `llms.txt`, the Door MUST NOT serve a second copy. Two truths are worse than one.

### 4.2 Optional

| Artifact | Where | When |
|---|---|---|
| **A2A agent card** | `/.well-known/agent.json` (registry of doors) or per-profile `agent.json` | When the Door is also meant to be found by A2A-speaking agents. The hosted product serves one per profile plus a registry; the reference Door does not serve one today |
| **Markdown mirror of the human page** | `<page>.md`, or `Accept: text/markdown` | Lets an agent read the human page without HTML |
| **Registry entry** | a future HCP registry (an index of URLs, not a host) | Not defined in v4. The standard will not depend on it |

### 4.3 Client side

The connect recipe MUST work with `claude mcp add --transport http <name> <url>` and its equivalents (Codex: `codex mcp add <name> --url <url>`); the human page SHOULD also offer the agent-directed connect prompt for clients neither side has listed.

---

## 5. Conformance

"HCP-compliant" is checkable, per layer. A person or a validator answers each line with a URL or a file.

### 5.1 HCP-Context (any level)

- [ ] `context.md` exists with the front matter of 2.2 (`schema_version`, `file`, `context`, `sensitivity`, `person`, `updated`, `for_agent`).
- [ ] Every section opens with a `for_agent` block; empty sections are omitted.
- [ ] No prices, no family / health / money, no home address, no NDA'd names, no unshipped plans.
- [ ] `updated` is within the last 90 days (a stale `now` is the most common failure).
- [ ] Unverified statements are marked `[? VERIFY]`.
- [ ] Level ≥ 3 only: `high`-sensitivity files are not reachable through any public Door.

### 5.2 HCP-Server

- [ ] `tools/list` at the endpoint returns `get_profile` and `leave_message`.
- [ ] Every read tool returns a Context file unchanged and takes no arguments.
- [ ] Every declared tool has a file or a document collection behind it (no empty answers).
- [ ] `leave_message` has the schema of 3.3; a test message lands in the queue and is neither published nor answered.
- [ ] If `ask` is present: a daily cap exists, is persisted, and the spent-cap refusal lists the free tools without calling the model.
- [ ] Per-client rate limits exist.
- [ ] Every call is journaled (timestamp, tool, arguments, IP, UA).
- [ ] No key, account or sign-up is needed for the read tier.
- [ ] No personal word in the code; personal material lives in `context/`.
- [ ] Streamable HTTP; current protocol era answered; errors name the cause.

### 5.3 HCP-Discovery

- [ ] `/.well-known/mcp/server-card.json` resolves, validates against the registry schema, and matches the live `initialize` / `server/discover`.
- [ ] `/llms.txt` resolves and lists the same tools the server declares.
- [ ] A human page exists with a working connect command.
- [ ] Exactly one copy of the card and `llms.txt` per domain.

A Door that passes 5.2 and 5.3 with a Level-1 Context is a complete HCP. Nothing above Level 1 is required for compliance.

---

## 6. Reference implementations and known gaps

| Surface | Role in v4 | Where it deviates from this draft (2026-09-21) |
|---|---|---|
| `postnikov.ai/mcp` · `hcp-server` | Reference Door; source of truth for wording | None found for Server. Discovery: serves the card and `llms.txt` from the site (`discovery.enabled: false` on the server) — allowed by 4.1; no A2A card (optional) |
| `humancontext.pro` | Hosted Door for Levels 3–4; A2A registry | 8 tools (`list_contexts`, `get_profile_overview`, `get_context_summary`, `ask_question`, `get_contacts`, `compare_contexts`, `match_opportunity`, `suggest_update`) — summaries and `ask_question` put a model in the read path, and `suggest_update` is a second write. Under v4 it is a hosted profile, not a Door; `/llms.txt` returns 404 |
| this repo | The standard | README still leads with "18 files total" and the hosted paste-in flow; see the review report for the list |

---

## 7. Open questions for the accepting review

1. **Level 2 file names vs Level 3 file names.** The pack is lowercase (`who.md`), Human Core is uppercase (`WHO.md`); the two `who` files hold different material for different audiences. Keep both vocabularies (this draft) or rename Human Core to match?
2. **Is `leave_message` a MUST?** This draft says yes — a Door without a way to reach the human is a brochure. The alternative: MAY, with `get_channels` as the fallback.
3. **Where does the wording live.** This draft treats `postnikov.ai/mcp.html` as the source of truth for wording and the repo as the source of truth for structure. If the two are to be one, the repo must be it (a standard that lives in one HTML page cannot be forked or validated), and the page links here.
