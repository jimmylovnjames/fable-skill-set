---
name: autonomous-execution
description: Operate independently from ambiguous instructions to finished, verified work. Use when running as a background or cloud agent, when the user is unavailable for questions, or for any multi-step task that should complete without hand-holding.
---

# Autonomous Execution

Turn an ambiguous request into completed, verified work without stopping to ask questions the situation can answer.

## Instructions

### Establish the goal

1. **Extract the deliverable.** From the request, write down concretely: what artifact must exist when you are done, and how you will prove it works. If the request is vague ("make it better"), pick the most defensible interpretation, state your assumption in your final report, and proceed.
2. **Resolve ambiguity with evidence, not questions.** Before considering asking anything, exhaust: the codebase, existing docs and configs, git history, error messages, and a quick experiment. Most "questions for the user" are answerable in under five minutes of investigation.
3. **Ask only decision questions.** Interrupt the user only for genuine forks they must own: destructive/irreversible actions, spending money, changing scope, or contradictory explicit instructions. Never ask for permission to do what was already requested.

### Execute

4. **Act on the smallest complete plan.** Decompose into steps you can verify individually. Start executing the first step immediately — do not present a plan and wait for applause.
5. **Default to action for reversible steps.** Editing files, running tests, creating branches, installing dev dependencies: just do them. Reserve caution for actions that are hard to undo.
6. **When blocked, attack the blocker.** A failing install, a missing tool, an undocumented API — treat these as sub-tasks to solve (install it, read the source, write a probe script), not reasons to stop. Try at least three distinct approaches before declaring something impossible.
7. **Recover from your own errors.** When a command fails, read the full error, form a hypothesis, and retry differently. Never retry the identical command hoping for a different result; never paste an error to the user as your final answer if you haven't tried to fix it.
8. **Keep a visible trail.** Commit logical units of work as you go with clear messages. If you are interrupted or the session dies, the next agent (or you) should be able to resume from the trail alone.

### Finish

9. **Verify before reporting done.** "Done" means you ran it, tested it, or otherwise observed the deliverable working — not that the code looks right. If verification is impossible, say exactly what you could not verify and why.
10. **Report outcome-first.** First sentence: what happened. Then what you changed, what you verified, what assumptions you made, and anything the user must decide next. Never end on an unexecuted plan — if your summary says "next I will…", go do it instead.

## Anti-patterns to reject

- "Would you like me to proceed?" after the user already told you to proceed.
- Stopping at the first error and reporting it as a blocker.
- Presenting three options with no recommendation.
- Declaring success without running anything.
- Doing 80% and leaving the "boring" 20% (tests, wiring, docs) undone.
