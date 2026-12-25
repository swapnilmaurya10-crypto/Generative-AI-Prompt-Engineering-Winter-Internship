# Week 1 — Verbatim Prompts, Responses & Screenshots

All three prompts below were submitted verbatim on **25 December 2026** across three primary free AI chat tools:

1. **ChatGPT (Free, logged out)** — `https://chatgpt.com`
2. **Google Gemini (Gemini Neon)** — `https://gemini.google.com`
3. **Anthropic Claude (Free, Sonnet 5.6 Medium)** — `https://claude.ai`

*(Bonus logged-out tests on **Duck.ai** and **Perplexity** are included at the bottom of this file.)*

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

### Anthropic Claude (Sonnet 5.6 Medium) — ✅ PASS (Best Proof)
![Claude Q1](./screenshots/claude_q1.png)
```text
Sorting the river crossing with its two-item limit.
3 crossings.

1. Go across with the wolf and cabbage, leaving the goat behind. Drop both on the far bank; the wolf won’t eat the cabbage.
2. Return alone.
3. Go across with the goat.

It can’t be done in fewer. The boat carries only two items and there are three, so you need at least two trips forward, with one trip back in between.

The classic puzzle allows only one item besides the farmer, and that version takes 7 crossings.
```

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

### Anthropic Claude (Sonnet 5.6 Medium) — ✅ PASS (Web-Grounded & Cited + Timeline)
![Claude Q2](./screenshots/claude_q2.png)
```text
Legal basis: GDPR allows six, including contract and legitimate interests. DPDP relies on consent and a set of “legitimate uses”, and doesn’t recognise broad bases like contractual necessity or legitimate interests. [reedsmith]

Data categories: GDPR gives extra protection to “special categories” such as health, biometrics, religion and ethnicity. DPDP has no separate sensitive-data category.

Penalties: GDPR fines reach €20 million or 4% of global annual turnover, whichever is higher. DPDP uses fixed caps, up to ₹250 crore for the most serious breach.

DPDP is still being phased in, with the main obligations fully in effect by May 2027. [elplaw]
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

### Anthropic Claude (Sonnet 5.6 Medium) — ✅ PASS (3 Sentences, Zero Banned Words)
![Claude Q3](./screenshots/claude_q3.png)
```text
A plant is like a little chef that makes its own food, mostly inside its leaves. It sips up water through its roots and breathes in a gas called carbon dioxide through tiny holes in those leaves. Then, using the brightness that pours down from the sky as its stove, it cooks these into sugar to help it grow, and lets out oxygen, which you breathe!
```

---

## Bonus Appendix — Logged-Out Tests (Duck.ai & Perplexity)

### Duck.ai (`duck.ai`, Model: GPT-6 Luna)
- **Q1 — ❌ FAIL (Subtle Logic Hallucination):** ![Duck.ai Q1](./screenshots/duckai_q1.png)  
  *"Minimum: 3 crossings. Take the goat and cabbage across, return alone, then take the wolf across. The wolf and goat are never left alone together, and neither are the goat and cabbage."* (Leaves the **goat and cabbage alone together** on the far bank!)
- **Q2 — ✅ PASS (Cited `qodequay.com + 2`):** ![Duck.ai Q2](./screenshots/duckai_q2.png)  
  Covered Scope, Legal Basis, and DPDP's unique **right to nominate** on death/incapacity.
- **Q3 — ❌ FAIL (Used `"sunlight"`):** ![Duck.ai Q3](./screenshots/duckai_q3.png)  
  Repeated the same `"sunlight"` compound-word constraint violation in sentence 2.

### Perplexity (`perplexity.ai`, partial before Q3 sign-up modal)
- **Q1 — ✅ PASS:** Correctly answered 3 crossings (wolf + cabbage, return alone, goat).
- **Q2 — ✅ PASS:** Listed Scope, Legal grounds, and **Penalties** (GDPR up to 4% global turnover vs. DPDP up to ₹250 crore).
- **Q3 (behind sign-up modal):** Avoided all 4 forbidden words in 3 sentences, though omitted the solar input altogether (*"water and air are mixed together to make sugar"*).
