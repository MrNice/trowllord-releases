# AGENTS.md

Public release mirror for TrowlLord (binaries, updater feed, README). Source lives in the private `MrNice/trowllord` repo. Do not commit source or secrets here.

<!-- ai-labs-standing-rules:begin (hand-written mirror; the shared generated block will replace this span) -->
## Packet-first (mirrors the AI Labs standing rules)

- Every ask of Nicholas is a packet on the review portal (private.pixelicious.com/review/), never inline chat. Packet = abstract under 150 words, what it blocks, 2-4 options with a recommendation, ONE ask, artifacts or toys (Claude artifacts as cards). Never a PR as the thing to review.
- Threads never chat with him; the coordinator posts a one-line pointer. Until the portal mailbox is approved, stage the bundle as JSON in the trowllord repo `packets/` (schema: `packets/README.md` there).
- Push back before starting when the ask is thin, has no done test, is under-scoped, or is novel research framed as routine. Propose the missing piece. "Go anyway" always works.
- Unattended work is a bounded batch: token cap, a gate it must pass, a hard stop, no merging, no scope growth. It ends in a packet.
- The reviewer is always a different model from the designer.
- Never hand Nicholas a mechanical step. Try it on Mac, Fedora or Shoebox first.
- `/gallery-verdict`, `/feel` and the loe-editor feedback seat stay. Each maps to a portal packet (batch = packet, cell = one answer item, verdict = answer).
- Anything unattended, stateful, watching or alerting follows the `fedora-service` skill (Podman Quadlet, Fedora only, never Mac or Shoebox), not a hand-run process.
<!-- ai-labs-standing-rules:generated-block-goes-here -->
<!-- ai-labs-standing-rules:end -->

## Keep work moving

- The maintainer must never have to hunt for loose ends. Agents end every turn with one last line `WAITING-ON:` plus exactly one of: `next-step <step>` or `nothing` (idle: not allowed, do the step now), the maintainer (with a link), `PR/CI <link>`, `thread <link>`, `machine <name> online`, `time <ISO time>`.
- Start idle work at once. Resume waiting work when the awaited thing changes.
- For a blocker: try to clear it first, then report it with one clickable link and the one next step.
- A loose end the maintainer had to chase is a bug. Log it in `docs/gotchas.md` (symptom, cause, fix).
