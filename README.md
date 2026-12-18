# Sean Newton, Portfolio of Production Builds

I build operational software: the systems that run the work, not the ones that report on it
afterwards. Real-time coordination on Cloudflare Workers and Durable Objects, SQL data
platforms fed by scheduled ETL, AI wired into live products behind real cost controls, route
optimization on Google Cloud Fleet Routing, and mobile capture for crews in the field. Across
everything I have built, the software has served more than 10,000 sites, 140 routes and 150 vehicles.

The stack follows the problem. I have shipped on edge compute, on Google Cloud, and on
low-code where low-code genuinely fits, and the interesting engineering is nearly always in
knowing which of those a given layer actually needs.

Three things sit behind that, and they are one career rather than three. Nearly two decades in
design: CAD kitchens and fitted furniture, and then the regional agency for the design system
itself. A sales record that runs from high-net-worth property through to enterprise B2B. And
the engineering above. Designing a specification with a customer in front of you and pricing it
while they watch is where the configurator instinct came from, and it is why I can run the
discovery as well as the build.

This repository is the hub for my written work and a set of representative, sanitized code
samples from the systems described below. Client engagements are generalized: no client names or
data appear here, the only figures are totals across everything I have built, and one engagement is
under an NDA and is described only in general terms.

## Systems I have built

