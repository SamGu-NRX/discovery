# Progress snapshot: discovery-mailbox (20261207)

The local checkout `~/Programming Projects/discovery-mailbox` was removed on 2026-12-07 to free disk space on Sam's Mac, after everything in it was pushed here. This file records where the work stood.

## What it is

discovery: Turns what Sam's X accounts see into finished work, asking him only before an irreversible step.



## State

- Checkout branch: `mailbox` at `111bc26dad`
- Snapshot branch: `archive/progress-20261207-discovery-mailbox` (HEAD plus the uncommitted work listed below)
- Last commits:
- 111bc26 2026-11-12 README: test count after stacking the mailbox on capture-eval
- 0988bce 2026-11-11 Mailbox: a pause during a subscribe handshake wins; README states what the tests now verify
- 05f1b78 2026-11-11 register-watchers: resolve the default watcher list with fileURLToPath
- 64af56d 2026-11-11 Room page: per-agent stamps, task states, folded long text, paused and empty states
- ab9bae1 2026-11-11 Mailbox: drop events to unlisted origins at delivery; document the fixes, references and rotation
- 3d92f47 2026-11-11 Mailbox: fix the Sol and Astra review findings on f536785
- aa39620 2026-11-11 Docs: mailbox contract, tokens, invariant 6 scoped to the runner, probe runbook
- e5f0a53 2026-11-11 Worker tests: every mailbox refusal rule, leases, wake bodies and signatures

The working tree was clean; nothing uncommitted was captured.

Git-ignored files that can't be rebuilt (.env files, local data) were copied to `~/MacSetup/worktree-leftovers-20261207/discovery-mailbox` on the Mac. They are not on GitHub or Drive.

## What's left

Nothing recorded beyond the commits above.

## How to resume

```sh
git clone git@github.com:SamGu-NRX/discovery.git "$HOME/Programming Projects/discovery-mailbox"
git -C "$HOME/Programming Projects/discovery-mailbox" checkout archive/progress-20261207-discovery-mailbox
```

Then copy the kept ignored files back: `cp -R "$HOME/MacSetup/worktree-leftovers-20261207/discovery-mailbox/." "$HOME/Programming Projects/discovery-mailbox/"`, and reinstall dependencies.

## Thread

No T3 thread was found for this checkout.
