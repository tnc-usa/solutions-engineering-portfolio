# NewRoots USA

Seven tools for people settling in the US, live at
[newroots.tnc-usa.com](https://newroots.tnc-usa.com). You pick where you are from, and the tools fit
their answers to that country, across 24 origin countries. I designed and shipped it on my own,
building with AI agents.

| Tool | What it does |
|---|---|
| Flip It | Converts units, metric to US and back |
| Greenbacks | Converts money at current rates |
| Uncle Sam | Finds the sales tax for a ZIP code or town and adds it to what you are buying |
| Kicks | Converts shoe sizes |
| Threads | Converts clothing sizes |
| Cruisin' | Explains US driving rules next to the ones you know |
| Lingo | Explains American terms (switched off for now) |

## How it is built

A hand-built vanilla-JS PWA on Cloudflare Pages. Its one AI tool, the guide to American terms, ran on
the Anthropic Claude API through a Worker that keeps the key server-side, with Turnstile bot
verification, a hard daily spend cap, per-IP rate limiting, input validation, KV response caching and
graceful degradation. The other six tools do not use a model.

Twice the right answer was to take the model out. A bundled 40,000-ZIP dataset does the sales-tax
arithmetic client-side instead, free and instant, with nothing for a model to get wrong. And the
driving rules moved from a runtime AI call to authored static files, one per country, once a
token-heavy language proved unable to finish inside the Worker's time limit: a Greek lookup went from
three failed 26-second attempts to 43 milliseconds.

## Where it stands

Live, and free to use. The AI tool has been switched off since December 15, 2026. The pricing tiers
are on the screen, but no payment is wired up behind them. The whole screen is
translated for eight of the 24 countries, and the rest read it in English.

The longer story is in
[Shipping an AI-powered product solo](../writeups/09_newroots_ai_native_product.md), and the Worker
pattern is in [ai-proxy-worker.js](../code-samples/ai-proxy-worker.js).

[Back to the portfolio](../README.md)
