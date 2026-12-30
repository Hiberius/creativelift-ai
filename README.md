<p><picture><source media="(prefers-reduced-motion: reduce) and (max-width: 767px)" srcset=".github/cover-still-phone.webp"><source media="(prefers-reduced-motion: reduce)" srcset=".github/cover-still.webp"><source media="(max-width: 767px)" srcset=".github/cover-phone.webp"><img src=".github/cover.webp" width="100%" alt="Which ad made the sale? A balance scale with ad A on one side and ad B on the other. Ad B is heavier and has a Sold tag."></picture></p>

# CreativeLift AI: find out which ad made the sale

You can make fifty versions of an ad in an hour. CreativeLift shows which one brings sales that would not have happened anyway, and tells you to promote it, retire it or keep testing. It runs on your own server.

**[Start it](#quickstart)** · [What it does](#what-it-does) · [Questions](#faq)

Next.js, FastAPI and Postgres, 171 tests and 8 browser journeys, Apache 2.0.

<p><picture><source media="(max-width: 767px)" srcset=".github/steps-phone.webp"><img src=".github/steps.webp" width="100%" alt="Three steps: Load the versions of your ad. It splits your visitors and counts who buys. It tells you what to do with each one."></picture></p>

![Open-source marketing analytics dashboard showing impressions, conversion rate and incremental lift computed from real events](docs/screenshots/02-dashboard.png)

The screenshots on this page show the demo data that comes with it.

## What it does

- **Creative Treatments**: every variant becomes a versioned, measurable unit: prompt lineage, hook, CTA, offer, compliance status, spend, revenue, lift.
- **Governance before spend**: approval queue with brand guardrails; experiments refuse to launch if approved claims lack evidence.
- **Real experiments, real statistics**: deterministic assignment, lift with confidence intervals, p-values, SRM (broken-randomization) checks, CUPED variance reduction, **always-valid sequential testing (mSPRT)** so you can peek without inflating false positives, and a plain-language recommendation: promote, retire, or keep collecting.
- **Event ingestion that survives restarts**: idempotent API/SDK ingestion into Postgres, with event-quality snapshots you can trend over time.
- **AI generation with lineage**: plug any OpenAI-compatible endpoint; every generated variant records model, prompt, and token usage. A deterministic mock provider keeps the quickstart free.
- **Connector sync that works today**: push raw payloads from any of the 7 adapters (`POST /v1/connectors/{id}/sync`) or pull straight from PostHog, with idempotent replay and per-sync quality snapshots.

![A/B test results with relative lift, p-value, confidence interval, SRM check and a promote/retire recommendation](docs/screenshots/05-experiment-results.png)

## Quickstart

The persistent profile (Postgres, migrations on boot):

```bash
cp .env.example .env
docker compose up --build
```

Open http://localhost:3000 (dashboard) and http://localhost:8000/docs (API). Click **Run demo** on the dashboard to seed a fully measured experiment, 224 events, computed lift, a decision, then restart the stack and watch the data survive.

No Docker? The zero-dependency lab runs entirely in memory:

```bash
python3 -m pytest          # 171 tests, no database needed
cd apps/api && python3 -m uvicorn app.main:app   # then open http://localhost:8000/demo
```

## The loop

```text
brand pack → brief → AI variants → creative treatment → approval (claims need evidence)
   → experiment → event ingestion → lift + SRM + confidence → promote / retire
```

| | |
|---|---|
| ![Creative approval queue with brand guardrails and claim evidence governance](docs/screenshots/03-approvals.png) | ![Event ingestion health with persisted data-quality trend](docs/screenshots/06-events-health.png) |
| Governance: review every treatment before it spends | Ingestion health with persisted quality trend |

Track events from your site or server in a few lines:

```bash
curl -X POST http://localhost:8000/v1/events/ingest \
  -H "Authorization: Bearer <your-api-key>" \
  -H "Idempotency-Key: evt_001" \
  -H "Content-Type: application/json" \
  -d '{"events": [{"event_name": "purchase", "timestamp": "2026-07-02T10:00:00Z",
       "anonymous_id": "anon_123", "creative_treatment_id": "<treatment-id>",
       "experiment_id": "<experiment-id>", "variant_id": "treatment",
       "value": 149.0, "currency": "USD"}]}'
```

Python and TypeScript SDKs live in [packages/](packages/), browser/server tracking examples in [examples/sdk-tracking/](examples/sdk-tracking/).

## Security by default

- **Human login with revocable sessions**: email + password (stdlib scrypt hashing), httpOnly session cookies, logout that actually revokes server-side. **RBAC**: viewers can't approve creatives, only owners/admins manage API keys, service keys can't impersonate humans.
- **Row-Level Security in Postgres**: every tenant table carries a FORCEd isolation policy tied to the authenticated organization; the runtime connects as a non-superuser role, so even an application bug can't read another tenant's rows. Proven by the migration smoke test.
- API keys are stored **HMAC-SHA256 hashed** (peppered) and resolved against the database, the raw key is shown exactly once. **Scoped keys** (`events:write`, …) enforced per endpoint; revocation is immediate.
- **Production guards**: the API refuses to boot in production with development credentials, and demo fallbacks are disabled outside development.
- Security headers on every response, CSP on the demo console, strict CORS, request-size limits, **Redis-backed rate limiting** with in-memory fallback.
- **Non-root containers**, daily **database backups** with 14-day retention, and CI runs `pip-audit`, `bandit`, and `npm audit` on every push.

## What the tests check

| Check | What actually runs |
|---|---|
| `python3 -m pytest` | 171 tests: API workflows, both storage backends, human auth + RBAC, idempotency, statistics, connectors |
| `make test-sqlalchemy` | The SQLAlchemy backend exercised on SQLite: parity, tenancy, hashing |
| `make migration-smoke` | Alembic upgrade → downgrade → re-upgrade, plus an RLS test proving tenant A cannot read tenant B |
| `make e2e` | 8 Playwright journeys (incl. register → dashboard → logout) against the production build and a live RLS-enforced Postgres |
| `docker compose restart api` | Ingested events, snapshots, and audit logs survive, persistence is real |

Every screenshot in this README was captured by the E2E suite from the running product.

## Architecture

```text
apps/web                   Next.js 15 dashboard
apps/api                   FastAPI · repository boundary with two backends:
                           in-memory (zero-dep quickstart) and SQLAlchemy/Postgres
services/experiment-engine Lift, SRM, CUPED statistics
services/bandit-service    Thompson Sampling
services/uplift-service    Segment-level uplift baseline
services/mmm-service       Media-mix modeling scaffold
connectors/*               7 adapters (Google Ads, Meta, PostHog, HubSpot, Snowplow, Rudder, webhook)
packages/*                 Shared schemas + Python/TS SDKs
```

Deep dives: [How it works](docs/how-it-works.md) · [Measurement methodology](docs/measurement-methodology.md) · [Self-hosting](docs/self-hosting.md) · [Honest implementation status](docs/implementation-status.md) · [API reference](docs/api-reference.md)

## FAQ

**How is this different from platform ROAS or last-click attribution?**
Platform-reported ROAS credits whatever the platform touched. CreativeLift AI runs real randomized experiments and reports **causal incremental lift**, with confidence intervals, SRM validity checks, and always-valid sequential testing so you can stop early without inflating false positives.

**Can I self-host it?**
Yes, that's the point. `docker compose up` gives you Postgres persistence, migrations, human login, and Row-Level Security multi-tenancy on your own infrastructure. No data leaves your servers.

**Does it work with Meta Ads, Google Ads, PostHog, or my CRM?**
Seven connector adapters ship today (Google Ads, Meta Ads, HubSpot, PostHog, Snowplow, RudderStack, generic webhook). Push raw payloads to `POST /v1/connectors/{id}/sync` from any of them, or pull directly from PostHog. Scheduled sync is on the roadmap.

**Is it production-ready?**
Read the honest answer in [implementation status](docs/implementation-status.md): the measurement loop, auth, RLS tenancy, and persistence are real and tested (171 unit + 8 E2E). Scheduled connectors and OIDC/SSO are still roadmap.

**Do I need an OpenAI key?**
No. A deterministic mock provider powers the quickstart for free; plug any OpenAI-compatible endpoint when you want real AI variant generation with full prompt lineage.

## Roadmap

- **v0.2**: scheduled connector sync and more live pulls (GA, ad platforms), ClickHouse event store, connector UI
- **v0.3**: contextual bandits, MMM calibration, warehouse-native exports

The [implementation status](docs/implementation-status.md) page says plainly what is working, what is demo, and what is scaffold, so you know before you start.

## The skill behind it

The statistics this platform runs on are packaged as an Agent Skill you can use without
deploying anything:

**[incrementality-testing](https://github.com/Hiberius/incrementality-testing)**: sample
ratio mismatch, an always-valid sequential test that survives daily peeking, CUPED
variance reduction, and the geo and holdout designs for channels where you cannot
randomise users. Standard library only, no SciPy.

```
npx skills add Hiberius/incrementality-testing
```

It is one of [ten](https://github.com/Hiberius/hiberius-skills) built the same way.

## Contributing

Issues and PRs welcome, see [CONTRIBUTING.md](CONTRIBUTING.md). Good first areas: a new live connector pull, connector scheduling, contextual bandits, dashboard polish.

## Works well with

- [Post generator](https://github.com/Hiberius/instagram-facebook-post-generator) learns your style from your website and keeps making Instagram and Facebook posts
- [Competitor ads](https://github.com/Hiberius/competitor-ad-intelligence) ranks the rival ads you saved: how long they run, in how many versions and countries

## Who makes this

[Generation L](https://generationl.agency/?utm_source=github&utm_campaign=creativelift-ai) is a lead generation agency in València, run by Christian Calabrò, in design and marketing since 2009. We draw the ads, build the pages and write the code. We make the ads as well as the software that measures them.

**[Get a proposal](https://generationl.agency/get-a-proposal?utm_source=github&utm_campaign=creativelift-ai)** or write to [christian@generationl.agency](mailto:christian@generationl.agency). Christian answers.

## Credits

Built with Claude Fable 5 and OpenAI Codex. The browser tests take the screenshots.

Licensed under [Apache 2.0](LICENSE).
