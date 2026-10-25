## Test-Driven Development

> Adapted from Superpowers `test-driven-development` v5.0.7 (MIT, © 2025 Jesse Vincent).

Write the test first. Watch it fail. Write minimal code to pass.

**Core principle:** If you didn't watch the test fail, you don't know if it tests the right thing.

### When to Use — Two Tiers

**Coverage target: ~60%, focused on scenarios that matter, not line count.**
Test the happy path, the critical error path, and the edge case that would wake someone
at 3am. Do not test getters, config wiring, or code that only reshapes data.

**Full TDD (test-first, RED-GREEN-REFACTOR):**
- New features with business logic
- Bug fixes
- Behavior changes to existing code
- Security-sensitive code

**Lightweight (test-after or skip):**
- Configuration changes (env vars, feature flags, thresholds)
- Prompt/copy text updates
- Documentation and comments
- Trivial wiring (renaming, re-exports, moving files)
- Generated code
- Throwaway prototypes

The tier is chosen per-task in the proposal phase. When unsure, default to Full TDD.

### The Iron Law (Full TDD tier only)

```
KEY SCENARIOS GET A FAILING TEST FIRST
```

Target ~60% scenario coverage, not line coverage. A scenario is: the happy path, the
critical error path, or the edge case that would page someone. Getters, config wiring,
and data reshaping are not scenarios.

For Full TDD tasks: write the test first for each key scenario, watch it fail, then implement.

For Lightweight tasks: implement first, add a smoke test if the change is verifiable,
skip testing if it is not (config, docs, prompts). Log the decision:

```
LIGHTWEIGHT: <reason> — <tested-after | no-test-needed>
```

### Resolving the test command

Verify RED and Verify GREEN below are required for Full TDD tasks and both need a real command.
Resolve it once, in this order, before the first task:

```
CLAUDE.md ## Commands (test, and test-single)
  → detect: package.json scripts.test · pom.xml · Makefile · pyproject.toml · Cargo.toml · go.mod
  → ask the user once, and offer to write the answer into CLAUDE.md
  → still unresolved: STOP. Do not proceed.
```

An unresolvable test command is a hard stop, not a silent degrade — without it the Iron Law is
a slogan. Below, `<TEST>` means the resolved single-test command.

### Legacy escape

When adding to code with **zero existing test coverage** AND no resolvable test command for
this module, ask the user explicitly:

> "No test infrastructure exists for this path. Skip TDD for this task? I'll record it."

If they approve, emit the forced output line:

```
LEGACY: no test infrastructure for <path>, approved by user
```

This line is visible in review. The escape is a conscious, auditable decision — not a silent
skip. It does not apply when a test command exists but the code is merely hard to test; that is
a design problem, not a legacy problem.

### Red-Green-Refactor (Full TDD tier only)

Skip this cycle for Lightweight tasks. For Full TDD tasks, follow the cycle below.

```
RED → verify fails correctly → GREEN → verify passes, all green → REFACTOR → stay green → next
                     ↑ wrong failure? back to RED          ↑ not passing? back to GREEN
```

#### RED — Write Failing Test

Write one minimal test showing what should happen. When the task comes from an OpenSpec
scenario, the test IS the EARS scenario: GIVEN → setup, WHEN → the call, THEN → the assertion.

Good — clear name, tests real behavior, one thing:

```typescript
test('retries failed operations 3 times', async () => {
  let attempts = 0;
  const operation = () => {
    attempts++;
    if (attempts < 3) throw new Error('fail');
    return 'success';
  };

  const result = await retryOperation(operation);

  expect(result).toBe('success');
  expect(attempts).toBe(3);
});
```

Bad — vague name, tests mock not code:

```typescript
test('retry works', async () => {
  const mock = jest.fn()
    .mockRejectedValueOnce(new Error())
    .mockRejectedValueOnce(new Error())
    .mockResolvedValueOnce('success');
  await retryOperation(mock);
  expect(mock).toHaveBeenCalledTimes(3);
});
```

