**Three pages are ready, but call Brix Roofing before sending theirs: the file I got sends no replies at all.** It's started by hand, runs on five made-up leads and has no sending step. If there's a live version, send me that export and I'll redo the page.

Files are in `outputs/`, each as a one-page PDF plus HTML named "Client, January 2027":
- **Halden Dental:** If a patient cancels by chat, the visit can stay in your calendar.
- **Fit Corner:** From January 14, your emailed invoices could stop reaching your spreadsheets.
- **Brix Roofing:** One lead without an email address can leave the people after them unanswered.

**Before you send them.** The pages promise these by January 8:
- **Halden:** in `AI Agent`, add a tool that sends cancel and move requests to the front desk, and change the system message to match. In `OpenAI Chat Model` › Model, choose `gpt-6-luna` (OpenAI's page confirms the January 14 shutdown).
- **Fit Corner:** make the same model change, then test with a sample invoice.
- **Brix:** replace the `Has an email address` filter with an IF whose "false" goes back to `Loop Over Items`.

**Check too**
- Halden's export is switched off, and its instructions name "Dr. Hakim". Confirm it's their live chat.
- Both "Still open" lines for Halden and Fit Corner will be read by the client. For "booked", turn on Return Intermediate Steps and check that `Creat_event` succeeded before confirming.

I didn't run anything in n8n or see past runs. No repairs are listed as done, since you didn't mention any.

**Next month:** keep these files and add the new exports, so February's pages can start with what changed.
