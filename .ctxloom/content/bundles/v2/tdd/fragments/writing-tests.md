---
description: "You are about to write, change or review a test, or brief an agent who will. For anyone doing test-driven work, where the tests are written before the implementation exists, however the moment is worded."
tags:
  - tdd
  - testing
notes: |
  Why: an LLM writing tests drifts to the happy path, weak assertions
  and mocks that verify themselves, and, handed a failing test, edits
  the test instead of the code. Each rule below closes one of those.
  Sources and the process controls for the human are in the bundle's
  notes. Pairs with the red-review skill: this says how to write each
  test, that says who reviews the batch before any implementation.
---
# Writing tests under TDD

The implementation does not exist when the tests are written. Red tests
are written, committed red and reviewed by the human before implementation
(`red-review`); these rules govern how each one is written.

## Hard rules

- Never edit, weaken, delete or skip a test that already exists or has been
  reviewed to make it pass. If it looks wrong, stop and explain why; don't
  change it without explicit approval.
- During the green phase, change only production code.
- Write and run each red test on its own, and confirm it fails for the
  expected reason: an assertion about missing behavior, not a compile error,
  import error or typo. The batch then goes to review per `red-review`.
- Pruning your OWN batch before review is not editing a test: dropping
  redundant tests and applying the Volume section are allowed until the
  human has seen it.

## Before writing each test

State, in a comment or the commit message:

1. The requirement or behavior this test pins down.
2. A specific, plausible bug in a future implementation that this test
   would catch.

If no concrete bug can be named, don't write the test.

## Assertions

- Assert on exact values, outputs and observable state changes.
- Don't assert only "not null", "does not throw", truthiness, type or
  collection non-emptiness, unless that is the requirement.
- One behavior per test. The name describes the behavior, not the method
  under test.
- Test through the public interface. Don't assert on private state or call
  order unless call order is the requirement.

## Mocking

- Mock only at system boundaries: I/O, network, filesystem, clock,
  randomness, external services.
- Don't mock the unit's own collaborators inside the domain. Prefer real
  objects or simple fakes.
- A test whose assertions mostly verify mock interactions is testing the
  mock. Rewrite it against observable output.

## Coverage of cases

Don't default to the happy path. For each behavior, consider:

- Empty, zero and single-element inputs
- Boundaries and off-by-one (just below, at, just above each limit)
- Invalid input and error paths, including the specific error raised
- Invalid or illegal state transitions
- Duplicate, unordered or very large inputs where relevant

Add a case only if it names a concrete bug.

## Volume

More tests is not better. Before finishing a batch, list:

- Tests redundant with another (same bug caught)
- Tests that would still pass against an obviously broken implementation
  (e.g. one that returns a constant or the input unchanged)

Remove or rewrite those.

## Mutation testing

- Where the project runs mutation testing locally, run it on the new code
  after green.
- Where mutation is CI-only (ctxloom is now), don't run it locally. The red
  run is the proof that each test bites, so it must fail on an assertion,
  not a compile error.
- Wherever mutation results exist, CI's included:
  - For each surviving mutant, add a test that kills it (subject to the
    rules above) or explain why the mutant is equivalent.
  - Delete tests that kill no mutants and document no requirement.
  - A high score doesn't prove the critical paths are covered. Check that
    each stated requirement has at least one test that fails when it is
    broken.
