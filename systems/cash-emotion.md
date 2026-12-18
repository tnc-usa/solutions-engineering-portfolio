# Cash eMotion™

My company's product for armored car operators: six web apps and a developer portal on one sign-in,
live and in daily use in South Africa. I design and build all of it myself, with AI agents for much
of the build.

| App | What it does |
|---|---|
| [BoxRoom™](#boxroom) | The live bag count when a truck comes back to base, and the ATM crew's route |
| [BagBoss™](#bagboss) | The crew's working day on a phone |
| [CashCentre](#cashcentre) | The control room |
| [ATM Operations](#atm-operations) | The ATM dashboard and the partner portal |
| [MySafe™](#mysafe) | The retailer's side of the safe |
| [Cash handover](#cash-handover) | The handover at the cash center, signed by both sides |
| [Developer portal](#developer-portal) | A partner's data, from an endpoint described in plain English |

The product's own public pages are at [tnc-usa.com/modules](https://tnc-usa.com/modules).

The pictures on this page are of Armored Eagle, an armored carrier I made up to show the product. Every
person, store, ATM owner and figure in them is invented.

## How it came about

I first built the crew's app, the control room and the cash handover as low-code apps for a cash
carrier. Low-code was a good way to put its crews on handsets. It could not show two people the same
live count, keep its history long enough to show a trend, or let in anyone outside the business. I
built those parts on Cloudflare first, and then rebuilt the crew's app, the control room and the
handover there as well. Since November 2026 they have all been one product.

## BoxRoom™

When a truck comes back to base, the crewman scans each sealed bag off it and the box room scans each
one in. Both scans land on one count, and every screen shows it in under a second, so a bag still on
the truck is found while the crew is there. Each side signs for its own part with its own PIN. A bag
that was never scanned off is named for the crew to answer, and a scan made after a signature asks
both sides to sign again. ATM returns come in the same way. A supervisor's board shows every route of
the day, a screen on the wall shows the counts to the whole room, and a terminal at the door takes
over when a phone cannot read a seal.

![The vault's screen with five routes and their bag counts, beside the crewman's phone showing five bags still in the truck](images/boxroom.png)

*The box room's screen (this carrier calls it the vault) and the crewman's phone, at the same moment. He has scanned 8 of the 13 bags on route NSH-R01 off the truck, and 6 of them have been received inside.*

The low-code field app syncs on an interval, so a scan crosses devices only after two sync cycles,
which makes a live shared tally impossible by design rather than by configuration. I built the
reconciliation layer as a Cloudflare Worker with one Durable Object per depot per day: colocated
SQLite, WebSocket Hibernation, and an offline-capable PWA with a replay queue. For the first customer
the field app stayed where it was and is still the system of record, updated through an async
write-back. A new customer needs no field app of its own, because the product keeps its own records.
The pattern is in [realtime-coordinator.js](../code-samples/realtime-coordinator.js).

### The ATM crew's route, and reading the slips

The ATM crew works each machine on its route here too, step by step, with the seals scanned and
signed for. The slip a machine prints goes into the sealed bag, and from then on the photograph is
the only copy. A Google Gemini vision model copies out the printed lines while the person is still
there and can take a better picture. Ordinary code then works out what each figure means and checks
it. The split came from testing on real slips: the model read them well and mixed up which figure was
which. Nearly all of the first version's bill was the model's own reasoning rather than the
photographs, so every read now stores what it used.

<img src="images/boxroom-atm-visit.png" width="560" alt="Two phone screens of an ATM visit: the slips to photograph, and the form for the notes loaded and removed">

*One ATM visit: the slips to photograph, then the crew's own count, which is compared with what the slips say.*

## BagBoss™

The crew's app for the whole working day. Each person checks in with their own PIN and scans the
day's change orders, supplies and ATM orders onto the truck, and a seal that is not on the order is
refused with the reason. At a pickup the client signs on the phone, and the seal is scanned again at
the signature, so the declaration names the bag in the client's hand. At a delivery each seal is
scanned at the door and the receiver signs. When a pickup cannot be made, the reason and a photo reach
the office. One list shows what is on the truck right now: loaded, delivered and still to deliver.

A capture is kept on the phone the moment it is saved. If there is no signal it goes out later, as the
person who made it.

This one began as a low-code app. ATM crews already work on the new product, and the rest of the
crew's day is moving over, with both running side by side until the switch.

![Three phone screens: the crew's menu, the day's pickups, and a client signing for a sealed bag](images/bagboss.png)

*The menu, the day's pickups, and a client signing for the bag that has just been scanned.*

## CashCentre

The control room, where the office runs the day from the first load to the ledger. The home screen
shows the day's sites scheduled, collected and still pending. Change orders and supplies are marked
ready to load, no-loads and re-route requests are decided as they come in, and each route sheet is
followed stop by stop until the day is submitted. The ledger holds every transaction with its status
and its slip, and every change made at the desk is on record with the person who made it.

An administrator sets the rest without a developer: which functions are on, how each column of data is
shown, the words, language, currency and colors on the screens, and the keys that let the customer's
own systems read its data.

This one began as a low-code app too.

![The control room's home screen with the day's counts and a progress bar for each route](images/cashcentre.png)

*The home screen a little after noon, with 31 of the day's 38 pickups collected.*

## ATM Operations

The dashboard of the ATM day: every order loaded, completed, returned, missed or not loaded, by route,
with route timing, vehicle usage and billing. Each person sees only the sections and the machines
granted to them, and a partner outside the business has a portal of its own.

Reporting used to sit on a hosted BI tool reading a source system that hard-deletes its own history on
a rolling 30-day window, so there was no backfill and no trend beyond a month. I moved the analytical
store off the source entirely: a Cloudflare Worker plus D1, a ten-minute cron ETL, and the incumbent
bucket logic ported rather than re-derived. It was multi-tenant from the first commit, so a second
customer is one configuration row instead of a rebuild. Building it surfaced a live cross-tenant fault
the incumbent reports had been quietly reproducing, records attributed to the wrong customer in both
directions. The pattern is in [d1-etl-upsert.js](../code-samples/d1-etl-upsert.js).

![The ATM dashboard with a week of orders counted by outcome and by route](images/atm-operations.png)

*A week of orders for one owner of ATMs. The plus beside a count opens the orders behind it.*

## MySafe™

For the store rather than the carrier. The people at the site announce each sealed bag as it goes into
the safe: they scan or key its number, enter the amount and confirm with their own PIN. A manual drop
safe needs no new hardware for it. It is the newest of the six.

![Three phone screens: a deposit being entered, the declaration confirmed with a PIN, and the confirmation](images/mysafe.png)

*A cafe announces a deposit: the amounts, the declaration signed with a PIN, and the instruction to put the bag in the safe.*

## Cash handover

A tablet app for the handover at the cash center. It lists every seal still waiting in the box room
there, each one is scanned as it is handed over, and both sides sign, so the record says who handed
over what. This one also began as a low-code app.

## Developer portal

A partner's developer describes the data they need in plain English. A Gemini model drafts a plan: one
dataset, a fixed list of columns, fixed filters. The plan is corrected against a live sample, and once
it is frozen the endpoint serves that plan and nothing else. The model never writes a query and never
sees a row of data, only the names and types of the columns.

## What they share

- One sign-in. Each person signs with their own PIN and sees only the modules, depots and routes
  granted to them.
- One codebase in two regions. The address a customer signs in at picks its databases, files and live
  objects, in Western Europe or the United States, and the data stays there.
- The whole screen in English or Spanish.
- A new customer, depot or reason code is a row of data.

## Where it stands

The bag count, the ATM crew's route and the ATM dashboard are in daily use in South Africa, and the
rest of the crew's day is moving over from the low-code app.

[Back to the portfolio](../README.md)
