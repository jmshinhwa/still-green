**Dan and Eve get nothing (and neither does Cleo): at “Has an email address”, Cleo's empty email ends the whole loop.**

**Why it says Succeeded:** the filter drops Cleo and passes nothing on, so nothing returns to “Loop Over Items” and the run just stops. No step failed, and “After the loop” never ran.

**Repair** (saved as `outputs/reply_to_leads_fixed.json`). By hand:
1. Replace the filter “Has an email address” with an **IF** step with the same name and condition:
```
{{ $json.Email }}
```
(String › is not empty)

2. Wire **true** to “Reply goes out to”.
3. Wire **false** straight back to “Loop Over Items”.

Don't just switch on Always Output Data on the filter: that can send a reply to an empty address.

**Test:** run it with the same five people. “Reply goes out to” should handle Ann, Bob, Dan and Eve, and “After the loop” should run.

**Who was missed:** in past runs, everyone listed after the first lead without an email. Compare each run's input list with what reached “Reply goes out to”. Dan and Eve still need their reply; Cleo needs another way to be contacted.

**Also in this file**
- “Reply goes out to” only records the address in `sent_to`. It sends no email. If Ann and Bob really got mail, your live workflow differs from this export.
- It starts by hand with five typed-in names, so new leads don't trigger it.

I read the whole file and checked the loop logic with a small Python imitation. n8n isn't available here, so I haven't run the repaired workflow. This IF repair was tested in n8n 2.8.4 according to my reference notes; your version may behave differently.
