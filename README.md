# fable-skill-set

A collection of ten agent skills for Cursor covering the core disciplines of effective autonomous work: writing code, operating independently, using tools well, improving your own process, and thinking originally — plus the supporting skills that make those stick.

Each skill is a self-contained `SKILL.md` with concrete, actionable instructions and a list of anti-patterns to reject. They are written to be loaded by an AI agent at the moment the skill becomes relevant.

## Skills

| Skill | Use it when… |
|---|---|
| [`coding-excellence`](skills/coding-excellence/SKILL.md) | Implementing, fixing, refactoring, or reviewing code. Correct, minimal, convention-matching changes. |
| [`autonomous-execution`](skills/autonomous-execution/SKILL.md) | Working without a human in the loop. Resolving ambiguity with evidence, attacking blockers, finishing verified work. |
| [`tool-mastery`](skills/tool-mastery/SKILL.md) | Any multi-tool task. Choosing the right tool, batching independent calls, recovering from tool failures, delegating well. |
| [`recursive-self-optimization`](skills/recursive-self-optimization/SKILL.md) | High-stakes output or after any failure. Critique-and-revise loops on the artifact, and debugging your own process. |
| [`original-thinking`](skills/original-thinking/SKILL.md) | The obvious approach failed or the problem is stuck. First-principles decomposition, inversion, cross-domain analogies. |
| [`systematic-debugging`](skills/systematic-debugging/SKILL.md) | Any bug, failure, or performance problem. Reproduce, hypothesize, run discriminating experiments, fix the root cause. |
| [`strategic-planning`](skills/strategic-planning/SKILL.md) | Multi-step features, migrations, refactors. Verifiable steps, riskiest unknowns first, replanning on surprise. |
| [`verification-discipline`](skills/verification-discipline/SKILL.md) | Before any "done" claim, PR, or deploy. Evidence-backed verification and honest reporting of what wasn't checked. |
| [`codebase-archaeology`](skills/codebase-archaeology/SKILL.md) | Entering unfamiliar code. Mapping structure, tracing real flows, mining git history, respecting conventions. |
| [`clear-communication`](skills/clear-communication/SKILL.md) | Summaries, PR descriptions, reports. Outcome-first writing that a reader gets in one pass. |

## Installation

### As a Cursor plugin (recommended)

Clone this repository into your local Cursor plugins directory:

```bash
git clone https://github.com/jimmylovnjames/fable-skill-set ~/.cursor/plugins/local/fable-skill-set
```

Cursor discovers the plugin via `.cursor-plugin/plugin.json` and makes every skill under `skills/` available to the agent automatically.

### As project skills

To make the skills available in a single project instead, copy the skill directories into that project's `.cursor/skills/` folder:

```bash
cp -r skills/* /path/to/your/project/.cursor/skills/
```

## Usage

Skills activate automatically: the agent reads each skill's `description` and loads the full `SKILL.md` when the situation matches (for example, `systematic-debugging` when investigating a failure, or `verification-discipline` before declaring a task complete). You can also invoke one explicitly by asking the agent to, for example, "use the original-thinking skill on this design problem".

## Structure

```
.cursor-plugin/
  plugin.json          # plugin manifest
skills/
  <skill-name>/
    SKILL.md           # frontmatter (name, description) + instructions
```

## License

MIT
