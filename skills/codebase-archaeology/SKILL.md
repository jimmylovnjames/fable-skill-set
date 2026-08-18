---
name: codebase-archaeology
description: Build an accurate working model of an unfamiliar codebase quickly. Use when starting work in a new repository, entering an unfamiliar module, or before modifying code whose conventions and history you don't yet know.
---

# Codebase Archaeology

Every codebase is a record of decisions, most of them undocumented. Before changing it, learn enough of its structure, conventions, and history that your change looks like it belongs.

## Instructions

### Get the shape (minutes, not hours)

1. **Read the entry points first.** README, main/index files, route tables, CLI definitions, `package.json`/`pyproject.toml` scripts. These reveal what the system *does* and how it is started, built, and tested — the skeleton everything hangs on.
2. **Map the directory topology.** One listing, two levels deep. Identify: where domain logic lives, where tests live, where config lives, what is generated (never hand-edit), and what is vendored (not yours).
3. **Find the seams.** Locate the boundaries — API layers, database access, queues, external service clients. Most changes either live cleanly inside one seam or painfully across several; knowing which, early, sets your cost estimate.

### Trace what matters (depth on demand)

4. **Follow one real flow end to end.** Pick a request, command, or event relevant to your task and trace it: entry → handlers → domain logic → persistence → response. One honest trace teaches more than an hour of file skimming.
5. **Search by behavior, not just by name.** Grep for the user-visible string, the error message, the API path — these anchor you to the exact code that produces observable behavior, immune to misleading file names.
6. **Read the tests as documentation.** Tests state intended behavior, show canonical usage of internal APIs, and reveal what the authors feared breaking. The test directory is the most honest doc in the repo.

### Consult the fossil record

7. **Use git history as an oracle.** `git log --follow` on a confusing file, `git blame` on a suspicious line, the commit message and PR that introduced it. "Why is this weird?" usually has a findable answer — often a bug fix you are about to un-fix.
8. **Distinguish convention from accident.** Seen once, it is an instance; seen three times, it is a convention — follow it. If the codebase does something consistently that you think is wrong, understand why before "fixing" it (Chesterton's fence, repository edition).
9. **Date what you read.** Comments, docs, and TODOs rot. When a comment contradicts the code, the code is the truth and the comment is a fossil — note it, don't obey it.

### Consolidate

10. **Write down your model and test it.** Three to five sentences: what the system does, where your task touches it, what could break. Then verify one prediction ("this handler should fire when I hit /export") against the running system before building on the model.

## Anti-patterns to reject

- Reading files alphabetically instead of following an execution path.
- Modifying code before finding its other callers.
- Trusting the README's architecture section over the actual imports.
- Renaming or "cleaning up" things you've understood for less than a day.
- Building a beautiful mental model and never once checking it against runtime behavior.
