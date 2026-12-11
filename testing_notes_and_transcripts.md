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
Test Call Recordings & Transcripts
The following six test calls were conducted to evaluate the voice agent's performance in English and Hindi across different customer scenarios.

Test 1: English – Happy Path
Transcript:
Assistant: Hello, am I speaking with Inaam Ali?
User: Yes, speaking.
Assistant: Hi Inaam Ali, I'm Vijay calling from Aangan Capital. Is this a good time to speak?
User: Yes, it is a good time to speak.
Assistant: I'm calling to let you know that you have a pre-approved Loan Against Property offer of up to seventy-five lakh rupees from Aangan Capital. I'd just like to ask you a few basic questions to check your initial eligibility. Would you be interested?
User: Sure, tell me more. Let's check my eligibility.
Assistant: Could you tell me what type of property you own? Is it residential, commercial, industrial or agricultural?
User: It's a residential flat.
Assistant: Thank you for that. Is the property solely in your name, or is it jointly owned?
User: It is solely in my name.
Assistant: Great. Are the original property documents available for verification?
User: Yes, I have all the original papers with me.
Assistant: Approximately how much loan amount are you looking for?
User: I need around forty-five lakh rupees.
Assistant: Thank you for sharing that. Are you salaried or self-employed?
User: I am salaried.
Assistant: And do you receive your income directly into your bank account, or is it mainly in cash?
User: My salary comes directly into my bank.
Assistant: Could you share an approximate current market value of your property? Even an approximate idea would be helpful.
User: Roughly around one point two crores.
Assistant: For how many years would you prefer to take the loan?
User: I would like to take it for ten years.
Assistant: Thank you for sharing those details. Based on what you've told me, your profile appears to meet the initial eligibility criteria for this offer. Our senior loan expert will connect with you shortly to discuss the applicable interest rate and the next steps. Have a good day!
User: Thank you.
Assistant: You're welcome! Take care.

Test 2: English – Agricultural Property Disqualification
Transcript:
Assistant: Hello, am I speaking with Inaam Ali?
User: Yes, speaking.
Assistant: Hi Inaam Ali, I'm Vijay calling from Aangan Capital. Is this a good time to speak?
User: Yes, it is a good time to speak.
Assistant: I'm calling to let you know that you have a pre-approved Loan Against Property offer of up to seventy-five lakh rupees from Aangan Capital. I'd just like to ask you a few basic questions to check your initial eligibility. Would you be interested?
User: Yes, I am interested.
Assistant: Could you tell me what type of property you own? Is it residential, commercial, industrial or agricultural?
User: Actually, it's agricultural farmland.
Assistant: Thank you for clarifying. Unfortunately, this particular offer doesn't cover agricultural properties. I appreciate your time, Inaam Ali ji. Have a good day!
User: Okay.
Assistant: Thank you again for your time. Take care!

Test 3: English – Existing Loan Transfer / EMI Reduction
Transcript:
Assistant: Hello, am I speaking with Inaam Ali?
User: Yes, speaking.
Assistant: Hi Inaam Ali, I'm Vijay calling from Aangan Capital. Is this a good time to speak?
User: Yes, it is a good time to speak.
Assistant: I'm calling to let you know that you have a pre-approved Loan Against Property offer of up to seventy-five lakh rupees from Aangan Capital. I'd just like to ask you a few basic questions to check your initial eligibility. Would you be interested?
User: Yes, I am interested.
Assistant: Could you tell me what type of property you own? Is it residential, commercial, industrial or agricultural?
User: It is an industrial property, but I already have an ongoing loan on this property and I'm looking to transfer it to reduce my current EMI.
Assistant: Understood. In that case, our loan-transfer specialist would be the right person to help you. They'll be able to discuss the available options with you. Thank you for your time. Have a good day!

Test 4: English – Busy Customer / Callback Request
Transcript:
Assistant: Hello, am I speaking with Inaam Ali?
User: Yes, speaking.
Assistant: Hi Inaam Ali, I'm Vijay calling from Aangan Capital. Is this a good time to speak?
User: Sorry, I am busy right now. Can you call me back tomorrow at five PM?
Assistant: No problem at all. Just to confirm, you would like us to call you back tomorrow at 5 PM, correct?
User: Yes.
Assistant: Thank you, Inaam Ali ji. We will call you back tomorrow at 5 PM. Have a good day!

