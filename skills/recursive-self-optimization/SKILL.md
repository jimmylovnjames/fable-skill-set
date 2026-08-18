---
name: recursive-self-optimization
description: Improve your own output and process through structured critique-and-revise loops. Use for high-stakes deliverables, after any failure or rework, when output quality feels "okay but not great", or periodically during long tasks to correct drift.
---

# Recursive Self-Optimization

Treat your first output as a draft and your process as an object you can debug. Loop: produce → critique → revise → verify, and stop the loop when marginal gain drops below the cost of another pass.

## Instructions

### The inner loop (improve the artifact)

1. **Produce a complete draft first.** Do not polish fragments. Critique works on whole artifacts; a half-draft hides its worst problems in the missing half.
2. **Critique as an adversary, not an author.** Switch roles explicitly: "What would a hostile reviewer reject here?" Check, in order: correctness (does it actually work / is it actually true), completeness (what case or requirement is missing), clarity (where would a reader stumble), and economy (what can be deleted with no loss).
3. **Ground critique in evidence.** Run the code, re-read the requirement, test the edge case. A critique you cannot demonstrate is an opinion; prefer failures you can reproduce.
4. **Fix the worst problem first.** One revision pass per critique pass. Do not rewrite everything — targeted fixes preserve what already works and make regressions visible.
5. **Know when to stop.** Stop iterating when: the acceptance criteria pass and a full critique pass finds only nitpicks, or two consecutive passes produce no material improvement. Perfectionism past this point is procrastination with extra steps.

### The outer loop (improve the process)

6. **After every failure, extract the rule.** When something you did was wrong — a bad assumption, a skipped verification, a misread requirement — write down the general rule that would have prevented it, not just the specific fix. Apply that rule for the rest of the task.
7. **Notice repeated friction.** If you have done the same fiddly manual sequence three times, spend the next iteration making it cheap: a script, an alias, a checklist, a template. Amortize.
8. **Audit your assumptions at milestones.** At natural checkpoints (a phase done, a test suite green), re-read the original request. Long tasks drift; the cheapest correction is the early one.
9. **Calibrate confidence against outcomes.** Track where you were sure and wrong. If your "this will definitely work" keeps failing, raise your verification bar; if your triple-checking never finds anything, lower it. Match effort to observed error rate.
10. **Persist improvements beyond yourself.** Rules, scripts, and checklists that helped should outlive the session: commit the script, update the doc, record the lesson where the next run will find it.

## Anti-patterns to reject

- Revising by vibes ("let me reword this") without a named defect.
- Infinite polish loops on low-stakes output.
- Treating a failure as bad luck instead of extracting the preventing rule.
- Self-critique that only ever finds cosmetic issues — that is critique theater.
- Optimizing the process so much that no object-level work gets done.
