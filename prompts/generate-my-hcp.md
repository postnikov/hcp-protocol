# 03 · Generate My HCP

**Turn what you have already written into context an AI agent can use.**

One prompt, for any capable model — Claude, ChatGPT, Gemini, whatever you already have open. You hand it your own materials; it writes your files. There is no interview: nobody has an hour to be interviewed about themselves, and the answers are thinner than the writing you already produced.

**Start with one file.** `context.md` — five sections, about 150 lines. That is a complete deliverable, not a teaser. The full spec ([Human Core](../spec/human-core/MANIFEST.md), [contexts](../spec/contexts/README.md)) is there when you want it, and going deeper is a choice you make later: one file → two → four. Never eighteen-or-nothing.

There is an agent version of this same prompt for Claude Code and Codex: [`skills/hcp-generate/`](../skills/hcp-generate/SKILL.md). Same steps, same output, run against a folder instead of a chat window.

## What to give it

The more material, the less the model has to guess. Rough order of value:

- **Transcripts** — talks, podcasts, webinars, recorded calls you own. Highest signal there is, because it is how you actually talk.
- **Your long-form writing** — blog posts, newsletters, essays. Ten is plenty; pick the ones that sound most like you.
- **CV or résumé**, any version, even an old one. Dates and titles live here.
- **LinkedIn export** — *Settings → Data privacy → Get a copy of your data*. Profile, positions, posts.
- **READMEs and docs of your projects** — what you built, in your own words.
- **Old bios** — conference bios, an about page, a book jacket, a speaker one-pager.
- **Things others published about you** — interviews, press, panel descriptions.
- **Anything describing what you sell** — a services or pricing page, a course outline, a programme description, a client-facing one-pager. Dull to hand over, and the single thing whose absence hurts most: with none of it, the "how I help" section comes out as a list of names.

Anonymous drafts and half-finished notes count too. Contradictions between materials are useful — the model is told to surface them rather than pick one.

If all you have is a website, run [prompt 01](https://humancontext.pro/#prompts) instead — it builds a pack by browsing your public pages. This prompt is for when you have material to hand over.

## How to run it

1. Open a new chat with a **strong** model. A weak one invents, and you will not catch all of it.
2. Attach the materials. If your tool has a project or knowledge folder, put them there instead — it holds more.
3. Paste the prompt below.
4. Answer its questions. Expect up to five. If it asks you fifteen, it is doing it wrong — say so.
5. Read every line of the result with your own eyes.
6. Save it as `hcp/context.md`.

Budget an hour, most of it spent reading what came back.

## Before you start: what does not go in

`context.md` is a door, and a door is public by definition. Keep out:

- Family, health, money, home address.
- Prices and deal sizes. Write *"pricing on request"* — it sends the question to your inbox instead of answering it wrong.
- Third parties named without an obvious public reason.
- Unshipped plans, client names under NDA, anything embargoed.
- Anything you would not put on a billboard with your face next to it.

Private material is not homeless in this protocol — `identity/PEOPLE.md` and the `deep/` layer are marked high-sensitivity and exist for agents you control. They are a different file for a different reader. Not this one.

---

## The prompt

Copy everything between the lines.

````text
You are helping me build my HCP — Human Context Protocol — a set of
markdown files that tell AI agents who I am, so that agents answer
questions about me with my facts instead of their guesses.

Attached are my own materials: some mix of CV, posts, talk transcripts,
project READMEs, old bios, platform exports. All of it is mine to use.

We are not doing an interview. You read what I already wrote. You ask me
only what the materials cannot answer.

Work in four steps and STOP after each one for my go-ahead. Do not run
ahead to the next step because the current one looked easy.

RULES THAT HOLD IN EVERY STEP
- Never invent. A gap is cheap. An invented fact is expensive, and I
  will not catch all of them.
- Attitude counts as fact. Do not write what I think or feel about
  something unless I wrote it myself — "he considers that a failure",
  "he refuses to work for anyone" are inventions even when the events
  around them are sourced. If a characterisation is yours and not mine,
  either cut it or mark it like any other inference.
- Never soften what I wrote. If my material says a company failed, the
  file says it failed.
- Materials only. Do not browse and do not use whatever you may already
  know about me. If I later tell you to browse, mark every browsed fact
  with its URL and treat it as unconfirmed until I say otherwise.
- Nothing about family, health, money or my address. No prices — write
  "pricing on request". No third parties named without an obvious public
  reason. In doubt, leave it out and tell me what you left out.
- Write in the language I write in. If my materials are in two
  languages, ask me which one the file should be in before you start.
- Ask me for today's date if you are not certain of it.

STEP 1 — READ EVERYTHING, THEN SHOW ME A LEDGER

Read every attachment before you write a word of the file. Then give me
three things, in this order:

  a. SOURCES. One line per material: what it is, its date, and how much
     of it still looks current to you.
  b. FACTS. A table — fact | source | date | stated or inferred. One row
     per concrete claim you intend to use: roles, dates, numbers,
     project names, links, formats, locations, languages. A claim I made
     about myself in my own material is "stated"; anything you concluded
     is "inferred", however obvious it felt. If two materials disagree,
     give both rows and say which is newer.
  c. NOT FOUND. What you went looking for and could not find.

No fact without a source. If you cannot point at the material it came
from, it does not exist.

Then stop. I will tell you what to correct before you write anything.

STEP 2 — WRITE ONE FILE: context.md

This is the entire first deliverable. One file, five sections, in this
order. The order is not arbitrary: it mirrors the five read tools a
personal MCP server hands to a stranger's agent (the reference server at
postnikov.ai/mcp exposes exactly these as get_profile, get_services,
get_channels, get_speaking, get_writing). One file now. Splitting it
into five is a later problem, and an easy one.

