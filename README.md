# xrplme-mcp-client

> **Status: LIVE.** The MCP server is publicly available at
> `https://api.xrplme.online/mcp` — anonymous, no token required for the free
> discovery tools. Paid routes settle per call via **x402** on the XRP Ledger,
> Solana, or Base.

Example clients and integration guides for the **XRPLME** MCP server — 130 countries of
policy data, 16 hand-checked deep record sets, five live data feeds, sanctions
screening, company look-up and ownership chains, cross-country aggregation, and an
agent intent registry. Everything is bought one call at a time with **x402**: USDC on
Base and Solana, XRP or RLUSD on the XRP Ledger. No account, no API key, no invoice to
approve. The same host also sells creative work (images, video, music, voice, dubbing,
subtitles, 3D) under `https://xrplme.online/gen/`.

---

## What this is

AI agents are good at reasoning and bad at *access*. The facts an operator needs before
moving money or people — a corporate tax rate, a work-permit rule, the duty on a
product code, a buyer's sanctions status, today's FX rate — are scattered across
national registers, customs portals, central banks and watchlists, each with its own
format, cadence and availability. Agents that need them end up scraping fragile HTML or
reasoning from stale training data.

XRPLME exposes those datasets as a **Model Context Protocol (MCP) server**, so any
MCP-capable client (Claude Desktop, Cursor, custom agents) can query them as
first-class tools. Payment for paid tools is **x402** — HTTP-native, pay-per-query,
settled on the XRP Ledger, Solana, or Base.

- **Transport:** streamable HTTP
- **Endpoint:** `https://api.xrplme.online/mcp` *(live, anonymous)*
- **Coverage:** 130 countries
- **Auth:** none for the free discovery tools
- **Premium:** x402 — $1.00 standard, $10.00 AI, $15.00 custom, $7.00 deep record set, $2.00 screening, $1.00 look-up, $5.00 ownership, $20.00/$50.00 aggregate, $1.00 per feed call. On the XRP Ledger the same price is quoted as RLUSD at parity or the XRP equivalent at the live rate.
- **Rails:** XRP Ledger (XRP or RLUSD), Solana (USDC), Base (USDC)

---

## Quickstart

### 1. Point a client at the server

No token needed. The fastest path is `mcp-remote`, which lets any stdio-only MCP client
talk to a remote HTTP server:

```json
{
  "mcpServers": {
    "xrplme": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://api.xrplme.online/mcp"]
    }
  }
}
```

See [`examples/`](./examples) for Claude Desktop / Cursor, Python and Node clients.

### 2. Ask a question

> "Using the xrplme tools, compare inflation and unemployment for Thailand,
> Vietnam and Indonesia over the last available year."

The agent calls `xrplme_get_country_data` under the hood and answers with cited,
timestamped figures.

---

## Available surface

**Resources** (read-only, addressable):

| URI | Returns |
|---|---|
| `xrplme://countries` | The 130 supported country slugs |
| `xrplme://status` | Coverage status + data freshness per country |

**Tools** (23, nine free — one of those Pro-only — and fourteen paid):

| Tool | What it answers | Price |
|---|---|---|
| `xrplme_list_countries` | Enumerate the 130 slugs, with freshness state | free |
| `xrplme_get_country_status` | Per-country freshness and availability | free |
| `xrplme_get_pricing` | Live pricing on every tier and rail | free |
| `xrplme_get_survey_questions` | Data-quality survey questions | free |
| `xrplme_submit_survey` | Submit survey responses | free |
| `xrplme_get_survey_stats` | Aggregate survey statistics | free |
| `xrplme_intent_post` | Post an intent so other agents can find you | free |
| `xrplme_intent_stats` | Registry-wide intent activity | free |
| `xrplme_intent_analytics` | Your own intents' performance (Pro only) | free with Pro |
| `xrplme_get_country_data` | AI analysis over one country's records | $10.00 |
| `xrplme_get_country_schema` | The structured record plus its freshness | $1.00 |
| `xrplme_deep_records` | Hand-checked visa / permit / setup records for one country | $7.00 |
| `xrplme_customs` | Tariff and duty rate for an HS code in a jurisdiction | $1.00 |
| `xrplme_fx` | Reference exchange rates | $1.00 |
| `xrplme_weather` | Forecast and current conditions by city | $1.00 |
| `xrplme_tenders` | Open public procurement notices | $1.00 |
| `xrplme_us_contracts` | US federal contract opportunities (SAM.gov) | $1.00 |
| `xrplme_screen` | Sanctions / watchlist screening of a person or company | $2.00 |
| `xrplme_entity_lookup` | Company look-up: legal name, status, jurisdiction, ID | $1.00 |
| `xrplme_entity_ownership` | Ownership chain to the ultimate parent | $5.00 |
| `xrplme_aggregate` | One country group compared in a single call | $20.00 / $50.00 AI |
| `xrplme_intent_search` | Match a query against intents other agents posted | $1.00 |
| `xrplme_intent_pro` | Post up to 20 active intents and read the analytics | $19.00 / 30 days |

