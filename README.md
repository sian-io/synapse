# Synapse

Five small skills for learning while you work with an AI agent. They are plain Markdown instructions that follow the open [Agent Skills](https://agentskills.io/specification) format, so they run in any harness that supports it (OpenCode, Claude Code and others).

The design rests on a few findings from cognitive science. Trying before being shown helps learning even when the attempt is wrong, working memory is small and benefits from chunking, and a smooth explanation can feel like understanding without being understanding. Each skill applies one of them.

## The skills

| Skill | What it does | Use it when |
| --- | --- | --- |
| `synapse-explain` | Explains a concept the way a smart outsider needs it: analogy first, causal links, what happens under the hood, jargon only after its idea. | You want to understand something. |
| `synapse-interrogate` | Interrogates you on a topic with targeted Socratic questions to expose empty jargon, reasoning gaps, shaky analogies, and factual errors, guiding you to reason toward understanding. | You want to test and deepen your understanding. |
| `synapse-map` | Breaks a topic into 3–7 chunks and writes a Markdown study map with a Mermaid flowchart, readiness checks, and answer-free self-explanation questions. | You are starting a broad topic. |
| `synapse-active` | Before doing a meaningful task, asks how you would approach it, gives compact feedback on gaps and trade-offs, then still delivers the work. | You want to think first, then see the solution. |
| `synapse-colab` | While building, shares codebase-specific insights and hands you small, meaningful pieces to implement (marked `TODO(human)`), then reviews what you wrote. | You want to learn by building together. |

A natural flow: `synapse-map` to see the territory, `synapse-explain` for each piece, `synapse-interrogate` to test yourself, and `synapse-active` or `synapse-colab` when applying it to real work.

## Install

Copy the folders in `skills/` into your harness's skills directory.

- **OpenCode**: `.opencode/skills/` (project) or `~/.config/opencode/skills/` (global). OpenCode also reads `.claude/skills/` and `.agents/skills/`.
- **Claude Code**: `.claude/skills/` (project) or `~/.claude/skills/` (global).
- **Other harnesses**: see their documentation. Most scan one of the locations above.

## Use

A harness loads a skill when its description fits, or when you ask for it. Simple requests may not trigger a skill on their own, so invoke the one you want explicitly.

- **OpenCode**: mention the skill in your prompt, for example `@synapse-explain how does a mutex work?` (in current versions), or ask the agent to load it.
- **Claude Code**: `/synapse-explain how does a mutex work?`
- **Anywhere else**: "Use the synapse-explain skill: how does a mutex work?"

For `synapse-interrogate`, add the topic or your current understanding right after the command; say `"exit"` or `"exit synapse"` to stop. For `synapse-active` and `synapse-colab`, add the task, for example `/synapse-active add pagination to the users endpoint`. Both stay on for the session until you say `"exit"` or `"exit synapse"`: `"skip"` bypasses a single gate in `synapse-active`, and `"you do it"` hands the current `TODO(human)` piece back to the agent in `synapse-colab`. In very long sessions an agent can drift, so re-invoke the skill if it stops behaving as described.

### Keeping `synapse-active` and `synapse-colab` explicit

The `synapse-active` and `synapse-colab` descriptions already say "use only when explicitly invoked". For a hard guarantee, use your harness's switch. OpenCode has `metadata.opencode/autoinvoke: false` (or a `skill` permission set to `ask`), and Claude Code has `disable-model-invocation: true`. They are not included in the files, to keep every `SKILL.md` strictly valid for the open specification. Check your version's documentation before adding them.
