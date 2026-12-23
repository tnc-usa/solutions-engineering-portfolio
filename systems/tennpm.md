# TennPM

My company's product for companies that manage short-term rentals: one web app that runs a home between
checkout and check-in, the cleaning, the inspection, the supplies and the repairs. It is live, in English
and Spanish. I design and build all of it myself, with AI agents for much of the build.

Its website is [tennpm.com](https://tennpm.com).

| Part | What it does |
|---|---|
| Inspections | Room by room, each standard is answered Good, Problem or N/A, with a photo where proof matters and a before and after photo on every correction. The report goes out as a link or a PDF, in either language and in the company's own colors. |
| Cleaning roster | The day with the soonest arrival at the top, the week by person, and a warning when guests are close or nobody is assigned. Cleaners see only their own homes. |
| Reported problems | Anyone can report one. It has a person and a due time, moves to the next person up when it is late, and closes only with a note or a photo of the result, or a stated reason. |
| Supplies | The store, what each housekeeper carries and the closet in each home, all counted. What a cleaning uses comes off by itself, and one tap turns low stock into an order. |
| Home inventory | Every room's furniture, linen, kitchen and appliances, with warranty and service dates. A service that falls due becomes a problem by itself. |
| Breakages and who pays | The guest, the owner, a supplier or the company, with the photos and receipts on one page and the last day to claim worked out from the checkout. |
| Work orders and buying | A quote, a date and photos of the result. Each rank approves up to its own limit, and above it the job waits for the next person up. |
| The guest's page | A guest scans the code in the home, says what is wrong and reads the answer on the same page. No app and no sign-in. |
| Wi-Fi, codes and house information | Door codes are locked away. Managers see them, cleaners only around their own job, and every look is recorded. |

The pictures on this page come from the product's website. They are drawn after the real screens, and
the homes and the people in them are made up.

## When a home is guest-ready

A home cannot be marked guest-ready while a standard is unanswered, a photo it asks for is missing, a
correction has no photo of the result or an urgent problem is open. That rule is one small function,
and both sides run it. The phone uses it to show the person what is still missing. The server uses it to
decide, from the answers it has stored, so the phone's word is never taken for it.

![An inspection screen that refuses to call a home guest-ready, two kitchen standards, and a cleaner's day written in Spanish](images/tennpm-inspection.png)

*An inspection under way. The home can't be declared ready yet: 12 standards are not checked and one problem is open. On the right, two of the kitchen's standards, and a cleaner's day written in the language she reads.*

## From a guest's message to the answer

The guest's page asks for no name and no number. What the guest writes reaches the company as a problem
with a person and a due time, and an urgent one rings on the phone of whoever has to deal with it. If it
runs late it moves to the next person up. When it is closed, the guest reads the answer on the page
where they asked.

![A guest reports a cold hot tub, the alert and the job on the team's side, and the answer the guest reads](images/tennpm-guest.png)

*A guest reports a cold hot tub, the job goes to a person with a due time, and the answer comes back on the guest's own page.*

## Supplies, inventory and breakages

![The store after three cleanings with two items running low, a home's inventory, and a breakage with the last day to ask for it](images/tennpm-supplies.png)

*The store after three cleanings: two items are running low, and the list says what to buy. On the right, what one home should hold, and a breakage with the last day to ask for it.*

## How it is built

- A Cloudflare Worker with a D1 database and R2 for the photos, in plain JavaScript without a framework.
  The data is kept in the United States.
- Inspecting, cleaning and reporting keep working with no signal and send themselves later. Every record
  gets its id on the phone, so what is sent twice counts once, and the tests send every write twice. One
  call that gets stuck does not hold up the rest. Planning and assigning need a connection.
- Roles, permissions, checklists and companies are rows of data, so a new customer needs no code. Each
  company has its own name, colors and logo, and everybody in it sees that company alone.
- The alert that wakes a phone carries no words. The phone asks the server what is new and shows it in
  that person's language, so nothing about a home passes through the push service.
- People choose their own PIN, through a link that works once.

## Beside a booking system

TennPM runs beside the booking system a company already has and takes the place of none. Once that
booking system has approved us, TennPM can read the homes from it, so that nobody types them in twice.
It only reads.

## The website

I built [tennpm.com](https://tennpm.com) too: a Cloudflare Worker with plain HTML, one stylesheet and one
script, with no cookies, no trackers and nothing loaded from another company's server. Two parts of the
app can be tried on its front page: a home that refuses to be called ready, and a supply shelf that
empties with every cleaning until the list says what to buy.

## Where it stands

The app has been live since December 22, 2026, with its first company starting on it, and the website
since December 23.

[Back to the portfolio](../README.md)
