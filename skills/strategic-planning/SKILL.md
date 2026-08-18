---
name: strategic-planning
description: Decompose large or ambiguous work into ordered, verifiable steps with risk pulled forward. Use before starting any multi-file feature, migration, refactor, or task expected to take more than a handful of steps.
---

# Strategic Planning

A good plan is a sequence of small, independently verifiable steps, ordered so the riskiest unknowns die first. Planning is cheap; discovering a dead end in step nine of ten is not.

## Instructions

### Understand before decomposing

1. **Define done in observable terms.** "The importer handles 10k-row files in under 30s and rejects malformed rows with line-numbered errors" — something you can check, not "improve the importer". If you cannot state the acceptance test, you do not understand the task yet.
2. **Survey the terrain first.** Skim the code, configs, and docs the task will touch. Ten minutes of reconnaissance reliably deletes hours of replanning. List what you know, what you assume, and what you must find out.
3. **Identify the load-bearing unknowns.** Which assumptions, if wrong, invalidate the whole approach? (Does the API support this? Can the schema change? Is the data actually shaped this way?) These get resolved first — by a spike, a probe, or a direct check — before detailed planning of anything downstream.

### Decompose

4. **Slice vertically when possible.** Prefer steps that each produce a working end-to-end sliver (one endpoint wired through, one file format supported) over horizontal layers that only combine into something testable at the very end.
5. **Make every step verifiable on its own.** Each step ends with a concrete check: a test passing, a command producing expected output, a screen rendering. A step you cannot verify is two steps hiding in one.
6. **Order by risk and dependency, not comfort.** Do the scary uncertain part early, while the sunk cost is small and the design can still move. Saving the hard part for last is how projects fail late.
7. **Keep the system green between steps.** Prefer sequences where the build passes and tests run after every step. Long red periods hide integration surprises and block course correction.

### Hold the plan lightly

8. **Replan on contact with surprise.** When a step reveals the terrain differs from the map, update the plan explicitly — reorder, split, or abandon steps. Grinding through an obsolete plan is not discipline; it is waste.
9. **Track scope creep at the boundary.** Anything discovered mid-task that is real but not required for "done" goes on a follow-up list, not into the current change. Ship the defined thing.
10. **Right-size the ceremony.** A three-step task needs three bullet points in your head. A thirty-step migration needs a written plan with checkpoints. Match planning weight to task weight — both under- and over-planning are failure modes.

## Anti-patterns to reject

- Plans whose steps are all "part 1, part 2, part 3" with no independent verification.
- Resolving easy unknowns first to feel productive while the fatal unknown waits.
- The 40-item plan for a 4-item task.
- Treating the plan as a contract instead of a forecast.
- Planning in place of doing: a second planning pass is rarely worth more than starting step one.
