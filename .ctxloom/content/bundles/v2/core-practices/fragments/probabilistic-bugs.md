---
tags:
  - quality
  - concurrency
  - debugging
premise: >-
  Troubleshooting a probabilistic bug: an intermittent or flaky failure, a
  hang, deadlock, wedge, race or starvation, a test that is red under load
  and green alone, or choosing a limit, thread count, cap, retry, sleep or
  timeout to make such a failure stop.
---
# Probabilistic bugs: fix the cause, never lower the odds

A failure that happens only sometimes still has a mechanism: a particular
interleaving, a wait on something that cannot make progress, an order two
parties disagree on. Find that mechanism and remove it. Making it rarer is
not a fix.

## Rejected: limits that lower the odds

A limit whose job is to make a remaining bug less likely to fire is a
bandaid. It leaves the defect in place, rarer and harder to find next time.
For example:

- a thread or worker count chosen "to avoid deadlock"
- a concurrency cap so a pool doesn't fill
- serialising work so a race doesn't happen
- a sleep, an extra retry or a wider timeout so the race "usually" resolves

**The test:** if this limit were removed or raised, would a bug appear? If
yes, the limit is hiding that bug. Fix the bug. Then the limit is either gone
or a plain tuning value with no correctness role.

## Fine: honest bounds

Bounds that define what happens when something is slow or absent are not
dodges: give up after N tries, a timeout on another process, a protocol
maximum. They state behaviour; they hide no defect.

## How to work one

1. **Force it.** Write a test that drives the exact interleaving with
   latches, barriers or held locks. Never sleep, and never wait for the race
   to happen on its own. Red proves the mechanism.
2. **Name the root cause:** which wait, on what, held by whom, and why that
   wait exists at all.
3. **Fix the structure.** For example: nothing blocks an async worker; one
   lock order, enforced; no wait on a party that cannot make progress.
4. **Keep the forcing test as the pin,** and add a guard (a lint, a debug
   assertion) that catches the whole class, not only this instance.

A test that is red under load and green alone is not flaky. Either the test
races or the product does. "Passed on re-run" settles nothing.
