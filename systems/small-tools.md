# Four smaller tools

Built in 2026 for my own company and for a business in my family.

## Visit records for a companion-care service for seniors

Built in October 2026. The day's visits come from a Google Calendar. On the phone, the companion opens
the client's card, stamps the arrival and the departure, works through the shopping list and the
services, adds the receipts, and a summary of the visit goes out from the phone's own messages. The bill
and the monthly statement come from the same record. A client never signs in: a link shows that one
bill and nothing else. Rates, holidays and lists are data, edited in the app. It is one Cloudflare Worker
with D1, with reminders by web push from a cron job, and people sign in with a PIN on a phone that has
been registered.

## Printing from a web app to a pocket printer

A web app on an Android phone prints straight to a pocket thermal printer over Bluetooth, with no
printer app in between. The maker publishes no protocol for that printer, so I worked it out from a
related one and proved it on the real one in October 2026. It is three small modules that any of my web
apps can take over unchanged, and the visit records above print their slips with it. The tests read back
what would be printed with a second, independent decoder.

## A customer system that works offline on a phone

The customer records of my own company, on one Cloudflare Worker with D1 and R2, in plain JavaScript. It
works with no signal, and a phone that has nothing new costs one database row to sync. Importing a list
again never overwrites what I typed, and never deletes anything because the new list left it out.

## Filing my own mailbox

A script in Google Apps Script files the mail in my company mailbox under a set of labels every fifteen
minutes, whether or not my computer is on. The rules are a list in Gmail's own search syntax, kept apart
from the code. For work on the whole mailbox there is a second tool, in Python. It shows what it would
change before it changes anything, writes each change to a log first, and can put a whole run back the
way it was. Its access to Gmail does not let it delete a message for good. Built in October 2026.

[Back to the portfolio](../README.md)
