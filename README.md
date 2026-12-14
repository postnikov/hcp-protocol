# 🧠 HCP — Human Context Protocol

**Your context, written by you, readable by every AI agent — yours and everyone else's.**

HCP is an open standard for describing a person to AI agents. It has three layers: the **Context** — markdown files you write about yourself; the **Server** — a personal MCP server, your door, that hands those files to any agent; and **Discovery** — three small files that let an agent find the door.

You can stop at the first layer. One file, `context.md`, is a complete HCP Context.

> 📄 **The specification:** [`spec/v4/MANIFEST.md`](spec/v4/MANIFEST.md) — HCP 4.1.
> ✍️ **Write your context from what you have already published:** [`prompts/generate-my-hcp.md`](prompts/generate-my-hcp.md) for a chat, [`skills/hcp-generate/`](skills/hcp-generate/SKILL.md) for a coding agent.
> 🚪 **A live door to point your agent at:** [postnikov.ai/mcp.html](https://postnikov.ai/mcp.html).

---

## Why this exists

- **You repeat yourself to every AI tool.** A context you write once and connect everywhere ends that.
- **Agents already look people up.** Without a source, they crawl a site and fill the gaps with guesses. With a door, they ask and get what you wrote.
- **Instructions belong next to data.** Every file carries `for_agent` — a direct instruction to the agent reading it.

## Layer 1 — Context

Four levels. They are options, not a ladder: pick one and stop.

| Level | What you keep | Who reads it |
|---|---|---|
| **1 · Lite** | `context.md` — one file, up to five sections: who and now, services, channels, speaking, writing | Any agent |
| **2 · Pack** | The same split into files: `who.md` (required), `now.md`, `speaking.md`, `services.md`, `channels.md`, `writing.md`, any `<topic>.md` | Any agent, usually through your door |
| **3 · Human Core** | The v3 INSIDE set — `core/`, `identity/`, `deep/` — voice, goals, people, patterns, boundaries | Your own agents only. Never public |
| **4 · Contexts** | The v3 branches `pro/` and `speaker/`, and future ones | Specific evaluators, once you publish a branch |

What you publish is plain public fact: no prices, nothing about family, health or money, nothing under NDA, unverified claims marked `[? VERIFY]`. Files marked `high` sensitivity never go behind a public door.

**Introduction.** A separate private file, `introduction.md`, for introducing yourself to your own agent — a proactive assistant, a new bot, a new chat. Part 1 is facts, one per line, each starting with a month and naming you, so every line survives a memory import that cuts the text apart. Part 2 is rules in four modes — do it yourself, only on my word, ask first, hand it to me — in at most 1 500 characters. Health, money and other people's lives stay out unless you ask the agent to remember a specific item. An introduction is never public. §2.8 of the spec; example: [`examples/introduction/`](examples/introduction/introduction.md).

File names are lowercase everywhere. The v3 files keep working: [`spec/human-core/`](spec/human-core/MANIFEST.md) and [`spec/contexts/`](spec/contexts/README.md) are Levels 3 and 4, and §2.7 of the spec maps every v3 name (`WHO.md` → `core/who.md`).

## Layer 2 — Server

A door is an MCP server over streamable HTTP that serves your public files to any agent, with no key and no sign-up.

| Tool | Required | What it does |
|---|---|---|
| `get_profile` | **yes** — the only required tool | Returns `context.md`, or `who.md` + `now.md` |
| `get_<topic>` | no | One per additional public file, declared only when the file exists |
| `list_<collection>` / `get_<document>` | no | Documents you already publish elsewhere, read by URL |
| `ask` | no, off by default | Answers from your public files only, under a daily budget you set. The only tool that costs money |
| `leave_message` | no, recommended | A note lands in a queue you read. Nothing is published or auto-answered. Without it, your profile names a contact |

A conforming server journals every call, validates every argument, and writes nothing a visitor sends except through `leave_message`. It never serves many people's context under one operator.

## Layer 3 — Discovery

| File | Where |
|---|---|
| Server card | `/.well-known/mcp/server-card.json` — valid against the MCP registry schema, plus HCP fields checked against the live server |
| `llms.txt` | `/llms.txt` — who you are, the endpoint, the connect command, every tool by name |
| Human page | any URL — the connect command and what the server gives out and records |

An A2A AgentCard is optional. The protocol baseline is MCP 2026-07-28.

## Conformance

A claim names the revision ("HCP 4.1") and the layers checked. The checklist has **8 + 1** Context checks (one advisory), **12** Server checks and **5 + 1** Discovery checks (one conditional). Every check names its evidence: the files, the public endpoint, a local fixture run, or operator evidence. Not assessed is not a pass. Full list: §5 of the spec.

## Reference implementation

- **Live door:** [postnikov.ai/mcp](https://postnikov.ai/mcp.html) — nine tools, running since August 2026.
- **Code and template:** [`hcp-server`](https://github.com/postnikov/hcp-server) — fork it, drop your files into `context/`, deploy. One file is enough to start: `who.md`, or `context.md` with one line of configuration (§3.2 of the spec).
- **Known gaps.** The reference does not yet meet every requirement of 4.1: a sensitivity gate that does not yet recognise an introduction file, no startup check for `get_profile`, argument types coerced rather than rejected, a token budget that can overshoot, a journal without redaction or rotation. The full table is §6.3 of the spec. None of these has been shown to leak private data.

## Repository

```
spec/
├── v4/MANIFEST.md             # HCP 4.0 — Context · Server · Discovery, conformance, reference gaps
├── human-core/                # v3 INSIDE set = Level 3 (manifest + 10 templates)
└── contexts/                  # v3 branches = Level 4
    ├── pro/                   #   5 templates, for external evaluators
    └── speaker/               #   3 templates, for event organisers
prompts/
├── generate-my-hcp.md         # write your context from your own materials — start here
└── bootstrap-human-core.md    # deprecated — the older interview-shaped bootstrap
skills/
└── hcp-generate/              # the same flow as an agent skill (Claude Code, Codex)
examples/
├── max-postnikov/             # the author's real Human Core, flattened for publication
└── introduction/              # an introduction file (§2.8) for a fictional person
```

The v3 templates are exported from the production code of [humancontext.pro](https://humancontext.pro).

## About humancontext.pro

[humancontext.pro](https://humancontext.pro) explains the standard and stores the profiles published there under v3. It is not a door under 4.0: its profile tools put a model in the read path, and one of them takes suggested edits from visitors. Sign-up is closed; the guided interview it once offered is retired.

## Status

- **HCP 4.1** — current, [`spec/v4/MANIFEST.md`](spec/v4/MANIFEST.md) (2026-12-14): HCP 4.0 plus the introduction file (§2.8).
- **HCP 4.0** — 2026-09-23: three layers, Lite-first levels, the Door contract, Discovery, conformance.
- **v3** (Inside / Outside / Side) — valid as Levels 3 and 4 of the Context layer.
- Earlier: v1 (single profile), v2 (mindset / portfolio). v2 file names (`IDENTITY`, `RISKS`, `DECISIONS`, `FAILURES`) are retired; their meaning lives in Human Core (`core/who.md`, `deep/patterns.md`, `deep/boundaries.md`).

## License

[MIT](LICENSE)
