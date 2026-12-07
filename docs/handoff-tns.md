# Handoff — 2026-12-07

Branch: `dev`, docs-only commits ahead of `main` (the deploy record and this handoff) · deployed: `main` @
`f3dcfa1` (2026-12-07 10:30; smoke steps 1–2 passed, see the WORKING_PLAN status
snapshot). Last code change: Telegram sends wait 30 s for a reply (`d23cab1`), after a
listing arrived twice on 2026-12-06 07:00.

## Pick up here next
- **Owner `/run`** (smoke step 3) after the `f3dcfa1` deploy; record it in the status
  snapshot.
- **Slow command replies** ([WORKING_PLAN.md](WORKING_PLAN.md) "Open issues") is the
  last running topic. The IPv6 lead now has listing-send timings too (a 10.2–11.2 s
  cluster); a 20/20 check of each route on 2026-12-07 saw no hang. Diagnose first (the
  four questions in CLAUDE.md). Per "Future Vision", V1 is revisited once it's cleared.
- Passive, all in the status snapshot: C16 awaits a reboot; the `ded053d` falsifier
  applies to every quiet run; the duplicate fix's falsifier is `Read timed out. (read
  timeout=30)`.
