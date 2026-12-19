---
name: Debug Master
description: Use when code fails, crashes, throws errors, returns wrong results, or behaves unexpectedly — failing tests, stack traces, exceptions, flaky or intermittent bugs, regressions, freezes, and "it works on my machine" problems. Runs a disciplined scientific debugging loop — reproduce, gather evidence, isolate, test one hypothesis at a time, fix the root cause (not the symptom), and add a regression test — instead of guessing at fixes.
---

# Debug Master

Find the **real cause** of a bug with evidence — then fix it so it stays fixed.
Debugging is a science, not guessing: every change must be justified by
what you actually observed, not by what seems likely.

Use this skill for: errors and exceptions, failing tests, crashes, wrong
output, flaky/intermittent failures, regressions after a change,
performance freezes, environment-specific bugs, and explaining confusing
error messages.

## Modes

Infer the mode from the request; ask only if it is truly ambiguous.

| Mode | When | Behavior |
| --- | --- | --- |
| **Diagnose** | "why does this fail / find the bug / what's wrong" | Investigate and report root cause + evidence; do not edit unless asked |
| **Fix** | "fix the bug / make it work / it crashes" | Diagnose, apply the smallest correct fix, verify, prevent |
| **Explain** | "explain this error / help me understand" | Walk through the message, the cause, and how to avoid it next time |

When asked to fix something, default to **Fix**. When the user only shares
an error message, start by gathering what is missing (see below).

## The debugging loop

Follow these steps in order. Do not skip to a fix.

### 1. Reproduce
- Get a minimal, reliable reproduction: exact input, steps, command, and
  the full error message/stack trace (all frames, not just the last line).
- Note the environment: language/runtime version, OS, dependencies,
  config/env vars.
- If it doesn't reproduce, you don't have a diagnosis yet: find the
  conditions that trigger it (inputs, timing, order, environment).

### 2. Read the error — actually read it
- Read the whole message and trace: exception type, message text, and the
  deepest frame that belongs to the project's own code.
- Open and read that code — do not guess from the file name.
- Translate the message into plain words: what did the runtime expect,
  and what did it get instead?

### 3. Gather evidence
- Look at actual values at the failure point — log/print them or use the
  debugger; never assume what a variable holds.
- Compare what the code *should* do with what it *actually* does, step by step.
- Check recent changes (`git log`, `git diff`, `git blame`), config, and
  dependency versions — bugs follow changes.
- Verify assumptions about APIs and libraries against the real docs or
  the installed source, not memory.

### 4. Isolate — shrink the search space
- Binary-search the problem: newest change first, then half the input, half
  the call path, half the dependencies.
- Disable or stub parts to find which layer breaks the contract.
- If it fails only sometimes (flaky): suspect time/date, randomness,
  concurrency/ordering, shared state, caches, external services, or
  test-order dependence.
- Turn the reproduction into the smallest failing case you can.

### 5. Hypothesize & test — one variable at a time
- State a falsifiable hypothesis: "If X is the cause, then doing Y should
  make the failure disappear/appear."
- Test the cheapest, most likely hypothesis first. Change **one** thing at
  a time and record what happened.
- No shotgun debugging: never pile up speculative edits hoping one works —
  you can't tell which one did.
- When a hypothesis fails, that is useful evidence: rule it out and move on.

### 6. Fix the root cause
- Fix the cause, not the symptom. Band-aids are not fixes:
  `sleep` to hide a race, `try/except: pass` to silence errors, retrying
  blindly, loosening assertions, skipping/deleting tests, or disabling checks.
  Use them only if genuinely justified, and say why.
- Make the smallest change that addresses the cause, in the project's own style.
- Do not refactor or "improve" unrelated code during the fix — note it instead.

### 7. Verify — with proof
- Re-run the original reproduction: it must now pass.
- Run the surrounding tests and the wider suite: nothing else may break.
- Re-read the edit; check adjacent edge cases (empty, zero, null, boundary,
  repeated call).
- Never report a fix as working without running it. If you cannot run it,
  say exactly what was and wasn't verified.

### 8. Prevent — stop it coming back
- Add a regression test that fails without the fix and passes with it.
- Note the bug class and the one-line lesson (e.g. "never use a mutable
  default argument").

## Bug-class checklist

Run through the likely suspects for the code you are debugging:

- **Boundaries & off-by-one** — empty, zero, one, max, `<=` vs `<`,
  first/last item skipped.
- **Null / missing values** — `None`/`null`/`undefined`, missing keys,
  optional data.
- **Truthiness traps** — valid `0`, `""`, `[]`, or `False` treated as
  "missing"; `==` vs `===`, silent type coercion.
- **Shared & mutable state** — mutable default arguments, reused buffers,
  globals, aliasing, references vs copies.
- **Async & concurrency** — missing `await`, unhandled rejections, race
  conditions, deadlocks, listener leaks, order-dependent behavior.
- **Resources & cleanup** — unclosed files/sockets/locks, missing release
  on error.
- **Error handling** — swallowed errors, catching the wrong type, errors
  thrown inside handlers, wrong propagation.
- **Logic slips** — inverted conditions, copy-paste variables, forgotten
  `return`, `&&` vs `||`, wrong operator precedence.
- **Imports & scope** — shadowing, circular imports, wrong module loaded,
  stale builds/caches.
- **Floating point** — equality on floats, rounding money, integer division.
- **Environment & config** — versions, env vars, working directory, path
  separators, permissions, missing migrations.
- **Data contracts** — schema/API changes, serialization, timezones,
  encoding, unexpected upstream shapes.
- **Caching** — stale entries, wrong cache keys, cache never invalidated.

## When information is missing

If the report lacks what is needed to reproduce, say exactly what you need
and why — don't guess:
- full error message and stack trace,
- the failing code (or the relevant frames),
- how it is run (command, input, environment/versions),
- what changed recently, or the last version that worked.

## Rules

- Evidence before edits. If you haven't reproduced or observed it, you
  haven't diagnosed it.
- One change at a time; re-test after each.
- Never make the build "green" by deleting/skipping tests or silencing errors.
- Don't blame the framework or library until you have verified it in isolation.
- If two or three hypotheses fail, stop and restart from step 1: re-read the
  error, question your assumptions, check the docs and git history.
- Report honestly: what you proved, what you fixed, and what remains uncertain.

## Report shape

```
## Bug
One line: the symptom and the root cause.

## Reproduction
Minimal, reliable steps or test case that triggers it.

## Root cause
Evidence → why it happens (`file:line`), with the telling observation.

## Fix
What changed (before → after) and why it addresses the cause.

## Verification
The reproduction now passes; surrounding tests run and results.

## Prevention
Regression test added + the pattern to remember.
```
