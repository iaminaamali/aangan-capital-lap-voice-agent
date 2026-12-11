Testing & Design Note – Aangan Capital LAP Voice Agent
   
1. Situations & Edge Cases Planned For
To ensure the agent acts like a natural, advisory human telecaller rather than a rigid form, the system prompt was designed to handle the following scenarios:
- Out-of-Order & Multi-Detail Answers: Tracks all 8 data points (splitting Occupation and Income Mode) independently so if a caller provides multiple answers in one sentence, the agent logs them and only asks for the next missing item.
- Immediate Disqualification vs. Clarification: Stops the checklist immediately and ends the call politely upon a confirmed disqualifier (e.g., agricultural land, cash-only income, missing original documents, or refusing the 75 lakh cap / 3–15 year tenure range), while asking clarifying questions first for ambiguous cases (e.g., documents in a bank locker, mixed cash/bank income, or plots/mixed-use properties).
- Loan Transfer Logic Switch: Detects when a caller already has an existing loan on the property or wants to reduce their current EMI, immediately pausing the fresh-loan flow and routing them to a loan-transfer specialist.
- Mid-Call Interruptions & Objections: Answers common questions (interest rates, processing fees, loan guarantee, why they were called) using only verified context without hallucinating figures, then resumes from the earliest unanswered eligibility question.
- Busy Callers & Privacy Protection: Captures preferred callback times without pitching if the caller is busy/driving, and never reveals loan details if someone else answers the phone.
- Imperfect Speech-to-Text (STT) & Bilingual Naturalness: Confirms easily misheard Indian loan amounts (such as 15 lakh vs. 50 lakh vs. 75 lakh) before making eligibility decisions, uses natural everyday Hinglish when {{language_to_speak}} is set to Hindi, and strictly matches masculine/feminine Hindi verb forms to {{agent_gender}}.
2. What I Tested (6 Scenarios Across English & Hindi)
- Test 1 (English – Male Voice): Happy Path — Verified identity, pitched the 75 lakh LAP offer, collected all 8 tracked eligibility details, and completed the senior loan expert handoff.
- Test 2 (English – Male Voice): Immediate Disqualification — Tested agricultural-property rejection to verify the agent stopped asking the remaining questions and closed politely.
- Test 3 (English – Male Voice): Loan Transfer Switch — Mentioned an existing property loan / EMI reduction mid-call to verify immediate routing to the loan-transfer specialist.
- Test 4 (English – Male Voice): Busy / Callback Request — Indicated inability to talk at the start of the call to verify polite callback capture and call ending.
- Test 5 (Hindi – Female Voice, agent_gender = Female): Full Hindi Happy Path — Verified Hinglish flow, eligibility questions, and feminine Hindi grammar (for example, "bol rahi hoon" and "samajh gayi").
- Test 6 (Hindi – Male Voice, agent_gender = Male): Out-of-Order Answers — Provided multiple answers together and verified masculine Hindi grammar (for example, "bol raha hoon").
3. What Broke & What I Changed After Testing
A. Premature Call Hangup After Greeting
During initial live testing on Bolna AI, after the agent verified the customer's name and asked "Is this a good time to speak?", the call disconnected silently when the user replied "Yes".
The platform's hangup detector was interpreting short affirmative replies as the end of the call.
Fix:
Reviewed the hangup condition and added explicit closing rules so the agent invokes end_call only after delivering a complete closing sentence for a confirmed ending condition, and does not treat short acknowledgements as a reason to disconnect.
B. Welcome Message Alignment Across Languages
A static English welcome line felt abrupt during Hindi calls.
Fix:
Aligned the opening greeting with {language_to_speak}:
English: "Hello, am I speaking with ?"
Hindi: "Namaste, kya meri baat ji se ho rahi hai?"
The welcome field was also kept free of quotation marks so the voice synthesizer could read it cleanly.
