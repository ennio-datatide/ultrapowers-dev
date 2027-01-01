---
name: Testing & TDD
description: >
  Use when writing tests, practicing test-driven development, designing test suites,
  or deciding what and how to test in any language or framework.
---

# Testing & TDD

Write the test first, watch it fail, make it pass, refactor. Every testing shortcut is a bug you'll debug later.

## When to Use

- Starting a new feature or fixing a bug
- Deciding what level of testing to apply
- Choosing between mocks, stubs, and real dependencies

## The TDD Cycle

| Step | Action | Rule |
|------|--------|------|
| Red | Write a failing test | Must fail for the *right reason* |
| Green | Minimum code to pass | No extra logic, no "while I'm here" |
| Refactor | Clean up code and tests | All tests still pass after cleanup |

Each cycle: 1-5 minutes. Longer means your step is too big.

## Test Design Principles

| Principle | Meaning |
|-----------|---------|
| Test behavior, not implementation | Assert *what* happens, not *how* |
| One assertion per concept | Each test verifies one logical thing |
| Independent and isolated | No test depends on another's state |
| Fast | Unit tests: milliseconds. Slow tests don't get run |

## Mocking Decision Table

| Situation | Approach |
|-----------|----------|
| External API / network call | Mock it |
| Code that reads or saves in the database | A real one, same version as production (see below) |
| Pure business logic | No mocks needed |
| Slow or nondeterministic dependency | Mock it |

## Tests That Need a Database

- **One database for each run.** Start it in Docker and delete it at the end. A run that is killed can't tidy up, so label what you start with its run. The next run deletes what has a label and whose run has ended, and nothing else: another run may be going on.
- **One copy for each test file.** Run the real migrations once, then copy the result for each file. In PostgreSQL, with invented names: `CREATE DATABASE file_7 TEMPLATE migrated`, while nobody is connected to `migrated`. Now files can run at the same time. Logins belong to the whole server, so files that change one take turns.
- **No database means failed, never skipped.** Say how to start it. A skipped test looks like a passed one until the mistake is live.
- **Go in the way a real request does.** Send the form and cookies a browser would send, then look at what was saved. Calling the inner function misses everything in front of it.
- **Wait for work that goes on after the answer** before you check its result or start the next test.

## Red Flags: Your Tests Are Lying

| Red Flag | What's Wrong |
|----------|-------------|
| Test passes when feature is broken | Testing implementation, not behavior |
| One line change breaks 20 tests | Too coupled to internals |
| Tests pass locally, fail in CI | Hidden environment dependency |
| You mock everything | No integration confidence left |
| "Passed", with some skipped | Nobody knows if those work |
| 100% coverage but bugs slip through | Covering lines, not edge cases |

## Anti-Rationalization Guide

| Excuse | Reality |
|--------|---------|
| "I'll add tests later" | You won't. Write them now. |
| "Tests slow me down" | Debugging without tests is slower. |

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Testing private methods directly | Test through the public interface |
| Enormous test setup | Extract builders/factories, simplify the scenario |
| Ignoring flaky tests | Fix or delete immediately -- flaky tests erode trust |
| No test for the bug you fixed | Every bug fix starts with a failing test |

## Attribution
**Original** -- Datatide, MIT licensed. Inspired by [obra/superpowers](https://github.com/obra/superpowers).
