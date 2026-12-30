# Roadmap

Milestones are sized so each one produces a shippable artifact. This is a deliberate hedge against the user's apps-stall pattern (per `feedback_finish_apps`): if any later milestone never lands, the earlier ones still leave a useful protocol + indexer + CLI in the world.

## M-1: Smoke Signal coordination *(week 1, 2026-04-29 → 2026-05-06)*

Open a discourse/issue thread with [Smoke Signal](https://smokesignal.events/) maintainers. Decide alignment vs. divergence. Outcome recorded in `docs/adr/0002-smoke-signal-relationship.md`. Until this lands, the `event` and `rsvp` lexicons are subject to change.

## M0: Lexicon v0.1 *(by 2026-05-29 — 30 days)*

The durable artifact. Even if every other milestone slips, this one is real.

- [x] `lexicons/app/hekate/{venue,slot,recurrence,event,rsvp}.json`
- [x] `docs/SPEC.md` narrative spec
- [x] `docs/adr/0001-pin-atproto-sdk-versions.md`
- [x] `make lex-validate` passes against the pinned AT Protocol meta-schema (5/5, 2026-12-30)
- [ ] First-pass review by ATProto-aware reviewer (community or maintainer)
- [ ] Tag `lexicon-v0.1.0`

## M1: Server v0.1 *(paused after the 2026-10-29 cutoff)*

The minimum that would make hekate useful as a federated indexer. No evidence of a shipped external-PDS read was found in the repository or release tags as of 2026-12-30, so the documented lexicons-only fallback applies. The following checklist records the state of the paused implementation; it is not a commitment to resume it.

- [x] Firehose subscriber (filtered to `app.hekate.*`) — `firehose.IndigoSource`, wired in `cmd/hekate-server`
- [x] Indexer: events table → typed tables, idempotent — `index.PgWriter` upserts `ON CONFLICT (did, rkey)`; PgWriter tests green against PostGIS 16-3.4
- [ ] Recurrence expander: 90-day horizon, daily tick — *partial:* `recurrence` package + unit tests exist; not scheduled from `cmd/hekate-server`, no slot materialisation
- [ ] Read API: `/venues`, `/slots`, `/events` with bbox + radius + filters — *stubbed:* routes return `501 not_implemented`
- [ ] PostGIS migrations + sqlc-generated queries — *partial:* goose migrations `0001`/`0002` exist; PgWriter uses hand-written pgx. The companion Compose stack applies the migrations; the main self-host stack does not.
- [ ] Integration tests (testcontainers-go) green — *partial:* PgWriter tests are env-gated on `HEKATE_TEST_DATABASE_URL`, not testcontainers.
- [ ] Self-host smoke green — the Go image mismatch from the October audit was fixed in #6. That fix alone is not evidence of an end-to-end self-host pass.
- [ ] **Reads at least one external PDS's records end-to-end** — `make server-integration-test` requires `HEKATE_TEST_HANDLE` and `HEKATE_TEST_APP_PASSWORD`. No passing external run was found. This test exercises firehose → indexer into an in-memory writer, not Postgres or the read API.

*Implementation audited on 2026-10-18; deployment and release claims reviewed against Forgejo main on 2026-12-30.*

**Kill criterion (precommitted):** if M1 has not shipped reads-from-external-PDS by **2026-10-29**, scope down to lexicons-only and pause. This is not negotiable mid-flight.

## M2: CLI v0.1 *(deferred under the lexicons-only fallback)*

The v0.1 reference client. Promoted from "stall insurance" to first-class per the salt-mines panel.

- [ ] `hekate venue create | list | get`
- [ ] `hekate slot post | list | cancel`
- [ ] `hekate event claim | list`
- [ ] `hekate rsvp going | maybe | declined`
- [ ] OAuth login flow (`@atproto/oauth-client-go` equivalent or manual app password)
- [ ] Round-trip integration test green
- [ ] Single-binary release artifacts (linux/amd64, linux/arm64, darwin/arm64)

## M2.5: AT Protocol grant submission *(by 2026-06-29 — 60 days)*

Per the salt-mines panel: only realistic monetization path. Forces a written external-facing scope artifact even if the grant is declined.

- [ ] Application drafted referencing M0 deliverables
- [ ] Submitted via the active grants channel (TBD)
- [ ] Outcome recorded in `docs/adr/0003-grant-decision.md`

## M3: Web v0.1 *(post-M1, off the critical path)*

Only pursued after M1 ships *and* there is an external user actually reading PDS records.

- [ ] SvelteKit 2 + Svelte 5 with `@sveltejs/adapter-node`
- [ ] OAuth via `@atproto/oauth-client-browser`
- [ ] Routes: `/`, `/v/[handle]`, `/s/[atUri]`, `/e/[atUri]`, `/me`
- [ ] MapLibre GL for venue map
- [ ] PWA manifest + service worker
- [ ] Reads via hekate-server REST; writes via `@atproto/api` to user PDS
- [ ] `pnpm check && pnpm build` green

## M4: Public reference instance *(post-M3)*

A live deployment at `hekate.<domain>` (domain TBD pending the GoDaddy → Cloudflare migration).

- [ ] DNS + TLS terminator
- [ ] `lexicons.hekate.app` resolves the `$type` URIs
- [ ] At least one non-author user successfully publishes and indexes records
- [ ] Public README updated with the reference instance URL

## M5: Native mobile *(optional, only if adoption justifies)*

Flutter or native — **not** scoped now. Revisit after M4 ships.

## What's *deliberately* out of scope

- Ticketing, payments, calendar invites (use external links via `event.externalUrl`)
- Real-time chat / comments (use existing ATProto patterns)
- Analytics / popularity ranking (the indexer is read; aggregation is a separate, downstream concern)
- Multi-language i18n in v0.1 (English only; structure permits later)
