# Ask Bruce

A free-first, mobile-friendly horse-racing namesake and accumulator helper.

## Current MVP

- Name-based matching against a racecard supplied by the user.
- Supports multiple names and doubles through six-folds.
- Decimal odds and potential-return calculator.
- Explicitly labels odds as user-supplied; no fabricated live runners, odds, or form.
- Responsible-gambling notice and 18+ positioning.
- No database, paid AI API, or third-party subscription required.

## Run locally

Open `index.html` in a browser.

## Deploy free with Cloudflare Pages

1. In Cloudflare, open **Workers & Pages → Create → Pages → Connect to Git**.
2. Select `Gilly-Glitch/ask-bruce`.
3. Framework preset: **None**.
4. Build command: leave blank.
5. Build output directory: `/`.
6. Save and deploy.

The site is static and requires no environment variables.

## Important limitations

This first version does not fetch live racecards, independently verify runners, or retrieve live bookmaker odds. The user must paste current racecard details and prices. Do not treat name matching as a prediction. A free, lawful, reliable data source must be assessed before adding automatic racecard/odds retrieval.

## Cost target

Designed to run on free static hosting with no paid API calls and no database. Provider terms, availability, and free-tier limits must be checked before any integration.
