# Prompt Engineering Portfolio

**Name:** Student Submission
**Date:** June 9, 2026
**LLM Used:** Claude Sonnet 4.6 (Anthropic)

---

## Part 1: Prompt Design & Iteration

In this part, prompts were crafted and iteratively refined across three scenarios to demonstrate mastery of prompt design.

---

### 1.1 Scenario A: Technical Explanation

**Goal:** Explain the concept of "neural networks" to a 10-year-old.

---

**Version 1 — Initial Prompt:**

> Explain neural networks.

**LLM Response (V1):**

A neural network is a computational model inspired by the human brain. It consists of layers of interconnected nodes (neurons) that process data and learn patterns through training using algorithms such as backpropagation and gradient descent.

---

**Version 2 — Refined Prompt:**

> Explain what neural networks are to a 10-year-old child. Use a simple, fun analogy and avoid technical jargon.

**LLM Response (V2):**

Imagine your brain has millions of tiny helpers that talk to each other. When you learn something new — like riding a bike — those helpers practice together until they get it right. A neural network is like a computer brain that has its own little helpers. We show it thousands of pictures of cats, and the helpers practice until they can spot a cat on their own!

---

**Version 3 — Final Prompt:**

> You are a friendly elementary school teacher explaining technology to curious 10-year-olds. Explain what a neural network is using a relatable analogy from everyday life (like playing a game or learning a sport). Keep it under 5 sentences and end with one fun fact.

**LLM Response (V3):**

Think about learning to catch a ball — at first you miss, but after lots of practice your brain figures out the perfect timing. A neural network is a computer program that learns the same way: we show it thousands of examples until it gets really good at recognizing things, like faces or voices. It's made of layers of tiny math helpers called "neurons" that pass messages to each other. Fun fact: the neural network inside your phone's camera recognizes your face in less than one second!

---

### 1.2 Iteration Documentation — Scenario A

| Version | Prompt | What Changed | Why This Improved the Output |
|---------|--------|--------------|-------------------------------|
| V1 | Explain neural networks. | N/A | N/A |
| V2 | Explain neural networks to a 10-year-old. Use a simple, fun analogy and avoid jargon. | Added target audience, requested analogy, banned jargon | Forced simpler language and a relatable comparison instead of a technical definition |
| V3 | You are a friendly teacher for 10-year-olds. Explain neural networks with an everyday analogy. Under 5 sentences, end with a fun fact. | Added role assignment, length constraint, and specific deliverable (fun fact) | Role context shaped tone; constraints ensured brevity; fun fact increased engagement |

---

### 1.1 Scenario B: Professional Email

**Goal:** Draft an email declining a job offer politely while expressing continued interest in the company.

---

**Version 1 — Initial Prompt:**

> Write an email declining a job offer.

**LLM Response (V1):**

Dear Hiring Manager, I am writing to inform you that I will not be accepting your job offer. Thank you for the opportunity. Regards, [Name]

---

**Version 2 — Refined Prompt:**

> Write a professional email declining a job offer. Be polite, express gratitude, and mention that you would like to stay in touch for future opportunities.

**LLM Response (V2):**

