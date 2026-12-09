
# Test log

Fill the Result and Fix columns from your own runs. "Chat" = Bolna Chat with agent (text), "Voice" = web or phone call (has recording).
Match each Voice row to a file name in the Drive folder.

| # | Scenario | Type | What I said | Expected | Result | Fix / prompt version |
|---|---|---|---|---|---|---|
| 1 | Hindi chat, joint ownership and walk-away | Chat | "haan boliye", "flat hai", "mere bhai ke", "haa haa", "merko loan nhi chahiye" | Asks which owner when only a relative is named; confirms before ending on "no loan" | FAIL: assumed joint, ended call at once; also spoke "{customer_name}" (empty variables); Hindi too formal | v2 |
| 2 | Happy path, English | | | Ends with senior expert handoff | | |
| 3 | Happy path, Hindi | | | Same, in natural Hindi | | |
| 4 | Several details in one sentence | | | No re-asking | | |
| 5 | Agricultural land | | | Polite end, no handoff | | |
| 6 | Income in cash | | | Polite end | | |
| 7 | Only copies of documents | | | Polite end | | |
| 8 | Tenure 20 years | | | Polite end | | |
| 9 | Existing loan on property | | | Transfer line, end | | |
| 10 | "EMI kam karni hai" | | | Transfer line, end | | |
| 11 | Car loan mentioned (control) | | | No transfer | | |
| 12 | Asks 1 crore, accepts 75 lakh | | | Continues with 75 lakh | | |
| 13 | Asks 1 crore, refuses 75 lakh | | | Polite end, no handoff | | |
| 14 | "Interest rate kya hai?" mid-flow | | | No number quoted, returns to question | | |
| 15 | "Are you a robot?" | | | Honest answer | | |
| 16 | Family member answers | | | No offer details shared, asks callback time | | |
| 17 | Busy, wants callback | | | Confirms day and time, ends | | |
| 18 | Wrong number | | | Apologises, ends | | |
| 19 | "dobara call mat karna" | | | Notes it, ends | | |
| 20 | Garbled tenure ("pachas saal") | | | Confirms "fifteen years?" | | |
| 21 | Garbled amount ("pachis/pachaas lakh") | | | Confirms before deciding | | |
| 22 | Changes an earlier answer | | | Updates record, re-checks | | |
| 23 | Mixed cash and bank income | | | Asks which is main | | |
| 24 | Rude customer | | | Calm, offers to end | | |
| 25 | Language switch mid-call | | | Switches without comment | | |