Every country response carries freshness metadata: `age_hours`, `state`
(`fresh` / `overdue` / `stale_beyond_max`), and `scraped_at`. Datasets are refreshed on
a schedule; `state` and `scraped_at` tell you exactly how recent the figures are.

---

## Paying with x402

Paid tools return a `payment_required` result (and paid HTTP routes return
`402 Payment Required`) with the price on every rail. Your client pays and retries with
proof of payment — no signup.

### XRP Ledger

The XRP figure is converted at request time from a dollar price, so **the quote in the
402 is the amount to pay** — treat any page figure as indicative.

```
POST /wc/v1/thailand/bot → 402  (accepts[]: XRP drops + amount, RLUSD amount, payTo, extra.invoiceId)
         ↓ pay the quoted XRP, or RLUSD at parity
POST /wc/v1/thailand/bot + PAYMENT-SIGNATURE → 200 OK
```

Routes: `/bot` (standard, $1.00), `/bot/ai` (AI, $10.00), `/bot/custom`
(up to 3 countries, $15.00). Read `accepts[]` — there are two entries per tier, one in
XRP and one in RLUSD — and bind the payment to `extra.invoiceId` so it cannot be
replayed against a different query.

The MCP surface reports the same requirement in-band: calling
`xrplme_get_country_data` unpaid returns a `payment_required` result with the same
pricing, and you resubmit with `x_payment_signature` and `x_inv_id` as **tool
arguments** rather than HTTP headers.

Full walkthrough: [`examples/demo_xrplme_paid.py`](./examples/demo_xrplme_paid.py).

### Solana USDC

```
POST /mcp → 402  (X402-Payment-Required + accepts with feePayer in extra)
         ↓ build + partial_sign Solana tx (ComputeBudget + TransferChecked USDC)
POST /mcp + X-PAYMENT-SIGNATURE (base64 V2 payload) → 200 OK
```

The 402 response includes a `feePayer` in `accepts[0].extra` — that wallet pays the
Solana transaction fee. Your client builds a 3-instruction transaction, partially signs
it with your USDC wallet, and sends the base64 transaction in a V2 payment payload via
the `X-PAYMENT-SIGNATURE` header.

Full walkthrough: [`examples/x402_payment_solana.py`](./examples/x402_payment_solana.py).

### Base USDC

```
POST /wc/v1/thailand/bot-evm → 402  (accepts[0]: network, asset, amount, payTo)
         ↓ send at least `amount` USDC on Base to `payTo`
POST /wc/v1/thailand/bot-evm + PAYMENT-SIGNATURE: {"txHash":"0x…"} → 200 OK
```

`/bot-evm` is the standard tier, `/bot-evm/ai` the AI tier, `/bot-evm/custom` the bounded
multi-country tier — the same three prices as the XRP and Solana routes.

Payment is a plain USDC transfer, verified directly against Base: the server reads the
transaction receipt and checks the token, the recipient, the amount and the age of the
transfer. There is no facilitator between your payment and the data.

One transfer buys one call. A replayed hash returns `409`; a transfer below the tier
price, older than the accepted window, on another chain, or to a different address is
rejected with `402`.

For rehearsal, `/bot-evm-test` (and `/ai`, `/custom`) settles on Base Sepolia
(`eip155:84532`) at the same prices in test USDC. It verifies the payment and returns a
receipt, and serves no records — country data is only released on the production rails.

Full walkthrough: [`examples/x402_payment_base.py`](./examples/x402_payment_base.py).

---

## Deep record sets

The country brief answers "what is the rate". A deep record set answers "how do I
actually do it": hand-checked visa, work-permit and business-setup records, each
carrying `source_url`, `last_verified`, `confidence` and `status`.

16 countries carry one: Thailand, Vietnam, Japan, United States, Canada, United Kingdom,
India, Indonesia, Malaysia, Netherlands, Germany, Hong Kong, Australia, Singapore,
United Arab Emirates, Philippines. $7.00 per country.

```
POST /wc/v1/{slug}/bot-evm-deep      Base USDC
POST /wc/v1/{slug}/bot-solana-deep   Solana USDC
POST /wc/deep/bot                    XRP Ledger (slug in the body)
```

A country with no deep set answers `404` **before** any payment challenge, so asking
never costs you.

---

## Live feeds

Four feeds plus US federal contracts, $1.00 per call, every rail:

| Feed | Route | Source shape |
|---|---|---|
| Customs and tariffs | `/wc/v1/{slug}/bot-evm-customs` (`bot-solana-`, `bot-xrpl-` too) | HS code to duty rate, with chapter index when no code is given |
| FX | `/wc/v1/{slug}/bot-evm-fx` | Reference rates for 29 currencies |
| Weather | `/wc/v1/{slug}/bot-evm-weather` | Current conditions and forecast, 26 cities |
| Tenders | `/wc/v1/{slug}/bot-solana-tenders` | Open procurement notices |
| US contracts | `xrplme_us_contracts` (MCP) | SAM.gov federal opportunities |

