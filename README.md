# Subly

**Stop paying for things you forgot you had.**

A local-first subscription and recurring-spend tracker with trial-end alerts, real monthly burn, category breakdowns, and plain-English cancellation walkthroughs for the services that hide the cancel button.

## Why this exists

The average person forgets they're paying for 3–5 subscriptions they no longer use. Rocket Money is US-only, paid, and reads your bank — most people don't want that. Real voices:

> *"I always forget to cancel and end up paying for apps I don't use... I've tried spreadsheets, calendar reminders, and even sticky notes, but nothing seems to stick."* — [r/Frugal](https://www.reddit.com/r/Frugal/comments/1npd1si/)

> *"I just flushed $120 down the drain on a subscription I forgot to cancel."* — [r/fiaustralia](https://www.reddit.com/r/fiaustralia/comments/1p6178y/)

> *"The charge hit my account. ₹499. Gone. I remember seeing it, thinking 'oh no,' but by then the money was already deducted."* — [r/personalfinanceindia](https://www.reddit.com/r/personalfinanceindia/comments/1tkomdq/)

> *"There's no straightforward cancellation button in the app or on the website. You have to dig through their help pages..."* — [r/whoop](https://www.reddit.com/r/whoop/comments/1vvl8k0/) on dark-pattern cancellation

## What it does

- 💸 **Track every recurring charge** — weekly / monthly / quarterly / yearly, with category tagging
- 🔔 **Trial-end alerts** — trials about to convert are flagged in violet, charges within 7 days flagged red
- 📊 **Real monthly burn** — annualized cost, category breakdown bars, supports 5 currencies (USD, GBP, EUR, INR, AUD)
- 🚪 **Cancel guides** — built-in plain-English cancellation walkthroughs for Netflix, Amazon Prime, Adobe, Whoop, gym chains, and a generic fallback. Difficulty rated 1–5 with the dark patterns called out by name.
- 🔒 **100% local** — `localStorage`, no bank connection, no signup, no telemetry

## Run it

Open `index.html` in any modern browser. No build step.

```bash
python3 -m http.server 8000
# visit http://localhost:8000
```

## Tech

Single self-contained HTML file. Vanilla JS. Multi-currency via static FX snapshot (swappable for a live API). Google Fonts (Inter + JetBrains Mono). No frameworks, no external API calls.

## Cancellation guide sources

Difficulty ratings and steps compiled from real user accounts on r/whoop, r/Costco, r/software, r/Adobestock, and the Consumer Reports dark-pattern audit. The Adobe 50%-cancellation-fee note and Whoop "no cancel button" note are both documented across multiple Reddit threads.

## Roadmap

- Web Push for trial-end reminders (60 / 7 / 1 day before)
- Email-in-a-bank-statement OCR import
- "Suggest cancellations" — flag subs you haven't opened the app for in 30 days

## License

MIT — see [LICENSE](LICENSE).
