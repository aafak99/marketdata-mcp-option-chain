# Market Data App MCP: is it official, what do the 4 tools actually do, and what does one full option chain cost you? (both endpoints, the ~30 extra tools, and the credit limits that decide your bill)

The MCP server you add to Claude Desktop, Cursor or Windsurf is not published by Market Data App. It is an unofficial Pipeworx pack, `@pipeworx/mcp-marketdata-app`, MIT-licensed, at version 0.2.2, published to the MCP registry on 16 November 2026. Installing it costs nothing. Every call, however, carries a required `_apiKey` argument, which is your own Market Data App API token, and that token is the only piece of the setup that bills you. Market Data App's own public roadmap still lists an official MCP server as a planned item.

The pack gives an AI client four tools: `marketdata_option_chain`, `marketdata_option_quote`, `marketdata_stock_quote`, `marketdata_candles`. Plugging it in is one JSON block in a config file. The part that takes a decision is credit consumption, because a chain request for one ticker can burn thousands of credits on the Market Data App side while the Pipeworx gateway happily reports it as a single call.

> **Quick verdict.** Connect the hosted endpoint, paste your own Market Data App key, and skip the Pipeworx account until the anonymous 50-call daily cap actually gets in your way. In practice the Market Data App credit window will bind long before that. 👉 [Get a Market Data App API key and check the current plan limits](https://www.marketdata.app/marketdata/aff/go/frvpsa)

## The two quotas, and which one you will hit first

Two independent meters run on every request, and almost nothing written about this pack separates them.

**Pipeworx meter.** Anonymous calls are capped at 50 per day. A free Pipeworx account with `PIPEWORX_API_KEY` set raises that to 200 per day. This is a call counter, nothing more, and it does not care whether the call returned a single quote or 20,000 option symbols.

**Market Data App meter.** Your `_apiKey` is charged in credits under your own subscription. Each successful response costs a minimum of one credit, and *a response containing more than one symbol costs more than one credit*. Option chains are the obvious trap: Market Data App's own documentation warns that downloading the entire SPX chain (20,000+ option symbols) can exhaust a credit limit very quickly. Only 200 and 203 responses consume credits; errors and nulls are free.

That asymmetry is why the tool exposes `delta`, `dte`, `strikeLimit` and `minOpenInterest` at all. They are not convenience filters, they are the difference between one credit and a five-figure bill in credits.

A few mechanics worth knowing before you point an agent at this:

- Free Forever, Starter and Trader reset on a daily window at 9:30 AM Eastern (NYSE open). Quant and Prime use per-minute windows instead. If you script anything, pin your scheduler to `America/New_York` so daylight saving doesn't shift your reset.
- A request is allowed while you have at least one credit left, even if it consumes more than you have. Your balance can go negative, and further requests are blocked until the window resets.
- One account, one IP address at a time. Running the MCP locally and from a cloud function under the same key is against the stated terms.
- AAPL stock, AAPL options and the VFINX mutual fund are free trial symbols and do not consume credits. Test your wiring on AAPL before you touch SPY or SPX.

### What each Market Data App plan allows

Pricing per plan is set on Market Data App's side and changes; the limit structure below is what actually decides whether a plan can carry your workload, so compare on that.

| Plan | Daily credits | Per-minute credits | Historical data | Options data | Get a key |
| --- | --- | --- | --- | --- | --- |
| Free Forever | 100 | No limit | 1 year | Delayed | [Get API key](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| Starter | 10,000 | No limit | 5 years | 15-minute delayed | [Get API key](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| Trader | 100,000 | No limit | No limit | Real-time | [Get API key](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| Quant | No limit | 10,000 | No limit | Real-time | [Get API key](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| Prime | No limit | 100,000 | No limit | Real-time | [Get API key](https://www.marketdata.app/marketdata/aff/go/frvpsa) |

Two footnotes the table can't hold. Stock data is delayed on Free Forever and real-time from Starter up (the docs mark that with an asterisk). Free Forever also gets standard endpoints only; premium endpoints and reference-data formulas are not available on free plans. Paid plans can use `mode=cached` on supported bulk endpoints to pull previously cached quotes instead of live ones, which is the cheapest way to iterate on an agent prompt without burning live credits.

And the gateway side, in one small table:

| Pipeworx access | Daily call cap | What you need |
| --- | --- | --- |
| Anonymous | 50 calls/day | Nothing |
| Free account | 200 calls/day | `PIPEWORX_API_KEY` in the server config |

👉 [Compare the credit tiers before you pick one](https://www.marketdata.app/marketdata/aff/go/frvpsa)

## The four tools, and the arguments that decide whether you get the chain you wanted

### `marketdata_option_chain`

Returns the full chain for an underlying stock, ETF or index with strike, bid/ask/mid/last, volume, open interest, IV and greeks (delta, gamma, theta, vega). Only `underlyingSymbol` is required.

| Argument | Type | What it does |
| --- | --- | --- |
| `underlyingSymbol` | string | Required. `"AAPL"`, `"SPY"`, `"TSLA"` |
| `expiration` | string | `YYYY-MM-DD`, or `"all"` for every expiration |
| `dte` | number | Contracts nearest to this many days to expiration |
| `delta` | string | Strike selection by delta: `"0.30"`, or a range like `".20-.40"` |
| `side` | string | `"call"` or `"put"`; both if omitted |
| `strikeLimit` | number | Caps strikes returned, nearest to the money |
| `minOpenInterest` | number | Drops contracts below this open interest |
| `date` | string | Historical snapshot date `YYYY-MM-DD`; live if omitted |
| `_apiKey` | string | Required. Your Market Data App token |

Two details cause most of the failed calls I've seen described. `delta` is a **string**, so `"0.30"` works and `0.30` as a number does not; the range form `".20-.40"` is also a string. And `expiration: "all"` is the single most expensive value you can pass on a broad index, because every expiration multiplies the symbol count in the response.

A 30-delta, 30-DTE, ten-strike SPY chain:

json
{
  "underlyingSymbol": "SPY",
  "dte": 30,
  "delta": "0.30",
  "strikeLimit": 10,
  "_apiKey": "your-marketdata-app-api-key"
}


The same tool with a dated snapshot, AAPL calls for 16 January 2026 above 100 open interest:

json
{
  "underlyingSymbol": "AAPL",
  "expiration": "2026-01-16",
  "side": "call",
  "minOpenInterest": 100,
  "date": "2026-01-15",
  "_apiKey": "your-marketdata-app-api-key"
}


### `marketdata_option_quote`

A single contract by OCC symbol, e.g. `AAPL260116C00150000` for the AAPL 16 January 2026 $150 call. Returns bid/ask/mid/last, volume, open interest, IV, all four greeks, and intrinsic plus extrinsic value. The optional `date` gives you an end-of-day quote for a past trading day, which makes this the tool for "what did this contract look like last Thursday" questions. One symbol in, one credit out.

### `marketdata_stock_quote`

Bid/ask/mid/last, absolute and percent change, session volume. `fiftyTwoWeek: true` adds the 52-week high and low. This is the cheap one, and it's also where the free trial symbol rule saves you credits while testing.

### `marketdata_candles`

Historical OHLCV. `resolution` takes `"D"`, `"W"`, `"M"`, `"H"`, or a minute count such as `"1"`, `"5"`, `"15"`, defaulting to daily. `from` and `to` are inclusive dates. `countback` returns N candles counting back from `to` and is **mutually exclusive with `from`** — pass both and you get a bad request, not a merged result.

json
{ "symbol": "SPY", "resolution": "5", "countback": 50, "_apiKey": "your-marketdata-app-api-key" }


## Four ways to connect, and when each one is the right call

| Method | What you configure | Pick it when |
| --- | --- | --- |
| Hosted pack endpoint | `"url": "https://gateway.pipeworx.io/marketdata-app/mcp"` | Default choice for Claude Desktop, Cursor, Windsurf |
| Full gateway | `"url": "https://gateway.pipeworx.io/mcp"` | You want several data packs and would rather pay the schema cost once |
| Local stdio via npx | `"command": "npx", "args": ["-y", "@pipeworx/mcp-marketdata-app"]` | Your client only speaks stdio, or you want only this pack's tools listed |
| Raw JSON-RPC or the SDK | `POST https://gateway.pipeworx.io/marketdata-app/mcp` | You're building a service, not chatting with an agent |

The hosted config, in full:

json
{
  "mcpServers": {
    "marketdata-app": {
      "url": "https://gateway.pipeworx.io/marketdata-app/mcp"
    }
  }
}


Both URLs hit the same gateway and the same catalog of data sources. The only difference is which pack's tools are listed directly in your client; `ask_pipeworx`, the plain-English router, reaches every pack from either one. For a script or a backend job, the gateway speaks JSON-RPC 2.0 over HTTP POST:

bash
curl -X POST https://gateway.pipeworx.io/marketdata-app/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'


There is also a single-tool REST probe that skips MCP entirely: `GET https://gateway.pipeworx.io/v1/tools/marketdata_option_chain` returns the schema, and a `POST` to the same URL with the arguments returns data. Useful for confirming what a tool actually expects before you let an agent guess.

## Three limits that don't make it into the setup guides

**1. The pack endpoint lists about 30 shared tools, not 4.** `tools/list` on `https://gateway.pipeworx.io/marketdata-app/mcp` returns the four Market Data App tools plus the gateway-wide set: `ask_pipeworx`, `discover_tools`, `search_within`, `remember`/`recall` and the rest. A single-pack endpoint currently lists roughly 30 shared tools alongside its own, and there is no way to mount a pack endpoint without them. Every one of those schemas sits in your model's context on every turn. The connection's `initialize` response states the exact scope and is the authoritative answer for a given day. If the extra schemas cost more context than the routing is worth, connect to the full gateway once instead of to several pack endpoints.

**2. The npx mode is not offline.** `@pipeworx/mcp-marketdata-app` is a local stdio bridge to the Pipeworx gateway: your client launches it with `npx` and it forwards every call to the same hosted endpoint. It needs network access, there is no offline mode. What it does buy you is a smaller tool list, since it exposes only this pack's tools by default; set `PIPEWORX_META_TOOLS=1` if you want `ask_pipeworx` and friends listed too.

**3. Node's fetch ignores `HTTPS_PROXY` unless you tell it otherwise.** On a corporate machine behind a proxy, the stdio bridge will hang with no useful error. Newer Node releases honour the proxy when `NODE_USE_ENV_PROXY=1` is set; check your Node version's docs before you spend an afternoon debugging the wrong layer.

## Who should skip this

If all you need is daily OHLCV for a handful of tickers, three of the four tools are dead weight for you, and `marketdata_candles` alone is a thin reason to wire up an MCP gateway. A plain HTTP call to the candles endpoint does the same job with none of the context overhead.

If you don't want a Market Data App account, this pack cannot help you. `_apiKey` is required on every one of the four tools, and the pack author is explicit that no shared key is fronted for you. A Pipeworx key alone gets you past the call cap and nothing else.

Where it earns its place is the combination of option chains with per-contract greeks plus a stock quote and candles in the same conversation. Asking an agent to pull the 30-delta SPY calls, compare implied volatility against the underlying's recent range, and then fetch a single contract's greeks is the workflow this was built for.

👉 [Start with a Market Data App key, then decide on the tier](https://www.marketdata.app/marketdata/aff/go/frvpsa)

## FAQ

**Is this the official Market Data App MCP server?**
No. It's an independent Pipeworx integration, not affiliated with, endorsed by or published by Market Data App. The MCP registry entry is literally titled "Market Data App (Unofficial)". Market Data App's roadmap still carries an official MCP server as a planned feature.

**Do I need two API keys?**
One is mandatory, one is optional. The Market Data App token goes in the `_apiKey` argument on every call and is required. The Pipeworx key goes in the `PIPEWORX_API_KEY` environment variable for the stdio mode, or in the headers of a hosted connection, and only moves you from 50 to 200 calls a day. Skip it and you still work, just with a lower ceiling.

**Why do I see 30+ tools when the docs say 4?**
Because the pack endpoint also lists the gateway's shared meta-tools. The four Market Data App tools are all there; the rest belong to Pipeworx. If the count bothers you or eats context, use the full gateway once, or the npx bridge, which lists only this pack by default.

**Can it pull historical data, or only live?**
Both. `marketdata_option_chain` accepts a `date` for a past chain snapshot, `marketdata_option_quote` accepts a `date` for a historical end-of-day contract quote, and `marketdata_candles` takes a `from`/`to` range or a `countback`. How far back you can go depends on your Market Data App plan: one year on Free Forever, five on Starter, unlimited from Trader up.

**What happens when I run out of credits?**
The request that crosses the line still completes if you had at least one credit left, then your balance can go negative and further requests are blocked until the window resets. Daily windows reset at 9:30 AM Eastern for Free Forever, Starter and Trader.

## Picking your setup

Match the configuration to what you're actually doing:

- Chatting with an agent in Claude Desktop or Cursor, one data source, casual use → hosted pack endpoint, no Pipeworx account, Market Data App Free Forever key while you test on AAPL.
- Agent that needs chains and greeks daily → Starter or Trader depending on volume, and use `delta` plus `strikeLimit` on every chain call so a single question can't eat a day of credits.
- Backend service or batch job → raw JSON-RPC against the pack endpoint, `mode=cached` where supported, and a scheduler pinned to Eastern time.
- Several data packs in one client → the full gateway URL, not three separate pack endpoints.

Before you pay for anything, confirm two things on the Market Data App side: the credit window your workload actually needs (a 10,000-credit day disappears fast if your agent likes full chains), and whether the endpoints you plan to call sit behind a premium tier your plan doesn't include. Both are answered by the plan limits, not by the MCP pack.

👉 [Check current Market Data App plan limits and get your API key](https://www.marketdata.app/marketdata/aff/go/frvpsa)
