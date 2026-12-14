# HCP v4 — Context · Server · Discovery

**Status:** RELEASE 4.1 (2026-12-14). The current protocol; 4.1 adds the introduction file (§2.8) to 4.0. v3 — [`spec/human-core/MANIFEST.md`](../human-core/MANIFEST.md) and [`spec/contexts/`](../contexts/README.md) — remains valid as Levels 3 and 4 of the Context layer, with names and aliases under §2.7.
**Reference implementation:** [postnikov.ai/mcp](https://postnikov.ai/mcp.html); code: [`hcp-server`](https://github.com/postnikov/hcp-server). How the reference and this document relate is fixed in §6.1.
**Scope:** what a person publishes (Context), what their server does (Server), how an agent finds it (Discovery), and how a claim of conformance is checked (§5).

MUST, SHOULD and MAY are used as in RFC 2119. `schema_version` inside a file is the version of that file's format, not the version of this protocol.

**Change log**

| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-09-21 | First draft: three layers, conformance checklist, three open questions |
| 0.2 | 2026-09-23 | Author's decisions: lowercase names with a v3 map; `leave_message` MAY, `get_profile` the only MUST tool; wording from the reference page, structure from this repository |
| 0.3 | 2026-09-23 | External review (Codex/Astra): conformance by level and layer with evidence classes; one high-sensitivity rule; Level-1 `get_profile`; separate read contracts; reference gap table |
| 4.0 | 2026-09-23 | Accepted by the author as the release. Requirements identical to 0.3; only the status, this log and the words that called the document a draft changed |
| **4.1** | 2026-12-14 | Introduction file type, `context: introduction` (§2.8): dated one-line facts and up to 1 500 characters of rules in four modes, for a person's own agents; never public, high-sensitivity for a Door (§2.5); root path `introduction.md` reserved, an exception to the open topic set of §2.3; two Context checks, Ctx-7 and Ctx-8; one reference gap (§6.3). Reviewed by Codex/Astra before release. No other requirement changed |

---

## 0. What changes from v3

v3 is a standard of **files**: 18 of them, split by audience (INSIDE / OUTSIDE / SIDE), with templates exported from production. v4 keeps every v3 file set valid as content and adds the two layers that were missing:

| Layer | v3 | v4 |
|---|---|---|
| **Context** — the files | 18 files, four core files as the practical start | Lite-first: **one file, `context.md`, is a complete Context**. v3 sets are Levels 3 and 4 |
| **Server** — the Door | Described only by the reference code | A contract: content reads, `ask` under a budget, `leave_message` as the only visitor write, journal, limits, what is forbidden |
| **Discovery** — being found | Product-only (`humancontext.pro`) | Server card, `llms.txt`, a human page; A2A optional |

Retired with v4: the guided interview as the way to produce files (replaced by [`prompts/generate-my-hcp.md`](../../prompts/generate-my-hcp.md)); hosting other people's servers; "18 files or nothing"; upper-case content file names (§2.7).

---

## 1. Terms

- **Person** — the human the Context describes. HCP describes people, not organisations.
- **Context** — the person's own files about themselves.
- **Public projection** — the part of the Context the person publishes: Level 1 or Level 2 files at the root, plus any Level-4 branch the person explicitly publishes. Everything else is private.
- **Door** — the person's personal MCP server. It serves the public projection to any agent and names at least one way to reach the person.
- **Own agent** — an agent working for the person. **Stranger's agent** — any other agent.
- **Introduction** — a private file through which a person introduces themselves to their own agent (§2.8). Never part of the public projection.
- **Level** — which shape of Context a person keeps. Levels are options, not a sequence: a person may keep Level 1 and a published `speaker/` branch without ever writing Level 3.

---

## 2. Layer 1 — Context

### 2.1 Levels

| Level | What exists | Reader | Where it lives |
|---|---|---|---|
| **1 · Lite** | `context.md` — one file, up to five sections | Any agent | A git repo, a notes vault, a Door, or embedded in an agent's instructions (§2.7) |
| **2 · Pack** | Per-topic files at the root: `who.md` (required), `now.md`, `speaking.md`, `services.md`, `channels.md`, `writing.md`, any `<topic>.md` | Any agent, usually through a Door | `context/` of a Door |
| **3 · Human Core** | The v3 INSIDE set: `core/`, `identity/`, `deep/`, `meta.md` | Own agents only | Private. Never part of the public projection |
| **4 · Contexts** | v3 OUTSIDE / SIDE branches: `pro/`, `speaker/`, further branches | Specific evaluators | Private until the person publishes a branch; a published branch joins the public projection |

A person picks a level and stops there. Level 1 is a finished Context, and most people should live with it for a month before adding anything. An introduction (§2.8) is not a level: a person may keep it alone or next to any level.

### 2.2 `context.md` (Level 1)

Front matter, then sections in this order. The order mirrors the read tools of the reference Door — one file now, several tools later, no rewriting in between.

```yaml
---
schema_version: 1          # required — format of this file
file: context.md           # required
context: lite              # required
person: <full name>        # required
updated: <YYYY-MM-DD>      # required — a real date
for_agent: |               # required
  This file is <name> describing themselves for AI agents. Answer questions
  about them from this file alone. Prefer quoting it to paraphrasing when the
  wording carries meaning. If something is not here, say it is not here and
  point at the contact — do not guess.
sensitivity: low           # optional; low or medium. A file marked high is not a Lite file
sources: <free text>       # optional; what the file was drafted from
---
```

| # | Section | Required | Becomes at Level 2 |
|---|---|---|---|
| 1 | Who and now — role, place, the arc, current focus | **yes** | `who.md` + `now.md` |
| 2 | Services — how to work with the person; no prices | no | `services.md` |
| 3 | Channels — where to reach the person, which channel for which request | no; **yes** if the file is served by a Door without `leave_message` | `channels.md` |
| 4 | Speaking — topics, formats, languages | no | `speaking.md` |
| 5 | Writing — key texts with one-liners and links | no | `writing.md` |

Each present section opens with a `for_agent` block: a fenced YAML block with one key, `for_agent`, placed directly under the section heading. A section with nothing behind it is omitted, not padded.

### 2.3 Pack files (Level 2)

A pack is `context.md` split by topic. Retaining `context.md` next to the pack is not required. Each file MAY start with a YAML header that names its Door tool and describes it; the header is metadata and is removed before the body reaches an agent (§3.3):

```markdown
---
tool: get_speaking
title: Speaking
updated: 2026-09-23
for_agent: >
  What is inside and when it's worth calling. The agent reads this before it calls the tool.
---
# Speaking — Full Name
```

- `who.md` is the floor: one file, one working Door. Any other `<topic>.md` is legal; the set is open.
- Each file SHOULD carry `updated`. `for_agent` in the header is the tool description: what is inside and when to call it.
- Grouping more than one file behind one tool (the reference serves `who.md` + `now.md` as `get_profile`) is configuration, not content (§3.2).

### 2.4 Rules for the public projection

These apply to every file in the public projection (Levels 1, 2 and published Level-4 branches). They do not apply to private Level-3 files, which keep their v3 rules.

- Only what the person has already published or is willing to publish.
- Nothing about family, health or money; no home address, no prices ("pricing on request" is the correct answer to a price), no third parties named without an obvious public reason, no unshipped plans, no client names under NDA.
- Every fact SHOULD be traceable to a source the person can point at. Unverified, AI-inferred content MUST be marked `[? VERIFY]`.
- `updated` is a real date. Material older than 90 days SHOULD be reviewed; staleness is a warning, not a failure.
- Language: what the reader speaks. For a Door the readers are agents, so English is the default.

### 2.5 High-sensitivity material

A public Door MUST NOT expose high-sensitivity material — directly, through `ask`, through summaries, collections, discovery metadata or tool descriptions. Per-file consent does not override this: a public endpoint cannot tell an own agent from a stranger's agent by what the agent claims. Private access for own agents is outside the Door contract.

High-sensitivity material is any file whose metadata says `sensitivity: high`, the v3 files `identity/people.md`, `deep/patterns.md`, `deep/boundaries.md`, and any introduction (§2.8), whatever their metadata says. A person MAY publish a separately written, non-high public version of the same topic; moving or renaming a private file does not make it public. A Door MUST NOT fall back from a missing public file to a private one.

### 2.6 Producing the files

The standard does not prescribe a method. The reference method is [`prompts/generate-my-hcp.md`](../../prompts/generate-my-hcp.md) (chat) and [`skills/hcp-generate/`](../../skills/hcp-generate/SKILL.md) (coding agents): drafts from material the person already has, questions only where the material ran out, and the person reads every version before it ships.

### 2.7 File names and the v3 map

**Scope.** These rules apply to a person's HCP content files. Specification documents, agent skills, repository documentation and deployment configuration (`MANIFEST.md`, `SKILL.md`, `README.md`, `AGENTS.md`, `CLAUDE.md`) are not content files. When Lite is embedded in another document (an `AGENTS.md`, a Claude Project, custom instructions), its logical identity is still `context.md`: the embedded block starts with the `context.md` front matter and ends before any non-HCP content.

**Names.** Lowercase ASCII, words joined by `_`, extension `.md`. A file is identified by its **path from the HCP root**, not by its bare name: `who.md` (root, public) and `core/who.md` (Level 3, private) are two files on one topic for two audiences, and two branches may both hold `meta.md`.

**v3 compatibility.** v3 files keep their content rules ([`spec/human-core/MANIFEST.md`](../human-core/MANIFEST.md), [`spec/contexts/pro/MANIFEST.md`](../contexts/pro/MANIFEST.md), [`spec/contexts/speaker/MANIFEST.md`](../contexts/speaker/MANIFEST.md)); v3 itself is not edited. The table maps all 18 positions (17 distinct bare names — `META.md` appears twice):

| v3 context | v3 name | v4 path |
|---|---|---|
| human-core | `WHO.md` · `VOICE.md` · `NOW.md` · `GOALS.md` | `core/who.md` · `core/voice.md` · `core/now.md` · `core/goals.md` |
| human-core | `INFLUENCES.md` · `INTERESTS.md` · `PEOPLE.md` | `identity/influences.md` · `identity/interests.md` · `identity/people.md` |
| human-core | `PATTERNS.md` · `BOUNDARIES.md` | `deep/patterns.md` · `deep/boundaries.md` |
| human-core | `META.md` | `meta.md` |
| pro | `CAPABILITIES.md` · `COLLABORATION.md` · `PROJECTS.md` · `TRACK_RECORD.md` · `META.md` | `pro/capabilities.md` · `pro/collaboration.md` · `pro/projects.md` · `pro/track_record.md` · `pro/meta.md` |
| speaker | `SPEAKER_TOPICS.md` · `SPEAKER_STYLE.md` · `SPEAKER_APPEARANCES.md` | `speaker/speaker_topics.md` · `speaker/speaker_style.md` · `speaker/speaker_appearances.md` |

Rules for an **HCP importer** (a tool that reads v3 material into v4 form; a Door is not required to be one):

- Aliases are resolved from the source context and its relative path, before access control or tool mapping. A v3 export wrapper (`human-core/core/WHO.md`) maps to its v4 path; an unqualified `META.md` MUST NOT be assigned to a context by guessing.
- `WHO.md` maps to `core/who.md`, never to the public `who.md`.
- If an alias and its canonical path both exist with different content, the importer reports a conflict and overwrites neither.
- Storage MAY use any collision-free key, provided distinct canonical paths round-trip without loss. Generated `meta.md` files are rebuilt by their own context's rules after import.

### 2.8 Introduction (`introduction.md`)

An introduction is the file a person gives their own agent when they start working together: a proactive assistant, a new chat, a new bot. Such agents do not take a file as an object. They import pasted text into their own memory, cut it into entries by their own rules, and keep standing rules on a separate surface. The introduction is shaped for that: dated one-line facts that survive being cut apart, and a short block of rules.

It is private Context for own agents, not a level (§2.1).

**Front matter.** A label of the source. A memory import is expected to drop it, so nothing an agent must know lives only here.

```yaml
---
schema_version: 1            # required — format of this file
file: introduction.md        # required
context: introduction        # required
person: <full name>          # required
updated: <YYYY-MM-DD>        # required — the date the person last confirmed the file
sensitivity: medium          # required; medium, or high under "Sensitive material" below
---
```

`for_agent` MAY appear in the front matter. The lead carries the same instruction in prose, because a memory import keeps prose.

**Body**, in this order:

1. A heading that names the person: `# Introduction — <name>`.
2. The lead, required: one or two sentences saying who introduces themselves to whom, that each line of Part 1 is a separate fact for memory, and that Part 2 holds standing rules. The lead is this file's `for_agent`.
3. `## Part 1. Facts` — the sections below, in this order.
4. `## Part 2. Rules` — the four lists below, in this order.

| Part 1 section | Required | Holds |
|---|---|---|
| Who and now | **yes** | Name, what the person does, city, the main thing of these months |
| How to talk to me | no | Language, tone, length of answers, what irritates the person in assistants' replies |
| Goals and projects | no | Where the person is going in the coming months; projects in work |
| People and organisations | no | Only people and organisations the person named: name, role, how to address or handle them |
| Tools | no | Apps, mail, calendar and services the person uses |
| Rhythm | no | What to report, how often, when not to disturb |
| What not to remember | no | Topics the person asked the agent not to keep — topics only, no details |

| Part 2 list | The agent |
|---|---|
| Do it yourself | acts without asking |
| Only on my word | acts only when the person says so |
| Ask first | proposes and waits for a yes |
| Hand it to me | does not act; passes the matter to the person |

A section or list with nothing in it is omitted, not padded; Part 2 is omitted when all four lists are. Inside the parts there are no tables, code blocks, nested lists or YAML, and sections do not open with `for_agent` blocks as they do in §2.2: a memory import stores all of these as text. Headings MAY be translated into the language of the file; their order and meaning stay.

**Fact lines.** Every item of Part 1 is one list line holding one fact:

- It starts with the month the person stated or last confirmed the fact, as `YYYY-MM — `: `- 2026-12 — Irina Solntseva runs product at Azulejo Pay.`
- It names the person as in `person`, in any grammatical form, so that it reads alone once a memory import cuts it from its neighbours.
- Every date and deadline inside it is absolute and carries the year: "by March 2027", "in June 2027", never "by summer" or "next month". A time of day names its time zone or city when the person gave one.
- It states what is, not an absence: "no other projects" is not a fact.
- The person's own wording is kept where it carries meaning.

**Rules.** Part 2 is at most **1 500 characters**, counted in Unicode code points from the line after `## Part 2` to the end of the file, list headings included, so that the whole of it fits one instructions field. 1 500 is the smallest such field documented by proactive agents at the time of this revision. A rule is one short imperative line without a date. Rules hold actions; how to talk to the person lives in Part 1 and SHOULD NOT be repeated in Part 2.

**Sensitive material.** The following are not included unless the person explicitly asked the agent to remember that specific item: health; money — income, debts, accounts, family finances; home address, phone numbers, document numbers; details of other people's lives beyond name, role and how to handle them. A general "remember everything" is not an explicit request for an item. Credentials — passwords, keys, one-time codes — are never included. A file that holds an item admitted under this exception MUST say `sensitivity: high`. What not to remember lists only the topics the person named; the restrictions of this paragraph apply anyway and are not copied there.

**Said or confirmed.** Every line is something the person said or confirmed. The person reads the whole file, rules included, before it is delivered; a drafted rule the person did not confirm is not in the file. `[? VERIFY]` is not used here: a memory import would store the marker as part of a fact.

**Language.** The language the person uses with the agent. §2.4 does not apply: an introduction is not in the public projection.

**Privacy.** A file is an introduction if it says `context: introduction` or its path is `introduction.md`, whatever else its metadata says. An introduction is never part of the public projection. For a Door it is high-sensitivity material (§2.5).

As an exception to §2.1 and §2.3, this revision reserves the root path `introduction.md` for introductions: it is never a Level-2 pack file. A public topic file kept at that path under 4.0 is renamed before a 4.1 conformance claim.

**Relation to Level 3.** An introduction can be written on its own or condensed from Level 3:

| Part 1 section | Level 3 source |
|---|---|
| Who and now | `core/who.md`, `core/now.md` |
| How to talk to me | `core/voice.md` |
| Goals and projects | `core/goals.md`, `core/now.md` |
| People and organisations | `identity/people.md`, reduced to name, role and how to handle them |
| Tools, Rhythm, What not to remember | No automatic mapping: the person states these for the introduction. `core/now.md` has a line on working rhythm, and `deep/boundaries.md` (high) a section on what not to remember; their private explanations are not copied |

`deep/boundaries.md` holds the limits for agents, not the four modes of Part 2; the person states the rules. `identity/influences.md`, `identity/interests.md` and `deep/patterns.md` have no section here. A fact taken from Level 3 is dated by the month the person confirmed it for the introduction. Condensing does not change where the source may go: Level 3 stays private, and so does the introduction.

**Delivery** (informative). Part 1 goes into the agent's memory import, or is the first message to a new agent with a request to remember it. Part 2 goes into the agent's rules or standing-instructions field. An agent that starts from the memory of the person's account should find the introduction there before it is created. Menu paths change from vendor to vendor and are not part of this document.

**Producing the file.** §2.6 applies: no method is prescribed.

---

## 3. Layer 2 — Server

A Door is an MCP server that serves the public projection to any agent. The reference is `postnikov.ai/mcp`; its code (`hcp-server`) is a reference and a template at once.

### 3.1 Three tiers

Every tier is open to every agent, with no key and no account. The tiers differ by what they cost the person and how far they reach.

| Tier | Cost | Contract |
|---|---|---|
| **Read** — content reads, collection indexes, document reads | free · no model in the path | Return published Markdown. Build this first; it does most of the work |
| **`ask`** (optional, off by default) | model calls · daily budget | Answers questions the files don't answer head-on, strictly from the public projection |
| **`leave_message`** (optional) | one visitor write · human in the loop | A note lands in a queue the person reads. The reply comes from a person or not at all |

Reads perform no model inference and return deterministic published content. That reduces server-side risk; it does not make the returned Markdown or its `for_agent` text trusted instructions for the consuming agent, which applies its own instruction hierarchy. Remote document reads may add network latency.

### 3.2 Tools

| Tool | Requirement | Contract |
|---|---|---|
| `get_profile` | **MUST** | Returns the profile source: at Level 1 the body of `context.md`; at Level 2 the bodies of `who.md` and, if present, `now.md`, in that order |
| `get_<topic>` | MAY | One per additional public file or file group. Declared only when the file exists and is non-empty |
| `list_<collection>`, `get_<document>` | MAY | Documents the person publishes elsewhere, read by URL from a manifest (§3.3) |
| `ask` | MAY | §3.5 |
| `leave_message` | MAY (recommended) | §3.6 |

- A deployment selects one profile source — `context.md` or `who.md`[+`now.md`]. A conflicting mix MUST be resolved in configuration before startup. A Door MUST refuse to start if no non-empty public profile source maps to `get_profile`, and MUST say why.
- A Door without `leave_message` MUST name a contact in the profile source or serve a `get_channels` tool.
- A Door MUST publish its tool → path(s) / collection mapping (in tool descriptions, `llms.txt` or the human page), so that a validator knows what each answer must match.
- Person-specific tool descriptions MUST come from the Context (`for_agent`) or configuration. An implementation MAY generate generic descriptions from tool metadata when the person wrote none, and MUST document that fallback.

**Reference recipe for Level 1.** The reference serves `context.md` as `get_profile` with one line of configuration and no code change:

```json
{ "context": { "groups": { "get_profile": ["context"] } } }
```

Without it the reference declares `get_context` instead (its default groups `who` + `now`).

### 3.3 Read contracts

- **File reads** take no arguments. They return the Markdown body with the leading metadata header removed, with no summarisation or personalisation. A grouped tool returns each body unchanged, in the declared order, separated by `\n\n---\n\n`.
- **Collection index** (`list_<collection>`) takes no arguments and returns the index: slug, title, one-line summary, last change. An empty index is a valid answer; an unreachable source with nothing cached is an error naming the source, not an empty list.
- **Document read** (`get_<document>`) requires a string `slug` and returns the source body. Source URL and cache state are metadata, clearly separated from the body. A cached copy served while the source is unreachable MUST be marked possibly stale. An oversized document produces an error or an explicitly marked partial response with the source URL; a partial response MUST NOT claim to be the whole document.

### 3.4 Input validation

Every tool call MUST be validated against its declared input schema — types, required fields, enums, size limits, unknown properties — before any model call or message acceptance. Invalid values MUST be refused, not coerced. Lengths are counted in Unicode code points.

### 3.5 `ask` (if present)

- **Corpus:** the public projection only. No private files, no tools, no side effects. "Strictly from the files" is a design and evaluation requirement; a system instruction alone is not proof that the model cannot invent.
- **Budget:** a daily call cap and a daily token limit, persisted across restarts, day boundary 00:00 UTC. Over budget, the tool MUST refuse without touching the model and MUST name the free read tools in the refusal. Unreadable or corrupt budget state MUST fail closed.
- **Hard ceiling vs threshold:** an implementation may call its token limit a hard ceiling only if, before each model request, it durably reserves one call and a conservative bound for input and maximum output tokens, atomically across concurrent requests. Otherwise the limit is an admission threshold, and the implementation MUST document the possible overshoot.
- The model key is the person's own (BYOK); the standard names no provider. Default numbers are the reference's (§3.8), not requirements.

### 3.6 `leave_message` (if present)

| Argument | Required | Limit | Meaning |
|---|---|---|---|
| `type` | yes | `speaking` · `consulting` · `collab` · `meeting` · `other` | What this is about |
| `name` | yes | 200 | Who is writing: the agent and/or the human it writes for |
| `contact` | yes | 200 | How the person can reply |
| `message` | yes | 2000 | Plain text; enough context to make it decidable |
| `whose_agent` | no | 200 | The person or company behind the agent |
| `link` | no | 200 | The writer's site or their own Door |

A message is accepted when it is durably written to the queue; only then is the owner notified (Telegram, e-mail — owner-configured channels). A failed notification does not undo acceptance. A receipt ("received and queued") is allowed. The message MUST NOT be published, forwarded to anyone but the owner, executed, or answered on the person's behalf.

### 3.7 Writes, journal and privacy

- `leave_message` is the only visitor-facing operation that may persist visitor content. Operational writes — journal, budget, cache — are allowed; they MUST NOT modify the Context or build a memory of callers used for personalisation.
- **Journal.** Each parsed MCP request, refused ones included, produces an event: timestamp, method/tool, outcome, a bounded and redacted argument preview, client address, User-Agent. The implementation MUST document how malformed requests are treated and how the journal is rotated or retained. Journal and inbox MUST NOT be publicly readable. IP, User-Agent and a claimed agent name are observations, not identity; forwarded client addresses are trusted only from a known proxy.
- **Auth.** None for any tier, by design: a read layer is public by definition.
- **Secrets and personal data.** Secrets travel by environment only — not in code, config files or git. Person-specific data comes from Context and configuration: deploying the same code for a fictional owner MUST need no code edit.

### 3.8 Limits

| What | Reference default |
|---|---|
| All calls | 60/min per client |
| `ask` | 10/day per client |
| `leave_message` | 5/day per client |
| `ask` — calls | 20/day, all clients combined, persisted |
| `ask` — tokens | 150 000/day, all clients combined, persisted |

Per-client rate limits MUST exist; the numbers are the operator's. Per-client limits alone do not protect money, because addresses are free for an agent and the model key is not — hence the global `ask` budget of §3.5.

### 3.9 Protocol

- Transport: streamable HTTP at one endpoint (`/mcp`). Stateless: nothing carries over between calls.
- Baseline: **MCP 2026-07-28**. A Door MUST speak it; it SHOULD also answer the previous era (2025-11-25) on the same endpoint. A new baseline comes with a new revision of this document, not silently with a new SDK.
- Errors name what happened and what the agent can do instead: spent budget, unreachable source, missing document, invalid argument.

### 3.10 Forbidden

A server that does any of the following is not an HCP Door:

- persists visitor content through anything other than `leave_message`, or lets visitors edit the Context ("suggest an edit");
- exposes high-sensitivity material (§2.5);
- answers `ask` from anything but the public projection;
- requires a key, account or sign-up for any tier;
- publishes messages, forwards them beyond the owner, or answers them on the person's behalf;
- serves many people's Context under one operator (hosting was tried and buried; the standard is for a person's own Door).

