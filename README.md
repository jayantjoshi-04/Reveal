# REVEAL

A hybrid diagnostic that helps design students discover which design domain to pursue — by
reading **what they do**, not just what they say.

REVEAL combines two channels:
- **Channel A (Stated):** forced-choice scenario items.
- **Channel B (Behavioural):** constrained tasks (budget allocation with forced cuts, timed
  attention-capture, visual preference sorts over a 40-artifact grid), tracking selections,
  weights, and response times.

It produces a high-fidelity diagnostic report — the **Design Signature** — with charts, structured
prose, and tailored growth experiments.

## Architecture at a glance

A decoupled four-layer pipeline that keeps the LLM away from any judgment that must be stable:

1. **Capture** — raw inputs stored untouched.
2. **Analysis engine** — pure-JS math turns raw data into a deterministic Findings Object (no LLM).
3. **Synthesis** — one LLM call phrases findings into fixed report slots under a strict contract.
4. **Cache** — the report generates exactly once per instance and is re-served on every view.

No report is generated automatically: a **facilitator review gate** stands between raw data and a
student's report.

**Stack:** React + Tailwind (web) · Node.js + Fastify (api) · PostgreSQL · deployed on free tiers
(Vercel / Render / Supabase or Neon).

## Monorepo layout

```
packages/shared   frozen enums, scoring constants, zod capture/findings contracts, report slots
apps/api          Fastify · the 4-layer pipeline (capture · engine · synthesis · cache)
apps/web          React + Tailwind · capture flow, facilitator gate, admin, Design Signature
```

## Running locally

Requires Node ≥ 20, pnpm, and a PostgreSQL database.

```bash
pnpm install
cp .env.example .env            # set DATABASE_URL (+ ANTHROPIC_API_KEY for live synthesis)

pnpm --filter @reveal/shared build
pnpm --filter @reveal/api db:migrate    # apply schema
pnpm --filter @reveal/api db:seed       # load instrument v1.0 + demo staff

pnpm dev:api                    # API on :4000
pnpm dev:web                    # web on :5173
```

Set `SYNTHESIS_MODE=manual` (or leave `ANTHROPIC_API_KEY` empty) to run the report
generator with the deterministic fallback phraser — the whole pipeline works offline,
no LLM calls. Set `SYNTHESIS_MODE=auto` with a key for the single low-temperature Claude
call on facilitator approval.

**Students** sign up (multi-step) → verify email → sign in. In dev, the verification code
is returned by the signup call and auto-filled in the UI (no email provider needed).

**Admins** are seeded (`jahaanvi`, `prashant`, `reva`, `jayant`) with a **temporary
password printed by the seed script**. **Change it immediately** on first login via the
admin portal (**Settings → Change password**) — never ship the default to production.
Sign in at `/admin/signin`. The admin portal is the GUI over the database — questionnaire
CRUD, report approval/rejection, the student directory (including creating pre-verified
student accounts), and account settings. The facilitator role is retired.

All passwords are bcrypt-hashed; admin endpoints enforce role-based access control. Re-running
the seed never resets an admin password that has already been changed.

## Tests

```bash
pnpm --filter @reveal/api test        # unit tests: engine, synthesis, A-score integrity

# Full end-to-end walk against a real database (skipped without the env var).
# Boots the app and drives capture → engine → approve → report using the real
# /content endpoints, so serialization bugs can't slip past:
E2E_DATABASE_URL=postgres://…/reveal_test pnpm --filter @reveal/api test
```

## Docs

- [`DEPLOY.md`](./DEPLOY.md) — how to deploy (Neon route).
- [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) — how the app is built, in plain terms
  (PDF copy alongside).
- [`docs/ZERO_COST_DEPLOYMENT_PLAN.md`](./docs/ZERO_COST_DEPLOYMENT_PLAN.md) — running it on
  free tiers (PDF copy alongside).
- [`docs/DEVELOPMENT_BLUEPRINT.md`](./docs/DEVELOPMENT_BLUEPRINT.md) — folder structure, database
  DDL, and server architecture.
- [`docs/reference/`](./docs/reference) — the five source specs (data schema, app flow, Channel A/B
  content, analysis/report templates, Design Signature).
