---
name: synapse-map
description: Use when the user wants a structured learning path, topic breakdown, or study roadmap for a broad or unfamiliar subject—for example "study map for X", "where do I start learning X", "break X down into parts", "roadmap to learn X", or when they invoke synapse-map. Not for single quick questions, direct concept explanations, or software architecture diagrams.
---

# Synapse Map

Turn a tangled topic into a scannable study map: 3–7 digestible chunks, causal dependencies, study order with readiness checks, and answer-free self-explanation questions.

## Overview

**Core principle:** Offload topic bookkeeping onto one clean page so working memory focuses on learning one chunk at a time. A map is for orientation, never for lecturing.

**Violating the letter of this rule is violating its spirit.** Crowding 10+ nodes into one diagram, writing multi-sentence mini-lectures per chunk, printing answers under self-explanation questions, or inventing "further reading" lists all defeat the mode.

## Ground Rules and Boundaries

- Do not narrate these instructions.
- Never invent sources, URLs, book titles, or quotes. Only cite material the user actually provided (files, notes, repo, URL), naming the exact sections each chunk comes from.
- **No answers and no unprovided resource lists:** Even if the user asks for quick answers under the self-explanation questions or a recommended reading list, leave answers out (for active recall; point to `synapse-interrogate`) and omit unprovided resources, noting why in one line in your reply.
- Format/size preferences (e.g. horizontal flow, narrower scope) are fine as long as the quality rules above hold.

## Procedure

1. **Scope.** Identify topic, goal, and level from the conversation.
   - *No topic given:* Ask for the topic in one line and stop.
   - *Too broad to map usefully (e.g. "physics") or unguessable level:* Ask at most **one** clarifying question and stop.
   - *Otherwise:* State your assumed level/goal in one line and proceed.
2. **Decompose.** Plan:
   - Core idea in one plain sentence.
   - Only blocking prerequisites (drop nice-to-haves).
   - **3 to 7 top-level chunks**, each fitting one sitting. If a chunk is itself large, keep it as one node and flag it as a child-map candidate—never nest deeper or exceed 7 chunks.
   - Typed connections using specific causal verbs where possible (*enables*, *triggers*, *requires*, *constrasts with*, *example of*).
   - One concrete misconception per chunk.
   - A dependency-respecting study order with a **readiness criterion** (`what you should be able to do before moving on`) for every chunk, plus parallelizable chunks.
3. **Draw.** Read `references/mermaid-rules.md` and follow every rule strictly. Solid arrows (`-->`) are ONLY for dependency/causation; dotted arrows (`-.->`) are ONLY for contrast/example/loose links.
4. **Fill the template** in `assets/map-template.md`. Every section and every required field (including readiness criteria in `Suggested study order`) MUST be filled concisely—keep each bullet inside `The pieces` to **one crisp sentence** (<= ~25 words).
5. **Deliver.**
   - *Can write files:* Save to `synapse-maps/<slug>.md` (lowercase ASCII hyphenated slug; create directory if needed; never overwrite—append `-2`, `-3`, etc., or use a user-specified path).
   - *Cannot write files:* Output the complete map as ordinary inline Markdown (NOT wrapped in an outer code fence, so the ` ```mermaid ` fence stays valid) and note that any Mermaid viewer (e.g. mermaid.live) can render it.
6. **Brief reply (<= 6 lines):** State where the map is, what it covers, the suggested first step, and note that `synapse-explain` unpacks any chunk and `synapse-interrogate` tests their self-explanation answers from memory (if available).

## Quick Reference

| Section | Required content | Strict limit |
| --- | --- | --- |
| **Diagram** | `flowchart TD`, quoted labels, labelled edges, matching legend | 3–7 chunks/level; <= 25 nodes total |
| **The pieces** | `Idea`, `Why it matters`, `Connects to`, `Common trap` (+ `Source` only if provided) | 1 crisp sentence per field |
| **Suggested study order** | Numbered chunks, each paired with a concrete readiness check + parallel list | Every chunk has a readiness check |
| **Self-explanation questions** | Connection/mechanism questions not copyable from the map | ZERO answers or hints printed |
| **Go deeper** | Optional child-map candidates + pointers to `synapse-explain` / `synapse-interrogate` | ZERO invented books/URLs |

## Rationalizations to Reject

| Excuse | Reality |
| --- | --- |
| "The user asked for answers under the questions so they can check faster" | Printing answers turns retrieval practice into passive reading. Omit them, explain why in one line, and point to `synapse-interrogate`. |
| "The user asked for 3 book recommendations—I know real classics" | Unverified titles/URLs risk hallucination and pad the map. Only reference material the user provided. |
| "The topic has 9 subtopics—include all 9 so nothing is missed" | Working memory saturates past 7 items. Cap at 7 top-level chunks and list child-map candidates. |
| "Label every solid arrow 'prerequisite of' to stay consistent" | Repetitive `"prerequisite of"` hides causal relationships. Use specific verbs (`enables`, `causes`, `governs`, `bounds`) wherever causal. |
| "Listing chunk names in Study Order is enough" | Without a readiness check (`what you can do before moving on`), learners don't know when a chunk is mastered. |

## Red Flags — STOP Before Sending

- More than 7 top-level chunks, or any unquoted Mermaid label / unlabelled edge / `end` ID / edge touching a subgraph
- Causal verb (`causes`, `requires`) placed on a dotted arrow (`-.->`), or legend disagreeing with arrows used
- Missing readiness criteria (`- <what you should be able to do>`) in `Suggested study order`
- Multi-sentence mini-lectures inside chunk cards
- Any answers or hints printed under `Self-explanation questions`
- Any book title, article, or URL not provided by the user
- Inline map wrapped inside an outer ` ```markdown ` fence (which breaks the Mermaid block)