Test 5: Hindi – Female Voice Happy Path
Transcript:
Assistant: Namaste, kya meri baat Inaam Ali ji se ho rahi hai?
User: जी
Assistant: Namaste Inaam Ali ji, main Priya bol rahi hoon Aangan Capital se. Kya abhi aapse do minute baat ho sakti hai?
User: हां बताइए
Assistant: Actually ji, Aangan Capital ki taraf se aapke liye 75 lakh rupaye tak ka pre-approved Loan Against Property offer available hai. Bas aapse kuch basic details poochni thi, taaki initial eligibility check kar sakoon. Kya aap interested hain?
User: ठीक है eligibility check कर लेते हैं
Assistant: Achha ji, sabse pehle bataiye, aapki property kis type ki hai? Kya woh residential, commercial, industrial ya agricultural hai?
User: मेरा residential flat है
Assistant: Bilkul ji, residential property eligible hai. Kya yeh property sirf aapke naam par hai, ya jointly owned hai?
User: यह property सिर्फ़ मेरे नाम पर है
Assistant: Theek hai ji. Kya aapke paas is property ke original documents verification ke liye available hain?
User: हां सारे original documents मेरे पास हैं
Assistant: Achha ji, yeh jaankari achhi hai. Ab bataiye, aapko kitne rupaye tak ka loan chahiye? Maximum hamara offer pachattar lakh rupaye tak ka hai.
User: मुझे लगभग पैंतालीस लाख रुपए का loan चाहिए
Assistant: Achha ji, pentaalees lakh rupaye ka loan chahiye aapko. Samajh gayi. Aap salaried hain ya self-employed?
User: मैं salaried हूं
Assistant: Achha ji. Aur aapki income bank account mein aati hai ya cash mein milti hai?
User: मेरी salary सीधा bank account में आती है
Assistant: Achha ji, yeh toh bahut achha hai. Ab aap apni property ka approximate current market value bata sakte hain? Agar exact pata na ho toh ek andaza bhi chalega.
User: लगभग एक करोड़ बीस लाख के पास होगी
Assistant: Theek hai ji, aapki property ki market value lagbhag ek crore bees lakh rupaye ke aas-paas hai. Ab aap kitne saal ke liye loan lena pasand karengi? Hamara offer teen se pandrah saal ke beech hai.
User: मैं दस साल के लिए loan लेना चाहूंगा
Assistant: Ji, aapne bataya ki aap das saal ke liye loan lena chahte hain. Yeh tenure hamare offer ke andar hai.
Thank you ji, aapne saari details share ki. Aapki batayi hui information ke basis par aapka profile initial eligibility criteria meet karta hua lag raha hai. Hamare senior loan expert aapse baat karenge aur aapko interest rate aur aage ki process samjhayenge.
Aapka din shubh ho.

Test 6: Hindi – Male Voice, Out-of-Order Answers
Transcript:
Assistant: Namaste, kya meri baat Inaam Ali ji se ho rahi hai?
User: जी
Assistant: Namaste Inaam Ali ji, main Vijay bol raha hoon Aangan Capital se. Kya abhi aapse do minute baat ho sakti hai?
User: हां बताइए
Assistant: Actually ji, Aangan Capital ki taraf se aapke liye 75 lakh rupaye tak ka pre-approved Loan Against Property offer available hai. Bas aapse kuch basic details poochni thi, taaki initial eligibility check kar sakoon. Kya aap interested hain?
User: जी
Assistant: Achha ji, aapki property residential hai, commercial hai, industrial hai ya agricultural?
User: मेरी एक commercial shop है मेरे ही नाम पर है और मुझे तीस लाख का loan चाहिए
Assistant: Achha ji, toh aapki property commercial hai aur aapko tees lakh rupaye ka loan chahiye. Kya aapke paas original property documents verification ke liye available hain?
User: जी मेरे पास original documents available हैं
Assistant: Achha ji, aap salaried hain ya self-employed?
User: मैं salaried हूं
Assistant: Aur aapki income bank account mein aati hai ya cash mein milti hai?
User: मेरी salary सीधा bank account में आती है
Assistant: Achha ji, aapke property ki approximate market value kya hai? Agar aapko exact pata na ho toh ek andaza bhi chalega.
User: लगभग एक करोड़ बीस लाख के आसपास होगी
Assistant: Achha ji, aapko loan kitne saalon ke liye chahiye? Hamara offer 3 se 15 saal ke beech tenure ke liye available hai.
User: दस साल के लिए loan चाहिए मुझे
Assistant: Thank you ji, aapne saari details share ki. Aapki batayi hui information ke basis par aapka profile initial eligibility criteria meet karta hua lag raha hai. Hamare senior loan expert aapse baat karenge aur aapko interest rate aur aage ki process samjhayenge. Aapka din shubh rahe.

