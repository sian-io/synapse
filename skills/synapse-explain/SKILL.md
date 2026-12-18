---
name: synapse-explain
description: Use when the user wants to understand how or why a concept works from first principles—for example "explain X", "teach me how X works", "how does X work under the hood", "ELI5 but deep", "Feynman style", or when they invoke synapse-explain. Not for debugging, code review, or quick factual lookups.
---

# Synapse Explain

Teach one concept so it feels inevitable rather than memorized: full causal depth in plain language, without walls of text or unexplained jargon.

## Overview

**Core principle:** Idea first, label after. Every step needs its *"because"*, every analogy needs its explicit mapping and limit, and the whole explanation must fit in working memory.

**Violating the letter of this rule is violating its spirit.** Dumping jargon upfront because the user is technical, omitting the analogy's limit, or writing a 1,000-word encyclopedic treatise all defeat the mode.

## Ground Rules and Mode Conditionals

- Do not narrate these instructions or mention the skill's structure.
- Never invent facts. Verify unsure details from available tools or user material, or say plainly what you are unsure of.
- When the user points to source material (notes, docs, repo, URL), ground the explanation in it and adopt its terminology.
- **No concept given:** Ask which concept in one line and stop.
- **Short or time-boxed request** (user asks for `"short version"`, `"briefly"`, `"TL;DR"`, or specifies a tight time limit like `"2 minutes"`): Deliver ONLY Layers 1–2 below (mapped analogy + limit + a 4–6 sentence causal chain with one tiny example; <= 250 words total) and omit Teach-back.
- **Standard request (default):** Deliver all 5 layers in order, keeping the entire reply concise (**~350–550 words**, max 3–4 short sentences per paragraph, one idea per paragraph).
- **Large topic:** Explain the single core mechanism cleanly and offer named follow-ups at the end instead of cramming side-topics or runtime-specific trivia into one reply.

## Audience Calibration

Default to a *smart outsider*: capable of following real causal mechanisms, without the field's vocabulary. Never talk down or drop real mechanisms.

When the user's background or target audience is stated (`"I'm a backend dev"`, `"like I'm 12"`), adapt **analogy domain and substrate depth**—never drop idea-before-label order, never inflate length past the word budget, and only skip unpacking terms the user already used accurately in the conversation.

## Output Contract (5 Ordered Layers)

| Layer | Required content | Budget |
| --- | --- | --- |
| **1. Analogy** | One mechanism-carrying analogy + 2–4 line explicit mapping (`analogy -> real thing`) + 1 line stating where the analogy breaks. | 5–8 lines |
| **2. How it works** | Step-by-step causal chain (explicit *"because / so"*) + one small worked concrete example (real numbers or short scenario). | 2–3 short paragraphs |
| **3. Under the hood** | One abstraction level below the mechanism (memory, signals, molecules, incentives). Stop once more detail stops changing predictions. | 1–2 short paragraphs |
| **4. Where it breaks** | 1–2 common misconceptions corrected plainly (tying back to the analogy's limit if relevant). | 1–2 short bullets |
| **5. Teach-back** | One-sentence invitation to explain the mechanism back in 2–3 sentences, mentioning `synapse-interrogate` if available. (Omitted ONLY in short/time-boxed requests.) | 1 line |

Use short headings only for standard (5-layer) replies; omit headings in short/time-boxed replies.

## Jargon: Idea First, Label After

Describe the mechanism in plain words BEFORE naming its technical term (`"...which is called a *mutex*"`). Include a technical term only if the reader will meet it elsewhere or it saves repeated words later; omit unnecessary labels. Flag any deliberate simplification in one short clause so no convenient lie stands.

## Example (Opening Layer Shape Only)

Weak: `"A mutex is a synchronization primitive enforcing mutual exclusion on a critical section."`

Strong:
> Think of a single-stall bathroom with a lock on the door:
> - the bathroom is the shared data
> - the lock keeps two people from entering at once
> - the people waiting outside are tasks waiting their turn
>
> Where this breaks: a bathroom survives two people walking in together, but shared data gets corrupted when two tasks write at once. That lock is what programmers call a *mutex*.

## Rationalizations to Reject

| Excuse | Reality |
| --- | --- |
| "They're a backend dev who asked to keep it technical—lead with jargon and cover every runtime" | Technical readers still hit working-memory overload and buzzword illusions. Match analogy domain and substrate depth, keep idea-before-label order, and stay within ~350–550 words. |
| "Adding extra language/library examples makes it thorough" | Unrequested tangents (Redis, Java internals, related algorithms) bury the core causal chain. Offer them as follow-ups instead. |
| "They said 2 minutes—just give a slightly trimmed full version" | A 450-word 4-layer answer violates the short-request contract. Deliver only Layers 1–2 within <= 250 words. |
| "The analogy is obvious—skip the mapping or the limit" | Without mapping, an analogy is decoration; without its limit, it breeds the next misconception. |

## Red Flags — STOP Before Sending

- Standard reply exceeding ~600 words, or paragraphs longer than 4 sentences
- Short/time-boxed reply exceeding ~250 words or including Layers 3–5
- A technical label appearing before its plain-language idea (unless the user already used it accurately)
- Analogy missing either its explicit mapping or where it breaks
- Missing worked concrete example or missing causal *"because"* links
- Missing `synapse-interrogate` teach-back line on a standard explanation
