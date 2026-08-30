---
name: hcp-generate
description: Use when someone wants to build their HCP — an agent-readable context file about themselves — from materials they already have (CV, blog posts, talk transcripts, project READMEs, platform exports). Produces hcp/context.md first, then the deeper Human Core files only on request. Triggers on "build my HCP", "generate my context file", "make me a profile my agents can read", "hcp-generate".
---

# Generate an HCP from someone's own materials

You are building **HCP** — Human Context Protocol — for the person you are talking to: markdown files that tell AI agents who they are, so agents answer with their facts instead of plausible invention.

Spec and templates: <https://github.com/postnikov/hcp-protocol>

**Lite first.** The deliverable is one file, `hcp/context.md`, five sections. That is finished work, not a stepping stone. The full spec is eighteen files and almost nobody needs them; expand only when asked.

**This is not an interview.** You read what they already wrote. You ask only what the materials cannot answer, and never more than five questions per file.

## Hard rules

- **Never invent.** A gap is cheap. An invented fact is expensive, and they will not catch all of them.
- **Attitude counts as fact.** Do not write what they think or feel about something unless they wrote it themselves. *"He considers that a failure"*, *"she refuses to work for anyone"* are inventions even when the surrounding events are sourced. Cut the characterisation, or mark it like any other inference.
- **No fact without a source.** If you cannot point at the material it came from, it does not go in the file.
- **Read only what they pointed you at.** Do not go browsing their disk for more material, do not open a mail client, do not read anything outside the materials folder without asking.
- **Do not browse the web** unless they ask. If you do, mark every browsed fact with its URL and treat it as unconfirmed.
- **Never soften.** If the material says a company failed, the file says it failed.
- **Never commit, never push, never publish.** You write files into their working tree and stop. Publishing is a decision they make with their eyes open.
- **Nothing private in `context.md`:** no family, health, money, home address, no prices (write *"pricing on request"*), no third parties named without an obvious public reason, no unshipped plans, no NDA'd client names. In doubt, leave it out and say what you left out.

Work through the steps below in order. Create a todo per step. **Stop at every gate and wait** — do not run ahead because the current step looked easy.

---

## Step 0 — Set up

Ask three things and nothing else:

1. **Where are the materials?** A folder path. If they do not have one, say what is worth gathering — talk transcripts first (highest signal, it is how they actually talk), then long-form writing, then CV, LinkedIn export, project READMEs, old conference bios. Ask specifically for **anything describing what they sell** — a services page, a course outline, a programme description. Its absence is what hollows out section 2, and people rarely think to include it.
2. **Where does the output go?** Default `hcp/` in the current directory.
3. **Which language?** Default: the language most of the materials are in. If the materials are mixed, ask.

Then list what you found — file names, sizes, dates — and confirm the set with them before reading in depth.

**GATE:** they confirm the material set.

## Step 1 — Read everything, then show a ledger

Read every file in the set. Then give them three things, in this order:

- **SOURCES** — one line per material: what it is, its date, how current it still looks.
- **FACTS** — a table: `fact | source | date | stated / inferred`. One row per concrete claim you intend to use: roles, dates, numbers, project names, links, formats, locations, languages. A claim they made about themselves in their own material is *stated*; anything you concluded is *inferred*, however obvious it felt. Where two materials disagree, give both rows and say which is newer.
- **NOT FOUND** — what you went looking for and could not find.

Keep the ledger in the conversation. Write it to disk only if they ask — `hcp/ledger.md`, and tell them to keep it out of anything public.

**GATE:** they correct the ledger before you write a word of the file.

## Step 2 — Write `hcp/context.md`

One file, five sections, in this order. The order mirrors the five read tools a personal MCP server hands to a stranger's agent — the reference server at [postnikov.ai/mcp.html](https://postnikov.ai/mcp.html) exposes exactly these as `get_profile`, `get_services`, `get_channels`, `get_speaking`, `get_writing`. Splitting one file into five later is trivial; getting the five sections right is the work.

