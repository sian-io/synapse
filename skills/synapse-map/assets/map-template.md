<!--
Template for synapse-map. Replace every <placeholder>. Remove this comment block in the final output.
-->

# Study map: <Topic>

> **In one sentence:** <the core idea in plain words>
>
> **Assumed level:** <assumed background> · **Goal:** <what the learner wants to do>

## Before you start

- **<Prerequisite 1>** — <why missing it blocks understanding>
- **<Prerequisite 2>** — <why missing it blocks understanding>

## The map

```mermaid
flowchart TD
    <diagram following references/mermaid-rules.md>
```

**Legend:** solid arrow (`-->`) = <dependency/causal meaning>; dotted arrow (`-.->`) = <contrast/example meaning>.

## The pieces

### 1. <Chunk name>

- **Idea:** <one crisp sentence>
- **Why it matters:** <one crisp sentence>
- **Connects to:** <named chunks and relation>
- **Common trap:** <one crisp sentence on the typical misconception>
- **Source:** <section or file — include ONLY if the user provided source material>

### 2. <Chunk name>

(same concise fields; omit Source if no material was provided)

## Suggested study order

1. **<Chunk 1>** — *Ready to move on when:* <concrete thing you can explain or do>
2. **<Chunk 2>** — *Ready to move on when:* <concrete thing you can explain or do>

**Can study in parallel:** <list, or "none">.

## Self-explanation questions

Answer these from memory in your own words without looking at the map, then test your answers with `synapse-interrogate`.

1. <Why does A lead to B?>
2. <What would break if C were missing?>
3. <How do D and E differ, and when does each apply?>

## Go deeper

- <Optional: child-map candidates for oversized chunks>
- Unpack any chunk with `synapse-explain` (e.g. `synapse-explain <chunk name>`).
- Probe your understanding of the whole topic with `synapse-interrogate`.
