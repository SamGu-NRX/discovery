# Progress snapshot: discovery-deploy-1112 (20261207)

The local checkout `~/Programming Projects/discovery-deploy-1112` was removed on 2026-12-07 to free disk space on Sam's Mac, after everything in it was pushed here. This file records where the work stood.

## What it is

discovery: Turns what Sam's X accounts see into finished work, asking him only before an irreversible step.



## State

- Checkout branch: `deploy/2026-11-12` at `87ab596206`
- Snapshot branch: `archive/progress-20261207-discovery-deploy-1112` (HEAD plus the uncommitted work listed below)
- Last commits:
- 87ab596 2026-11-14 Worker tests: run the test files one at a time
- 27e6c55 2026-11-14 Digest: bound the failure list in bytes; count classes without a prototype
- 62e3611 2026-11-14 Digest: report failed saves, with each one's error class
- 676fa20 2026-11-13 Evidence: push_prod's full report for the bundles run, with the 70 registered rows
- 7b33f59 2026-11-13 Evidence: push_prod with bundles, 70 cards registered in production
- 4eac53d 2026-11-13 knowledge_digest MCP tool; read-only hints for the dot
- fef55e6 2026-11-12 Round 3: expiry counts with pending work; unexpanded t.co is a card gap
- aaa3d18 2026-11-12 Dry-run evidence: 70 Nov 12 saves through /k/intake, 65 complete

The working tree was clean; nothing uncommitted was captured.

Git-ignored files that can't be rebuilt (.env files, local data) were copied to `~/MacSetup/worktree-leftovers-20261207/discovery-deploy-1112` on the Mac. They are not on GitHub or Drive.

## What's left

Nothing recorded beyond the commits above.

## How to resume

```sh
git clone git@github.com:SamGu-NRX/discovery.git "$HOME/Programming Projects/discovery-deploy-1112"
git -C "$HOME/Programming Projects/discovery-deploy-1112" checkout archive/progress-20261207-discovery-deploy-1112
```

Then copy the kept ignored files back: `cp -R "$HOME/MacSetup/worktree-leftovers-20261207/discovery-deploy-1112/." "$HOME/Programming Projects/discovery-deploy-1112/"`, and reinstall dependencies.

## Thread

No T3 thread was found for this checkout.
