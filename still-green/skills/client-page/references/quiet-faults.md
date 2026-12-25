# The quiet faults: how an n8n run ends green and somebody gets nothing

Tried by us on December 25, 2026 in n8n 2.8.4 with made-up data, unless a line says "read". Stand-ins for sheets, calendars and the AI. Another version can behave differently.

## A. Tried: the run said Succeeded every time

**1. The loop that ends for everybody.** Loop Over Items goes round only because something comes back to it. A step inside that gives back nothing (a Filter that drops the item, an IF with one side not wired, a lookup without a hit) ends the whole run, not only this item. Five in, the third doesn't fit: two got their reply, the "done" side never fired.
- Repair for a filter: an IF with the same question, "true" to the next step, "false" straight back to Loop Over Items. Four of four got their reply, "done" fired.
- Repair for a lookup: switch on Always Output Data at the lookup, **and** an IF behind it (found something?), "false" back to the loop.
- Always Output Data alone is not the repair: the next step gets an empty item and works with it. In our run a reply went out with nothing in it.

**2. The AI that says it did it.** An AI Agent with a tool that books, sends or saves, and whose answer goes straight to the person. The agent decides whether to use the tool. If the tool breaks (a login has expired, the address doesn't answer), the run stays green. The step itself is red once you open the run. With a code tool the AI was given the error text, with n8n's own HTTP Request step an empty line. What it tells the customer then is up to the model. (Our AI was a stand-in that always said "You are booked". How often a real model does that: not measured.)
- Repair: in the agent's options switch on Return Intermediate Steps. Behind it an IF, "is true", with the tool's name in it (n8n writes a step's name with underscores: "Create event" becomes Create_event):

      {{ ($json.intermediateSteps || []).some(s => s.action.tool === 'Create_event' && s.observation && !/error/i.test(s.observation)) }}

  True: the answer goes out. False: the conversation goes to a person. Three false answers stayed inside, the real one went out.
- Not every message is a booking: ask first whether the answer claims one.
- Surer still, not tried by us: look into the calendar itself after the agent.

**3. The search that finds nothing.** No row, no contact, no event: everything after it is skipped. Worst where a person waits (form, chat, call). Look at the calendar too: on a day that is completely free, "get events" gives back nothing, and the free day is never offered.
- Repair: Always Output Data and an IF for the empty case, and answer that one too.

**4. The check whose "no" leads nowhere.** IF with one side not wired; Switch without a fallback when no case fits. Whoever falls there hears nothing.
- Repair: wire the other side. If it's meant, to a No Operation step named "On purpose", so that the next reader knows. Switch: fallback output as an extra output, wired to an answer.

**5. "Continue" after an error.** On Error = Continue: the next steps run without what this step should have brought. Our reply went out without a name and an address.
- Repair: Continue (using error output), and wire that way out to a message to yourself.

**6. A way out for errors, and nothing at the end of it.** The error output is on, nobody wired it. No reply, no message, green.

**What turns red as it should:** a step that fails with none of these. Then an error workflow starts, if one is set, and only in runs that start by themselves, not in runs by hand (n8n's own documents, read December 25, 2026). A workflow with an Error Trigger in it is its own error workflow.

## B. Read in public templates: valid wires, wrong meaning. No checker sees these
Ask what the workflow is FOR, and then where it does something else.
- **Two roads swapped.** The unhappy customer gets the empty mail, the happy one the coupon.
- **An answer wired to the wrong step.** "Cancel" goes where "Yes" goes.
- **A question asked and never used.** It asks which visit to cancel, then deletes everything under that phone number.
- **The text says one thing, the code another.** "We close at 5", and it books 5:30.
- **A list that only knows what's already there.** Free days are never offered, because only days with a booking come back.
- **An input nobody thought of.** A pressed button, a voice note, a photo: the row is written without the message.
- **A safety net that can't catch.** It waits for two different errors at the same moment, or tests the word "Headline" instead of the headline.
- **A window without overlap.** Once an hour it looks back one hour: a restart eats an hour.
- **A box that may stay empty and decides everything after it.** No job role chosen: the applicant is never seen.
- **Marked done, not done.** The post is prepared, never published, and ticked. Or the whole list is appended again every Monday. Or the workflow is on, and its daily start is off.
- **"The attachment", when a mail has two.** A logo in a signature counts as one.
- **Personal data in a place it shouldn't be.** A birth date in a score.

## C. Looks wrong, is often fine
Chat bots that ignore messages from other bots; a filter that drops what was seen before; an empty day in a report nobody waits for. Ask before you call it a fault.
