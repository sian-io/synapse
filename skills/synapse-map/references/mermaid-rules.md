# Mermaid Rules for Study Maps

Stay inside the Mermaid flowchart subset below so diagrams render reliably across GitHub, Obsidian, VS Code, and mermaid.live.

## Diagram Shape

- Start with `flowchart TD` so arrows flow downward as a study path. Use `flowchart LR` only for a pure linear sequence.
- At most 7 chunks per level and 25 nodes total. Split larger topics into a parent map plus child maps.
- Use `subgraph` only when grouping adds clarity (e.g. `"Prerequisites"`), max 1 level of nesting.

## Syntax Rules

1. **IDs:** Short, ASCII, unique, starting with a letter (`p1`, `c1`, `c2`). No spaces, accents, or punctuation. Never use lowercase `end` as an ID or label; avoid IDs starting with `o` or `x`.
2. **Labels:** Always double-quoted and concise (<= 6 words): `c1["Resistance (R)"]`. Never put `"` inside a label; avoid `<`, `>`, and `&`.
3. **Arrows:** Always spaces around arrows. Use ONLY `-->` (solid) and `-.->` (dotted). Never use `---`, `==>`, or other arrow types.
4. **Edge labels:** Always pipe-quoted, 1–3 words: `p1 -->|"enables"| c1`. Every edge MUST carry a label.
5. **Subgraphs:** `subgraph g1["Prerequisites"]` ... `end`. Never draw an edge to or from a subgraph ID itself—connect nodes inside it.
6. **Styling:** Optional, at most two `classDef` lines using stroke-width or stroke-dasharray (no fill colors, so light and dark themes both stay readable).
7. **Forbidden:** `click`, `%%{init}`, HTML tags, and `<br>` tags.

## Edge Semantics (Strict)

Every arrow style has ONE meaning, stated in the legend immediately below the diagram:

| Arrow | Allowed meaning | Example edge labels |
| --- | --- | --- |
| Solid `-->` | Dependency or causation (ordering) | `"requires"`, `"enables"`, `"causes"`, `"governs"`, `"triggers"` |
| Dotted `-.->` | Non-ordering relation | `"contrasts with"`, `"example of"`, `"complements"` |

Prefer specific causal verbs over repeating `"prerequisite of"` on every edge. Never put a causal or prerequisite label on a dotted arrow.

## Reference Example

````markdown
```mermaid
flowchart TD
    subgraph g1["Prerequisites"]
        p1["Voltage and current"]
    end
    c1["Ohm's Law"]
    c2["Resistance (R)"]
    c3["Electrical power"]
    c4["Capacitance"]
    p1 -->|"grounds"| c1
    c1 -->|"defines"| c2
    c1 -->|"computes"| c3
    c2 -.->|"contrasts with"| c4
    classDef core stroke-width:3px
    class c1 core
```
````

## Pre-Delivery Check

- [ ] Every label is double-quoted, <= 6 words, with no inner quotes or `< > &`.
- [ ] All IDs are unique ASCII, none is `end`, none starts with `o` or `x`.
- [ ] Every `subgraph` has a matching `end`, and no edge connects to a subgraph ID.
- [ ] Every edge has a 1–3 word pipe-quoted label; solid = dependency/causation, dotted = contrast/example; legend matches.
- [ ] At most 7 chunks per level; if a Mermaid validator is available, run it. If uncertain a complex diagram will render, simplify it rather than shipping broken syntax.
