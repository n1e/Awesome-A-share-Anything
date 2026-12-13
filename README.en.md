# AAA · Awesome A-Share Anything

[![Sources](https://img.shields.io/badge/sources-934-blue)]() [![Categories](https://img.shields.io/badge/categories-11-green)]() [![License](https://img.shields.io/badge/license-MIT-brightgreen)]()

English · [中文](README.md)

---

## About

AAA (Awesome A-Share Anything) is an index of free, publicly accessible data sources for China A-share research. It lists **934 entries in 11 categories**, each pointing to a specific page or API endpoint rather than a homepage. Only links that open are listed.

- **Endpoint-level**: `push2ex.eastmoney.com/getTopicZTPool` for the limit-up pool, `qt.gtimg.cn` for realtime snapshots.
- **Indicator-level**: `fundb.cn/indicators?tab=fg` for fear & greed, `sse.net.cn/index/singleIndex?indexType=scfi` for SCFI.
- **Working links only**: every row opens the page or endpoint it describes.

The full list is maintained in the [Chinese README](README.md) — entry names and descriptions are in Chinese, but the tables work as a link directory without reading Chinese. Category links below jump straight to the matching section.

---

## Categories

| # | Category | Entries | What it covers |
| --- | --- | ---: | --- |
| 01 | [Market data](README.md#c01) | 96 | Exchange post-close files, realtime snapshots and K-line endpoints, open-source SDKs, free terminals, fund / ETF / options, indices |
| 02 | [Fundamentals & filings](README.md#c02) | 55 | Filings and periodic reports, statements and ratio APIs, dividends and shareholders, IPO and refinancing, consensus estimates, XBRL |
| 03 | [Industry chain & themes](README.md#c03) | 102 | Concept and industry boards, limit-up and failed-limit pools, dragon-tiger list, sector money flow, industry-chain maps, spot prices, policy catalysts |
| 04 | [Macro & industry](README.md#c04) | 53 | PBOC, NBS, MOF, customs; industry association indices; power, freight, box office and flights as high-frequency proxies |
| 05 | [Overseas & cross-market](README.md#c05) | 41 | Hong Kong and China ADRs, Stock Connect holdings, FX fixings, global commodities and indices, cross-border ETFs, A/H premium |
| 06 | [Indicators & factors](README.md#c06) | 42 | Technical indicator libraries, Alpha158/191, backtesting frameworks, factor evaluation and portfolio optimisation, factor mining |
| 07 | [Platforms & tooling](README.md#c07) | 53 | Crawling, storage (DuckDB / Parquet), scheduling, deployment, visualisation, LLM finance apps, trading gateways |
| 08 | [Alternative & sentiment](README.md#c08) | 53 | News wires with timestamps, forums, third-party research, e-commerce / jobs / tenders, Chinese NLP sentiment |
| 09 | [Industry verticals](README.md#c09) | 255 | 16 verticals: drug BD and trials, optical modules and semiconductors, autos, solar and storage, chemicals and metals, agriculture, property and shipping, media, defence and environment, light industry |
| 10 | [Regional](README.md#c10) | 100 | Provincial statistics and industry bureaus, specialised market indices (Yiwu, Keqiao, Yuyao, Yongkang ...), parks and development zones |
| 11 | [Trader radar](README.md#c11) | 84 | Trading and event calendar, disclosure schedule, insider / buyback / pledge, IPO and convertible bonds, regulation and litigation, futures positions and option PCR |
| | **Total** | **934** | — |

---

## Cross-dataset recipes

### Recipe 1 — Event radar for a single holding

Reading research visits, lock-up expiries and filings separately always leaves gaps. Sort nine sources by `ticker × date` and the picture of who is buying, who is selling and when supply hits becomes obvious.

| Dimension | Source | Answers |
| --- | --- | --- |
| Research visits | [Eastmoney · institutional research](https://data.eastmoney.com/jgdy/) | who visited in the last 90 days, how many institutions |
| Ratings | [Eastmoney · research centre](https://data.eastmoney.com/report/) | rating mix, target price, estimate revisions |
| Filings | [CNINFO · announcement search](http://www.cninfo.com.cn/new/commonUrl?url=disclosure/list/notice) | inquiry letters, major contracts, equity incentives |
| Lock-up expiry | [Eastmoney · share unlocks](https://data.eastmoney.com/dxf/) | expiry date, value, holder type (IPO vs private placement) |
| Private placement | [Eastmoney · private placement](https://data.eastmoney.com/other/gkzf.html) | four milestones from plan to expiry |
| Insider selling | [Eastmoney · shareholder changes](https://data.eastmoney.com/executive/gdzjc.html) | who sells, how much |
| Buybacks | [Eastmoney · buybacks](https://data.eastmoney.com/gphg/) | progress and cancellation |
| Chip structure | [Eastmoney · shareholder count](https://data.eastmoney.com/gdhs/) | quarter-on-quarter change, shares per holder |
| Unusual moves | [Eastmoney · dragon-tiger list](https://data.eastmoney.com/stock/lhb.html) | institution seats vs retail branches |

**How to use**: one row per `event_type / magnitude / source_url`. Flag the ticker only when unlock value ÷ 20-day average turnover > 1.

### Recipe 2 — Optical module cycle

One indicator is never enough: monthly revenue shows current shipments, tenders set orders for the next two quarters, filings confirm delivery.

| Layer | Source | Signals |
| --- | --- | --- |
| Volume lead | [MOPS monthly revenue](https://mopsov.twse.com.tw/mops/web/index) | Taiwan module and ODM revenue, one month ahead of A-share filings |
| Orders | [C114](https://www.c114.com.cn/news/550.html) | carrier optical-network tenders, computing-network buildouts |
| Delivery | [CWW](https://www.cww.net.cn/) | capex and tender interpretation |
| Price and product | [Fiber Online · data centre](https://www.c-fol.net/focus/data_center/) | module and fibre prices, 800G / 1.6T progress |
| Industry | [ICCSZ](http://www.iccsz.com/Site/CN/ArticleList.aspx?ColumnType_id=2&column_id=58c951efbf8048579988759b8d4c4a99) | capacity expansion, customer qualification, roadmap |
| Confirmation | [CNINFO · announcement search](http://www.cninfo.com.cn/new/commonUrl?url=disclosure/list/notice) | expansion, pre-announcements, major orders |

**How to use**: the cycle is confirmed only when monthly revenue rises two months in a row, tenders land, and filings confirm delivery. Price alone usually means a short squeeze in supply, not a trend.

---

## Usage

- **Search beats scrolling**: the Chinese list is long; `Ctrl+F` for indicator names, or jump by category above.
- **Bulk collection**: the JSON endpoints behind these pages (Eastmoney `datacenter-web` / `push2ex`, Tencent `qt.gtimg.cn`) are more stable than HTML scraping.
- **Attribution**: keep the original link and fetch date when redistributing.

## Boundaries

- Public data only; no insider information and no paid-terminals cracking.
- Rate-limit bulk collection and respect `robots.txt`.
- This repository only answers "where is the data"; it is not investment advice.

## Contributing

Broken links or better replacements: open an Issue / PR with the page title and a screenshot.
