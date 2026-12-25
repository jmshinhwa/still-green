# Still Green

**What to tell your n8n client.** For people who build and look after automations for others. Works with Claude.

It is the first week of January. Everything runs, every tick is green, and there is a mail:

> *Quick question before we renew: what do I pay you for every month? It all seems to run by itself.*

We gave Claude her booking chat and asked for something to send with the invoice, without Still Green and with it (the first try of each, December 25, 2026).

**Without:** a neat page called "Your booking chat", with a list of what it is built to do: takes the request, checks the calendar, waits for a yes. That the AI behind it is switched off in twenty days didn't stand on it.

**With:**

> **From January 14, your booking chat can stop answering patients**
>
> Wed, Jan 13: a patient asks for a visit. *The chat can answer.*
> Thu, Jan 14, if nothing changes: a patient asks for a visit. *No answer comes.*
>
> **What we do:** move the chat to the replacement and try a test booking, by January 8.

One printed page, your agency's name and colour, one question only she can answer. No hours saved that nobody counted. No word from n8n.

## What it does

| The moment | You get | Skill |
|---|---|---|
| Something to send with the invoice, for one client or for all of them | one printed page per client, with your name on it, and what you have to repair before you send it | `client-page` |
| "What do I pay you for?", a renewal, a quiet month | one true thing out of this client's workflows, the mail to send, and the repair for you | `client-answer` |
| "It says Succeeded, but only two of five got a reply" | who gets nothing and at which step, the repair, and how to find the ones who were missed | `quiet-faults` |
| "gpt-4o goes off on January 14. Who of my clients is hit?" | one table over all clients, what stops first, and one short letter per client | `switched-off` |

## Why green means so little

n8n marks a run red when a step fails and nobody caught it. We built these and ran them (n8n 2.8.4, December 25, 2026, made-up data). Every one said **Succeeded**:

- Five leads went into a loop, the third was dropped by a filter. Two got a reply. The last two were never touched.
- An AI agent answered "You are booked for Tuesday at 3 pm". The step that books had failed.
- A search found nothing, and everything behind it was skipped.
- A lookup was down, the mail went out all the same, with nothing in it.

The sheet inside has the repair for each, tried the same way, and twelve faults that no checker sees, because every wire is right and only the meaning is wrong. The AI in our test was a stand-in that always says "booked". How often a real one does, we didn't measure.

## January 14, 2027

On that day OpenAI's own API stops answering for gpt-4o, gpt-4o-mini, gpt-4.1 and gpt-4.1-mini. In 85 of 199 much-copied public n8n templates one of them stands. Google has let another model answer for gemini-2.5-flash and gemini-2.5-pro since December 1, and n8n still shows the old name. The sheet has the days of OpenAI, Anthropic, Google and Meta, read on their own pages on December 25, 2026. If Claude can search, it opens the page again before it names a day.

## Try it

1. Attach the exports of two or three clients. *"I'm Northlight Automations, our colour is #0f6b5c. Make me one page for each of them to send with the January invoice, so they see what they pay for."*
2. Paste a canvas (Ctrl+A, Ctrl+C in n8n). *"This says Succeeded, but only the first two leads got a mail. Why?"*
3. Attach a client's exports. *"She asks what she pays me for every month. What do I write her?"* Or, for all of them: *"Who is hit on January 14, and what do I write to whom?"*

If you have connected n8n to Claude, it can read the workflows from there. It changes nothing in them.

The folder [`examples`](examples) shows real answers: what was asked, and the whole reply.

## What it will not do

- **It invents nothing for you.** If you did nothing this month, it won't write that you did. It looks today, and says today.
- It doesn't see your past runs unless you show them. "This can happen", not "this happened".
- It doesn't repair a live workflow by itself. You get what to change, where, and how to check it.
- It doesn't come back next month by itself. Keep the pages and the files: with last month's beside the new export, the next page begins with what changed.
- Make, Zapier and others: it was written and tried for n8n only.

## Good to know

- An exported workflow can hold a key somebody typed into a step. Take it out before you share a file with anybody. If one is in there, Still Green names the step and doesn't repeat it.
- These lists age. Every date says when it was read.
- For the pages as files, "Code execution and file creation" (in some accounts "Create and edit files") has to be switched on in Claude, under Capabilities. The text you get without it.
- We tried it with Claude Sonnet 5.6 and the smaller Haiku 5.5.
- Something wrong? support@getreadystack.com. Please leave out your client's name.

Not made by n8n and not connected with n8n GmbH.

## Data

No server, no account, no connector of its own. It is written instructions and two sheets, and it sends nothing to us or to anybody else. See [PRIVACY.md](still-green/PRIVACY.md).
