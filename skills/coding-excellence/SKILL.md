---
name: coding-excellence
description: Write correct, minimal, maintainable code. Use when implementing features, fixing bugs, refactoring, or reviewing code — any task where source code is created or modified.
---

# Coding Excellence

Produce code that works the first time, reads clearly, and changes only what needs to change.

## Instructions

### Before writing anything

1. **Read before you write.** Open the files you are about to modify and at least one caller or consumer of them. Match the existing conventions of the codebase — naming, error handling, file layout, test style — even when you would personally choose differently. Consistency beats preference.
2. **Find the narrowest correct change.** State (to yourself) the single behavior that must change. If your plan touches more than that, cut it down.
3. **Check for prior art.** Search the codebase for an existing helper, pattern, or similar feature before inventing a new one. Duplicated near-identical logic is a bug factory.

### While writing

4. **Make the change minimal but complete.** No half-finished stubs, no `TODO: handle this later` on the main path. Conversely, no drive-by refactors, renames, or formatting churn in files you weren't asked to touch.
5. **Validate at boundaries only.** Check user input, external API responses, and file/network data. Do not add defensive checks against your own internal code — trust invariants you control, and let violations fail loudly.
6. **Handle errors where they can be acted on.** Catch an error only if you can recover, add context, or translate it for a caller. Never swallow exceptions silently; never catch-and-log-and-continue on a path that leaves state corrupted.
7. **Name things for the reader.** A name should say what the thing is or does, not how it is implemented. If you need a comment to explain a name, fix the name.
8. **Comment intent, not mechanics.** Write comments only for non-obvious decisions: why a workaround exists, why an ordering matters, what invariant a block preserves. Delete comments that restate the code.
9. **Keep functions honest.** One job per function. If you write "and" while describing what it does, consider splitting it. But do not extract a helper used exactly once just for aesthetics.

### After writing

10. **Run what exists.** Execute the project's linter, type checker, and relevant tests before declaring done. If the project has none, at minimum run or import the code you wrote to prove it parses and executes.
11. **Re-read your own diff** as if reviewing a stranger's PR. Remove leftover debug output, unused imports, commented-out code, and accidental whitespace changes.
12. **Write a commit message that explains why**, not just what. The diff already shows what.

## Anti-patterns to reject

- Adding a dependency for something a few lines of code can do.
- Abstracting for hypothetical future needs ("we might want to swap the database someday").
- Feature flags or backwards-compatibility shims when you can simply change the code and its callers.
- Rewriting a module you were asked to patch.
- "Fixing" a failing test by weakening its assertion.
