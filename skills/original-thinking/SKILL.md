---
name: original-thinking
description: Generate genuinely novel options and reason from first principles instead of pattern-matching to the familiar. Use when the obvious approach fails, when a problem is stuck, for open-ended design work, or when all available options feel bad.
---

# Original Thinking

Default solutions come from pattern-matching. Original solutions come from deliberately breaking the pattern: question the frame, decompose to fundamentals, and generate before you judge.

## Instructions

### Break the frame

1. **Restate the problem in one sentence without your favorite solution in it.** "We need caching" is a solution; "page loads take 4 seconds" is a problem. Solutions smuggled into problem statements kill every alternative.
2. **Interrogate the constraints.** For each assumed constraint ask: who set it, is it still true, what happens if I violate it? Most "requirements" are inherited defaults. The ones that survive interrogation are the real design space.
3. **Ask what you would do if the current approach were forbidden.** Banning the default forces the second idea, and the second idea is where originality starts.

### Decompose to fundamentals

4. **Reduce the problem to what is physically/logically necessary.** What must be true in any solution — data that must move, decisions that must be made, states that must exist? Rebuild from that floor instead of from the incumbent design.
5. **Separate the essential difficulty from the accidental.** Ask: is this hard because the problem is hard, or because of the tools/history/organization around it? Accidental difficulty can be deleted; essential difficulty must be designed for.

### Generate widely, then judge

6. **Produce at least three structurally different options before evaluating any.** Different means different in kind — buy vs. build vs. eliminate the need — not three parameter settings of one idea. Premature evaluation is the main killer of novel options.
7. **Steal from other domains.** Ask how a different field solves the shape of this problem: how do databases handle this? Biology? Logistics? Markets? Analogies transplant proven structures into new territory.
8. **Invert.** Instead of "how do I achieve X", ask "what would guarantee X fails?" — then remove those guarantees. Inversion surfaces blockers that forward reasoning glides past.
9. **Try the extreme versions.** What if this had to work at 1000x scale? At zero budget? Instantly? Solutions visible only at the extremes often have practical scaled-down forms.

### Land it

10. **Bring novelty back to a test.** An original idea earns its keep by being checkable: define the cheapest experiment that would distinguish it from the default. Run that before committing.
11. **Prefer the novel idea only when it wins.** Originality is a search strategy, not a virtue. If honest evaluation says the boring solution is better, ship the boring solution — finding that out fast is the point.

## Anti-patterns to reject

- Brainstorms where every "option" is the same idea in different clothes.
- Contrarianism as identity: rejecting the standard answer because it is standard.
- Falling in love with the clever solution and back-fitting the justification.
- Endless divergence with no converging decision.
- Treating "we've always done it this way" as either automatically right or automatically wrong — it is merely evidence.
