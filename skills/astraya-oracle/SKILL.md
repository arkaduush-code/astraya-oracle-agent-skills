---
name: astraya-oracle
description: How an AI agent uses the Astraya Oracle pay-per-call astrology, tarot, numerology, calendar and ephemeris APIs over x402. Covers what the service does, where to discover tools, how payment works and on which networks, how to read live prices, whether tools are read-only, and how errors and retries are billed. Read this before signing any payment.
---

# Astraya Oracle agent skill

This guide tells an agent what to check before it spends money on astrayaoracle.com.

## What the service does

Astraya Oracle sells pay-per-call calculation APIs for AI agents: Western, Vedic, Hellenistic, Chinese and other astrology systems, natal charts and synastry, transits and timing, tarot, numerology, Human Design, lunar and cultural calendars, and ephemeris data computed from astronomical positions. Results are JSON, and some tools return SVG charts. There is no account and no API key: each paid call is paid on its own with an x402 payment.

Readings are for entertainment and self-reflection only.

## Discover tools before you pay

All of these are free to read:

- OpenAPI 3.1 with prices, inputs and outputs: https://astrayaoracle.com/openapi.json
- x402 discovery document (resources, prices, networks, idempotency contract): https://astrayaoracle.com/.well-known/x402
- Machine-readable catalog: https://astrayaoracle.com/api/x402
- llms.txt overview: https://astrayaoracle.com/llms.txt and the full reference https://astrayaoracle.com/llms-full.txt
- Remote MCP server (Streamable HTTP): https://astrayaoracle.com/mcp
- MCP server card: https://astrayaoracle.com/.well-known/mcp/server-card.json
- Free tool finder: https://astrayaoracle.com/api/x402/v1/find-tool?task=<task>
- Free directory: https://astrayaoracle.com/api/x402/v1/directory
- Developer guide: https://astrayaoracle.com/developers and agent overview: https://astrayaoracle.com/agents

Pick the tool whose description matches the question, read its input schema in openapi.json, and check the price in the live 402 offer.

## How payment works

1. Send the request without payment. A paid route answers HTTP 402 with a base64 `PAYMENT-REQUIRED` header that lists the accepted payment options (scheme `exact`, network, asset, amount, payTo).
2. Choose one option and sign it with an x402 client and a wallet that holds the asset on that network.
3. Repeat the same request with the `PAYMENT-SIGNATURE` header. A successful call returns HTTP 200 with JSON, a `PAYMENT-RESPONSE` header and a signed `X-VBL-Receipt` header.

Networks and assets offered in live 402 responses:

- Base (`eip155:8453`): USDC
- Solana (`solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp`): USDC
- Polygon (`eip155:137`): USDC
- Arbitrum (`eip155:42161`): USDC
- Arc Mainnet (`eip155:5042`): USDC or EURC
- Robinhood Chain (`eip155:4663`): USDG

Always use the options and amounts from the 402 response you received, not from this list.

## Prices

Each tool has a fixed price per successful call. Read it from the 402 offer, from `price_usd` in https://astrayaoracle.com/.well-known/x402, or from `x-payment-info.price.amount` in openapi.json. Never assume a price.

Live catalog range when this guide was written (2026-12-21): from $0.01 to $0.12 per call. Most single readings cost $0.02. Bundles that combine several readings cost more, up to $0.12.

## Read-only tools and tools with side effects

The paid API tools take the birth data, date, place or question you send, compute the result and return it. They do not publish content, start scheduled jobs or send messages. The server keeps payment, idempotency and receipt records for billing and retries, as described below. Some tools build text meant for a notification or webhook, but they only return that payload; delivering it is up to the caller.

## Errors, charging and retries

- An x402 payment is settled only after the route handler answered with an HTTP status below 400. HTTP 402 quotes, validation errors and 4xx/5xx responses are not settled, so a failed call is not charged.
- Optional `Idempotency-Key` header (1 to 255 visible ASCII characters): a retry with the same key and the same request returns the stored paid response for 24 hours without a second charge, with `Idempotent-Replayed: true`. The same key with a different request returns 422. A retry while the first call is still running returns 409. Neither is charged.
- After a network timeout, resend the same `PAYMENT-SIGNATURE` with the same `Idempotency-Key`. Reusing a settled payment without the same key is rejected with 409 and is not charged again. Sign a new payment only if the earlier authorization expired or failed.
- Machine-readable contract: the `idempotency` object in https://astrayaoracle.com/.well-known/x402.
- Receipts can be verified at https://astrayaoracle.com/trust/.

## Examples

Prices below were read from live data on 2026-12-21. Confirm them in the 402 offer.

1. Horoscope by sign, $0.02.
   `GET https://astrayaoracle.com/api/x402/v1/horoscope?sign=leo` (optional `period` and `lang`).

2. Sunrise, sunset and twilight times, $0.01.
   `POST https://astrayaoracle.com/api/x402/v1/sky/sun-times` with body `{"date":"2026-12-22","lat":52.23,"lon":21.01,"timezone":"Europe/Warsaw"}`.

3. Tarot card of the day, $0.02.
   `GET https://astrayaoracle.com/api/x402/v1/tarot/daily` (optional `lang`).

For each example: send the request, read the 402 offer, sign one option, and retry with `PAYMENT-SIGNATURE`.

## Birth Chart of the Internet

Explore the free [exhibit](https://astrayaoracle.com/internet-birth-chart) for three historical charts, readings and sources.

POST JSON to https://astrayaoracle.com/api/x402/v1/internet/birth-chart for $0.03 per successful x402 call. Send the request without payment, check the HTTP 402 PAYMENT-REQUIRED header, sign one accepted option and retry the same request with PAYMENT-SIGNATURE.

Choose exactly one of `milestone`, `moment_utc` or `date`. The milestone names are `arpanet-first-message`, `web-public-announcement` and `web-public-domain`. Each uses its own time and place. Only `title` and `size` can be added to a milestone. Preserve the assumptions in `data.subject.note` when quoting a chart.

```json
{"milestone":"arpanet-first-message"}
```

```json
{"title":"First broadcast","moment_utc":"2000-01-01T00:00:00Z","lat":51.48,"lon":0,"place":"Greenwich"}
```

```json
{"date":"1993-04-30"}
```

Use years 1900 through 2100. Optional labels are limited to 80 characters for title and 60 for place. The SVG size defaults to 800 pixels and accepts integers from 400 through 1200.

Read data.svg, data.sha256_svg, data.planets, data.aspects and data.reading. The reading is symbolic and intended for reflection. Planetary positions are approximate. Houses, ascendant and midheaven require both coordinates and an exact time. Set time_known to false for an approximate instant. At the geographic poles, the chart omits houses and angles. A date alone uses noon UTC. If moon_sign_uncertain is true, report both entries in moon_signs. Invalid JSON requests return 422 with charged false before payment. An empty unsigned request only requests a price quote.

For entertainment and self-reflection only.