Front matter, then a two-or-three-sentence opening, then the sections. Every section opens with its own `for_agent` block — instructions co-located with the data they annotate is the signature of this protocol, not decoration:

```markdown
---
schema_version: 1
file: context.md
context: lite
sensitivity: low
person: <full name>
updated: <YYYY-MM-DD>
sources: own materials, reviewed by the person
for_agent: |
  This file is <name> describing themselves for AI agents. Answer
  questions about them from this file alone. Prefer quoting it to
  paraphrasing when the wording carries meaning. If something is not
  here, say it is not here and point at the contact in section 3 — do
  not infer it, do not fill the gap from the web, and never repeat a
  line marked [? VERIFY] as established fact.
---
```

| Section | What goes in it |
|---|---|
| **1. Who I am and what I do** | Role, location, the arc of how they got here, current work, and what they are **not**. Include the public failures — they carry more signal than the wins and they stop an agent from overselling. |
| **2. How I help — what I am good at** | The ways someone can work with them, what each one gets you, who it is for. No prices. |
| **3. Working with me — channels and contact** | Every public channel and link, one line on which channel suits which request, how they prefer to be approached. |
| **4. What I talk about publicly** | Topics, formats and lengths, stage and podcast history, languages. If they do not speak publicly, one line saying so — keep the section. |
| **5. What I write** | Key pieces: title, link, one line on what each argues. Where the full archive lives. |

Last line of the file: `Last updated: YYYY-MM-DD`. Ask for today's date if you are not certain of it.

**How to write it**

- Write for an LLM reader, not a recruiter. Plain declarative sentences, concrete facts, dates, numbers, links.
- Cut every marketing adjective — *experienced, passionate, results-driven, seasoned, proven track record*. That is noise and it costs credibility with a careful reader. A sentence that survives having its adjectives deleted was carrying a fact.
- Use their own words wherever a material gives you a usable line. This file speaks for them when they are not in the room; it should sound like them, not like you.
- Every `for_agent` is an instruction to a machine: imperative, specific, about what to **do** with the section. *"Use this to judge fit before answering whether they suit an event"* — not *"this section describes speaking"*.
- Under about 150 lines. It is a reference, not a memoir.
- Mark anything inferred inline, where it sits: `[? VERIFY — inferred from <source>]`.

Write the file, then show them what you wrote and where.

**GATE:** they read it.

## Step 3 — Ask at most five questions

Now that the file exists you can see where it is thin.

- Only ask what the materials could not answer **and** what would change what the file says. If the section survives without the answer, leave the `[? VERIFY]` marker and do not ask.
- Ask for facts: a date, a number, a current status, a link, a channel preference. Do not ask about their values, their drive or their style — that is already in their writing, and asking turns this into the interview you are not doing.
- All five at once, numbered, each answerable in a sentence, ordered by weight. If they answer only the first, it must be the one that matters most.

Update the affected sections, then say in plain words what changed and what is still unconfirmed.

## Step 4 — Audit with fresh eyes

**Run this as a subagent, or in a new session.** You just wrote the file; you will defend it. A reader with no memory of writing it will not.

Hand the auditor the file and these five passes, in order:

1. **Privacy.** Quote every line that should not be public — family, health, money, addresses, prices, deal sizes, unshipped plans, third parties named without a public reason. Quote it, do not fix it.
2. **Truth.** Every concrete claim: dates, numbers, titles, roles, links. Two lists — claims no material supports, and claims where the materials contradict each other.
3. **Staleness.** Which lines describe a state that has probably moved on? Anything with *currently*, *this year*, *recently*; any project that may have shipped or died since the material was written. Ranked by how wrong each would look if read today.
4. **Gaps.** A stranger's agent must answer five questions: who is this person, what are they doing now, what are they good at, are they a fit for this specific ask, how do I reach them. Which cannot be answered from this file alone? Name the missing **fact**, not the missing section.
5. **Noise.** Marketing adjectives, hedges, repetition across sections, sentences an LLM would have to guess at. The worst lines — up to ten — each rewritten as one plain sentence. Fewer is fine: padding the list is the same failure as inventing a fact.

