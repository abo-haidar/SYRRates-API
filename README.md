# SYRRates-API | Exchanger API

Exchanger API provides Damascus exchange rates, local and international gold, silver, and selected energy prices through a read-only JSON API.

**Base URL:** `https://api.exchanger.sy`  
**Website:** [English](https://api.exchanger.sy/en) · [العربية](https://api.exchanger.sy/ar)  
**Full documentation:** [api.exchanger.sy/en/docs](https://api.exchanger.sy/en/docs)

## What you can access

- Currency buy and sell rates against the Syrian pound, including a single currency by code or the complete available list.
- Local gold buy and sell prices by karat, plus international spot and karat prices in USD.
- Silver prices per troy ounce and gram in USD, plus buy and sell prices per gram in Damascus in SYP.
- Energy prices in both Syrian pounds and US dollars.
- Historical changes for a currency or gold karat, with a date range and pagination.
- A combined endpoint for currencies, gold, silver, and energy.

The website presents a small selection of rates. The API provides the full set of currently visible and priced items. The available currency and gold codes may change; use their collection endpoints or the [live code list](https://api.exchanger.sy/en/docs#available) to discover them.

## Get an API key

**A free API key is available to everyone.** Open the [developer console](https://api.exchanger.sy/console?lang=en), sign in with Telegram, and create a key under the free plan. The console also shows your key status, usage, and available plans. For assistance, contact [@api365 on Telegram](https://t.me/api365).

Your secret key is displayed once when created or rotated. Store it in a server-side environment variable or secret manager. Do not place it in a public repository, browser code, or a URL.

Send the key in either HTTP header:

```http
X-API-Key: syp_YOUR_KEY
```

```http
Authorization: Bearer syp_YOUR_KEY
```

All endpoints below use HTTPS `GET` and return JSON. For example:

```bash
curl 'https://api.exchanger.sy/api/v1/currencies/USD' \
  -H 'X-API-Key: syp_YOUR_KEY' \
  -H 'Accept: application/json'
```

To request prices in the new Syrian pound for this call, add `denomination=new`:

```bash
curl 'https://api.exchanger.sy/api/v1/currencies/USD?denomination=new' \
  -H 'X-API-Key: syp_YOUR_KEY' \
  -H 'Accept: application/json'
```

## Endpoints

| Endpoint | Description |
| --- | --- |
| `GET /api/v1/rates` | Currencies, local and international gold, silver, and energy |
| `GET /api/v1/currencies` | All available currencies |
| `GET /api/v1/currencies/{CODE}` | One currency, such as `USD` |
| `GET /api/v1/gold` | All available gold karats |
| `GET /api/v1/gold/{KARAT}` | One karat, such as `21K` |
| `GET /api/v1/gold/international` | Gold spot price per troy ounce and karat prices in USD |
| `GET /api/v1/silver` | Silver spot prices in USD and Damascus buy and sell prices per gram in SYP |
| `GET /api/v1/energy` | All available energy items |
| `GET /api/v1/energy/{CODE}` | One energy item, such as `GAS95` |
| `GET /api/v1/history` | Accepted changes for one currency or gold karat |

Collection endpoints return arrays in `data`. A single-item endpoint returns an object. The combined `/rates` response includes `data.currencies`, `data.gold`, and `data.energy` arrays and the `data.gold_international` and `data.silver` snapshots. A request for a hidden item returns `404`.

Every endpoint accepts the optional `denomination` query parameter, including `/history`. It controls the SYP values in that response only; see [Display units and timestamps](#display-units-and-timestamps).

### Response format

A currency response has this structure. Values shown here illustrate the format and are **not current prices**.

```json
{
  "data": {
    "type": "currency",
    "code": "USD",
    "name": {"ar": "دولار أمريكي", "en": "US Dollar"},
    "symbol": "USD",
    "flag": "🇺🇸",
    "buy": "13725.000000",
    "sell": "13800.000000",
    "metrics": {},
    "source_updated_at": 1790513102,
    "accepted_at": 1790513110,
    "status": "fresh",
    "fallback_reason": null
  },
  "meta": {
    "denomination": "old",
    "round": 6,
    "timestamp_unit": "unix_seconds"
  }
}
```

Gold items use the same price fields with `"type": "gold"`. `buy` and `sell` are decimal **strings**, so applications should parse them with a decimal type where exact arithmetic matters. `status` can be `fresh` or `cached`; a cached item retains its last accepted price. `accepted_at` identifies when that price was accepted. A time field can be `null` when no time is available.

### International gold and silver

```bash
curl 'https://api.exchanger.sy/api/v1/gold/international' \
  -H 'X-API-Key: syp_YOUR_KEY'

curl 'https://api.exchanger.sy/api/v1/silver?denomination=new' \
  -H 'X-API-Key: syp_YOUR_KEY'
```

| Endpoint | Response fields |
| --- | --- |
| `/api/v1/gold/international` | `data.spot_price.price_usd` is the USD price per troy ounce. Each item in `data.karats` includes the karat, buy and sell prices per gram, `price_per_gram`, and `price_per_ounce` in USD. |
| `/api/v1/silver` | `data.usd` provides `price_per_ounce` and `price_per_gram`. `data.damascus` provides `buy` and `sell` per gram in SYP. |

USD price fields are JSON numbers. Damascus silver price fields in SYP are decimal strings in the requested denomination. Both snapshots expose `source_updated_at` and `accepted_at` in Unix seconds and a `status` of `fresh` or `cached`. A failed refresh leaves the last accepted snapshot available with `status: "cached"`.

Before any price is available for a metal, its standalone endpoint returns `503` with `no_prices`. Its corresponding field in a successful aggregate response is `null`.

### Energy prices

Energy prices are shown as `price_syp` and `price_usd` decimal strings, with a `unit` and an `updated_at` timestamp. USD conversion uses the available USD sell rate. An energy item is returned only when it has a visible price; the energy endpoints require a USD rate to provide both currencies.

| Code | Item | Unit |
| --- | --- | --- |
| `GAS95` | Gasoline 95 | liter |
| `GAS90` | Gasoline 90 | liter |
| `DIESEL` | Diesel | liter |
| `LPG` | Household gas | cylinder |
| `HOME_LT300` | Residential electricity up to 300 kWh | kWh |
| `HOME_GT300` | Residential electricity above 300 kWh | kWh |
| `INDUSTRIAL` | Industrial electricity | kWh |

### Historical changes

`/api/v1/history` covers currencies and gold karats. It returns accepted price changes in newest-first order. Supply all four required parameters:

| Parameter | Description |
| --- | --- |
| `type` | `currency` or `gold` |
| `code` | An item code such as `USD` or `21K` |
| `from` | ISO 8601 timestamp with a time zone |
| `to` | ISO 8601 timestamp with a time zone |
| `page` | Optional; defaults to `1`, maximum `10000` |
| `per_page` | Optional; defaults to `50`, maximum `100` |

The inclusive range must be no longer than **31 days**. The response includes `meta.total`, `meta.page`, and `meta.per_page` for pagination. An empty `data` array is a successful result when the item has no changes in that range. Energy history is not available.

```text
GET /api/v1/history?type=currency&code=USD&from=2026-09-01T00:00:00Z&to=2026-09-30T00:00:00Z&page=1&per_page=50
```

## Display units and timestamps

Choose how SYP amounts are displayed with an optional query parameter:

| Query parameter | SYP amounts returned |
| --- | --- |
| Omitted | The default selected by the service administrator |
| `denomination=old` | Old Syrian pounds |
| `denomination=new` | New Syrian pounds; the old-pound amount divided by 100 |

This applies to currency and local gold `buy`/`sell`, energy `price_syp`, Damascus silver prices, and historical prices. USD prices retain their original units. `meta.denomination` reports the effective unit and `meta.round` reports the administrator's SYP decimal precision from `0` to `6`.

The parameter name `Denomination` is also accepted. Send it only once, using either spelling, with exactly `old` or `new`. An invalid or duplicate value returns `400`.

```text
GET /api/v1/currencies/USD?denomination=new
GET /api/v1/rates?Denomination=old
```

Response timestamps are Unix **seconds** in UTC, or `null`. Convert them to the user's preferred time zone in your application. History request parameters `from` and `to` remain ISO 8601 timestamps.

## Usage limits and errors

A key may have a start time, an expiry, a total request allowance, and separate minute, hour, and day limits. A plan can also allow unlimited duration, requests, or both. The [key usage page](https://api.exchanger.sy/en/usage) shows your status and remaining allowance without consuming API quota. Submit the key through the form.

When a limit applies, responses include `X-RateLimit-Limit` and `X-RateLimit-Remaining`. Time windows also include `X-RateLimit-Reset` as a Unix timestamp in seconds. When you reach a limit, the API returns `429`. Time-based limits also return `Retry-After` in seconds. Keys without limits may have no rate-limit headers.

| HTTP | Meaning |
| --- | --- |
| `400` | Invalid query parameters |
| `401` | Missing or invalid API key |
| `403` | Disabled, not-yet-active, or expired key |
| `404` | Unknown endpoint or item |
| `405` | Unsupported HTTP method |
| `429` | Request allowance reached |
| `500` | Internal processing error |
| `503` | Required price data or the service is unavailable |

Error responses include an `error.code` and an `error.message`.

```json
{"error":{"code":"quota_exceeded","message":"API key request limit exceeded"}}
```

Check the HTTP status first, then `error.code` for the specific reason. An authorized `GET` to a supported endpoint consumes quota even if the parameters are invalid or the item is missing. Unsupported routes and methods, invalid or inactive keys, and requests rejected by quota limits consume no allowance.

## Further information

- [English API documentation](https://api.exchanger.sy/en/docs)
- [التوثيق بالعربية](https://api.exchanger.sy/ar/docs)
- [Developer console](https://api.exchanger.sy/console?lang=en)
- [Telegram support](https://t.me/api365)
