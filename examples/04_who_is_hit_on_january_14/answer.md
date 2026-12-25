**Three of your four clients are hit: four steps stop on January 14, and one law firm step has been off since October 23.** I checked the dates on [OpenAI's deprecations page](https://developers.openai.com/api/docs/deprecations) today, December 25.

| Client | Step | Names | Off | OpenAI names instead | What stops |
|---|---|---|---|---|---|
| Law firm | OpenAI Chat Model (writes the reply) | gpt-4-turbo | **Already, Oct 23** | gpt-5.6-sol | Reply drafts |
| Law firm | OpenAI Chat (does it need a reply?) | gpt-4o | Jan 14 | gpt-6-luna | Mail sorting, so no drafts |
| Bakery | OpenAI Chat Model (answers) | gpt-4o-2024-08-06 | Jan 14 | gpt-6-luna | Replies to text messages |
| Bakery | OpenAI Chat Model1 (brochure lookup) | gpt-4o-2024-08-06 | Jan 14 | gpt-6-luna | Product lookups |
| Gym | OpenAI Chat Model (reads invoices) | gpt-4o-mini | Jan 14 | gpt-6-luna | Entering mailed invoices |

**Florist:** not hit. Its Monday stock list uses no AI model.

## Do this first
**Open the law firm's run history and look for failures since October 23.** Then change the reply step in a copy, send three real emails through it and compare the drafts. Mail that arrived while it was failing will probably not get a draft afterwards.

Test the others the same way before swapping:
- **Law firm sorting step:** check the new model accepts temperature 0 and JSON output, and still returns `needsReply`.
- **Gym:** the code step reads the answer as strict JSON. Check that three real invoices fill their sheet rows.
- **Bakery:** include a question that needs the brochure.

## Letters

**Law firm (send now)**
```
Hello,

The automatic reply drafts in your inbox rely on an AI service that has
retired one part, so drafting should have stopped on October 23. A second
part retires on January 14. I will check and move both by December 30.
Meanwhile, please make sure no email since late October is still waiting
for an answer. Once fixed, drafts should appear as before.

[Your name]
```

**Bakery**
```
Hello,

The AI service behind your WhatsApp assistant retires the version it uses
on January 14. Without a change, customers who write to you would get no
answer from that day. I will move it to the newer version and test it by
January 8. If all goes well you will notice nothing. If an answer sounds
odd afterwards, please forward it to me.

[Your name]
```

**Gym**
```
Hello,

The AI service that reads the invoices arriving by email retires the
version it uses on January 14. Without a change, new invoices would no
longer be entered into your spreadsheets from that day. I will move it to
the newer version and test it by January 8. If all goes well you will
notice nothing. If a figure looks wrong or an invoice is missing, please
tell me.

[Your name]
```

## Check before sending
- **The bakery file doesn't look like a bakery's.** It's an assistant for Yamaha loudspeakers, and its brochure address contains a placeholder (`YOUR_AWS_SECRET_KEY_HERE`). Make sure this is what that client really runs.
- **The florist file may be a template too.** It reads a table called `books` and writes to a sheet ID `qwertz`.
- **Is it switched on?** Only the law firm file says it is; the other three don't say.
- **Whose service is it?** I couldn't see the logins or run history. These dates apply to OpenAI's own service, not Azure or a reseller.
- **Deadlines:** December 30 and January 8 are my proposals, so change them if you can't meet them.

I haven't changed any of the workflow files. The table and letters are saved in `outputs/openai_shutdown_clients.md`.