**Requirements:** one behavior · clear name · real code (no mocks unless unavoidable)

#### Verify RED — Watch It Fail

**Required for Full TDD tasks.**

Run `<TEST>`. Paste the assertion error, not just "FAILED".

Confirm:
- Test fails (not errors)
- Failure message is expected
- Fails because feature missing (not typos)

**Test passes?** You're testing existing behavior. Fix test.

**Test errors?** Fix error, re-run until it fails correctly.

#### GREEN — Minimal Code

Write simplest code to pass the test. Don't add features, refactor other code, or "improve"
beyond the test. Options objects with `maxRetries`, `backoff`, `onRetry` that no test demands
are YAGNI.

#### Verify GREEN — Watch It Pass

**Required for Full TDD tasks.**

Run `<TEST>`, then the full suite.

Confirm:
- Test passes
- Other tests still pass
- Output pristine (no errors, warnings)

**Test fails?** Fix code, not test.

**Other tests fail?** Fix now.

#### REFACTOR — Clean Up

After green only: remove duplication · improve names · extract helpers.

Keep tests green. Don't add behavior.

Apply the architect ladder here — this is where the fresher stops at formatting and the
architect deletes. Emit the line:

```
REFACTOR: deleted N lines / inlined <X> / no change because <Y>
```

"No change because it is already minimal" is a valid answer. "No change" with no reason is not.

### Test Validity — a green test can still be worthless

A test is **invalid**, and the task is not done, if it:

- asserts nothing
- only asserts that a mock was called
- is marked skip / xfail / `@Disabled` / `.only` on something else
- asserts a value the implementation computes, rather than a value the spec demands
- passes with the implementation reverted

Before checking a task off: mentally revert your implementation. Would the test still pass?
Then it is worthless — rewrite it.

**Never weaken a test to make it pass.** Deleting a test, skipping it, or loosening an
assertion is a *spec change*, not a fix. Say so out loud and get approval first.

### Good Tests

| Quality | Good | Bad |
|---------|------|-----|
| **Minimal** | One thing. "and" in name? Split it. | `test('validates email and domain and whitespace')` |
| **Clear** | Name describes behavior | `test('test1')` |
| **Shows intent** | Demonstrates desired API | Obscures what code should do |

### Guardrails

If you find yourself skipping tests on a Full TDD task, stop: that is rationalization.
If you find yourself writing full TDD for a config change, stop: that is ceremony.

Match the tier to the task. When genuinely unsure, ask your human partner.

### Coverage Target

~60% scenario coverage. Test what matters:
- The happy path
- The critical error path (data loss, security, corruption)
- The edge case that would page someone at 3am

Do NOT test:
- Getters, setters, or trivial accessors
- Config wiring and dependency plumbing
- Code that only reshapes data between formats
- Every permutation of valid input

### Verification Checklist

**Full TDD tasks:**
- [ ] Key scenarios have a test that was watched failing before implementation
- [ ] All tests pass
- [ ] Test uses real code, not just mocks

**Lightweight tasks:**
- [ ] Smoke test added if the change is verifiable
- [ ] `LIGHTWEIGHT:` line emitted with reason

**Both tiers:**
- [ ] Output pristine (no errors, warnings)
- [ ] No test weakened, skipped, or deleted without approval

### When Stuck

| Problem | Solution |
|---------|----------|
| Don't know how to test | Write wished-for API. Write assertion first. Ask your human partner. |
| Test too complicated | Design too complicated. Simplify interface. |
| Must mock everything | Code too coupled. Use dependency injection. |
| Test setup huge | Extract helpers. Still complex? Simplify design. |

### Testing Anti-Patterns

When adding mocks or test utilities, avoid: testing mock behavior instead of real behavior;
adding test-only methods to production classes; mocking without understanding dependencies.

### Final Rule

Full TDD tasks: test exists and failed first, or it is not done.
Lightweight tasks: the decision was logged, not silently skipped.