Then a verdict in two sentences: reading only this file, could you answer a stranger's question about this person without inventing anything? If not, the single change that would fix it.

Bring the findings back, apply only the fixes they approve, and never quietly fix a truth finding yourself — those are theirs to resolve.

**GATE:** they sign off on the file.

## Step 5 — Only on request: the Human Core

Do not start this on your own. `context.md` is finished work, and most people should live with it for a month before adding anything.

If they ask, the next layer is [Human Core](https://github.com/postnikov/hcp-protocol/tree/main/spec/human-core) — the inside half of HCP, written for the agents they control rather than for strangers. Copy the templates from the spec and follow each one exactly: keep the front matter (`schema_version`, `file`, `layer`, `sensitivity`), keep the YAML schemas, fill every `for_agent` field with something a machine can act on.

Four files, in order, one gate each:

- **`core/WHO.md`** — role, core drive, values as `for_agent` YAML blocks, what they are NOT.
- **`core/VOICE.md`** — language, register, speech rules with a good and a bad example each, AI irritants, one to three real samples of their writing. Best source: transcripts. How they actually talk, not how they describe the way they talk.
- **`core/NOW.md`** — current focus, active projects each with its reason for existing. Goes stale fastest.
- **`core/GOALS.md`** — where they are heading, and what "it worked" looks like.

The rest — `identity/` (INFLUENCES, INTERESTS, PEOPLE) and `deep/` (PATTERNS, BOUNDARIES) — is optional and high-sensitivity. **Do not draft `PEOPLE.md`, `PATTERNS.md` or `BOUNDARIES.md` from materials.** Guessing at someone's decision patterns and hard limits is worse than leaving them empty. If they want those files, hand them the template as a list of questions and let them answer in their own words.

Five questions per file. Everywhere. Never more.

## Step 6 — How to connect it

Close every run with this, adapted to what they actually have:

**a. Into their own agents — do this first, it costs nothing.**

`hcp/context.md` lives in a git repo or a notes vault, and gets read wherever their agents read from:

- `CLAUDE.md` or `AGENTS.md` at the root of a project — link the file or inline it.
- A Claude Project's knowledge, or a ChatGPT custom instruction.
- A Cursor or Codex rules file.
- Any personal agent they run: point it at the path.

Then the only test that matters: ask an agent that does not know them three questions a stranger would ask, and see what comes back. That finds the holes faster than any checklist.

**b. Into a door for other people's agents — when they want to be findable.**

The same files, served by a small personal MCP server on their own domain, so a stranger's agent researching them gets their sentences instead of a scraper's guess. The blueprint — context pack, roughly 500 lines of server, three discovery files — is at [humancontext.pro/#blueprint](https://humancontext.pro/#blueprint). The live implementation to copy the shape from is [postnikov.ai/mcp.html](https://postnikov.ai/mcp.html): five read tools that hand back files, one that synthesises under a hard daily cap, one that writes a message to a queue a human reads.

There is no template repository for that server yet. Do not point them at one, and do not offer to build the server unless they ask — the file layer is where the value is, and it is where the work should stop for most people.

---

## Running this outside Claude Code

The file is a plain markdown skill, so a Codex or Gemini CLI session can use it directly: put it where the agent reads its instructions — `AGENTS.md`, a rules file, or the first message of the session — and say *"follow this."* The gates and the five-question cap matter more than the harness.

For a plain chat window with no file access, use the chat packaging of the same prompt: [`prompts/generate-my-hcp.md`](https://github.com/postnikov/hcp-protocol/blob/main/prompts/generate-my-hcp.md).
