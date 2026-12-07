# Progress snapshot: discovery-capture-eval (20261207)

The local checkout `~/Programming Projects/discovery-capture-eval` was removed on 2026-12-07 to free disk space on Sam's Mac, after everything in it was pushed here. This file records where the work stood.

## What it is

discovery: Turns what Sam's X accounts see into finished work, asking him only before an irreversible step.



## State

- Checkout branch: `capture-eval` at `c2ceb8627e`
- Snapshot branch: `archive/progress-20261207-discovery-capture-eval` (HEAD plus the uncommitted work listed below)
- Last commits:
- c2ceb86 2026-11-11 Inbox: drop an incomplete trailing UTF-8 sequence from reject bodies; answer oversized bodies cleanly
- 083a4b6 2026-11-11 mutation-check: on a hung suite, stop only this checkout's wrangler
- 4a5b481 2026-11-11 Inbox review fixes, relation on thread items, and Discover more ids in the thread record
- 92491ce 2026-11-11 Worker: POST /inbox/x for GrokBot runs, and admin exports of inbox and extension data
- ba93815 2026-11-04 Runner: record each codex prep's pid and group; stop-preps ends only verified preps it started
- f323229 2026-11-04 Runner: allocate prep by Codex pool headroom and value, not fixed daily budgets
- eee4991 2026-11-04 Runner: security notices settle by a read-only exposure check, low-value work is declined rather than starved, branches always end in a PR
- ff2b977 2026-11-04 Runner: deferred candidates skip model calls until tomorrow, finished media is never busywork, rework obeys the application reserve; resumable rounds

The working tree was clean; nothing uncommitted was captured.

Git-ignored files that can't be rebuilt (.env files, local data) were copied to `~/MacSetup/worktree-leftovers-20261207/discovery-capture-eval` on the Mac. They are not on GitHub or Drive.

## What's left

Nothing recorded beyond the commits above.

## How to resume

```sh
git clone git@github.com:SamGu-NRX/discovery.git "$HOME/Programming Projects/discovery-capture-eval"
git -C "$HOME/Programming Projects/discovery-capture-eval" checkout archive/progress-20261207-discovery-capture-eval
```

Then copy the kept ignored files back: `cp -R "$HOME/MacSetup/worktree-leftovers-20261207/discovery-capture-eval/." "$HOME/Programming Projects/discovery-capture-eval/"`, and reinstall dependencies.

## Thread

No T3 thread was found for this checkout.
