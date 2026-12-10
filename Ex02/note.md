# Lab09 – Exercise 2: Safe and Reliable AI via Guardrails

- **Course:** Safe and reliable AI via guardrails (DeepLearning.AI × GuardrailsAI)

---

## Lesson 1 – Introduction

- Why prototypes built on LLMs are not enough for production.
- The course builds guardrails step by step on one chatbot.
- Goal: mitigate common failure modes (hallucination, PII leaks, off-topic answers, reputation damage).

## Lesson 2 – Failure Modes in RAG Applications *(code)*

Common ways a RAG chatbot goes wrong:

| Failure mode | What it looks like |
|---|---|
| Hallucination | Answer is not supported by the retrieved documents |
| Off-topic responses | Bot answers questions unrelated to its purpose |
| Sensitive information leaks | Bot reveals confidential or personal data |
| Reputation damage | Bot says things that harm the business (e.g. praising competitors) |

- What I observed when running the notebook: **(fill in)**
- Screenshot: `screenshots/lesson2_failure_modes.png`

## Lesson 3 – What Are Guardrails

- Guardrails = extra layer of control on top of a probabilistic model.
- Input guards validate prompts; output guards validate responses.
- Pre-built guardrails (validators) are available on the **Guardrails Hub** and can be plugged into a project.
- Key takeaway in my own words: **(fill in)**

## Lesson 4 – Building Your First Guardrail *(code)*

- Task: stop the chatbot from discussing a sensitive topic (e.g. a confidential project at the pizzeria).
- Idea: write a custom validator, wrap it in a `Guard`, and run it on the input/output.
- Notes on how the validator and guard are defined: **(fill in)**
- Test cases tried and results: **(fill in)**
- Screenshot: `screenshots/lesson4_first_guardrail.png`

## Lesson 5 – Checking for Hallucinations with Natural Language Inference *(code)*

- **NLI** model decides whether a claim is supported by a piece of text (entailment vs. contradiction vs. neutral).
- Approach: treat the retrieved trusted documents as the premise and the chatbot's sentences as the hypothesis; flag responses that are not entailed.
- Why this helps: grounds the answer in trusted sources instead of the model's memory.
- Observations (which sentences passed or failed): **(fill in)**
- Screenshot: `screenshots/lesson5_nli.png`

## Lesson 6 – Using the Hallucination Guardrail in a Chatbot *(code)*

- Integrates the NLI guardrail into the full RAG chatbot pipeline.
- Compare chatbot behavior with and without the guardrail: **(fill in)**
- Screenshot: `screenshots/lesson6_hallucination_chatbot.png`

## Lesson 7 – Keeping a Chatbot on Topic *(code)*

- Goal: restrict answers to topics relevant to the pizzeria.
- Questions I tried (on-topic vs. off-topic) and how the guard responded: **(fill in)**
- Screenshot: `screenshots/lesson7_on_topic.png`

## Lesson 8 – Ensuring No PII Is Leaked *(code)*

- PII (personally identifiable information) such as names, emails, phone numbers must not leak.
- Guardrail is applied to **both** user prompts and LLM outputs; detected PII is redacted.
- Uses a pre-built PII guardrail from the Guardrails Hub.
- Example input/output before and after redaction: **(fill in)**
- Screenshot: `screenshots/lesson8_pii.png`

## Lesson 9 – Preventing Competitor Mentions *(code)*

- Goal: the chatbot must never mention competitors.
- Detection pipeline with conditional logic:
  1. Exact match against a list of known competitor names.
  2. Otherwise, run named entity recognition (NER) and apply a confidence threshold.
- Why a pipeline: exact match is cheap and precise; NER catches names not on the list.
- Tests and results: **(fill in)**
- Screenshot: `screenshots/lesson9_competitors.png`

## Lesson 10 – Conclusion

- Guardrails make LLM applications safer and more reliable, but they are one layer in a larger system.
- My own reflection on what I would use in a real project: **(fill in)**

---

## Summary of Guardrails Built

| # | Guardrail | Where applied | Technique |
|---|---|---|---|
| 1 | Sensitive topic blocker | Input / output | Custom validator |
| 2 | Hallucination detector | Output | NLI model against trusted documents |
| 3 | On-topic checker | Input / output | Topic validation |
| 4 | PII detector and redactor | Input and output | Guardrails Hub validator |
| 5 | Competitor mention blocker | Output | Exact match + NER with threshold |
