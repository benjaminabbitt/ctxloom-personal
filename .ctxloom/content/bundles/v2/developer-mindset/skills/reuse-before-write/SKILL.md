---
name: reuse-before-write
description: Before creating any new thing — a function, method, struct, type or helper, or a new mechanism such as a config key or source, a flag, a gate, a credential path or a channel — look for what already does the job, including private, unexported and test-only code and every stage an existing mechanism spans. Use whenever you feel the need to create something new, and before dispatching an implementer or writing a design that would. A second need for a private helper is the signal to raise it, not to copy it; a second way to do a mechanism's job is the signal to extend the first.
metadata:
  type: workflow
---

# Look for it before you write it

Every new function is a second implementation of something until proven
otherwise. Two implementations of one behaviour drift: one gets the bug fix,
the other keeps the bug, and nothing tells you which is which.

So before writing a new unit of code, spend a few minutes proving it doesn't
already exist.

## 1. Name the effect, not the function

Write one sentence saying what the code must DO — its behaviour, its inputs,
its result. Not the name you were about to give it. Names differ between
authors; effects don't. "Turn a Windows host path into the path a Linux
container sees" finds code that `mapPath`, `toContainer` and `translate` all
might be.

## 2. Search by behaviour, everywhere

- Grep for the operations the effect needs, not the name you'd choose: the
  stdlib calls, the syscalls, the file names, the error text it would produce.
- Search private and unexported code. An unexported helper in another package
  is still an implementation.
- Search test helpers and test-support packages. A fake that already does it is
  half of a real implementation.
- Ask whether it's a standard: the stdlib, a dependency already in the module,
  a documented convention.
- Use the symbol search you have (serena, an LSP, `git grep`). Don't stop at the
  first miss; try two or three phrasings of the effect.

## 2b. A new mechanism: map every path that already does the job

A mechanism is more than a unit: it is a way for the system to get, decide or
deliver something — a config key or source, a credential path, a flag, a gate,
a channel. It lives in several stages, and an existing one may own any of them.
One grep for the effect will find one stage and miss the rest.

- Name the JOB, not your design: "how a run gets its credential", not "a file
  source for env templates".
- Find every path that does that job today, at every stage: where it is
  configured, where it is validated or gated, where it is applied at runtime,
  where it is reported (doctor, status, help), and how it crosses boundaries
  (child processes, containers, other hosts).
- For each path, note who reads it and when. A new source that the gate does
  not see, or the report does not show, is a second truth: the system will
  judge one and act on the other.
- Extend the existing mechanism. If it cannot take the change, say why before
  adding a second one, and put the overlap in front of the human first.
- Before telling anyone how to use the result, trace those instructions end to
  end through every stage above. Instructions that pass the stage you built and
  fail the one you did not look at are wrong.

Measured: a token-file source was added as an env template beside an existing
`auth:` block, a credential gate and an env-carrier path, none of which it
touched. The gate kept reading the raw environment, so the setup instructions
given for the new source would have been refused before launch.

## 3. Decide from what you found

- **It exists and you can reach it:** use it.
- **It exists but is private or unreachable:** a second need is the signal to
  RAISE it. Move or export it to the lowest place both callers may import, keep
  ONE implementation, and repoint the original caller. Never copy it. Raising
  changes a package's surface, so present the new signature before doing it,
  and check the layering rules allow the new import.
- **Something close exists:** extend or parameterize it rather than forking a
  near-copy. If extending would distort it, say why before writing a new one.
- **Nothing exists:** write it — and write down what you searched.

## 4. Say what you searched

In the plan, the brief or the report, state the effect you looked for, where
you looked, and what you found: reused, raised, extended, or nothing. "Searched
for X in A and B; found C (unexported), raised it" lets a reviewer check your
work in seconds. A new function with no search behind it is a claim nobody can
verify.
