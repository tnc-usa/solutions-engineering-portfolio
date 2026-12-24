# Sean Newton, Portfolio of Production Builds

I build operational software: the systems that run the work, not the ones that report on it
afterwards. Real-time coordination on Cloudflare Workers and Durable Objects, SQL data
platforms fed by scheduled ETL, AI wired into live products behind real cost controls, route
optimization on Google Cloud Fleet Routing, and mobile capture for crews in the field. Across
everything I have built, the software has served more than 10,000 sites, 140 routes and 150 vehicles.

## The systems, by name

**[Cash eMotion™](systems/cash-emotion.md)** is my company's product for armored car operators: six
web apps and a developer portal on one sign-in, live and in daily use in South Africa.

| App | What it does |
|---|---|
| [BoxRoom™](systems/cash-emotion.md#boxroom) | One live count of every sealed bag when a truck comes back to base, on every screen in under a second. The ATM crew works its route in it too. |
| [BagBoss™](systems/cash-emotion.md#bagboss) | The crew's working day on a phone: every load, pickup and delivery scanned and signed for, with or without a signal. |
| [CashCentre](systems/cash-emotion.md#cashcentre) | The control room: the day's sites, orders, route sheets and ledger. |
| [ATM Operations](systems/cash-emotion.md#atm-operations) | A dashboard and a partner portal over a data warehouse of its own. |
| [MySafe™](systems/cash-emotion.md#mysafe) | For the retailer, whose staff announce each sealed bag as it goes into the safe. |
| [Cash handover](systems/cash-emotion.md#cash-handover) | On a tablet at the cash center: each seal scanned as it changes hands, and both sides sign. |
| [Developer portal](systems/cash-emotion.md#developer-portal) | A partner describes the data it needs in plain English and gets an endpoint that serves that and nothing else. |

**[TennPM](systems/tennpm.md)** is my company's product for companies that manage short-term rentals, live
since December 2026: one web app, in English and Spanish, for the cleaning, the inspection, the supplies
and the repairs between checkout and check-in.

The others, each with its own page or writeup:

| System | What it is |
|---|---|
| [NewRoots USA](systems/newroots-usa.md) | Seven tools for people settling in the US, live. |
| [Route planning for cash-in-transit](writeups/01_route_optimization.md) | Daily plans for crews and vehicles on Google Cloud, under NDA and described in general terms. |
| [FLOW](writeups/08_bali_pools_erp.md) | The ERP system and the technician's app that my own pool company ran on. |
| [A betting assistant that never places a bet](systems/betting-assistant.md) | A personal tool, run live in September 2026 and now mothballed. |
| [Four smaller tools](systems/small-tools.md) | Visit records for a companion-care service for seniors, printing from a web app to a pocket printer, a customer system that works offline on a phone, and a script that files my mailbox. |
| [Thirteen low-code apps](writeups/02_engineering_discipline_lowcode.md) | For five businesses and my own company. I have since rebuilt three of them as web apps of Cash eMotion. |

## How I came to build them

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

**Cash eMotion™, one product for armored car operators** (live; [its page here](systems/cash-emotion.md),
[its public pages](https://tnc-usa.com/modules))
The bag count is a Cloudflare Worker with one Durable Object per depot per day, so a scan on any device
lands on every other screen in under a second. The ATM dashboard reads a D1 warehouse fed by a
ten-minute cron ETL, because the source it reports on deletes its own history after 30 days. A Google
Gemini vision model copies out the slips crews photograph, and ordinary code works out what each figure
means and checks it. One codebase serves two regions, each customer's data stays in its own, and a new
customer is a row of data. The page says what each app does and why it is built that way.

**TennPM, one app between checkout and check-in** (live; [its page here](systems/tennpm.md),
[its website](https://tennpm.com))
A web app for companies that manage short-term rentals. A home cannot be marked guest-ready while a
standard is unanswered, a correction has no photo of the result or an urgent problem is open, and the
server works that out from the answers it has stored rather than taking the phone's word for it.
Inspecting, cleaning and reporting keep working with no signal, and every record gets its id on the
phone, so what is sent twice counts once. It is a Cloudflare Worker with D1 and R2 in plain JavaScript,
and roles, checklists and companies are rows of data, so a new customer needs no code.

**NewRoots USA** (live at [newroots.tnc-usa.com](https://newroots.tnc-usa.com); [its page here](systems/newroots-usa.md))
A PWA with seven tools for people settling in the US, localized across 24 origin countries and built
with AI agents. Its one AI tool ran on the Anthropic Claude API through a Worker with a hard daily
spend cap, rate limiting and caching, and is switched off for now. Twice the right answer was to take
the model out, for a bundled dataset and for static files.

**A betting assistant that never places a bet** (`betcha`, run live in September 2026, now mothballed;
[its page here](systems/betting-assistant.md))
A personal tool for my own sports betting in Tennessee, where it is licensed. It compares prices, flags
the lines a sportsbook has mispriced, sizes the stake, keeps the ledger and grades each bet from the
scores. I placed every bet by hand, and nothing in it can place one.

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
analytics, and for anything an external party has to reach. I have since rebuilt the crew app, the
control room and the handover on Cloudflare, as web apps of Cash eMotion, and the ATM dashboard there
replaced hosted reports.

**[tnc-usa.com](https://www.tnc-usa.com)**
The TNC Software LLC site, written for independent armored car operators: what the software does, a
plain guide to the Federal Reserve's E-Manifest, and a public page for each module, served by the
product itself on the same domain. Cloudflare Pages, with a Google Apps Script lead-capture backend
(honeypot-filtered, logged to Sheets, email notification).

## Concepts in exploration

Not built as products. So far they are research, measurement and specification, and in one case a test
that can be played.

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

**A darts scorer you talk to**
The player says what they hit, the app keeps the score, and the television shows the board while an AI
caller comments on the game. Ordinary code holds the score, and a language model never decides one. In
December 2026 I built a test of one game that can be played: the players join by scanning a QR code with
their phones, and it runs on Cloudflare Workers, Durable Objects and Workers AI. The product itself is not
built. Behind it are a feasibility study and a catalog of darts games with their rules.

**An artificial window for rooms with no daylight**
A screen in a real window frame, run by a small computer, that shows a view and lights the room to match.
So far there is research and two design notes: how much light a screen can give, what a maker may say
about light and health, and who already sells one. I had started from the idea that nobody sells one at
an ordinary price. A company in Japan does, so mine became a larger window that is bought once, with no
subscription.

**A network of small indoor farms for restaurants**
A way to grow microgreens for nearby restaurants: one central depot sows and germinates the trays, people
with a small indoor space finish and harvest them, and a QR code on each tray follows it from the seed to
the kitchen. It began as lettuce grown outdoors in people's gardens. The arithmetic showed that driving
between scattered gardens would use up the margin, so the crop and the layout changed. The one condition
I set is that it has to be profitable and fair for everyone in it.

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
- Web apps for people who work on a phone, in English and Spanish, that keep working with no signal:
  ids made on the phone, writes that can safely be sent twice, and the rules that matter decided on the
  server.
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
- Founder and operator: I have co-founded and owned businesses and built the software that ran them. I
  sold the most recent, a pool service company, in 2024, and its system let us run it remotely when we
  pleased.
- Pre-sales discovery, solution design, demos and proof-of-value delivery, behind a career
  sales record across enterprise B2B and high-net-worth markets.

## Contact

Sean Newton, Tennessee, USA
sean@tnc-usa.com · [tnc-usa.com](https://www.tnc-usa.com) · [tennpm.com](https://tennpm.com) ·
[newroots.tnc-usa.com](https://newroots.tnc-usa.com)
