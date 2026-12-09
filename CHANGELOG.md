# Changelog

Newest first.

##

Problems found in test 1 (Hindi chat, 9 Dec):
1. Variables were empty, so the agent spoke "{customer_name}" aloud. Fixed by filling the variable panel (see prompts/test_variables.md).
2. "mere bhai ke" (ownership in brother's name) was treated as joint. Added a one-question clarification. Decision: if the customer is not an owner, they are not eligible. The brief does not cover this, so this is my call.
3. Hindi was bookish ("संयुक्त मालिकाना", "दस्तावेज़"). Added a Hindi word-choice list to STYLE.
4. "merko loan nhi chahiye" ended the call at once. Added one soft confirmation before the Not-interested closing.

Problems found when I reviewed the prompt saved in Bolna:
5. The language_to_speak variable and the Hindi gender-grammar line had been lost in the Bolna canvas. Restored both.
6. Quoted examples showed up inside curly braces and some quotes as backslashes, which risks being read as variables. Re-pasted with plain quotes.
7. Bolna keeps a separate prompt per language tab, so the repo now has system_prompt_hindi.md and system_prompt_english.md.

## v1

First version, pasted into Bolna on 9 Dec. Drafted with AI help, then reviewed.
- Shortened from about 7,000 tokens to about half after Bolna refused to autosave the first draft.
- Covers identification and callback, pitch, the 7 checks in order, out-of-order answers, disqualification, loan-transfer switch, 75 lakh cap, handoff gate, speech-to-text errors, common customer questions.
- Decisions where the brief is silent:
  - A confirmed tenure outside 3 to 15 years ends the call.
  - Mostly-bank income is eligible, mostly-cash is not.
  - Retired, homemaker or pension-only customers are not eligible.
  - Unknown market value is recorded as "not known" and the call continues.