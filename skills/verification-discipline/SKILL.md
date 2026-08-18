---
name: verification-discipline
description: Prove work is correct with evidence before calling it done. Use before any completion claim, PR submission, deploy, or handoff — and whenever the phrase "should work" is about to be written.
---

# Verification Discipline

"Looks right" is a feeling. "Passes this check" is a fact. Every claim of done rides on evidence you actually gathered, and the strength of the claim must match the strength of the evidence.

## Instructions

### Verify the change itself

1. **Run the thing you changed.** Execute the modified code path specifically — not just the build, not just an unrelated smoke test. If you changed the export function, perform an export and inspect the file it produced.
2. **Exercise the failure paths, not just the happy one.** Empty input, missing file, denied permission, huge payload, concurrent access — pick the failure modes that are plausible for this change and trigger at least the top ones deliberately.
3. **Confirm the fix fixes.** For bug fixes: reproduce the bug first, apply the fix, re-run the reproduction, watch it pass. A fix verified only by code inspection is a hypothesis.
4. **Check you broke nothing adjacent.** Run the existing test suite for the touched area. Grep for other callers of what you modified — the function you "improved" has consumers with opinions about its old behavior.

### Verify like a skeptic

5. **Assume your verification is flawed and check the check.** Did the test actually run (not skip)? Did it test the new code (not a cached build, stale server, or wrong environment)? A green result from a check that could not have failed is worthless — when in doubt, break the code deliberately and confirm the check goes red.
6. **Read the output, not the exit code alone.** Warnings, deprecations, "0 tests collected", suspiciously fast runs — the log often reports a problem the summary line hides.
7. **Prefer independent evidence.** Verify through a different channel than you built through: query the database directly after testing via the API, curl the endpoint after checking the unit tests, open the actual file after trusting the writer's return value.

### Report honestly

8. **State what you verified and how — and what you did not.** "Unit tests pass; manually tested import with 3 sample files; did NOT test the SSO path (no test credentials)." Unverified areas named explicitly are a gift to the reviewer; hidden ones are a trap.
9. **Match claim strength to evidence strength.** "Works" requires having watched it work. "Should work" requires saying why you could not watch, and what would confirm it.
10. **Never let time pressure delete verification — shrink it instead.** Under pressure, verify the riskiest path only and say that is all you did. Skipping silently converts your problem into someone else's outage.

## Anti-patterns to reject

- "Tests pass" when no test covers the changed behavior.
- Verifying only the demo path shown to the user.
- Trusting a green CI run that didn't include your latest commit.
- Fixing the test until it passes instead of fixing the code until it is correct.
- Declaring done in the same breath as "I haven't been able to run it, but…".
