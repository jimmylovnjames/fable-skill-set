---
name: systematic-debugging
description: Find root causes through hypothesis-driven investigation instead of guess-and-patch. Use for any bug, test failure, crash, performance problem, or "it works on my machine" situation.
---

# Systematic Debugging

A bug is a fact about the system you don't understand yet. Debugging is the process of making the system explain itself — not the process of trying fixes until one sticks.

## Instructions

### Reproduce and observe

1. **Reproduce before anything else.** Find the smallest, fastest, most deterministic way to trigger the failure. A bug you cannot reproduce you cannot verify as fixed. If it is intermittent, first make it reliable (tight loop, forced timing, fixed seed).
2. **Read the actual error, all of it.** The full stack trace, the first error in the log (not the last — later errors are usually fallout), the exact message. Half of all debugging time is wasted on a misread error.
3. **Establish what changed.** Bugs appear when something changes: a commit, a dependency bump, a config, an input, a clock. `git log`, `git bisect`, deploy history, and "when did this last work?" are the fastest tools you have.

### Hypothesize and test

4. **State a falsifiable hypothesis before touching code.** "The cache returns stale entries when TTL is zero" — something an experiment can refute. If you cannot state one, you are not debugging yet; you are still observing. Go gather more evidence.
5. **Run the cheapest discriminating experiment.** Choose the observation that splits your hypothesis space fastest: a log line at the suspected boundary, a debugger breakpoint, a unit test of the suspect function in isolation. Change nothing else while testing.
6. **Bisect the system, not just the history.** Cut the pipeline in half: is the data already wrong at this boundary, or does it go wrong after? Repeat. Ten components become three or four checks.
7. **When surprised, stop.** An experiment that contradicts your model is the most valuable event in debugging — it localizes your misunderstanding. Revise the model before running more experiments.

### Fix and verify

8. **Find the root cause, then choose the fix level deliberately.** Sometimes the right fix is upstream (bad data should never have been accepted); sometimes it is at the failure site. Choose knowingly — never patch a symptom while the cause remains unknown.
9. **Prove the fix with the reproduction.** The original repro must now pass, and you must understand *why* the fix works. "It stopped failing" without a mechanism is a bug in remission, not a bug fixed.
10. **Add the missing test.** The bug existed because no test caught it. Write the test that would have, confirm it fails without your fix and passes with it.

## Anti-patterns to reject

- Shotgun debugging: changing several things at once and keeping whatever "worked".
- Blaming the compiler, framework, or cosmic rays before checking your own code. (It is your code. It is almost always your code.)
- Adding a `sleep()` to fix a race and calling it done.
- Deleting the failing test.
- Debugging by staring: re-reading the same code for the fourth time instead of getting new evidence from the running system.
