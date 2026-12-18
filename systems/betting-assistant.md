# A betting assistant that never places a bet

A personal tool for my own sports betting in Tennessee, where it is licensed. I ran it live for a week
in September 2026 and then mothballed it.

## What it does

It reads prices from a licensed odds aggregator, removes the bookmaker's margin from a sharp reference
price, flags the lines a sportsbook has mispriced against that consensus, sizes the stake by
fractional Kelly, keeps the ledger, grades each bet from the scores, and records closing line value,
which is the measure of whether the process works. Human-in-the-loop is the design: nothing in it logs
in to a sportsbook or places a wager, and I placed every bet by hand.

## How it is built

A Cloudflare Worker with D1, four cron jobs and a phone-first PWA; bet slips read from a screenshot by
a Claude vision model; a metered API client with a budget floor that stops visibly rather than falling
back to anything dearer; every sport, book and threshold a config row.

## What I learned

Player props were built, measured, found to carry no more edge than the main markets, and left switched
off. I mothballed the whole thing after a week of live use, because recording each bet twice, once at
the book and once in the app, was a chore, and I wrote the revival procedure down before switching
anything off.

[Back to the portfolio](../README.md)
