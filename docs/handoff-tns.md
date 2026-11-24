# Handoff — 2026-11-24 (late afternoon)

Branch: `dev` @ `3a0b035`, in sync with `origin/dev` before this handoff, 3 docs-only
commits ahead of `main` ·
deployed: `main` @ `8654717` (verified on the server 2026-11-24 15:56 over read-only
ssh: `git log`, `funda-bot` active; live checks are in the WORKING_PLAN status snapshot).
Last commit: stale-doc audit after the `ded053d` deploy (`46610a5`, merged `3a0b035`).

## Pick up here next
- **Push `dev`** (owner's approval): this handoff. The docs commits on `dev` but not
  `main` need no deploy of their own; they go out with the next one.
- **Slow command replies** ([WORKING_PLAN.md](WORKING_PLAN.md) "Open issues") is the
  last running topic. Per "Future Vision", V1 is revisited once it's cleared.
  Diagnose first (the four questions in CLAUDE.md): the inbound side was 0–3 s on
  all 14 samples, so re-measure the reply side and the IPv6 lead from the server.
- Passive, all in the status snapshot: C4 / `no url` await a run with matches, C16
  awaits a reboot, and the `ded053d` falsifier (a quiet run failing with `Total
  listings count is not a number`) applies to every run.