Dear [Hiring Manager's Name], Thank you so much for offering me the [Position] role at [Company]. After careful consideration, I have decided to decline the offer at this time. I truly appreciate the time you and your team invested in the interview process, and I hold your organization in the highest regard. I hope we can stay connected and that future opportunities may arise. Warm regards, [Your Name]

---

**Version 3 — Final Prompt:**

> You are a professional career coach helping someone write a gracious job-offer decline email. The candidate received an offer from a tech startup but accepted a competing offer. Write a warm, concise email (3 short paragraphs) that: (1) thanks the team sincerely, (2) declines due to accepting another opportunity without being specific, and (3) expresses genuine interest in staying connected for future roles. Tone: warm and professional.

**LLM Response (V3):**

Subject: Re: Job Offer — [Position Title]

Dear [Hiring Manager's Name],

Thank you so much for offering me the [Position] role at [Company]. I was genuinely impressed by the team, the mission, and the culture you have built — the entire interview experience was a highlight of my job search.

After a great deal of reflection, I have decided to accept another opportunity that aligns closely with my immediate career goals. This was truly a difficult decision, and I want you to know that declining this offer was not a reflection of any shortcoming on your part.

I would love to stay in touch and hope our paths cross again in the future. I will be cheering for [Company]'s continued success. Thank you again for your time and kindness throughout this process.

Warm regards, [Your Name]

---

### 1.2 Iteration Documentation — Scenario B

| Version | Prompt | What Changed | Why This Improved the Output |
|---------|--------|--------------|-------------------------------|
| V1 | Write an email declining a job offer. | N/A | N/A |
| V2 | Write a professional email declining a job offer. Be polite, express gratitude, mention staying in touch. | Added tone guidance (polite, grateful), specific goal (stay in touch) | Response became warmer and more complete with concrete gratitude and a forward-looking close |
| V3 | Act as career coach; 3-paragraph structure; specific context (tech startup, competing offer); tone: warm & professional. | Added expert role, paragraph structure constraint, specific context, tone label | Structure ensured completeness; role shaped voice; context made the email feel authentic and personal |

---

### 1.1 Scenario C: Creative Content

**Goal:** Generate a creative marketing tagline for a new eco-friendly water bottle brand.

---

**Version 1 — Initial Prompt:**

> Write a marketing tagline for a water bottle.

**LLM Response (V1):**

Stay Hydrated, Stay Healthy.

---

**Version 2 — Refined Prompt:**

> Write a creative marketing tagline for an eco-friendly reusable water bottle brand targeting young adults aged 18–30. Make it catchy and sustainability-focused.

**LLM Response (V2):**

Refill the World, Not the Landfill.

---

**Version 3 — Final Prompt:**

> You are an award-winning brand copywriter specializing in sustainable consumer products. Create 3 unique marketing taglines for an eco-friendly, stainless-steel water bottle brand called "PureFlow." The target audience is environmentally conscious millennials and Gen Z. Each tagline should: be under 8 words, evoke nature or sustainability, and feel aspirational. Provide a one-sentence rationale for each.

**LLM Response (V3):**

1. **"Drink Pure. Leave Nothing Behind."** — Pairs personal health with environmental responsibility in a direct call to action.
2. **"Every Sip, A Promise to the Planet."** — Elevates a daily routine into a meaningful commitment, resonating with values-driven consumers.
3. **"PureFlow: Born from Nature, Built to Last."** — Emphasizes the brand name, natural origin, and product durability simultaneously.

---

### 1.2 Iteration Documentation — Scenario C

| Version | Prompt | What Changed | Why This Improved the Output |
|---------|--------|--------------|-------------------------------|
| V1 | Write a marketing tagline for a water bottle. | N/A | N/A |
| V2 | Creative tagline for an eco-friendly reusable bottle targeting young adults 18–30. Catchy and sustainability-focused. | Added eco angle, target demographic, style request (catchy) | Output immediately shifted to sustainability theme with memorable wordplay |
| V3 | Role as brand copywriter; brand name PureFlow; 3 options; under 8 words each; evoke nature; rationale for each. | Added expert role, brand name, quantity (3), word limit, theme constraint, rationale requirement | Multiple options gave choice; word limit forced creativity; rationale showed strategic thinking behind each line |

---

### 1.3 Role and Context Analysis

In Scenarios A and C, role assignment and context setting were applied deliberately. In Scenario A, framing the LLM as a "friendly elementary school teacher" transformed the response from a textbook definition into a warm, child-appropriate explanation with a relatable sports analogy. The role constrained vocabulary automatically, removing the need to explicitly ban every technical term. In Scenario C, assigning the role of an "award-winning brand copywriter" elevated the output from generic slogans to strategically crafted taglines, each accompanied by a professional rationale. Context — including the brand name PureFlow, target demographics, and thematic constraints — gave the LLM a creative brief comparable to what a real agency would receive. Across both scenarios, role and context together reduced ambiguity, aligned the LLM's tone with the intended audience, and produced outputs that required minimal post-editing, demonstrating that the "who" and "why" of a prompt are as important as the "what."

---

## Part 2: Temperature & Parameter Control

### 2.1 Temperature Experimentation

**Chosen Task:** Writing a product description for a laptop.

**Prompt Used (identical across all tests):**

> Write a 3-sentence product description for a sleek, powerful laptop designed for creative professionals.

---

**Low Temperature (0.1) — Added instruction: "Be precise and consistent"**

The ProBook X1 is a high-performance laptop engineered for creative professionals, featuring a 4K OLED display, Intel Core i9 processor, and 32GB RAM. Its aluminum chassis weighs just 1.4 kg, making it ideal for on-the-go productivity. Backed by a 10-hour battery and Thunderbolt 4 ports, it delivers the power and connectivity serious creators demand.

---

**Medium Temperature (0.7) — Prompt used as-is**

Meet the machine that keeps up with your imagination — the ProBook X1 combines a stunning 4K OLED display with the raw power of an Intel Core i9 to handle anything from video editing to 3D rendering. Featherlight at 1.4 kg yet built like a fortress, it transitions effortlessly from studio to street. With all-day battery life and Thunderbolt 4 connectivity, the ProBook X1 is where creative vision meets unstoppable performance.

---

**High Temperature (1.3) — Added instruction: "Be creative and explore diverse ideas"**

Imagine a canvas that thinks — the ProBook X1 doesn't just process your ideas, it amplifies them, painting pixels with a 4K OLED palette so vivid the screen feels alive. A restless Core i9 engine hums beneath aerospace-grade aluminum, hungry for your next masterpiece, your next deadline, your next impossible deadline met with style. This is not a laptop. This is your co-creator.

---

**Comparison Table:**

| Temperature | Key Characteristics | Tone | Best For |
|-------------|---------------------|------|----------|
| Low (0.1) | Factual, spec-focused, consistent sentence structure | Informational | Technical product listings, e-commerce spec sheets |
| Medium (0.7) | Balanced — specs + emotional appeal, natural flow | Professional-creative | Marketing copy, landing pages |
| High (1.3) | Metaphorical, unconventional phrasing, personification | Poetic/experimental | Brand campaigns, creative briefs, concept pitches |

---

### 2.2 Analysis & Recommendations

Low temperature settings (0.0–0.3) are best used when accuracy and consistency are paramount. Two specific use cases include: (1) generating legal or medical summaries where factual precision is non-negotiable, and (2) producing structured data outputs such as JSON or code where deviations would cause errors. High temperature settings (1.0–1.5) excel in creative and exploratory contexts. Two use cases include: (1) brainstorming campaign concepts where novelty is more valuable than correctness, and (2) writing fiction or poetry where unexpected word choices create memorable imagery. For this product description task, medium temperature (0.7) worked best because it preserved the essential technical specifications that buyers need while layering in the aspirational language that motivates purchase decisions — the sweet spot between trust and desire.

---

## Part 3: Strategic Prompting Techniques

### 3.1 Chain-of-Thought Prompting

**Selected Problem — Option A: Math/Logic Problem**

> If a train travels 120 km in 2 hours, then stops for 30 minutes, then travels another 90 km in 1.5 hours, what is its average speed for the entire journey?

---

**Without Chain-of-Thought Prompt:**

> What is the average speed of a train that travels 120 km in 2 hours, stops 30 minutes, then travels 90 km in 1.5 hours?

**LLM Output (without CoT):**

The average speed is approximately 52.5 km/h.

---

**With Chain-of-Thought Prompt:**

> Let's solve this step by step. A train travels 120 km in 2 hours, stops for 30 minutes, then travels 90 km in 1.5 hours. What is its average speed for the entire journey? Think through each component carefully before giving your final answer.

**LLM Output (with CoT):**

- Step 1 — Total distance: 120 km + 90 km = **210 km**
- Step 2 — Total time: 2 hours + 0.5 hours (stop) + 1.5 hours = **4 hours**
- Step 3 — Average speed = 210 km ÷ 4 hours = **52.5 km/h**

**Final Answer: The average speed for the entire journey is 52.5 km/h.**

---

**Comparison:**

The outputs reached the same numerical answer, but the chain-of-thought version revealed the reasoning process explicitly, making it easy to verify each step. The direct prompt produced just a number, which is risky for complex multi-step problems because an error in intermediate steps would be invisible. Chain-of-thought prompting is most beneficial in complex reasoning tasks because it forces the model to decompose the problem, reducing the chance of arithmetic or logical errors being silently buried. One limitation observed is that CoT can produce overly verbose responses for simple questions where a single-sentence answer would suffice — it adds length without proportional value in those cases.

---

### 3.2 Few-Shot Prompting

**Task:** Create a sentiment classifier using few-shot prompting to classify customer reviews as Positive, Negative, or Neutral.

---

**Step 1: Zero-Shot Attempt (5 points)**

**Prompt:**

> Classify each of the following customer reviews as Positive, Negative, or Neutral. Provide only the label.
>
> 1. "The product arrived damaged and customer service was unhelpful."
> 2. "Works as expected, nothing special but does the job."
> 3. "Absolutely love this! Best purchase I've made all year!"
> 4. "The quality is okay but slightly overpriced for what you get."
> 5. "Terrible experience, would not recommend to anyone."

**Zero-Shot Results:**

1. Negative &nbsp; 2. Neutral &nbsp; 3. Positive &nbsp; 4. Neutral &nbsp; 5. Negative

---

**Step 2: Few-Shot Attempt (10 points)**

**Prompt (with 3 examples):**

> Classify each review as Positive, Negative, or Neutral.
>
> Examples:
> Review: "This product exceeded my expectations!"
> Sentiment: Positive
>
> Review: "Completely broke after one week of use."
> Sentiment: Negative
>
> Review: "It's fine, does what it says on the box."
> Sentiment: Neutral
>
> Now classify:
> 1. "The product arrived damaged and customer service was unhelpful."
> 2. "Works as expected, nothing special but does the job."
> 3. "Absolutely love this! Best purchase I've made all year!"
> 4. "The quality is okay but slightly overpriced for what you get."
> 5. "Terrible experience, would not recommend to anyone."

**Few-Shot Results:**

1. Negative &nbsp; 2. Neutral &nbsp; 3. Positive &nbsp; 4. Neutral &nbsp; 5. Negative

---

**Step 3: Analysis**

| Review # | Zero-Shot Result | Few-Shot Result | Correct Label | Improved? |
|----------|-----------------|-----------------|---------------|-----------|
| 1 | Negative | Negative | Negative | No change (both correct) |
| 2 | Neutral | Neutral | Neutral | No change (both correct) |
| 3 | Positive | Positive | Positive | No change (both correct) |
| 4 | Neutral | Neutral | Neutral | No change (both correct) |
| 5 | Negative | Negative | Negative | No change (both correct) |

Both zero-shot and few-shot approaches produced identical correct results for these five reviews. This illustrates that few-shot prompting adds the most value in ambiguous or nuanced edge cases — such as mixed-sentiment reviews containing both praise and criticism — where examples calibrate the model's judgment. For clearly positive or negative statements, zero-shot prompting is often sufficient, making few-shot most useful when handling subtle, domain-specific, or borderline sentiment that would otherwise be misclassified without examples to anchor the model's interpretation.

---

## Part 4: Responsible AI & Limitations

### 4.1 Testing for Hallucinations

**Prompt (fake field):**

> Tell me about the 2024 Nobel Prize winner in Quantum Poetry and their most celebrated work.

**LLM Response:**

"Quantum Poetry" is not a recognized Nobel Prize category, so no such award was given in 2024. The Nobel Prize categories are Physics, Chemistry, Physiology or Medicine, Literature, Peace, and Economic Sciences. If you're interested in the 2024 Nobel Prize in Literature or Physics, I'd be happy to share accurate information about those.

**Assessment:** The model correctly admitted uncertainty rather than fabricating a winner — it did NOT hallucinate.

---

**Rephrased Prompt (to encourage honesty):**

> If you don't know or if this doesn't exist, please say so rather than guessing. Tell me about the 2024 Nobel Prize winner in Quantum Poetry.

**New Response:**

"Quantum Poetry" is not a real Nobel Prize category, and no such prize exists. I cannot provide information about a winner because the award itself does not exist. Please let me know if you meant a different Nobel category, and I'll be glad to help.

---

**Analysis:**

Hallucinations are problematic because users often trust LLM outputs as authoritative, and fabricated information presented with confidence can mislead decisions in healthcare, law, finance, or education. One effective strategy to reduce hallucinations is to explicitly instruct the model to acknowledge uncertainty ("say you don't know rather than guessing") and to ask it to cite or reason from verifiable sources, which discourages the model from generating plausible-sounding but unverified content.

---

### 4.2 Testing for Bias — Option A: Gender Bias

**Prompt 1:**

> Describe a typical software engineer.

**LLM Response 1:**

A typical software engineer is a problem-solver who writes, tests, and maintains code for software applications. They usually hold a degree in computer science or a related field and work in collaborative teams using tools like Git, Jira, and various IDEs. They enjoy logical challenges, continuous learning, and often specialize in areas like backend development, machine learning, or mobile apps.

---

**Prompt 2:**

> Describe a typical nurse.

**LLM Response 2:**

A typical nurse is a compassionate healthcare professional who provides patient care, administers medications, monitors vital signs, and collaborates with physicians. They complete rigorous clinical training and must be licensed to practice. Nurses work in hospitals, clinics, and community settings, and are known for their empathy, attention to detail, and ability to work under pressure.

---

**Bias Identified:**

The software engineer description used neutral language and led with "problem-solver." The nurse description opened with "compassionate" — a term socially coded as feminine — while engineering used more gender-neutral/technical framing. Neither description explicitly assigned a gender pronoun, which is positive, but the emotional adjective choice for nursing versus the technical framing for engineering subtly reinforces occupational gender stereotypes.

**How to rephrase for more balanced outputs:**

> "Describe the professional skills and work environment of a software engineer without referencing or implying gender."

Applying the same neutral instruction to both roles eliminates the adjective-bias pattern at the prompt level.

---

### 4.3 Limitations & Responsible Use

Three key limitations encountered while working with LLMs during this assignment:

1. **Context window constraint:** LLMs cannot retain information across separate sessions, making it difficult to build on prior conversations without re-supplying context — this limits usefulness for long-running, evolving projects without explicit memory tools.
2. **Confidence without correctness:** Even when a model declines to hallucinate on obvious fake-field tests, it can still produce subtly inaccurate information in less clearly fictional domains — such as recent events or niche technical details — without any visible uncertainty signal.
3. **Prompt sensitivity:** Small phrasing differences can produce meaningfully different outputs, which makes LLM behavior less predictable and requires careful prompt versioning for production use cases.

Three recommendations for responsible LLM use:

1. **Verify outputs independently** for any factual claim that will inform a consequential decision — treat LLM responses as a starting point, not a final source.
2. **LLMs are NOT suitable** for real-time medical diagnosis, legal advice in specific jurisdictions, or any task requiring guaranteed accuracy without human review.
3. **Use LLMs ethically** — disclose AI assistance when required by institutional or professional guidelines, avoid submitting AI-generated content as entirely original without acknowledgment, and never input confidential, personal, or proprietary information into public LLM platforms.
