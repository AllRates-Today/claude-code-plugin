# AllRatesToday for Claude Code

Currency exchange rates your coding agent can actually trust — because it
fetches them instead of remembering them.

```
/plugin marketplace add AllRates-Today/claude-code-plugin
/plugin install allratestoday@allratestoday
```

Using Cursor, Codex, Gemini CLI or another [Agent Skills](https://agentskills.io) client?
Install just the two skills (`exchange-rates`, `official-rates`):

```
npx skills add AllRates-Today/claude-code-plugin
```

**No API key needed to start.** The hosted MCP server runs keyless out of the box.

## What you get

**Two skills** that load themselves when the work calls for them:

- `exchange-rates` — live mid-market rates, currency conversion, localized
  pricing, historical series, and the rules for wiring any of it into a
  codebase (cache by pair, money in minor units, explicit failure behaviour).
- `official-rates` — the official rate from a *named* institution, which is
  what invoices, VAT returns, customs valuation and statutory accounting
  actually require. [141 central banks and 68 tax and customs authorities](https://allratestoday.com/central-bank-rates-api/institutions/).

**Five slash commands:**

| Command | Does |
|---|---|
| `/rate USD EUR` | Current rate for a pair |
| `/convert 1500 USD to EUR` | Convert an amount, rounded to the target currency's precision |
| `/official-rate ecb USD EUR` | The latest rate a named authority published (past dates need a paid plan) |
| `/fx-history USD EUR 30d` | Historical series for a pair (paid plan) |
| `/add-currency-support` | Reads your project and wires rates in the way that project already does things |

**One hosted MCP server**, so the model can fetch rates directly:
[`https://allratestoday.com/api/mcp`](https://allratestoday.com/mcp/). Nothing
runs on your machine. Its 11 tools cover live mid-market rates for 160+
currencies, official tables from 141 central banks and 68 [tax and customs authorities](https://allratestoday.com/tax-authority-rates-api/),
publication calendars, the Daily Reference Rate (16:00 London fix), and a
`request_trial_key` tool that self-issues a 100-call, 7-day key when the keyless
tools are not enough. Prefer a local stdio server?
[`@allratestoday/mcp-server`](https://www.npmjs.com/package/@allratestoday/mcp-server) and
[`@allratestoday/central-bank-mcp`](https://www.npmjs.com/package/@allratestoday/central-bank-mcp)
expose the same tools.

The skills also point at the right package when Claude writes the integration:
[`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk) /
[`allratestoday`](https://pypi.org/project/allratestoday/) for mid-market rates,
[`@allratestoday/central-bank`](https://www.npmjs.com/package/@allratestoday/central-bank) /
[`allratestoday-central-bank`](https://pypi.org/project/allratestoday-central-bank/)
for official ones.

## Keyless vs keyed

Installed with no key, the plugin answers from the open, edge-cached
endpoints: the official ECB daily reference rate (~30 major currencies) and the
latest official table of any covered central bank or tax authority. That is
enough for most "what is this in EUR" work and for display-only features.

**Attribution.** Keyless use requires a visible, followable link to AllRatesToday wherever the rates are shown (a footer, an about page, a README). With an API key it is appreciated but not required.

```html
<a href="https://allratestoday.com">Exchange rates by AllRatesToday</a>
```

Markdown: `Exchange rates by [AllRatesToday](https://allratestoday.com)`. Full wording: <https://allratestoday.com/terms/#attribution>.

A **free API key** (<https://allratestoday.com/register> — no card, under a
minute) adds real-time mid-market rates across 160+ currencies, multi-target lookups,
publication calendars, and cross-source comparison. All history and dated rates
— mid-market history, dated official tables and official history — need a paid
plan (free and trial keys get a 403).
Claude Code asks for it when you enable the plugin (leave it blank to stay
keyless) and keeps it in your system's secure credential store. To add or
change it later, open `/plugin`, pick **allratestoday**, and edit its settings.

## Why it exists

An LLM asked for an exchange rate will happily produce one from training data.
It will look right. It will be months stale, and in a checkout or an invoice
that is a financial bug, not a rounding error. This plugin makes fetching the
rate the path of least resistance, and makes the mid-market/official
distinction — the one that quietly breaks tax filings — explicit.

## Links

- API docs: <https://allratestoday.com/docs> · for agents: <https://allratestoday.com/llms.txt>
- Central bank coverage: <https://allratestoday.com/central-bank-rates-api/>
- Pricing: <https://allratestoday.com/pricing> · Support: support@allratestoday.com
- [Register (Free)](https://allratestoday.com/register)
- [Dashboard](https://allratestoday.com/profile)
- [Status](https://allratestoday.com/status)
- [Postman collection](https://allratestoday.com/postman/)
- [ChatGPT app](https://chatgpt.com/plugins/plugin_asdk_app_6ae1e76098f48191a285ac3f5ab7a83b) — ask ChatGPT for live and official central bank rates
- [OpenAPI reference on Bump.sh](https://bump.sh/allratestoday/doc/allratestoday-api) — also on [SwaggerHub](https://app.swaggerhub.com/apis-docs/allratestoday/allratestoday-exchange-rate-central-bank-rates-api/2.2.0)
- [Bank Exchange Rate API](https://allratestoday.com/bank-exchange-rate-api/) — live buy and sell rates from 1,200+ commercial banks in 120+ countries · [npm](https://www.npmjs.com/package/bank-exchange-rates) · [GitHub](https://github.com/AllRates-Today/bank-exchange-rates)
- [GitHub](https://github.com/AllRates-Today/claude-code-plugin)

MIT licensed.
