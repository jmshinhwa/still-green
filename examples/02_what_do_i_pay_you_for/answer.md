**From January 14, patients can't book through your chat unless it's moved to a newer AI first.**

**Send this**

```
You pay me to look after your booking chat, including changes outside it that you wouldn't see. One is coming: the AI behind the chat is being switched off on January 14. Without a change, patients could no longer book there.

I'll move it to the newer one and test a booking by Friday, January 8.

One more thing: the chat can add appointments but can't remove them, so a cancellation made there stays in your calendar. When patients want to cancel, what would you like it to tell them: to phone you, or should it cancel for them?
```

**For you**
- **Booking chat › OpenAI Chat Model › Model:** `gpt-4o-mini` → `gpt-6-luna`, OpenAI's named replacement ([date confirmed today](https://developers.openai.com/api/docs/deprecations)). Then make one test booking, check calendar and sheet, and delete both entries.
- **AI Agent › System Message:** it promises cancellations, but no tool can do them. Until she answers, replace that line with: "You cannot change or cancel appointments. Ask the patient to phone the practice."
- The export says `active: false`. Check that the live chat is on and matches this file.
- A failed calendar booking could still be answered with "booked".
- Saturday closes at 1 PM, but the slot suggestions run until 8 PM.

**What I couldn't see:** past chats, the calendar, the sheet or your logins. I haven't run the chat or tried the new model.

This could also be a printed page for her with your agency's name on it (client-page).
