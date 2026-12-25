# OpenAI shutdowns: who is hit (checked December 25, 2026)

**Three of your four clients are hit: four steps stop on January 14, and one law firm step has been off since October 23.**

| Client | Workflow | Step | Names | Off | OpenAI names instead | What stops |
|---|---|---|---|---|---|---|
| Law firm | Draft replies for the inbox | OpenAI Chat Model (writes the reply) | gpt-4-turbo | **Already, Oct 23, 2026** | gpt-5.6-sol | No reply drafts |
| Law firm | same | OpenAI Chat (does it need a reply?) | gpt-4o | Jan 14, 2027 | gpt-6-luna | Mail is no longer sorted, so no drafts |
| Bakery | WhatsApp sales assistant | OpenAI Chat Model (answers) | gpt-4o-2024-08-06 | Jan 14, 2027 | gpt-6-luna | Text messages get no answer |
| Bakery | same | OpenAI Chat Model1 (brochure lookup) | gpt-4o-2024-08-06 | Jan 14, 2027 | gpt-6-luna | Product lookups fail |
| Gym | Invoices from mail to sheet | OpenAI Chat Model | gpt-4o-mini | Jan 14, 2027 | gpt-6-luna | Mailed invoices are not entered |

Florist (Monday stock list): not hit, it uses no AI model (checked December 25, 2026).

## Do this first
Open the law firm's run history and look for failures since October 23. Then change the reply step in a copy, send three real emails through it and compare the drafts. Mail that arrived while it was failing will probably not get a draft afterwards, so someone should check it was answered.

Then do the same three-case test for the others before swapping anything:
- Law firm sorting step: it sets temperature 0 and JSON output. Check the new model accepts both and still returns needsReply.
- Gym: the next code step reads the answer as strict JSON. Test three real invoices and check that the sheet rows are filled.
- Bakery: ask one question that needs the brochure.

## Letters

### Law firm (send now)
> Hello,
>
> The automatic reply drafts in your inbox rely on an AI service that has retired one part, so drafting should have stopped on October 23. A second part retires on January 14. I will check and move both by December 30. Meanwhile, please make sure no email since late October is still waiting for an answer. Once fixed, drafts should appear as before.
>
> [Your name]

### Bakery
> Hello,
>
> The AI service behind your WhatsApp assistant retires the version it uses on January 14. Without a change, customers who write to you would get no answer from that day. I will move it to the newer version and test it by January 8. If all goes well you will notice nothing. If an answer sounds odd afterwards, please forward it to me.
>
> [Your name]

### Gym
> Hello,
>
> The AI service that reads the invoices arriving by email retires the version it uses on January 14. Without a change, new invoices would no longer be entered into your spreadsheets from that day. I will move it to the newer version and test it by January 8. If all goes well you will notice nothing. If a figure looks wrong or an invoice is missing, please tell me.
>
> [Your name]

## Check before sending
- **The bakery file is not about a bakery.** It is an assistant for Yamaha loudspeakers, and its brochure address contains a placeholder (YOUR_AWS_SECRET_KEY_HERE). Make sure this is the workflow that client really runs.
- The florist file reads a table called "books" and writes to a sheet ID "qwertz", which look like template placeholders.
- Only the law firm file is marked as switched on. The other three don't say.
- I could not see the logins or run history. The dates apply to OpenAI's own service, not to Azure or a reseller.
- I assumed one workflow per client is all there is to check, as you described. Other workflows were not seen.
- The dates December 30 and January 8 in the letters are my proposals. Change them if you can't meet them.

Source: https://developers.openai.com/api/docs/deprecations
