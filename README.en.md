# Korea Data MCP — 데이터와통찰

[한국어](README.md) | **English**

Remote [MCP](https://modelcontextprotocol.io) connectors that let an AI assistant query Korean public data: government procurement, defense procurement, local businesses, real-estate transactions, land parcels, official land prices, companies, corporate filings, trade statistics, startup support programs, population and public auctions.

**Listed in the official plugin directories of ChatGPT and Claude as "데이터와통찰".** Find it by name, connect, and ask.

Operated by Data & Insight (㈜데이터와통찰) — <https://datawatongchal.com>

- **Nothing to download.** Connect it inside the ChatGPT or Claude you already use.
- **No Datawatongchal account and no API key.**
- **Lookup only.** Every tool just looks data up, except `request_data`, which submits a data request when you agree to it.
- **Free** to use.

## Install

Pick your AI: [ChatGPT](#install-in-chatgpt) · [Claude](#install-in-claude) · [Claude Code and other clients](#connect-by-url)

### Install in ChatGPT

**[Open the 데이터와통찰 plugin in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b0f85a415d88191aafeadbfaceb4465)**

1. Open **Plugins** in the ChatGPT sidebar ([chatgpt.com/plugins](https://chatgpt.com/plugins)).
2. Search for `데이터와통찰` (copy and paste the Korean name).
3. Open **데이터와통찰**, the one with the black DT logo, and select **Connect** (shown as **Install plugin** on some screens). If a dialog appears, select **Connect** again.
4. In a new chat, pick `@데이터와통찰` and ask, e.g. `@데이터와통찰 Find this month's AI-related government tenders in Korea`

Plugins work in ChatGPT on the web, desktop and mobile, on every plan ([OpenAI help](https://help.openai.com/articles/20001256)). A company or school workspace may have them turned off.

### Install in Claude

**[Open the Claude directory](https://claude.ai/directory)**

1. Open the directory with the link above, or select **Plugins** in the Claude sidebar.
2. Search for `데이터와통찰` (copy and paste the Korean name) and pick the one made by **(주)데이터와통찰**. It is labeled as a Community connector.
3. Select **Connect to Claude** or **Add**, whichever the page shows.
4. Ask in a new chat, e.g. `How many cafés are there in Seongsu-dong, Seoul?` If Claude doesn't use it, select **+** in the message box, then **Connectors**, and check that it is on.

Works in Claude on the web, desktop and mobile ([Claude help](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)). On Team and Enterprise plans an organization owner has to add it first.

The same directory also has **조달 데이터와통찰** (procurement). It includes the same tools for every field, with guidance ordered for bidding companies. If only one of the two shows up, connect that one. If neither does, [connect by URL](#connect-by-url).

> Menu names can change. The ChatGPT steps (December 30, 2026) and the Claude search screen (December 24–26, 2026) were checked on the Korean-language web screens; the Claude connect button follows Claude's official documentation.

## Videos

<table>
<tr>
<td align="center"><a href="https://youtube.com/shorts/uYt5e3pDpEc"><img src="assets/video-connect.jpg" alt="41-second video on connecting 데이터와통찰 from the ChatGPT and Claude plugin directories (YouTube, Korean)" width="250"></a></td>
<td align="center"><a href="https://youtube.com/shorts/HJjUX5V7jS0"><img src="assets/video-chatgpt-plugin.jpg" alt="38-second video of asking about Korean public data in ChatGPT with the 데이터와통찰 plugin (YouTube, Korean)" width="250"></a></td>
</tr>
<tr>
<td align="center"><b>How to connect (41 seconds, Korean)</b><br>Find and connect it in the ChatGPT and Claude directories</td>
<td align="center"><b>Asking in ChatGPT (38 seconds, Korean)</b><br>Tenders and apartment prices, asked and answered</td>
</tr>
</table>

<details>
<summary><b>8 videos by field</b> — connecting to Claude and building a small app, 40 to 60 seconds each, in Korean</summary>

<br>

| Field | Video |
|---|---|
| Procurement | [나라장터를 이해하는 AI 를 만드는 방법](https://youtube.com/shorts/uZTV6BncxzM) |
| Defense procurement | [국방조달을 이해하는 AI 를 만드는 방법](https://youtube.com/shorts/NFZelIr2X0c) |
| Local businesses | [우리 동네 가게를 아는 AI 를 만드는 방법](https://youtube.com/shorts/QMzmf3lIng0) |
| Real estate | [부동산을 이해하는 AI 를 만드는 방법](https://youtube.com/shorts/ypJOAh4YIz4) |
| Land prices | [공시지가를 읽는 AI 를 만드는 방법](https://youtube.com/shorts/LZLqYmJBKac) |
| Companies | [회사를 들여다보는 AI 를 만드는 방법](https://youtube.com/shorts/b6bYDYG59ag) |
| Trade | [무역을 읽는 AI 를 만드는 방법](https://youtube.com/shorts/c1B5mzJnNYg) |
| Population | [우리 동네 인구를 읽는 AI 를 만드는 방법](https://youtube.com/shorts/ZJrfDEHsf_A) |

These videos show the older way of connecting, by entering the URL. The [Install](#install) steps above are simpler.

</details>

This repository is documentation only. It contains no server source code and does not redistribute any dataset — the connectors are a lookup service on top of data published by Korean public agencies, and every answer names its source.

## Connect by URL

Use this if your client has no plugin directory, or if you want a single field only. The address below covers every field; single-field addresses are in [Connectors](#connectors). None of them has a login.

```
https://datawatongchal.com/mcp
```

**Claude Code**

```bash
claude mcp add --transport http datawatongchal https://datawatongchal.com/mcp
```

**Other clients**
Any client that supports remote Streamable HTTP MCP servers should work with the URL alone. Check your client's documentation for the exact syntax.

<details>
<summary><b>Add by URL in Claude</b></summary>

1. On the [connectors page](https://claude.ai/customize/connectors), select **Add**, then **Add custom connector**.
2. Enter the server URL and select **Continue**.
3. Check the name, choose **No sign-in**, and select **Add**.

The Free plan allows one custom connector ([Claude help](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)).

</details>

<details>
<summary><b>Add by URL in ChatGPT</b></summary>

Custom servers can be added on the web (chatgpt.com) only. These steps were checked on the Korean-language screen on November 30, 2026; the labels below are translations.

1. On the [Plugins](https://chatgpt.com/plugins) page, select **Add** (top right), then **Add custom MCP server**.
2. Enter a name (description optional) and, under **Connection**, the server URL.
3. For authentication choose **No authentication**.
4. Read the notice, tick **I understand and want to continue**, then select **Create as a plugin**.
5. Select **Connect** in the dialog that follows. The plugin then appears under the personal tab of the Plugins page.
6. In a new chat, type `@`, pick the plugin you just created and ask your question.

This also works on the free plan (confirmed in December 2026). A company or school workspace may require admin permission.

</details>

If tools do not show up, refresh the tool list in the connector settings and start a new conversation.

## Connectors

One all-in-one connector and twelve single-field connectors. Tool-name prefixes tell you the field.

| Field | URL | Tools | What it covers |
|---|---|---|---|
| **All-in-one** | `https://datawatongchal.com/mcp` | 55 | Everything below in a single connector. New fields are added automatically. |
| Procurement | `https://datawatongchal.com/mcp/g2b` | 9 | KONEPS (나라장터): order plans → pre-specifications → bid notices → awards → contracts. Also includes every other field's tools, with guidance ordered for bidding companies |
| Defense procurement | `https://datawatongchal.com/mcp/d2b` | 3 | DAPA defense e-procurement (a separate system from KONEPS) |
| Local businesses | `https://datawatongchal.com/mcp/store` | 4 | About 2.7 million operating shops by administrative district and industry |
| Real estate | `https://datawatongchal.com/mcp/realestate` | 5 | About 24 million actual transactions since 2020, plus commercial rent and vacancy and registered developers |
| Land (Pointology) | `https://datawatongchal.com/mcp/pointology` | 3 | Everything about one coordinate: land category, official land price, zoning, satellite observations |
| Land prices | `https://datawatongchal.com/mcp/landprice` | 3 | 2026 official individual land prices for about 35.9 million parcels nationwide: most and least expensive land, regional distribution, single parcels |
| Companies | `https://datawatongchal.com/mcp/corp` | 4 | About 550,000 workplaces from National Pension data, plus Data Voucher suppliers |
| Filings | `https://datawatongchal.com/mcp/dart` | 4 | DART disclosure filings and listed-company financials |
| Trade | `https://datawatongchal.com/mcp/trade` | 4 | Customs export/import statistics since 2015 by item (HS 10-digit), country and month |
| Startup support | `https://datawatongchal.com/mcp/startup` | 7 | Support program notices, incubator space, free courses, location data |
| Population | `https://datawatongchal.com/mcp/population` | 3 | Resident registration population since 2011, by neighborhood, sex and 5-year age group |
| Public auctions | `https://datawatongchal.com/mcp/auction` | 4 | Current Onbid (KAMCO) listings and winning bids since 2005; court auctions are not included |

Tool counts per field cover that field's own tools. Every connector also has two shared tools, `onto_describe` and `onto_resolve`, the procurement connector includes the full all-in-one tool set, and the real-estate connector also includes the land price (`lp_`) and public auction (`auc_`) tools.

Counts are approximate, as of December 2026. An introduction page for each field is at `https://datawatongchal.com/connectors/{all|g2b|d2b|store|realestate|pointology|landprice|corp|dart|trade|startup|population|auction}`.

## Tools

### Procurement — `g2b_`

| Tool | What it returns |
|---|---|
| `g2b_search_notices` | Bid notices: counts, monthly trend, work type, median estimated price, plus a list with deadlines |
| `g2b_prespecs` | Pre-specifications: allocated budget, comment deadline, software-project flag, spec document link |
| `g2b_order_plans` | Order plans: planned month, amount, contract method |
| `g2b_award_stats` | Awards: award-rate distribution, number of bidders, frequent winners |
| `g2b_contracts` | Contracts: amount, method, period, vendor shares, ordering agency |
| `g2b_breakdown` | Counts and amounts by group (month, field, agency, region, price band, or your own segments) |
| `g2b_bid_timeline` | The history of one project from order plan to contract |
| `g2b_partners` | Consortium (joint-bid) partner candidates: companies that won similar contracts, their joint-bid history, main regions and frequent partners |

### Defense procurement — `d2b_`

| Tool | What it returns |
|---|---|
| `d2b_search` | Search and summary of procurement plans, bid notices, open negotiated contracts, bid results and contracts |
| `d2b_vendors` | Vendor ranking and share by contract amount |
| `d2b_detail` | Every original field of one item, with its cancellation and change history |

### Local businesses — `store_`

| Tool | What it returns |
|---|---|
| `store_count` | Number of shops and rankings by industry, sub-region or administrative district |
| `store_trend` | Quarterly shop counts and shops newly listed or dropped |
| `store_brand` | Shop counts and regional spread for a brand, matched by shop name |
| `store_editions` | Available editions and the caveats of each |

### Real estate — `re_`

| Tool | What it returns |
|---|---|
| `re_stats` | Transaction counts, median price trend and regional rankings |
| `re_deals` | Individual transaction records |
| `re_complex` | One apartment complex: price by floor area, jeonse-to-price ratio, recent deals |
| `re_commercial` | Retail and office rent per ㎡, vacancy rate and investment return |
| `re_developers` | Registered real-estate developers, their reported projects, violations and sanctions |

### Land (Pointology) — `point_`

| Tool | What it returns |
|---|---|
| `point_find` | Address or place name → coordinate candidates |
| `point_info` | For one coordinate: address, parcel, land cover (7-year change), land category, official land price, zoning, buildings, terrain, soil, vegetation (NDVI), radar, surface temperature, night lights, agricultural weather |
| `point_geo` | Twelve national spatial themes: administrative area, cadastre, zoning, regulations, buildings, roads, school districts, soil, geology, watershed, aviation restrictions, nearby facilities |

### Companies — `corp_`

| Tool | What it returns |
|---|---|
| `corp_search` | Companies matching conditions, ordered by change in subscribers |
| `corp_profile` | One company: monthly subscribers, joiners, leavers, estimated average reported income per person |
| `corp_changes` | Changes in a period: new, closed, industry, address or name changes, incorporation |
| `corp_stats` | Company counts by industry, region and size |

### Land prices — `lp_`

| Tool | What it tells you |
|---|---|
| `lp_rank` | The most and least expensive parcels (official price per m²) nationwide or in a region |
| `lp_stats` | A region's price distribution (min, percentiles, max, mean) and a ranking of the regions directly below it |
| `lp_parcel` | One parcel's official price and its rank within its neighborhood and district |

### Filings — `dart_`

| Tool | What it returns |
|---|---|
| `dart_filings` | Filing list with counts by type and links to the originals |
| `dart_company` | Company overview, recent financials, filings and National Pension headcount |
| `dart_financials` | Annual and quarterly trend of key accounts (full statements on request) |
| `dart_rank` | Listed-company rankings by account value or growth rate |

### Trade — `trade_`

| Tool | What it returns |
|---|---|
| `trade_items` | Item name → HS code candidates |
| `trade_trend` | Monthly and yearly trend by item and country, with year-over-year change |
| `trade_flash` | Preliminary export figures for the latest 10-day periods |
| `trade_rank` | Item and country rankings |

### Startup support — `startup_`

| Tool | What it returns |
|---|---|
| `startup_search` | Search support program notices |
| `startup_match` | Notices open now that fit a company's region and age |
| `startup_cert` | Look up a startup confirmation certificate by business registration number |
| `startup_space` | Incubator rooms and rent |
| `startup_edu` | Free startup courses |
| `startup_notice` | Full text of one notice |
| `startup_location` | Location data for a region: rent, vacancy, key money, shop-count trend |

### Population — `pop_`

| Tool | What it returns |
|---|---|
| `pop_stats` | One area's population: total, male, female, 5-year age groups, elderly share, median age |
| `pop_rank` | Ranking of sub-areas by population, change or age structure |
| `pop_trend` | Population trend since 2011 and the peak |

### Public auctions — `auc_`

| Tool | What it returns |
|---|---|
| `auc_items` | Items open or scheduled for bidding (property, vehicles, goods): appraisal, minimum bid, failed rounds, bid period |
| `auc_detail` | One property in detail: key registry entries, leases, appraisal, remaining bid rounds |
| `auc_results` | Bid results since 2005: winning price, ratio to appraisal, number of bidders |
| `auc_stats` | Number of sales and median winning ratio by year, month, region and use |

### Shared

| Tool | What it does |
|---|---|
| `onto_describe` | Concept dictionary for each field: concepts and units, code systems, how to read the numbers. Available on every connector. |
| `onto_resolve` | Turns a word into each field's codes and links them (legal ↔ administrative districts, business number ↔ stock code, industries, HS items). Available on every connector. |
| `request_data` | Sends a request for data that is not available yet. Works only when the user agrees and provides an email address. Available on the all-in-one and procurement connectors. |

## Data sources and freshness

| Field | Source | Coverage | Updated |
|---|---|---|---|
| Procurement | Public Procurement Service, KONEPS (data.go.kr OpenAPI) | 2023-01-01 – today | Notices hourly; pre-specifications every 3 h; awards and order plans every 6 h; contracts daily |
| Defense procurement | DAPA defense e-procurement (data.go.kr) | 2023-01 – | Daily |
| Local businesses | Small Enterprise and Market Service, shop information (data.go.kr) | 2023-03 – | One edition per quarter |
| Real estate | Ministry of Land, Infrastructure and Transport, actual transaction prices (data.go.kr OpenAPI); Korea Real Estate Board R-ONE commercial rental survey; MOLIT real-estate developer registry | 2020-01 – | Daily (last 3 months re-fetched for late filings and cancellations); rental survey quarterly; developer registry monthly |
| Land | Data & Insight's own Sentinel-1/Sentinel-2 archive; MOLIT V-World; Ministry of Environment land cover map; MAFRA Farm Map; others | Korean Peninsula; NDVI since 2019 | Each value carries its own source and date |
| Land prices | MOLIT official individual land prices (V-World spatial data download) | 2026 (as of January 1) | Yearly |
| Companies | National Pension Service workplace data; K-Data Data Voucher supplier list (data.go.kr) | Monthly editions from 2026-01 | Monthly |
| Filings | Financial Supervisory Service, DART OpenAPI | Filings: last 3 years; financials: 2015 – (incl. quarterly) | Daily |
| Trade | Korea Customs Service trade statistics (data.go.kr) | 2015 – ; about 245 countries; USD; 10-day flash since 2016 | Monthly |
| Startup support | KISED K-Startup, startup space platform and startup education; MSS Bizinfo; SME public purchasing portal | Current notices; about 420 spaces and 340 courses | Daily |
| Population | Ministry of the Interior and Safety resident registration statistics (via KOSIS) | Year-end since 2011; month-end this year | Monthly |
| Public auctions | KAMCO next-generation Onbid (data.go.kr) | Current listings; winning bids since 2005 | Daily |

## Things to know before you trust a number

The connectors return organized data and notes on how to read it. The judgment is left to you and your AI.

- **Procurement** — Anything before 2023 is *outside the coverage period*, not "nothing happened". 1–5 January 2025 has no notices, awards or pre-specifications in the original source because of the KONEPS system migration. Compare award rates within the same contract method. Unit-price contracts for "each ordering agency" are a shared ceiling and should not be summed.
- **Defense procurement** — A separate system from KONEPS. Cancelled notices and amended contracts are folded into one project and counted once.
- **Local businesses** — "New" and "gone" mean shops that entered or left the list, not actual openings and closures; the jump in December 2024 reflects wider collection. Brand counts are matched by shop name and are not official store counts.
- **Real estate** — Prices are transaction medians, not averages or an index, so they can move against the market when the mix of deals changes. Cancelled deals are excluded. The latest one to two months look low because filings are allowed up to 30 days.
- **Companies** — Average income per person is an estimate derived from National Pension contributions. Linking a company across months relies on partial registration numbers, names and addresses and is not perfect.
- **Land prices** — Official land prices are set by the government for taxes and charges. They are not market prices and are usually lower. The cheapest parcels are usually roads and forest land in remote mountains.
- **Filings** — Filings are written by the filers; the Financial Supervisory Service does not guarantee their accuracy.
- **Trade** — Amounts are in USD. 10-day flash figures are preliminary.
- **Population** — Based on resident registration, which can differ from the number of people actually living in an area.
- **Public auctions** — Onbid public auctions only; court auctions are not included. The winning ratio is relative to the appraisal. Check the original Onbid notice before bidding.
- **Everything** — For investment or business decisions, check the original source and the situation on the ground. The connectors do not give buy or sell opinions.

## Example questions

Questions work best in Korean, since place names and agency names are Korean. More in [EXAMPLES.md](EXAMPLES.md).

- "올해 나라장터에서 가장 많이 수주한 기업 순위" — top vendors on KONEPS this year
- "카페가 가장 많은 행정동" — the district with the most cafés
- "은마아파트 84㎡ 시세와 전세가율" — price and jeonse ratio for one apartment complex
- "최근 2년 반도체(8542) 월별 수출과 나라별 비중" — monthly semiconductor exports and country shares
- "성수동 아파트값, 새로 생긴 가게, 구청 발주 사업을 한 번에 정리해줘" — home prices, new shops and public projects for one neighborhood, across three fields

## Privacy

Lookup tools do not ask for anything that identifies you, and your conversation with the assistant is not sent to the server. See the [privacy policy](https://datawatongchal.com/mcp/privacy).

## Links and contact

- Website: <https://datawatongchal.com>
- Guide: <https://datawatongchal.com/mcp/docs>
- Summary for AI: <https://datawatongchal.com/llms.txt>
- Questions, bug reports and security reports: <dkc@datawatongchal.com>, or open an issue in this repository
