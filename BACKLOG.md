# BACKLOG.md

Portfolio backlog for this repository. Pending items are candidates for
execution - manually or via crew-chief. Entries sourced from archility audit are
tagged `[archility:YYYY-MM-DD]`; manual entries use `[manual:YYYY-MM-DD]`.

The archility weekly job populates this file automatically via
`archility audit --write-backlog`. To execute a backlog item with crew-chief:
`crew-chief agent "Work on item: <item text>"`. Mark items `[x]` when complete
and move them to Done.

## Pending

- [ ] [manual:2026-12-23] **Decide whether the proxy moves to K3s**, using `docs/k3s-investigation.md`.
  **Requires human:** choose, and if yes run the restart test with a real miner and the cutover.
- [ ] [manual:2026-10-15] **Ask GitHub Support to purge pre-rewrite commits** — this
  repository's published history was rewritten (most recently on 2026-10-15,
  to remove per-commit AI attribution trailers). GitHub keeps serving the old
  commits to anyone with a hash, and through the read-only `refs/pull/*` refs
  of earlier pull requests, until Support garbage-collects them. The request
  is filed once for the whole portfolio from traction-control's backlog; mark
  this done when an old hash returns 404 here. Never push an old clone's
  history back. **Requires human:** file (or confirm filed) the GitHub Support purge request.

- [manual:2026-04-09] Decide whether the proxy should remain transparent or grow
  protocol-aware credential rewriting and richer miner telemetry. **Requires human:** owner
  decision (the repo lesson says to stay transparent until there is a concrete need).

## In Progress

## Done

- [x] [manual:2026-11-15] **Investigate running the Stratum proxy in K3s.** Findings and a recommendation
  are in `docs/k3s-investigation.md`.
- [x] [manual:2026-04-09] **Systemd unit for the proxy.** Already shipped: `packaging/bit-byte-block.service`
  (with a firewalld service for LAN exposure) and `config/clockwork.toml`.
- [x] [manual:2026-12-23] **Upload build artifacts from CI.** The `build` job keeps the wheel and sdist for 14 days.
- [x] [manual:2026-12-23] **Run CI jobs only when relevant files change.** Jobs are skipped when a change cannot affect them (rules in `ci.yml`).
- [x] [manual:2026-04-09] Seed the repository baseline, asyncio proxy, and
  solo.ckpool.org status client.
