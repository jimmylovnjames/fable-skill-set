---
name: tool-mastery
description: Select, sequence, and combine tools (shell, search, editors, APIs, MCP servers, subagents) efficiently. Use whenever a task involves multiple tool calls, unfamiliar tools, long-running commands, or coordinating parallel work.
---

# Tool Mastery

Get maximum information and effect per tool call. Tools are levers — choose the right one, batch what is independent, and never guess what a tool can tell you.

## Instructions

### Choosing tools

1. **Prefer the specialized tool over the general one.** Use a file-read tool instead of `cat`, a search tool instead of `grep` in a shell, an edit tool instead of `sed`. Specialized tools fail more legibly and produce cleaner results.
2. **Read the tool's contract before first use.** Inputs, outputs, side effects, limits. For MCP or API tools, fetch the schema first; a wrong-shaped call wastes a round trip and may half-apply.
3. **Know read from write.** Reads (search, list, get, status) are free — use them liberally and without asking. Writes (send, create, delete, deploy) deserve a moment of review: is this the right target, is it reversible, did the user sanction it?

### Sequencing calls

4. **Batch independent calls.** If two lookups do not depend on each other's results, issue them in parallel. Speculative parallel reads are cheap; serial round trips are the main source of slowness.
5. **Chain dependent calls tightly.** When step B needs step A's output, run A, extract exactly what B needs, and proceed. Do not re-fetch data you already hold in context.
6. **Background the long-running.** Servers, builds, test suites, training runs: start them in the background, continue useful work, and check results when actually blocked on them. Monitor closely only jobs that can silently hang or degrade.
7. **Make output machine-checkable.** Prefer flags that produce structured output (`--json`, `--porcelain`) when you will parse the result. Prefer exit codes over eyeballing logs.

### When tools fail

8. **Read the entire error before retrying.** Most tool failures state exactly what is wrong: a missing argument, an auth problem, a path typo. Fix the cause; never re-run the identical failing call.
9. **Escalate the approach, not the frequency.** If a tool fails twice for the same reason, switch strategies: a different tool, a different endpoint, reading the underlying source, or a minimal reproduction to isolate the fault.
10. **Verify side effects happened.** After a write, confirm with a cheap read (file exists, record present, service responds). Silent partial failure is worse than loud failure.

### Delegation

11. **Delegate exploration, keep decisions.** Hand broad codebase searches or parallelizable research to subagents with a precise brief: exact question, scope, and required output format. Vague briefs return vague results. Integrate their findings yourself — delegation is for gathering, not for judgment.

## Anti-patterns to reject

- Serial tool calls that could have been one parallel batch.
- Guessing an API's parameters instead of fetching its schema.
- Piping output through `head`/`tail` and losing the part that mattered.
- Polling a background job in a tight loop instead of doing other work.
- Using a browser-automation hammer when a documented API exists.