**Cash eMotion™, one product for armored car operators** (live,
[tnc-usa.com/modules](https://tnc-usa.com/modules))
Since November 2026 the next three systems are parts of one product, beside the crew's phone app and
the office's control room. A capture made with no signal stays on the phone and goes out later as the
person who made it. Each person signs with their own PIN and sees only the modules, depots and routes
granted to them. A new customer, depot or reason code is a row of data. One codebase serves two
regions: the address a customer signs in at picks its databases, files and live objects, in Western
Europe or the United States, and the data stays there. The whole screen reads in English or Spanish.
ATM crews already work on it, and the rest of the crew's day is moving over from the low-code app,
with both running side by side until the switch.

**Real-time reconciliation at depot handover** (`boxroom`, a module of the above, live)
Two people counting the same sealed bags on two devices, with no shared view between them.
The existing field app syncs on an interval, so a scan crosses devices only after two sync
cycles, which makes a live shared tally impossible by design rather than by configuration.
Built the reconciliation layer as a Cloudflare Worker with one Durable Object per depot per
day: colocated SQLite, WebSocket Hibernation, and an offline-capable PWA with a replay queue.
A scan on any device lands on every other screen in under a second. For the first customer the
field app stayed where it was and is still the system of record, updated through an async
write-back. A new customer needs no field app of its own, because the product keeps its own records.

**ATM operations warehouse and partner portal** (`atmops`, a module of the above, live)
Reporting sat on a hosted BI tool reading a source system that hard-deletes its own history
on a rolling 30-day window, so there is no backfill and no trend beyond a month. Moved the
analytical store off the source entirely: Cloudflare Worker plus D1, a ten-minute cron ETL,
and the incumbent bucket logic ported rather than re-derived. Multi-tenant from the first
commit, so a second customer is one configuration row instead of a rebuild. Building it
surfaced a live cross-tenant fault the incumbent reports had been quietly reproducing,
records attributed to the wrong customer in both directions.

**Reading the slips crews photograph** (a part of the same product, live)
The slip a machine prints goes into the sealed bag, and from then on the photograph is the only
copy. A Google Gemini vision model copies out the printed lines while the person is still there and
can take a better picture. Ordinary code then works out what each figure means and checks it. The
split came from testing on real slips: the model read them well and mixed up which figure was which.
Nearly all of the first version's bill was the model's own reasoning rather than the photographs, so
every read now stores what it used.

**NewRoots USA** (live at [newroots.tnc-usa.com](https://newroots.tnc-usa.com))
A PWA with seven tools for people settling in the US, localized across 24 origin countries and
built with AI agents. Hand-built vanilla-JS front end on Cloudflare Pages. Its one AI tool, a guide
to American terms, ran on the Anthropic Claude API through a Worker that keeps the key server-side,
with Turnstile bot verification, a hard daily spend cap, per-IP rate limiting, input validation, KV
response caching and graceful degradation. It is switched off for now; the other six tools do not
use a model. Twice the right answer was to take the model out. A bundled 40,000-ZIP dataset does the sales-tax
arithmetic client-side instead: free, instant, and impossible to get wrong. And the driving
rules moved from a runtime AI call to authored static files, one per country, once a
token-heavy language proved unable to finish inside the Worker's time limit: a Greek lookup
went from three failed 26-second attempts to 43 milliseconds.

**A betting assistant that never places a bet** (`betcha`, run live in September 2026, now mothballed)
A personal tool for my own sports betting in Tennessee, where it is licensed. It reads prices
from a licensed odds aggregator, removes the bookmaker's margin from a sharp reference price,
flags the lines a sportsbook has mispriced against that consensus, sizes the stake by
fractional Kelly, keeps the ledger, grades each bet from the scores, and records closing line
value, which is the measure of whether the process works. Human-in-the-loop is the design:
nothing in it logs in to a sportsbook or places a wager, and I placed every bet by hand. A
Cloudflare Worker with D1, four cron jobs and a phone-first PWA; bet slips read from a
screenshot by a Claude vision model; a metered API client with a budget floor that stops
visibly rather than falling back to anything dearer; every sport, book and threshold a
config row. Player props were built, measured, found to carry no more edge than the main
markets, and left switched off. I mothballed it after a week of live use, because recording
each bet twice, once at the book and once in the app, was a chore, and I wrote the revival
procedure down before switching anything off.

**Route optimization for cash-in-transit** (under NDA, described in general terms)
A cloud optimizer returns an ordered list of stops, not a schedule an operation can run.
Google Cloud Fleet Routing solves the geometry; the constraint layer above it is custom, and
that is where the engineering lives: capacity ceilings, per-location time windows, stop
consolidation, precedence, automatic diversion handling, and a crew and vehicle allocator
working under hard rules, over a relational model of roughly 35 tables. The pipeline is
idempotent, so it can be re-run on the same day's data and safely left on a schedule.

**Reporting layer over a live operational backend** (part-built, parked since July 2026)
A device-agnostic PWA that renders print-ready PDF reports over a live Sheets backend through
a thin JSON bridge, deliberately on a different stack to the operational apps it reports on.
Auth is email and password with PBKDF2 hashing, HMAC sessions, token-version revocation,
Turnstile, formula-injection sanitizing, and enumeration-neutral registration, all hardened
after an adversarial security review I commissioned against my own build.

**Thirteen low-code apps for five businesses and my own company**
A crew app, a control room and a cash handover signed by both sides for a cash carrier, with IoT
monitoring and settlement behind them; alarm monitoring for a smart-safe manufacturer's machines in
the field; daily planning for a regional cash-in-transit operator; a pool company's ERP; and a
dumpster rental company's orders. The carrier's five apps share one backend and are still in use.
Low-code was a good way to put crews on handsets. It was the wrong call for real-time state, for
analytics, and for anything an external party has to reach, which is why the systems at the top are
not built on it, and why the crew's app is moving to Cloudflare as well.

**[tnc-usa.com](https://www.tnc-usa.com)**
The TNC Software LLC site, written for independent armored car operators: what the software does, a
plain guide to the Federal Reserve's E-Manifest, and a public page for each module, served by the
product itself on the same domain. Cloudflare Pages, with a Google Apps Script lead-capture backend
(honeypot-filtered, logged to Sheets, email notification).

## Concepts in exploration

Not built. Research, measurement and specification only.

**A home-services marketplace built on a binding price**
Recurring exterior property maintenance in the US, mowing first: the price quoted is the
price paid, and payment is released on proof that the work was done. A viability assessment,
a data-model specification and screen designs exist. There is no code yet, deliberately: a
manual concierge test of the idea gates the build.

**A courier that runs a timetable instead of a route**
A subscription courier on a fixed circuit along one commercial road, serving only the
right-hand side of each leg, so one up-and-down circuit covers both sides with no left turns
across traffic. The constraint removes the vehicle-routing problem: a stop is a position along
a line plus a side, so a manifest is a sort, and the service can publish a timetable rather
than an estimated arrival. Corridor business density was measured from open map data with
reproducible queries, and the measurement overturned the founding fixed-mileage design.

## Writeups

- **[Putting route optimization into production for cash-in-transit](writeups/01_route_optimization.md)**:
  where a cloud route optimizer ends and the real engineering begins, the constraint layer,
  allocating crews under hard rules, and the idempotency that lets you automate without fear.

- **[The engineering discipline low-code is missing](writeups/02_engineering_discipline_lowcode.md)**:
  version control for cloud-editor code, idempotency, and self-documenting systems across a
  production estate.

- **[One person, thirteen production apps, and a desk full of AI agents](writeups/03_ai_native_solo_portfolio.md)**:
  what AI-native delivery means in practice, and what it does not.

- **[I built the software for a job I had done myself](writeups/08_bali_pools_erp.md)**:
  I started a pool business with a pickup and did the diagnosis and the repairs myself. I
  designed and wrote the ERP system we ran the company on and the technician's field app, and
  sold the business eight years later. Why the system came first and the growth followed it, and
  where the line really falls between the part of an expert process you can turn into a question
  and the part you cannot.

- **[Shipping an AI-powered product solo: the parts that aren't the AI](writeups/09_newroots_ai_native_product.md)**:
  the operational shell around a live LLM endpoint, server-side keys, spend caps, rate limits,
  caching, graceful degradation, and why you pin a model alias rather than a dated snapshot.

## Code samples

Representative, runnable samples of the patterns behind the systems above. Synthetic
configuration, no client data. See [code-samples/README.md](code-samples/README.md).

- **[realtime-coordinator.js](code-samples/realtime-coordinator.js)**: the Durable Object
  pattern behind live shared state. Colocated SQLite, WebSocket Hibernation so idle sockets
  cost nothing, monotonic sequencing, idempotent scan handling, and a replay endpoint that
  lets a client that missed messages catch up without a full refetch.
- **[d1-etl-upsert.js](code-samples/d1-etl-upsert.js)**: the scheduled ETL pattern behind a
  warehouse whose source deletes its own history. Watermarked incremental pulls, in-JS dedupe,
  multi-row upserts batched under D1's bound-parameter ceiling, an explicit quarantine bucket
  for unresolvable rows, and a run log that makes a partial failure visible.
- **[ai-proxy-worker.js](code-samples/ai-proxy-worker.js)**: a Cloudflare Worker fronting the
  Anthropic Claude API for a public, unauthenticated app. Server-side keys, a hard daily spend
  cap, per-IP rate limiting, input validation, KV caching, and graceful degradation.
- **[drift-indexer.gs](code-samples/drift-indexer.gs)**: version control for code that lives
  in a cloud editor. Reads live Apps Script source through the Apps Script API, fingerprints
  it, and reports drift against a stored baseline.
- **[drive-backup.gs](code-samples/drive-backup.gs)**: config-driven disaster-recovery backup
  with per-source scheduling, dynamic header mapping, per-item error isolation, and an audit
  log.
- **[idempotent-pipeline.gs](code-samples/idempotent-pipeline.gs)**: the skeleton every
  scheduled job follows. One lock, isolated stages, change-detected key-based writes, anchored
  output paths, and a dry-run flag.

## What I build

- Real-time coordination on Cloudflare Workers and Durable Objects: colocated SQLite,
  WebSocket Hibernation, offline-capable PWAs with replay queues, sub-second shared state.
- Analytical stores on D1 with scheduled ETL, multi-tenancy from the first commit, and
  reconciliation against the incumbent report before anything is switched over.
- AI inside products, on Google's Gemini and Anthropic's Claude: reading photographed
  slips, server-side proxying, hard cost caps, rate limiting, response caching and bot protection,
  plus the judgment to say when a bundled dataset beats a model call.
- Production route optimization on Google Cloud Fleet Routing with a custom constraint solver
  and crew and vehicle allocator.
- Two-way API integration, OAuth2 service accounts, webhooks, idempotent ETL, and BigQuery
  analytics.
- AI-native delivery: research, prototyping, documentation and much of the build run through AI
  agents (Claude Code, MCP-connected tools, multi-agent workflows).
- Founder and operator: I have co-founded businesses, built the software that ran them, and
  sold them. The systems I built let owner-run companies operate remotely.
- Pre-sales discovery, solution design, demos and proof-of-value delivery, behind a career
  sales record across enterprise B2B and high-net-worth markets.

## Contact

Sean Newton, Tennessee, USA
sean@tnc-usa.com · [tnc-usa.com](https://www.tnc-usa.com) ·
[newroots.tnc-usa.com](https://newroots.tnc-usa.com)