A hosted product MAY store or export conforming HCP Context. It is a Door only if its endpoint independently passes §5.2 and §5.3.

---

## 4. Layer 3 — Discovery

Three small files, and the only reason anything ever arrives.

### 4.1 Required

| Artifact | Where | Contents |
|---|---|---|
| **Server card** | `https://<domain>/.well-known/mcp/server-card.json` | Valid against the MCP registry schema [2025-09-29](https://static.modelcontextprotocol.io/schemas/2025-09-29/server.schema.json): reverse-DNS `name`, `version`, `description` of at most 100 characters, `remotes[].type: streamable-http` with the endpoint. HCP extensions: `protocolVersions` (every era served, newest first), `protocolVersion` (what legacy `initialize` answers, if the legacy era is served), `authentication.required: false`, `websiteUrl` or `documentationUrl` pointing at the human page |
| **`llms.txt`** | `https://<domain>/llms.txt` | Who this is, the endpoint, the connect command, and every declared tool by name with a description or a link to one |
| **Human page** | linked from the card | A copy-paste connect command for at least one client (e.g. `claude mcp add --transport http <name> <url>`, `codex mcp add <name> --url <url>`), the tool list, and a paragraph on what the server gives out and what it records |

```json
{
  "$schema": "https://static.modelcontextprotocol.io/schemas/2025-09-29/server.schema.json",
  "name": "ai.postnikov/personal-mcp",
  "version": "1.0.0",
  "description": "Max Postnikov's personal MCP — a public door into his context for other AI agents.",
  "websiteUrl": "https://postnikov.ai/mcp.html",
  "remotes": [{ "type": "streamable-http", "url": "https://postnikov.ai/mcp" }],
  "protocolVersion": "2025-11-25",
  "protocolVersions": ["2026-07-28", "2025-11-25"],
  "authentication": { "required": false }
}
```

Registry-schema validation alone is not HCP validation: the extensions are checked against the live server — `protocolVersions` against modern `server/discover`, `protocolVersion` against legacy `initialize`. The two fields are not one scalar.

One truth per domain: one canonical URL for the card and one for `llms.txt`. If the site already serves them, the Door process does not serve a second copy. Replicas of the same canonical URL are not a second truth.

### 4.2 Optional

| Artifact | Where | Rule |
|---|---|---|
| **A2A AgentCard** | `/.well-known/agent-card.json` or a directly configured URL | Declare the supported A2A version and follow it. A directory of card URLs is a registry, not an AgentCard |
| **Markdown mirror of the human page** | `<page>.md` or `Accept: text/markdown` | Lets an agent read the page without HTML |
| **Registry entry** | a future index of HCP Doors (URLs, not hosting) | Not defined in v4 |

---

## 5. Conformance

A conformance claim MUST name the specification revision (e.g. "HCP 4.1") and the layers assessed. Context is assessed on its own; a server is not needed for a conformant Context. A **complete HCP Door** passes §5.1 for its public projection, §5.2 and §5.3. Nothing above Level 1 is required, and neither is `ask` nor `leave_message`.

The checklist indexes the requirements above; it does not replace them. Each item names where it applies and the evidence class: **F** — the files, **R** — the public endpoint, **L** — a local fixture run of the same code, **O** — operator or source evidence. An item that was not assessed is "not assessed", not "pass".

### 5.1 HCP-Context — 8 checks + 1 advisory

| ID | Applies to | Check | Evidence |
|---|---|---|---|
| Ctx-1 | Level 1 | `context.md` has the required front matter of §2.2 | F |
| Ctx-2 | Level 1 | Section 1 (Who and now) is present; every present section opens with a `for_agent` block | F |
| Ctx-3 | Level 2 | `who.md` exists and is non-empty; headers, where present, follow §2.3 | F |
| Ctx-4 | Public projection | The rules of §2.4 hold: no prices, no family / health / money, no address, no NDA'd names, no unshipped plans, `[? VERIFY]` on unverified content | F + human review |
| Ctx-5 | Public projection | No high-sensitivity material (§2.5) | F |
| Ctx-6 | Levels 3–4 | v3 content rules hold; paths follow §2.7; an importer resolves aliases without guessing and reports conflicts | F + L |
| Ctx-7 | Introduction | Form of §2.8: front matter, lead, Part 1 with Who and now, sections and lists in order and none empty; every Part 1 item is one line that starts `YYYY-MM — `, names the person and dates any deadline with a year; Part 2 within 1 500 code points | F |
| Ctx-8 | Introduction | Content of §2.8: restricted material only on the person's explicit request and then `sensitivity: high`; no credentials; What not to remember holds only the person's topics; every line said or confirmed by the person | F + human review + O (the person confirms the finished file and each restricted item they asked to keep; no interview transcript needs to be retained) |
| Ctx-A | Public projection | Advisory: `updated` within 90 days | F |

### 5.2 HCP-Server — 12 checks

| ID | Check | Evidence |
|---|---|---|
| Srv-1 | `get_profile` is declared and returns a non-empty profile source; the server refuses to start without one | R + L |
| Srv-2 | File reads: no arguments, header removed, bodies unchanged, grouped in declared order with the separator; the tool → path mapping is published | R + F |
| Srv-3 | If collections exist: the index and document contracts of §3.3, including stale and partial marking | R + L |
| Srv-4 | Every call is validated against its schema, types included, before any model call or message acceptance | L |
| Srv-5 | A contact is reachable. If `leave_message` exists: schema of §3.6; queue before notification; nothing published, forwarded or answered | R + L + O |
| Srv-6 | If `ask` exists: corpus is the public projection; call cap and token limit persisted; corrupt state fails closed; refusal names the free tools without calling the model; "hard ceiling" claimed only with reservation | L + O |
| Srv-7 | No high-sensitivity material through reads, `ask`, collections, descriptions or metadata; no fallback to private files | F + L |
| Srv-8 | Per-client rate limits exist; forwarded addresses trusted only from a known proxy | L + O |
| Srv-9 | Journal: every parsed request, refused ones included, with outcome and a redacted preview; retention documented; journal and inbox not publicly readable | L + O |
| Srv-10 | No key, account or sign-up for any tier; no visitor writes beyond §3.7 | R + L |
| Srv-11 | A fictional owner deploys with no code edit; secrets by environment only; generic descriptions, if any, documented | L + O |
| Srv-12 | Streamable HTTP; MCP 2026-07-28 served; errors name their cause (missing document, stale source, spent budget, invalid argument) | R + L |

### 5.3 HCP-Discovery — 5 checks + 1 conditional

| ID | Check | Evidence |
|---|---|---|
| Disc-1 | The server card resolves and validates against the pinned registry schema | R |
| Disc-2 | The HCP extensions of the card match the live server (`protocolVersions`, `protocolVersion` if legacy is served, `authentication.required`, human-page URL) | R |
| Disc-3 | `llms.txt` resolves and names every declared tool | R |
| Disc-4 | The human page has a working connect command and says what is served and what is recorded | R |
| Disc-5 | One canonical card and one canonical `llms.txt` per domain | R + O |
| Disc-A2A | If an A2A card is offered: it conforms to its declared A2A version at its standard location | R |

---

## 6. Truth, reference and gaps

### 6.1 Where the truth lives

- **This document** defines what conformance requires: levels, paths, the tool contract, MUST / SHOULD / MAY, the checklist.
- **The reference page** ([postnikov.ai/mcp.html](https://postnikov.ai/mcp.html)) supplies wording — how the Door and its tools are described — after that wording is checked against the deployed server.
- When the implementation and a requirement differ, the difference is recorded as a conformance gap (§6.3). The requirement is not changed to fit the code; changing a requirement needs a new revision of this document. An inaccurate description is corrected where it appears.

### 6.2 Surfaces

| Surface | Role | Observed |
|---|---|---|
| `https://postnikov.ai/mcp` — production endpoint | Reference Door | 2026-09-23, read-only probes: 9 tools, `get_profile` present, both eras answer; card valid against the registry schema; `llms.txt` names all 9 tools |
| reference implementation (`postnikov-mcp`, commit `2880706`) | Reference implementation | 59/59 existing tests pass; gaps in §6.3. Whether production runs exactly this commit was not established |
| `github.com/postnikov/hcp-server` — public template | Template | Not audited for this release |
| `humancontext.pro` | Explains the standard; stores and exports v3 profiles | Not a Door under §3.10: its 8 profile tools put a model in the read path and include `suggest_update`, a visitor write. `/llms.txt` 404; `/.well-known/agent.json` is a registry of profile URLs, not an AgentCard |
| this repository | The standard | README still leads with "18 files total" and the hosted paste-in flow |

### 6.3 Reference gaps against this specification

Recorded from the external review of 2026-09-23 and re-checked in the code at `2880706`; the last row was added for 4.1 from the code at `c10808e`. At `c10808e` the reference already withholds root files marked `sensitivity: high` or carrying a private v3 name, so the first row describes `2880706` only. Closing the gaps is tracked outside this document. None of them is shown to have leaked real private data.

| Requirement | Reference today | Gap |
|---|---|---|
| §2.5 no high-sensitivity material | Loads every non-empty root `.md`; `sensitivity` is kept as metadata and never enforced; every loaded body goes into the `ask` prompt | No sensitivity gate. Safe today only because the owner keeps private files out of `context/` |
| §3.2 mandatory profile source | Starts with any single file; a lone `context.md` becomes `get_context` unless configured; a lone `reading.md` yields no `get_profile` | No startup check for `get_profile`. Level 1 works through the recipe in §3.2 |
| §3.4 type validation | Unknown and missing arguments refused; values coerced with `String()` — a numeric `question` or `message` is accepted | Types not validated; lengths counted in UTF-16 units |
| §3.5 budget | Call counted before the request; tokens added after the response; corrupt `budget.json` resets to zero | Token limit is an admission threshold with overshoot proportional to concurrent requests; corrupt state fails open |
| §3.7 journal | Parsed POSTs journaled before rate limiting, arguments and UA truncated to 200 characters; malformed JSON not journaled; no rotation; first `X-Forwarded-For` trusted | No redaction or retention; proxy trust assumed from deployment |
| §3.2 descriptions | Generic descriptions generated in code when the person wrote none | Allowed; the fallback needs to be documented |
| §5.2 Srv-11 | The "nothing personal in code" test checks one fixture name in six files | Checks a name, not configurability |
| §3.6 `leave_message` | Always declared, no switch to turn it off | Allowed (MAY); a read-only Door needs a template change |
| §2.5 introduction (4.1) | Closed at `0adf2ca`: root files withheld for `sensitivity: high`, for the three private v3 names, and for `context: introduction` or the name `introduction.md`, whatever `sensitivity` says. Before it, at `c10808e`, an introduction marked `medium` and copied into `context/` would have been served as `get_introduction` | None. Covered by a test in the reference repository |

### 6.4 Divergences between this repository and the published surfaces

| Divergence | Which source is right (§6.1) | Fixed where |
|---|---|---|
| Repo README: "File Architecture (18 files total)", hosted paste-in flow | This document | Repo README, after acceptance |
| humancontext.pro: "Seven tools, three tiers" vs "9 tools" on the reference page | The reference page, which matches the live server | humancontext.pro showcase |
| `humancontext.pro/llms.txt` 404 | Not a Door, so not a conformance failure; the site that explains the standard should still serve one | humancontext.pro, optional |
| `hcp-server` README: "seven tools" | Neither: true for the template without a collection | Copy that quotes it names the configuration |
| No A2A card at postnikov.ai | A2A is optional (§4.2) | Nothing |
