---
description: 'Prefer open extension points over closed enums with per-variant rules: in FOSS and configurable systems, the set of things is not ours to close.'
tags:
  - default
  - architecture
  - design
  - extensibility
notes: |-
  Owner ruling 2026-12-06. ctxloom's containerization design specified a
  closed MountTable of about nineteen kinds, each with validator rules. The
  open MountLayer pipeline already in the code won. Everything the table
  offered (closure, a named purpose per mount, per-purpose rules) the open
  design already had. Its one extra, an independent re-check of each kind's
  rule, was ruled pointless complexity.
---
# Open over closed

In FOSS and configurable software, the set of things a system handles grows
from outside it: users configure new ones, contributors add new ones, other
tools plug new ones in. A closed enum with a rule table per variant makes each
of those a change to the core. It means a new variant, a new match arm
wherever the enum is matched, and a new validator rule. The core becomes the
bottleneck for every extension.

## Prefer open

- An extension point is an interface plus data. A new case is a new
  implementor or a new declaration, and nothing central changes.
- Facts about a thing live with the thing. An adapter declares its own data;
  no central table has to be kept in step with it.
- Keep an invariant at the producer, or at the one boundary that actually
  enforces it: a constructor's visibility, a type, a single proof. Do not add
  a second, central re-check of every case.
- Use a closed enum only where the DOMAIN closes the set, not today's list:
  a protocol's fixed states, a wire format's tags, the outcomes of a
  decision.

## Where closed is right

Embedded systems, safety-critical code, and anywhere the fundamental
assumptions differ: a fixed hardware set, a certified list of variants. Not
ctxloom and its family.

## How to apply

- When a design proposes an enum of kinds with per-kind rules, ask what adding
  the next kind costs and who is able to add it. If the answer is "edit the
  core", propose the open shape.
- In review, a match over kinds of thing that users or contributors can add is
  a smell. The default is an interface with implementors.