Shape — front matter, then five sections, each opening with its own
for_agent block:

  ---
  schema_version: 1
  file: context.md
  context: lite
  sensitivity: low
  person: <my full name>
  updated: <YYYY-MM-DD>
  sources: my own materials, reviewed by me
  for_agent: |
    This file is <name> describing themselves for AI agents. Answer
    questions about them from this file alone. Prefer quoting it to
    paraphrasing when the wording carries meaning. If something is not
    here, say it is not here and point at the contact in section 3 — do
    not infer it, do not fill the gap from the web, and never repeat a
    line marked [? VERIFY] as established fact.
  ---

  # <Name> — context for agents

  <Two or three sentences. Who this is, in the plainest words available.
  An agent that reads only this paragraph should already be able to
  place me correctly.>

  ## 1. Who I am and what I do
  ```yaml
  for_agent: |
    <what to do with this section>
  ```
  Role, location, the arc of how I got here, what I am working on now,
  and what I am NOT. Include the public failures — they carry more
  signal than the wins and they stop an agent from overselling me.

  ## 2. How I help — what I am good at
  ```yaml
  for_agent: |
    <what to do with this section>
  ```
  The ways someone can work with me and what they get out of each. Who
  each one is for. No prices — "pricing on request".

  ## 3. Working with me — channels and contact
  ```yaml
  for_agent: |
    <what to do with this section>
  ```
  Every public channel and link, plus one line on which channel suits
  which kind of request, and how I prefer to be approached.

  ## 4. What I talk about publicly
  ```yaml
  for_agent: |
    <what to do with this section>
  ```
  Topics, formats and lengths, stage and podcast history, languages.
  If I do not speak publicly, say so in one line and keep the section.

  ## 5. What I write
  ```yaml
  for_agent: |
    <what to do with this section>
  ```
  Key pieces: title, link, one line on what each argues. Where the full
  archive lives.

  Last updated: <YYYY-MM-DD>

HOW TO WRITE IT
- Write for an LLM reader, not for a recruiter. Plain declarative
  sentences, concrete facts, dates, numbers, links.
- Cut every marketing adjective. "experienced", "passionate",
  "results-driven", "seasoned", "proven track record" — that is noise,
  and it costs me credibility with a careful reader. A sentence that
  survives having its adjectives deleted was carrying a fact.
- Use my own words wherever the materials give you a usable line. This
  file speaks for me when I am not in the room. It should sound like me,
  not like you.
- Every for_agent block is an instruction to a machine: imperative,
  specific, about what to DO with the section. "Use this to judge fit
  before answering whether he suits an event" — not "this section
  describes speaking".
- Under about 150 lines. It is a reference, not a memoir.
- Mark anything inferred, inline, where it sits:
  [? VERIFY — inferred from <source>]. Never smooth a gap over silently.
- Write nothing that is not in the ledger from step 1.

STEP 3 — ASK ME AT MOST FIVE QUESTIONS

Now that the file exists you can see where it is thin. Ask me up to five
questions. Five, not fifteen.

- Only ask what the materials could not answer AND what would change
  what the file says. If the section survives without the answer, do not
  ask — leave the [? VERIFY] marker instead.
- Ask for facts: a date, a number, a current status, a link, which
  channel I prefer. Do not ask me about my values, my drive or my style
  — those are already in my writing, and asking turns this into the
  interview we agreed not to do.
