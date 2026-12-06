---
name: closeout
description: Close out a turn that changed something — verify against the real gate, fix falsified docs and comments and document added behaviour, leave the task log true, and fix or file what was found. Use when finishing a turn that touched code, tests, docs or the task log; when asked to "close out", "wrap up", "finish this properly"; and at the end of a unit of work. Reports honestly, including "not done" where that is the truth.
---

# closeout

The close-out contract for a turn that CHANGED something.

**INVOKED DELIBERATELY — by a human, or by you when a unit of work ends. NOTHING
FIRES IT AUTOMATICALLY, and that is a decision rather than an omission:** it was
once wired to a per-turn hook and the checklist MASSIVELY POLLUTED CONTEXT,
arriving on every turn whether or not it was wanted. Firing it costs a chunk of
the window, so it is spent when the work is done, not on a timer.

Do not re-wire it to a hook. A later reader finding `ctxloom hook turn-changed`
and concluding the automation is "missing" is re-deriving exactly the thing that
was removed on purpose — that has already happened once.

**This file is the single source of the checklist.** Anything that points at
close-out points HERE rather than restating it, because a rule hand-copied into
two places is the expensive kind of drift: one copy gets retired and the other
keeps asserting it, with nothing to say which is current.

## The checklist

1. **VERIFY, against the real gate.** → `turn-gates`
   Build from THIS tree and drive that binary. Read exit codes, and know the
   three that lie: `gofmt -l` lists files and exits 0, `go test -run` matching
   nothing exits 0 having run nothing, and a pipeline reports the LAST
   command's status.
   **Close-out runs no mutation.** Mutation is judged at pre-push, over the
   diff being pushed against the repository's thresholds, and by a scheduled
   CI pass over the whole workspace; an unattended run adds one pass over its
   branch when its queue is exhausted (the `unattended` skill). The owner
   moved it out of the per-turn path on 2026-10-29 ("excessive and killing
   productivity").
2. **UPDATE THE DOCUMENTATION: fix what you falsified, document what you
   added.** → `unchecked-bindings`
   Nothing tests a comment or a doc, which is why this is on a checklist and
   not in CI. Two halves, and the second is the one that gets skipped:
   - **Falsified:** every doc and comment your change made untrue. Cite by
     symbol; state the invariant, not the history.
   - **Added or changed behaviour:** a new or changed command, flag, config
     key, output, error or user-visible behaviour goes into the docs that
     cover that surface — the user/website docs, the area's architecture doc,
     the README when it is a feature. Everything still true is not the same as
     documented: a change can falsify nothing and still leave its own
     behaviour described nowhere. Regenerate generated docs rather than
     hand-editing them. Extend an existing page; creating a new doc file is
     the human's call — ask, and say so in the report if you did not.
   **UPDATE THE ARCHITECTURE DIAGRAMS, if any exist for what you touched.** A
   mermaid call, delegation or data-flow graph that names a symbol you added,
   moved, renamed or deleted is now wrong, and a wrong diagram outranks a
   missing one: readers trust the picture over the code. Find them
   (`git grep -l 'mermaid' -- docs` and the area's `docs/architecture/**`),
   redraw only the nodes and edges your change moved, keep the graph's own
   vocabulary, and cite symbols and files — never line numbers. If no diagram
   covers the area, do not draw one here; say so in the report.
3. **LEAVE THE TASK LOG TRUE.** → `close-the-turn`
   Close what landed, quoting ask against outcome. Cut a partly-satisfied task
   down to what REMAINS. Re-tag what you moved. BEFORE CLOSING, re-read it for
   anything still open — closing is destructive to queryability, so a live
   decision or deferral inside it must exist as its OWN row first.
   **UPDATE THE PLAN REFERENCES**: if you wrote, moved, superseded or corrected
   a plan, link it to every task it governs with `taskloom plans link <plan>
   --governs <task>` (and `--supersedes <plan>` when it corrects one) — and add
   the link where the association exists only in prose. A task takes several
   plans BECAUSE it is often governed by a deep design AND a later document that
   corrects it; carrying only the newer loses the reasoning, only the older
   sends the next reader to build something that already exists. Nothing else
   will do this: a link has no compiler and no gate, and a path written in a body
   is found only by regexing prose — which fails SILENTLY on a path wrapped
   across a line break, reporting "none cited" for a reference that is intact
   AND for one that is broken.
4. **FIX WHAT YOU FOUND.** → `close-the-turn`
   Filing is the exception. Defer only for a human decision (tag it
   `human:decision`, state the question) or a genuinely large load — and say
   which.
5. **LAND BY THE MERGE POLICY, when the unit of work is landing.** →
   `merge-policy`
   - A feature or bug-fix branch is SQUASH-merged onto its target: one
     commit, through the hooks, its body naming every ID it settles.
   - A long-lived integration branch is merged NORMALLY (`--no-ff`), never
     squashed or rebased.
   - After a squash, prove the branch's content landed (patch ids) before
     deleting it, and name the squash commit in the report.
   - A kind you cannot tell is the human's call; ask before landing.

## How to report

Report what is now TRUE, not what you noticed. Lead with what landed, not with
what you observed. **Do not call the work done while a found item is still open
and unnamed** — name it, or it does not exist.

Say "not done" where that is the truth. A confident wrong claim costs the reader
their next hour; an honest gap costs a sentence.
