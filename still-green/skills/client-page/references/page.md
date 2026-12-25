# The page

Copy everything between the two lines into one .html file. Fill what stands in [brackets]; no bracket may be left. Change nothing in the design except the colour: it is made to fit one printed page, Letter or A4. Leave out a whole block if there is nothing true to put in it.

---

    <!doctype html><html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>[Client], [Month Year]</title><style>
    :root{--a:#174f86}
    *{box-sizing:border-box}body{margin:0;background:#e6ebef;color:#15202b;font:16px/1.5 "Segoe UI",system-ui,-apple-system,Roboto,"Helvetica Neue",Arial,sans-serif}
    main{background:#fff;max-width:800px;margin:20px auto;padding:44px 52px}
    header{display:flex;justify-content:space-between;gap:16px;align-items:center;border-bottom:3px solid var(--a);padding-bottom:12px;margin-bottom:24px}
    .who{font-weight:700;font-size:18px;color:var(--a)}.for{text-align:right;font-size:14px;color:#55636f}.for b{display:block;color:#15202b}
    h1{font-size:34px;line-height:1.12;letter-spacing:-.01em;margin:0 0 12px;text-wrap:balance}h2{font-size:18px;margin:22px 0 6px}p{margin:8px 0;max-width:62ch}
    .two{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin:18px 0 10px}.two div{border:1.5px solid #d3dbe2;border-radius:6px;padding:12px 14px;font-size:15px;color:#55636f}.two b{display:block;font-size:19px;color:#15202b}.two .x{border-color:#b3321b;background:#fdf3f0}.two .x em{color:#b3321b;font-style:normal;font-weight:600;display:block;margin-top:6px}.two em{font-style:normal;font-weight:600;display:block;margin-top:6px;color:#18794e}
    .see b{color:var(--a)}dl{display:grid;grid-template-columns:9em 1fr;gap:6px 14px;margin:8px 0 0;border-top:1px solid #d3dbe2;padding-top:12px}dt{font-weight:700}dd{margin:0}
    .ask{background:var(--a);color:#fff;border-radius:6px;padding:14px 18px;margin-top:22px}.ask h2{margin:0 0 4px}.ask p{margin:0}
    footer{display:flex;justify-content:space-between;gap:20px;margin-top:22px;font-size:13px;color:#55636f}footer b{color:#15202b;white-space:nowrap}
    @media(max-width:600px){main{margin:0;padding:24px 20px}h1{font-size:27px}dl{grid-template-columns:1fr;gap:0}dd{margin-bottom:9px}footer{flex-direction:column;gap:6px}}
    @media print{@page{margin:12mm}body{background:#fff;font-size:11pt}main{margin:0;padding:0;max-width:none}*{-webkit-print-color-adjust:exact;print-color-adjust:exact}}
    </style></head><body><main>
    <header><div class="who">[Agency]</div><div class="for"><b>[Client]</b>Your automations, [Month Year]</div></header>
    <h1>[What happens to a person, in her words]</h1>
    <p>[Two or three sentences: why, and whom it touches. What was tried.]</p>
    <div class="two"><div><b>[A day, a customer]</b>[what they do]<em>[what comes of it]</em></div><div class="x"><b>[The same day, the other one]</b>[what they do]<em>[what doesn't happen]</em></div></div>
    <p class="see"><b>When you'd notice:</b> [the moment, or: you wouldn't]</p>
    <p class="see"><b>What we do:</b> [the next step, and by which day]</p>
    <dl><dt>Repaired</dt><dd>[only what the user said or two versions show]</dd><dt>Changed by others</dt><dd>[what somebody else switches off, and the day]</dd><dt>Still open</dt><dd>[what it means until then]</dd><dt>Looked at</dt><dd>[which automations, in her words, on which day]</dd></dl>
    <section class="ask"><h2>One question only you can answer</h2><p>[…]</p></section>
    <footer><b>[Agency]</b><span>Read from the export files on [date]. Past runs, logins and the data itself were not looked at.</span></footer>
    </main></body></html>

---

**The two boxes,** examples: "Tue, Jan 5, 10:00 · cancels by chat · Still in the calendar" beside "Tue, Jan 5, 10:00 · asks for this time · Looks taken". Or "Ann · on the list · Reply sent" beside "Dan · on the same list · Never written to". Made-up names only. For a day somebody else sets: "Wed, Jan 13 · a customer writes · Gets an answer" beside "Thu, Jan 14 · a customer writes · Gets none".