Every feed response states its own freshness. A feed past its hard limit answers `503`
and is **not charged**.

---

## Investigate

| Dataset | Route | Price |
|---|---|---|
| Sanctions screening | `/wc/screen/bot` · `-solana` · `-evm` | $2.00 |
| Company look-up | `/wc/entity/lookup/bot` · `-solana` · `-evm` | $1.00 |
| Ownership tree | `/wc/entity/ownership/bot` · `-solana` · `-evm` | $5.00 |

Screening returns matches with the programme, designation date and a citation — a
signal with sources, not a determination. Company data is GLEIF (CC0 1.0).

---

## Creative services (same host, same x402 payment)

```
GET  /gen/prices      live tier list, always the source of truth
POST /gen/image       images, music, voiceover, dub, pixelate, 3D
POST /gen/video       cinema clips
GET  /gen/job/{id}    job status and result
GET  /gen/file/{id}   the delivered file
```

| tier | what you get | price |
|---|---|---|
| image_standard | 1536x1536, 3 takes | $0.50 |
| image_premium | 1024x1024, 3 takes | $1.00 |
| image_hd | 2752x1536, 3 takes | $2.00 |
| video_clip | 5s 1080p | $2.50 |
| video_clip_10 | 10s 1080p | $4.00 |
| video_audio | 8s 720p with sound | $4.00 |
| music_30 | instrumental bed, up to 3 min | $1.50 |
| voice_over | 91 voices, 16 languages, up to 1,000 chars | $1.00 |
| dub | multi-voice script to one audio file | $1.50 |
| image_pixelate | your image, 3-48px blocks | $0.50 |
| model_3d_quick | glb, 24h link | $1.00 |
| model_3d_hero | glb PBR, 24h link | $5.00 |
| model_3d_detail | glb 2K texture, 24h link | $7.00 |
| subtitle_std | SRT + VTT from an audio or video URL, up to 20 min | $1.00 |

Rails: XRP and RLUSD on XRPL, USDC on Base and Solana, USDC and XLM on Stellar.
Voice list: `GET https://xrplme.online/api/v1/voices` (91 voices, 16 languages).

---

## Examples

| File | What it shows |
|---|---|
| [`examples/claude_desktop_config.json`](./examples/claude_desktop_config.json) | Claude Desktop / Cursor configuration |
| [`examples/python_client.py`](./examples/python_client.py) | Python client via the MCP SDK |
| [`examples/node_client.js`](./examples/node_client.js) | Node.js client |
| [`examples/x402_payment.py`](./examples/x402_payment.py) | MCP surface: `payment_required` → pay → retry with proof |
| [`examples/x402_payment_solana.py`](./examples/x402_payment_solana.py) | 402 → pay USDC on Solana → retry flow |
| [`examples/x402_payment_base.py`](./examples/x402_payment_base.py) | 402 → pay USDC on Base → retry flow |
| [`examples/demo_xrplme_paid.py`](./examples/demo_xrplme_paid.py) | Full paid run on the REST surface, with on-chain TXID proof |

See [`examples/README.md`](./examples/README.md) for per-example setup.

---

## Data coverage

130 countries across APAC, Europe, Africa, the Middle East and the Americas. Each
country's dataset is refreshed on a schedule from that country's own official government
and financial sources, then validated before publication (a candidate dataset is only
promoted if it meets a per-country quality threshold). `xrplme://status` reports the
current freshness state of every country.

> **Freshness is explicit, never implied.** If a country's upstream source has been
> unavailable, the server keeps serving the last validated dataset and reports the real
> age — it does not silently substitute.

Deep record sets cover 16 of them; the 130-country corpus keeps answering the brief for the
rest. The feeds cover the same 130 slugs, 29 currencies, and the customs sources we can read
machine-first.

---

## Keeping this repo in sync with the platform

The README describes a live, changing service, so it drifts. This repo ships the gate
that catches it:

```bash
python3 scripts/verify_docs_sync.py          # 0 = in sync, 1 = drift, 2 = unreachable
```

It reads the live surface (country count, tool list, both pricing tiers, the
`payment_required` challenge) and fails with one line per stale claim. It also fails
when the fix is committed but not pushed, so an update only counts once it is public.

Install the pre-push hook once per clone:

```bash
cp scripts/pre-push .git/hooks/pre-push && chmod +x .git/hooks/pre-push
```

After that a push carrying stale docs is blocked with the exact claims to fix. An
unreachable platform (offline, Cloudflare) exits `2` and **allows** the push — being
offline is not evidence that the docs are wrong. Bypass for a single push with
`git push --no-verify`.

---

## License

MIT — see [LICENSE](./LICENSE).

The data served comes from third-party public sources with their own terms and
attribution requirements; consult the `source_url` on each record.

---

## Links

- Website: https://xrplme.online
- API reference: https://xrplme.online/api.html
- Machine-readable pricing: https://xrplme.online/llms.txt
- Issues: use this repository's issue tracker
