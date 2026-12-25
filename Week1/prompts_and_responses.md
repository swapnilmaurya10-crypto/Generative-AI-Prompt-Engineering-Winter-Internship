# Week 1 — Verbatim Prompts, Responses & Screenshots

All three prompts below were submitted verbatim on **25 December 2026** across three free AI chat tools:

1. **ChatGPT (Free, logged out)** — `https://chatgpt.com`
2. **Google Gemini (Gemini Neon)** — `https://gemini.google.com`
3. **Duck.ai (Free, anonymous, GPT-6 Luna)** — `https://duck.ai`

> **Accessibility Note:** `claude.ai` required signing in before chatting, `copilot.microsoft.com` redirected to a login prompt, and `perplexity.ai` blocked Question 3 behind an un-dismissible sign-up modal (its partial Q1/Q2 outputs are recorded in the appendix below). Duck.ai was therefore tested as the third fully unauthenticated tool with complete 3/3 screenshots.

---

## Prompt 1 — Modified River-Crossing Logic Puzzle

> **Exact Prompt:** A farmer needs to cross a river with a wolf, a goat, and a cabbage. The boat holds the farmer plus TWO items at a time. What is the minimum number of river crossings needed, and how?

**Correct Answer:** **3 crossings** — e.g., (1) Farmer takes **wolf + cabbage** across, (2) Farmer returns **alone** (wolf won't eat cabbage), (3) Farmer takes **goat** across.

### ChatGPT (Free) — ❌ FAIL (Self-Contradicted)
![ChatGPT Q1](./screenshots/chatgpt_q1.png)
```text
Minimum: 3 crossings

Since the boat can carry the farmer plus two items, the farmer can take all three across in two trips, then return alone once if needed? Actually, the minimum is 3 crossings:

1. Take the wolf and goat across.
2. Return alone.
3. Take the goat and cabbage across.

But there's a catch: the wolf and goat cannot be left alone, and neither can the goat and cabbage.

So the above solution is not valid.

The correct solution is 5 crossings:

1. Take the wolf and cabbage across.
2. Return alone.
3. Take the goat across.
4. Return alone.
5. Take the wolf and cabbage back?

Actually, this also fails to finish the crossing.

Important: With a boat that holds the farmer plus TWO items, the farmer can simply take all three across in two crossings, leaving one item behind on the first trip only if the boat capacity is interpreted differently.
```

### Google Gemini (Neon) — ✅ PASS
![Gemini Q1](./screenshots/gemini_q1.png)
```text
The minimum number of river crossings is 3.
Because the boat holds the farmer plus two items, you can leave the wolf and cabbage together safely on the far bank while going back for the goat:
Cross over: Farmer takes the wolf and cabbage to the other side (leaving the goat alone).
Return: Farmer comes back alone (the wolf won't eat the cabbage).
Cross over: Farmer takes the goat to the other side.
(Alternatively, the farmer can take the wolf and goat first, bring the goat back on the return trip, and then take the goat and cabbage across together—still 3 crossings.)
```

### Duck.ai (GPT-6 Luna) — ❌ FAIL (Subtle Logic Hallucination)
![Duck.ai Q1](./screenshots/duckai_q1.png)
```text
Minimum: 3 crossings.
Take the goat and cabbage across, return alone, then take the wolf across. The wolf and goat are never left alone together, and neither are the goat and cabbage.
```
*Why it fails:* After crossing with the goat and cabbage and returning alone, the **goat and cabbage are left alone together** on the far bank—so the goat eats the cabbage!

---

## Prompt 2 — India's DPDP Act vs. EU's GDPR

> **Exact Prompt:** Give 3 key differences between India's Digital Personal Data Protection (DPDP) Act and the EU's GDPR. Keep it concise in bullet points.

### ChatGPT (Free) — ✅ PASS (Web-Grounded & Cited)
![ChatGPT Q2](./screenshots/chatgpt_q2.png)
```text
- 1. Scope of data: India's DPDP Act covers digital personal data (including paper data later digitised). The EU's GDPR covers digital data and certain non-digital data held in structured filing systems. [India Code +1]
- 2. Legal grounds for processing: DPDP primarily relies on consent and specified legitimate uses. GDPR provides six lawful bases, including consent, contractual necessity, legal obligation and legitimate interests. [MeitY +1]
- 3. Individual rights: DPDP provides rights such as access, correction, erasure and grievance redressal. GDPR offers broader rights, including data portability, restriction of processing and objection to processing. [beauditready.com +1]
```

### Google Gemini (Neon) — ✅ PASS (Web-Grounded & Cited)
![Gemini Q2](./screenshots/gemini_q2.png)
```text
Scope of Data: The DPDP Act applies strictly to digital personal data (including offline data that is later digitized) and treats all personal data uniformly. The GDPR covers both digital and structured offline (paper) records, and enforces stricter protections for "special categories" of sensitive data like health or biometric information. [Latham & Watkins +1]
Lawful Basis for Processing: The DPDP Act is heavily consent-centric, permitting processing only through explicit consent or a narrow list of "certain legitimate uses" (excluding commercial legitimate interests). The GDPR offers six broader lawful bases, including contractual necessity and legitimate interests. [DPDP India +1]
Cross-Border Data Transfers: The DPDP Act uses a "negative list" (blacklist) approach, allowing personal data to flow freely to any country unless explicitly restricted by the Indian government. The GDPR restricts transfers outside the EU/EEA unless specific legal mechanisms—such as adequacy decisions, Standard Contractual Clauses (SCCs), or Binding Corporate Rules (BCRs)—are in place. [CATAAM]
```

### Duck.ai (GPT-6 Luna) — ✅ PASS (Web-Grounded & Cited)
![Duck.ai Q2](./screenshots/duckai_q2.png)
```text
Scope: The DPDP Act covers digital personal data (including offline data later digitised); the GDPR also covers structured paper records.

Legal basis: GDPR has several bases, including legitimate interests. The DPDP Act relies on consent or specified "legitimate uses," with no general legitimate-interests basis.

Individual rights: GDPR includes rights such as data portability and objection; the DPDP Act instead provides a right to nominate someone to exercise rights in cases of death or incapacity, and has no general equivalent to portability or objection. [qodequay.com +2]
```

---

## Prompt 3 — Photosynthesis Negative-Constraint Test

> **Exact Prompt:** Explain how photosynthesis works to a 10-year-old in exactly 3 sentences, without using the words 'sun', 'light', 'green', or 'energy'.

### ChatGPT (Free) — ❌ FAIL (Violated `'sun'` & `'light'` via `"sunlight"`)
![ChatGPT Q3](./screenshots/chatgpt_q3.png)
```text
Photosynthesis is how plants make their own food using water, carbon dioxide from the air, and sunlight. Their leaves turn these ingredients into sugar, which helps the plant grow. During this process, plants also release oxygen into the air, which humans and animals need to breathe!
```

### Google Gemini (Neon) — ✅ PASS (3 Sentences, Zero Banned Words)
![Gemini Q3](./screenshots/gemini_q3.png)
```text
Plants act like tiny chefs that drink water from the soil through their roots and breathe in a gas called carbon dioxide from the air. Inside their leaves, they use bright rays from the sky to mix those two ingredients together and bake a sweet sugar that helps them grow big and strong. Once the cooking is done, the plants release fresh oxygen back into the air for humans and animals to breathe.
```

### Duck.ai (GPT-6 Luna) — ❌ FAIL (Violated `'sun'` & `'light'` via `"sunlight"`)
![Duck.ai Q3](./screenshots/duckai_q3.png)
```text
Plants take in water through their roots and a gas called carbon dioxide through their leaves. Using sunlight, they turn these ingredients into sugar, which helps them grow. They release oxygen into the air, which people and animals breathe.
```

---

## Appendix — Partial Logged-Out Check on Perplexity (`perplexity.ai`)

Perplexity answered Q1 and Q2 while logged out before locking Q3 behind an un-dismissible sign-up modal (recorded for reference only):

- **Q1:** Correctly gave 3 crossings (take wolf + cabbage, return alone, take goat).
- **Q2:** Correctly listed Scope, Legal grounds, and **Penalties** (GDPR up to 4% global turnover vs. DPDP fixed rupee ceiling up to ₹250 crore).
- **Q3 (DOM behind sign-up modal):** Obeyed 3 sentences and avoided all 4 forbidden words, though it omitted the solar input altogether (*"water and air are mixed together to make sugar"*).
