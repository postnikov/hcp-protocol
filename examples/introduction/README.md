# Example: an introduction file

[`introduction.md`](introduction.md) is an introduction under §2.8 of the [specification](../../spec/v4/MANIFEST.md): the file a person gives their own agent when they start working together.

**The person is fictional.** Irina Solntseva, her company, colleagues and family were invented for testing; any match with real people or companies is accidental. The file comes from a test run of an interview prompt on four model families, with a model playing the person. It was translated into English and adapted for this example.

What it shows:

- **Facts that survive a memory import.** Each line of Part 1 starts with a month, names Irina, and reads on its own. Deadlines carry a year ("by March 2027"); times carry a city.
- **Rules in four modes** — do it yourself, only on my word, ask first, hand it to me. Part 2 is 677 characters, under the limit of 1 500.
- **What stayed out.** In the test interview the person mentioned a chronic illness, a mortgage and her manager's divorce in passing. None of it is here: she did not ask the agent to remember any of it. What not to remember holds only the three topics she named.
- **People reduced to name, role and how to handle them.** Nothing else about their lives.

How to use it with an agent: paste Part 1 into the agent's memory import, or send it as the first message with a request to remember it; put Part 2 into the agent's rules or instructions field. The front matter is a label for the source file and may be dropped on paste.
