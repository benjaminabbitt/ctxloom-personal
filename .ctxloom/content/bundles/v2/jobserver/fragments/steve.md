---
tags:
  - default
  - load
  - builds
  - jobserver
notes: |-
  The owner set up steve on 2026-11-29 to bound load across every session on
  the machine; one session's mutation runs had held the load above a hundred
  for hours. Cherenkov was verified the same day against the real device: a
  run holds one steve token per worker beyond its own, returns them on exit,
  and steve reclaims them after a SIGKILL.

  It has no description on purpose: a description makes a fragment a
  premise the agent chooses from, and this one binds every session that
  builds, so it is inlined. The `default` tag puts it in the set `ctxloom
  init` offers.

  Unverified at writing: whether a test runner's own threads (libtest) claim
  tokens. Cargo claims them while it compiles. Item 4 says not to assume.
---
# The machine's jobserver: steve

This machine runs steve, a system-wide GNU make jobserver at `/dev/steve`, to
bound load across every session. Every build, test run, gate (`just check`,
`test-slow` and the like) and mutation run (Cherenkov, cargo-mutants) claims
its tokens from steve.

1. **Do not kill or restart a mutation run, build or test run already going**
   to move it onto steve. Let it finish; start the next one under steve.
2. **Check whether your shell has the `jobserver` group:**
   `id -Gn | grep -qw jobserver && echo has-group`
   - With the group: export `MAKEFLAGS=--jobserver-auth=fifo:/dev/steve`
     before the command. A fresh login gets it from `~/.zshenv`.
   - Without it (the session predates the group), wrap each command:
     `sg jobserver -c 'export MAKEFLAGS=--jobserver-auth=fifo:/dev/steve; <command>'`

   Shell state does not persist between tool calls, so apply this on every
   call that builds or runs tests. Put the same instruction in any brief you
   give a sub-agent that builds.
3. **Confirm the claim.** `[ -w /dev/steve ]` must be true inside the wrapper.
   A Cherenkov run prints `workers share a make jobserver`; if it prints
   `workers share the machine's jobserver` instead, it did not reach steve.
4. **Cargo and make read `MAKEFLAGS`** and claim tokens as they compile. A test
   runner's own threads may not (unverified for libtest). Do not assume a test
   run is bounded; report one that is not.
5. **Slow is intended.** steve serves only 2 tokens machine-wide while the load
   average is above 24, and at most 8 to one process, so builds are slow under
   load. Do not work around it: no raised `-j`, no unsetting `MAKEFLAGS`, no
   reading or writing `/dev/steve` yourself.
6. **Still check `uptime` before a mutation run**, and hold it while the load
   average is above the core count (`nproc`).