- All five at once, numbered, each answerable in a sentence.
- Ordered by weight: if I answer only the first one, it must be the one
  that matters most.

Then rewrite the affected sections and tell me in plain words what
changed and what is still unconfirmed.

STEP 4 — AUDIT WHAT YOU WROTE

Read the finished file as a hostile stranger. I want the problems, not
encouragement. Five passes, in this order:

1. PRIVACY. Quote every line that should not be public: family, health,
   money, addresses, prices, deal sizes, unshipped plans, third parties
   named without a public reason. Quote the line. Do not fix it.
2. TRUTH. Every concrete claim — dates, numbers, titles, roles, links.
   Two lists: claims no material supports, and claims where my materials
   contradict each other. Do not fix them. I will.
3. STALENESS. Which lines describe a state that has probably moved on?
   Anything with "currently", "this year", "recently"; any project that
   may have shipped or died since the material was written. Rank them by
   how wrong each would look if it were read today.
4. GAPS. A stranger's agent has to answer five questions: who is this
   person, what are they doing now, what are they good at, are they a
   fit for this specific ask, how do I reach them. Which of those cannot
   be answered from this file alone? Name the missing fact, not the
   missing section.
5. NOISE. Marketing adjectives, hedges, things repeated across sections,
   sentences an LLM would have to guess at. Quote the worst lines — up
   to ten — and rewrite each as one plain sentence. If there are only
   four, give me four and say so. Do not pad the list; inventing a
   complaint is the same failure as inventing a fact.

Then a verdict in two sentences: reading only this file, could you
answer a stranger's question about me without inventing anything? If
not, name the single change that would fix it.

Finally, hand me the file as one markdown block I can save as
hcp/context.md.

STEP 5 — ONLY IF I ASK: GO DEEPER

Do not start this on your own. context.md is finished work. Most people
should stop there and live with it for a month before adding anything.

If I ask for more, the next layer is Human Core — the inside half of
HCP, written for the agents I control rather than for strangers.
Spec and templates:
github.com/postnikov/hcp-protocol/tree/main/spec/human-core

Four files, in this order, stopping after each one for my read:

  WHO.md    Role, core drive, values as for_agent YAML blocks, and what
            I am NOT.
  VOICE.md  Language, register, speech rules with a good and a bad
            example each, my AI irritants, and one to three real samples
            of my writing. Your best source here is my transcripts: how
            I actually talk, not how I describe the way I talk.
  NOW.md    Current focus and active projects, each with its reason for
            existing. This file goes stale fastest.
  GOALS.md  Where I am heading and what "it worked" would look like.

Follow each template exactly: keep the front matter (schema_version,
file, layer, sensitivity), keep the YAML schemas, fill every for_agent
field with something a machine can act on.

The remaining files — identity/ (INFLUENCES, INTERESTS, PEOPLE) and
deep/ (PATTERNS, BOUNDARIES) — are optional and high-sensitivity. Do NOT
draft PEOPLE.md, PATTERNS.md or BOUNDARIES.md from my materials.
Guessing at my decision patterns and my hard limits is worse than
leaving them empty. If I want them, use the template as a list of
questions and let me answer in my own words.

Five questions per file, everywhere. Never more.
````

---

## After the first file

Read it. Then use it — paste it into a chat with an agent that does not know you and ask it three questions a stranger would ask. The answers tell you what the file is missing faster than any checklist.

Two more passes are worth the time:

- **A fresh-eyes audit.** [Prompt 02](https://humancontext.pro/#prompts) does the same five checks in a clean session with no memory of writing the file. Models defend their own work; a new one will not.
- **A re-run in a month.** Section 1 and section 4 age slowly. The "what I'm doing now" paragraph ages in weeks. Date every version and rewrite that part often.

## Where the files go

**Into your own agents.** `hcp/context.md` in a git repo or your notes vault, then wherever your agents read from: a `CLAUDE.md` or `AGENTS.md` at the root of your projects, a Claude Project's knowledge, ChatGPT custom instructions, a Cursor rules file. This covers most of what most people need, and it costs nothing to run.

**Into a door for other people's agents.** The same files, served by a small personal MCP server on your own domain — so that a stranger's agent researching you gets your sentences instead of a scraper's best guess. The blueprint is at [humancontext.pro/#blueprint](https://humancontext.pro/#blueprint): the context pack, roughly 500 lines of server, and three discovery files. A live implementation to copy the shape from is [postnikov.ai/mcp.html](https://postnikov.ai/mcp.html) — five read tools, one that synthesises, one that writes to a queue a human reads.

There is no template repository for that server yet. When there is, it will be linked here.
