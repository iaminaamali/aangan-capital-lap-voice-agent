# aangan-capital-lap-voice-agent

An outbound AI voice agent developed using **Bolna AI** for **Aangan Capital**. The agent contacts existing customers to introduce a pre-approved Loan Against Property (LAP) offer of up to ₹75 lakhs and conducts a natural, human-like preliminary eligibility check in both English and Hindi.

---

## Repository Contents

- **`system_prompt.md`** — The final system prompt, covering all 7 eligibility checks, dynamic variable injection, speech-to-text ambiguity handling, and call-ending logic.
- **`testing_notes_and_transcripts.md`** — A summary of the edge cases considered, improvements made during live testing, issues identified and resolved, and complete transcripts from 6 test calls.
- **Google Drive Recordings & Docs Folder:** [Paste Your Public Google Drive Folder Link Here]

---

## Key Capabilities Implemented

- **Natural, Flexible Eligibility Tracking:** The agent independently tracks all 7 eligibility areas (with Occupation and Income Mode handled separately). Customers can share information in any order, and the agent remembers their answers instead of repeatedly asking the same questions.

- **Eligibility Checks and Call Routing:**
  - **Immediate Disqualification:** Politely ends the conversation when a customer clearly doesn't meet an eligibility condition, such as having agricultural property, receiving income entirely in cash, or not being able to provide original property documents. It also handles requirements above the ₹75 lakh limit or outside the 3–15 year tenure range, while clarifying unclear answers before making a decision.
  - **Loan Transfer Routing:** Recognises customers looking to transfer an existing property loan or reduce their EMI and directs them to the appropriate loan-transfer specialist.
  - **Busy Caller and Privacy Handling:** Respects customers who are unavailable, asks for a preferred callback time without proceeding with the offer pitch, and never shares loan-related information with anyone other than the intended customer.

- **Bilingual and Gender-Consistent Conversations:** Supports English and everyday Indian Hindi/Hinglish through `{{language_to_speak}}`. It also maintains consistent masculine or feminine Hindi grammar based on `{{agent_gender}}`, making conversations more natural and appropriate.

---

## Test Call Summary – Bolna AI

The agent was tested through six live calls to check its behaviour across different customer responses and situations.

1. **Test 1 – English (Male Voice):** Completed the full eligibility conversation, covering all 7 eligibility areas, followed by the senior loan expert handoff.

2. **Test 2 – English (Male Voice):** Tested immediate disqualification when a customer failed an eligibility condition during the conversation.

3. **Test 3 – English (Male Voice):** Tested how the agent handles customers with an existing property loan who are interested in reducing their EMI or transferring their loan.

4. **Test 4 – English (Male Voice):** Tested how the agent handles a busy customer, confirms a preferred callback time, and ends the call without pitching the offer.

5. **Test 5 – Hindi (Female Voice, `agent_gender = Female`):** Tested the complete Hindi eligibility conversation and checked that feminine Hindi verb forms remained consistent throughout.

6. **Test 6 – Hindi (Male Voice, `agent_gender = Male`):** Tested customers providing multiple eligibility details out of order, along with a mid-call interruption, while checking masculine Hindi grammar and the agent's ability to resume from the next unanswered question.
