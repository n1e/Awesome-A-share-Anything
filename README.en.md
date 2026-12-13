# AAA · Awesome A-Share Anything

[![Sources](https://img.shields.io/badge/sources-934-blue)]() [![Categories](https://img.shields.io/badge/categories-11-green)]() [![License](https://img.shields.io/badge/license-MIT-brightgreen)]()

English · [中文](README.md)

---

## About

AAA (Awesome A-Share Anything) is an index of free, publicly accessible data sources for China A-share research. It lists **934 entries in 11 categories**, each pointing to a specific page or API endpoint rather than a homepage. Only links that open are listed.

- **Endpoint-level**: `push2ex.eastmoney.com/getTopicZTPool` for the limit-up pool, `qt.gtimg.cn` for realtime snapshots.
- **Indicator-level**: `fundb.cn/indicators?tab=fg` for fear & greed, `sse.net.cn/index/singleIndex?indexType=scfi` for SCFI.
- **Working links only**: every row opens the page or endpoint it describes.

The full list below mirrors the [Chinese README](README.md) entry by entry (same 934 entries); names and descriptions stay in Chinese, so the tables also work as a plain link directory. Category links jump to the matching section.

---

## Categories

| # | Category | Entries | What it covers |
| --- | --- | ---: | --- |
| 01 | [Market data](#c01) | 96 | Exchange post-close files, realtime snapshots and K-line endpoints, open-source SDKs, free terminals, fund / ETF / options, indices |
| 02 | [Fundamentals & filings](#c02) | 55 | Filings and periodic reports, statements and ratio APIs, dividends and shareholders, IPO and refinancing, consensus estimates, XBRL |
| 03 | [Industry chain & themes](#c03) | 102 | Concept and industry boards, limit-up and failed-limit pools, dragon-tiger list, sector money flow, industry-chain maps, spot prices, policy catalysts |
| 04 | [Macro & industry](#c04) | 53 | PBOC, NBS, MOF, customs; industry association indices; power, freight, box office and flights as high-frequency proxies |
| 05 | [Overseas & cross-market](#c05) | 41 | Hong Kong and China ADRs, Stock Connect holdings, FX fixings, global commodities and indices, cross-border ETFs, A/H premium |
| 06 | [Indicators & factors](#c06) | 42 | Technical indicator libraries, Alpha158/191, backtesting frameworks, factor evaluation and portfolio optimisation, factor mining |
| 07 | [Platforms & tooling](#c07) | 53 | Crawling, storage (DuckDB / Parquet), scheduling, deployment, visualisation, LLM finance apps, trading gateways |
| 08 | [Alternative & sentiment](#c08) | 53 | News wires with timestamps, forums, third-party research, e-commerce / jobs / tenders, Chinese NLP sentiment |
| 09 | [Industry verticals](#c09) | 255 | 16 verticals: drug BD and trials, optical modules and semiconductors, autos, solar and storage, chemicals and metals, agriculture, property and shipping, media, defence and environment, light industry |
| 10 | [Regional](#c10) | 100 | Provincial statistics and industry bureaus, specialised market indices (Yiwu, Keqiao, Yuyao, Yongkang ...), parks and development zones |
| 11 | [Trader radar](#c11) | 84 | Trading and event calendar, disclosure schedule, insider / buyback / pledge, IPO and convertible bonds, regulation and litigation, futures positions and option PCR |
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

## Full list / 全量清单

Mirrors the Chinese README entry by entry. Each row: name (small text = category · access), key features / use cases, link. Names and descriptions stay in Chinese.

<a name="c01"></a>

## 01 · 行情数据 · Market data · 96 条

> 收录范围：沪深京三市股票、指数、基金、可转债、期权、期货的**实时快照、历史 K 线、分时逐笔、盘后文件**。
> **颗粒度到端点**：每一条都是一个可直接请求的接口或可直接打开的页面，不做"某网站首页"式收录。

### 1.1 交易所官方与盘后文件（权威底稿）

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 1 | 上交所-行情信息<br><sub>官方行情 · 网页</sub> | 沪市指数与个股快照入口，官方口径，做第三方数据校准 | https://www.sse.com.cn/market/price/ |
| 2 | 上交所-交易公开信息<br><sub>官方龙虎榜 · 网页 + 文件</sub> | 每日异动与龙虎榜原始披露，涨停归因的第一手底稿 | https://www.sse.com.cn/disclosure/diclosure/public/ |
| 3 | 上交所-股票列表查询接口<br><sub>官方基础信息 · 非官方 API（JSON）</sub> | query.sse.com.cn 的 SQL 接口，按 sqlId 取股票/债券/期权列表，做证券主数据 | https://query.sse.com.cn/commonQuery.do?sqlId=COMMON_SSE_ZQPZ_GP_GPLB_C |
| 4 | 上交所-期权T型报价<br><sub>期权行情 · 网页</sub> | 50ETF/300ETF/500ETF 期权合约、隐含波动率与持仓，做波动率研究 | http://www.sse.com.cn/assortment/options/price/ |
| 5 | 深交所-市场数据接口（ShowReport）<br><sub>官方行情 · 非官方 API（JSON）</sub> | 按 CATALOGID 直取深市股票列表/行情 JSON，比爬页面稳，适合做底表 | https://www.szse.cn/api/report/ShowReport/data?SHOWTYPE=JSON&CATALOGID=1815_stock |
| 6 | 深交所-行情与走势<br><sub>官方行情 · 网页</sub> | 深市指数与个股行情页，官方口径 | https://www.szse.cn/market/trend/index.html |
| 7 | 深交所-交易公开信息<br><sub>官方龙虎榜 · 网页 + 文件</sub> | 深市龙虎榜与异动披露，与上交所合并即全市场官方口径 | https://www.szse.cn/disclosure/deal/public/ |
| 8 | 深交所-ETF 期权<br><sub>期权行情 · 网页 + 文件</sub> | 创业板 ETF 等期权合约与行权信息 | http://www.szse.cn/option/ |
| 9 | 北交所-官网<br><sub>官方行情 · 网页 + 文件</sub> | 北交所个股行情、公告与市场统计，补全沪深京三市覆盖 | https://www.bse.cn/nq/quotation.html |
| 10 | 中证指数-官网<br><sub>指数行情 · 网页 + 文件</sub> | 全量中证/上证系列指数行情、成分与权重下载，ETF 跟踪必备 | https://www.csindex.com.cn/#/indices/family/list |
| 11 | 国证指数-官网<br><sub>指数行情 · 网页 + 文件</sub> | 国证系列指数行情与成分，成长/价值风格指数覆盖好 | http://www.cnindex.com.cn/module/index-detail.html?act_menu=1&indexCode=399001 |
| 12 | 中国结算-市场统计<br><sub>市场统计 · 网页 + 月报下载</sub> | 投资者数量、持仓结构、结算月报，做增量资金与情绪研究 | https://www.chinaclear.cn/zdjs/zqsfw/about_blist.shtml |
| 13 | 中金所-官网<br><sub>期货/期权 · 网页 + 文件</sub> | 股指期货、国债期货、股指期权行情与持仓排名，做对冲成本与情绪 | http://www.cffex.com.cn/ccpm/ |
| 14 | 上期所-每日行情文件（kxYYYYMMDD.dat）<br><sub>期货行情 · 文件下载（JSON）</sub> | 按日期直取全品种日行情 JSON，无频率限制，最适合批量落库 | https://www.shfe.com.cn/data/tradedata/future/dailydata/kx20261211.dat |
| 15 | 上期所-官网<br><sub>期货行情 · 网页 + 文件</sub> | 铜铝锌、黄金白银、螺纹等主力合约与仓单日报 | https://www.shfe.com.cn/reports/tradedata/datadownload/ |
| 16 | 上海国际能源交易中心<br><sub>期货行情 · 网页 + 文件</sub> | 原油、20 号胶、国际铜行情，做能源化工板块的成本映射 | https://www.ine.cn/reports/marketdata/delayedquotes/ |
| 17 | 广州期货交易所<br><sub>期货行情 · 网页 + 文件</sub> | 工业硅、碳酸锂等新品种行情，新能源链成本端最直接的期货锚 | http://www.gfex.com.cn/gfex/index.shtml |

### 1.2 实时快照接口（端点级）

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 18 | 腾讯-批量快照接口（qt.gtimg.cn）<br><sub>实时接口 · 非官方 API（文本）</sub> | 一次拼多只代码（q=sh600519,sz000001），返回价格/五档/量比/换手，盘中监控最稳 | https://qt.gtimg.cn/q=sh600519,sz000001 |
| 19 | 腾讯-分时接口（ifzq minute）<br><sub>分时数据 · 非官方 API（JSON）</sub> | 单只个股当日逐分钟价格与均价，延迟低，适合做盘中曲线 | https://web.ifzq.gtimg.cn/appstock/app/minute/query?code=sh600519 |
| 20 | 腾讯-复权K线接口（ifzq fqkline）<br><sub>历史K线 · 非官方 API（JSON）</sub> | param=代码,周期,,,条数,复权方式，一次拿前复权/后复权日线，免算复权因子 | https://web.ifzq.gtimg.cn/appstock/app/fqkline/get?param=sh600519,day,,,20,qfq |
| 21 | 东财-当日分时接口（trends2）<br><sub>分时数据 · 非官方 API（JSON）</sub> | secid=1.600519 取当日逐分钟开高低收与均价，可直接画分时图 | https://push2his.eastmoney.com/api/qt/stock/trends2/get?secid=1.600519&fields1=f1,f2,f3,f4,f5,f6,f7,f8&fields2=f51,f52,f53,f54,f55,f56,f57,f58&iscr=0&ndays=1 |
| 22 | 东财-多日分时接口（ndays=5）<br><sub>分时数据 · 非官方 API（JSON）</sub> | 把 ndays 改成 5 即取近 5 日分时，做短线形态复盘 | https://push2his.eastmoney.com/api/qt/stock/trends2/get?secid=1.600519&fields1=f1,f2,f3,f4,f5,f6,f7,f8&fields2=f51,f52,f53,f54,f55,f56,f57,f58&iscr=0&ndays=5 |
| 23 | 东财-涨停池接口（push2ex）<br><sub>涨停数据 · 非官方 API（JSON）</sub> | 当日涨停/跌停/炸板池结构化 JSON，含涨停原因与连板数，打板核心 | https://push2ex.eastmoney.com/getTopicZTPool?ut=7eea3edcaed734bea9cbfc24409ed989&dpt=wz.ztzt&Pageindex=0&pagesize=10&sort=fbt%3Aasc&date=20261211 |
| 24 | 东财-行情中心（网页）<br><sub>网页终端 · 网页</sub> | 自选股、板块、涨速榜的网页入口，配合上面的接口做人工核对 | https://quote.eastmoney.com/center/gridlist.html |
| 25 | 雪球-行情页<br><sub>网页终端 · 网页</sub> | 行情 + 讨论聚合，看散户预期与热度 | https://xueqiu.com/hq |
| 26 | 百度股市通<br><sub>网页终端 · 网页 + App</sub> | 移动端体验好的轻量行情入口，适合手机速查 | https://finance.baidu.com/rank |

### 1.3 历史 K 线与复权（端点级）

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 27 | 东财-日K接口（push2his kline，klt=101）<br><sub>历史K线 · 非官方 API（JSON）</sub> | secid + klt=101 + fqt（0 不复权/1 前复权/2 后复权）+ lmt 控制条数，字段最全 | https://push2his.eastmoney.com/api/qt/stock/kline/get?secid=1.600519&fields1=f1,f2,f3,f4,f5,f6&fields2=f51,f52,f53,f54,f55,f56,f57,f58,f59,f60,f61&klt=101&fqt=1&beg=0&end=20500101&lmt=20 |
| 28 | 东财-周K接口（klt=102）<br><sub>历史K线 · 非官方 API（JSON）</sub> | 同接口换 klt=102，取周线，做中周期趋势 | https://push2his.eastmoney.com/api/qt/stock/kline/get?secid=1.600519&fields1=f1,f2,f3,f4,f5,f6&fields2=f51,f52,f53,f54,f55,f56,f57,f58,f59,f60,f61&klt=102&fqt=1&beg=0&end=20500101&lmt=20 |
| 29 | 东财-月K接口（klt=103）<br><sub>历史K线 · 非官方 API（JSON）</sub> | 同接口换 klt=103，取月线，做长周期与估值对照 | https://push2his.eastmoney.com/api/qt/stock/kline/get?secid=1.600519&fields1=f1,f2,f3,f4,f5,f6&fields2=f51,f52,f53,f54,f55,f56,f57,f58,f59,f60,f61&klt=103&fqt=1&beg=0&end=20500101&lmt=20 |
| 30 | 东财-分钟K接口（klt=1/5/15/30/60）<br><sub>历史高频 · 非官方 API（JSON）</sub> | 同一 kline 接口把 klt 改成 5/15/30/60 即取分钟线，免费源里最省事的高频底库 | https://push2his.eastmoney.com/api/qt/stock/kline/get?secid=1.600519&fields1=f1,f2,f3,f4,f5,f6&fields2=f51,f52,f53,f54,f55,f56,f57,f58,f59,f60,f61&klt=5&fqt=1&beg=0&end=20500101&lmt=50 |
| 31 | 东财-指数K线接口<br><sub>指数行情 · 非官方 API（JSON）</sub> | secid=1.000001（上证）/0.399001（深证）取指数历史，做基准与相对强弱 | https://push2his.eastmoney.com/api/qt/stock/kline/get?secid=1.000001&fields1=f1,f2,f3,f4,f5,f6&fields2=f51,f52,f53,f54,f55,f56,f57,f58,f59,f60,f61&klt=101&fqt=1&beg=0&end=20500101&lmt=20 |
| 32 | 腾讯-日K复权接口<br><sub>历史K线 · 非官方 API（JSON）</sub> | 前复权日线，与东财口径互为校验（次新股与除权日差异最明显） | https://web.ifzq.gtimg.cn/appstock/app/fqkline/get?param=sh600519,day,,,20,qfq |
| 33 | BaoStock<br><sub>开源库 · 开源库 pip</sub> | 免注册、无积分限制的日/周/月线与复权因子，教学与回测起步首选 | http://baostock.com/baostock/index.php/%E9%A6%96%E9%A1%B5 |
| 34 | Tushare-日线行情文档（doc_id=27）<br><sub>数据 API · API 文档</sub> | daily 接口字段与积分要求说明，日线落库的标准做法 | https://tushare.pro/document/2?doc_id=27 |
| 35 | Tushare-周线行情文档（doc_id=28）<br><sub>数据 API · API 文档</sub> | weekly 接口，做中周期因子 | https://tushare.pro/document/2?doc_id=28 |
| 36 | Tushare-每日指标文档（doc_id=32）<br><sub>数据 API · API 文档</sub> | daily_basic：换手率、量比、市盈率、市值，估值与流动性因子直接来源 | https://tushare.pro/document/2?doc_id=32 |
| 37 | AkShare-股票数据文档<br><sub>开源库文档 · 在线文档</sub> | 全部 A 股接口目录与字段说明，查函数名比翻源码快（stock_zh_a_hist 等） | https://akshare.akfamily.xyz/data/stock/stock.html |
| 38 | 通达信-本地分钟数据<br><sub>历史高频 · 客户端文件 + 解析</sub> | 客户端下载的 1/5/15/30/60 分钟线，配合 mootdx/pytdx 解析，离线无频率限制 | https://www.tdx.com.cn/data_center.html |

### 1.4 开源库与 SDK（按仓库收）

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 39 | AkShare（仓库）<br><sub>开源库 · 开源库 pip</sub> | A 股数据"瑞士军刀"，行情/财务/宏观/期货/基金一站式，更新极快 | https://github.com/akfamily/akshare |
| 40 | Tushare（仓库）<br><sub>开源库 · 开源库</sub> | 早期采集与接口实现，可借鉴字段映射与落库结构 | https://github.com/waditu/tushare |
| 41 | efinance<br><sub>开源库 · 开源库 pip</sub> | 东财数据轻封装，行情/龙虎榜/基金净值/期货都覆盖，接口简单 | https://github.com/Micro-sheep/efinance |
| 42 | adata<br><sub>开源库 · 开源库 pip</sub> | 多源聚合（东财/同花顺/新浪/腾讯）并内置容灾切换，适合做稳定性兜底 | https://github.com/1nchaos/adata |
| 43 | qstock<br><sub>开源库 · 开源库 pip</sub> | 面向"看图 + 选股"的轻量工具，内置题材与资金流图表 | https://github.com/tengyuanjack/qstock |
| 44 | pywencai<br><sub>开源库 · 开源库 pip</sub> | 问财自然语言选股转 DataFrame，题材/条件选股神器 | https://github.com/zsrl/pywencai |
| 45 | easyquotation<br><sub>开源库 · 开源库 pip</sub> | 新浪/腾讯/集思录实时行情极简封装，盘中监控首选 | https://github.com/shidenggui/easyquotation |
| 46 | mootdx<br><sub>开源库 · 开源库 pip</sub> | 通达信协议行情与财务数据，免费拿到分钟线与除权信息 | https://github.com/mootdx/mootdx |
| 47 | pytdx<br><sub>开源库 · 开源库 pip</sub> | 通达信行情协议解析元老级实现，可直连行情服务器 | https://github.com/rainx/pytdx |
| 48 | Ashare<br><sub>开源库 · 开源库</sub> | 仅依赖 requests 的极简 A 股行情（新浪/腾讯源），单文件好用 | https://github.com/mpquant/Ashare |
| 49 | QUANTAXIS<br><sub>开源框架 · 开源框架</sub> | 采集/清洗/回测/可视化全链路，自带行情落库模块 | https://github.com/QUANTAXIS/QUANTAXIS |
| 50 | qteasy<br><sub>开源框架 · 开源库 pip</sub> | 内置数据下载与本地缓存，支持多源行情与策略回测 | https://github.com/shepherdpp/qteasy |
| 51 | funcat<br><sub>开源库 · 开源库</sub> | 把通达信/同花顺公式语法翻译为 Python，指标复现成本极低 | https://github.com/cedricporter/funcat |
| 52 | MyTT<br><sub>开源库 · 开源库</sub> | 通达信公式的 Python 移植（MACD/KDJ/RSI 等），一行出指标 | https://github.com/mpquant/MyTT |
| 53 | InStock（myhhub/stock）<br><sub>开源项目 · 开源项目</sub> | 全流程股票分析系统，含采集、选股、可视化与定时任务 | https://github.com/myhhub/stock |
| 54 | jqdatasdk<br><sub>官方 SDK · 官方 SDK</sub> | 聚宽数据本地化 SDK，字段与聚宽研究环境一致，迁移成本低 | https://github.com/JoinQuant/jqdatasdk |
| 55 | rqdatac<br><sub>官方 SDK · 官方 SDK</sub> | 米筐数据 API，含分钟线、因子与指数成分，机构级口径 | https://github.com/ricequant/rqdatac |

### 1.5 免费行情终端与个股页

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 56 | 东财-个股行情页<br><sub>网页终端 · 网页</sub> | F10、五档、资金流、龙虎榜聚合，A 股免费信息密度最高的单页 | https://quote.eastmoney.com/sh600519.html |
| 57 | 同花顺-个股页<br><sub>网页终端 · 网页</sub> | 概念标签、资金流、龙虎榜聚合，题材归因信息密度高 | https://stockpage.10jqka.com.cn/600519/ |
| 58 | 同花顺-个股资金流页<br><sub>网页终端 · 网页</sub> | 个股资金流明细（DDE/大单），做盘中资金异动核对 | https://stockpage.10jqka.com.cn/300750/funds/ |
| 59 | 雪球-个股页<br><sub>网页终端 · 网页 + App</sub> | 行情 + 讨论 + 组合，做情绪与预期差观察 | https://xueqiu.com/S/SH600519 |
| 60 | 百度股市通-个股页<br><sub>网页终端 · 网页 + App</sub> | 个股概览 + 估值 + 新闻，移动端体验好 | https://gushitong.baidu.com/stock/ab-600519 |
| 61 | 富途牛牛-个股页<br><sub>跨市场终端 · 网页 + OpenAPI</sub> | 免费 Level-1，港美股与 A 股映射一站式 | https://www.futunn.com/stock/600519-SH |
| 62 | 新浪财经<br><sub>网页终端 · 网页 + 接口</sub> | 老牌行情接口源与资讯入口，配合 hq.sinajs.cn 使用 | https://vip.stock.finance.sina.com.cn/mkt/ |
| 63 | 腾讯财经<br><sub>网页终端 · 网页 + 接口</sub> | 行情接口稳定（qt.gtimg.cn），分时与逐笔延迟低 | https://stockapp.finance.qq.com/mstats/ |
| 64 | 网易财经<br><sub>网页终端 · 网页</sub> | 历史行情与财务数据页面，适合做交叉校验 | http://money.163.com/special/ggjx/ |
| 65 | 金融界<br><sub>网页终端 · 网页</sub> | 行情与资金流专题，板块热度可视化 | https://stock.jrj.com.cn/skzj.shtml |
| 66 | 证券之星<br><sub>网页终端 · 网页</sub> | 行情与选股工具，估值与财务速览 | https://stock.stockstar.com/list/4007.shtml |
| 67 | 中金在线<br><sub>网页终端 · 网页</sub> | 行情与财经数据页，补充资讯维度 | https://news.cnfol.com/tushuocaijing/ |
| 68 | 第一财经<br><sub>资讯+行情 · 网页</sub> | 权威财经资讯与直播，配合行情看事件驱动 | https://www.yicai.com/news/ |
| 69 | 大智慧<br><sub>网页/客户端 · 客户端 + 网页</sub> | 老牌行情软件，板块与资金流指标体系完整 | https://www.gw.com.cn/ |
| 70 | 通达信<br><sub>客户端 · 客户端</sub> | 本地行情数据可离线解析，免费 L1 分钟线 | https://www.tdx.com.cn/data_center.html |
| 71 | 同花顺 i问财<br><sub>选股引擎 · 网页 + 开源库</sub> | 自然语言条件选股，配合 pywencai 批量取数 | https://www.iwencai.com/unifiedwap/home/index |

### 1.6 券商与量化平台（免费额度）

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 72 | 聚宽 JoinQuant<br><sub>量化平台 · 网页平台 + API</sub> | 免费研究环境 + JQData 试用额度，社区策略多 | https://www.joinquant.com/data |
| 73 | 米筐 RiceQuant<br><sub>量化平台 · 网页平台 + API</sub> | 免费策略研究环境，数据口径严谨，适合机构化流程演练 | https://www.ricequant.com/data |
| 74 | BigQuant<br><sub>量化平台 · 网页平台</sub> | 低代码/AI 量化，免费算力与数据，适合因子挖掘入门 | https://bigquant.com/data/home |
| 75 | 掘金量化<br><sub>量化平台 · 官方 SDK</sub> | 免费 SDK + 仿真交易，分钟级数据与实盘接口打通 | https://www.myquant.cn/ |
| 76 | 同花顺 SuperMind<br><sub>量化平台 · 网页平台</sub> | 免费策略研究与回测，问财数据加持，题材选股友好 | https://quant.10jqka.com.cn/platform/html/strategy.html |
| 77 | 果仁网<br><sub>选股平台 · 网页平台</sub> | 免费条件选股与回测，界面化因子组合，适合非程序员 | https://guorn.com/stock |
| 78 | 迅投 QMT<br><sub>券商终端 · 券商开通 + SDK</sub> | 券商免费提供的量化终端，含 Level-1 行情与实盘 API | https://dict.thinktrader.net/nativeApi/start_now.html |
| 79 | 恒生 PTrade<br><sub>券商终端 · 券商开通</sub> | 券商版量化交易终端，行情与交易一体，适合自动化下单 | https://www.hundsun.com/ |

### 1.7 基金、ETF、可转债、期权行情

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 80 | 天天基金-基金排行<br><sub>基金行情 · 网页</sub> | 全市场基金净值与阶段涨幅排行，做基金筛选 | https://fund.eastmoney.com/data/fundranking.html |
| 81 | 集思录-可转债数据<br><sub>可转债 · 网页</sub> | 债底、溢价率、强赎进度一屏看完，转债轮动必备 | https://www.jisilu.cn/data/cbnew/ |
| 82 | 集思录-ETF 数据<br><sub>ETF · 网页</sub> | ETF 份额、折溢价与规模，做 ETF 轮动与套利 | https://www.jisilu.cn/data/etf/ |
| 83 | 蛋卷基金-指数估值表<br><sub>指数估值 · 网页</sub> | 指数 PE/PB 分位与估值温度，做定投与风格切换 | https://danjuanfunds.com/dj-valuation-table-detail/ |
| 84 | 且慢<br><sub>基金组合 · 网页</sub> | 策略组合与估值表，适合长期配置视角 | https://qieman.com/idx-eval |
| 85 | 韭圈儿<br><sub>基金工具 · 网页 + App</sub> | 基金对比、风格归因、组合回测，免费工具齐全 | https://www.jiucaishuo.com/tools/fund-rank |
| 86 | 中国证券投资基金业协会<br><sub>基金统计 · 网页 + 下载</sub> | 公募/私募规模、产品备案与行业月报 | https://www.amac.org.cn/sjtj/ |
| 87 | 中国银河证券-基金评价<br><sub>基金评价 · 网页</sub> | 基金评价与星级，做同业对比参考 | http://www.yhzqjj.com/ |
| 88 | 东财-可转债数据<br><sub>可转债 · 网页</sub> | 转债行情、转股价值、强赎与下修公告聚合 | https://data.eastmoney.com/kzz/ |

### 1.8 指数、行业分类与基准

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 89 | 中证指数-指数列表<br><sub>指数基准 · 网页 + 文件</sub> | 按系列/风格筛选指数并下载成分与权重，ETF 对照基准 | https://www.csindex.com.cn/#/indices/family/list |
| 90 | 申万宏源研究-行业分类<br><sub>行业分类 · 网页 + 文件</sub> | 申万一级/二级/三级行业，A 股行业研究通用口径 | https://www.swsresearch.com/ |
| 91 | 中债估值中心<br><sub>债券基准 · 网页 + 下载</sub> | 中债收益率曲线与债券估值，做股债性价比与信用分析 | https://yield.chinabond.com.cn/cbweb-mn/yield_main?locale=zh_CN |
| 92 | 中国外汇交易中心 CFETS<br><sub>汇率/利率 · 网页 + 下载</sub> | 人民币汇率中间价、CFETS 指数、银行间利率 | https://www.chinamoney.com.cn/chinese/bkccpr/ |
| 93 | 恒生指数公司<br><sub>港股指数 · 网页</sub> | 恒生系列指数成分与行情，做 A/H 联动 | https://www.hsi.com.hk/schi |
| 94 | 华证指数<br><sub>指数/ESG · 网页</sub> | 华证 ESG 评级与指数，做 ESG 因子与主题筛选 | https://www.chindices.com/esg-ratings.html#esg_indexes |
| 95 | 中信证券-研究<br><sub>行业分类 · 网页/研报</sub> | 中信行业分类标准，卖方研报口径对齐 | https://research.citics.com/reportList |
| 96 | 证监会-行业分类标准<br><sub>行业分类 · 网页</sub> | 官方行业分类（门类/大类），信披与监管口径 | https://www.csrc.gov.cn/csrc/tjsj/index.shtml |

---

<a name="c02"></a>

## 02 · 基本面与财务 · Fundamentals & filings · 55 条

> 收录范围：定期报告原文、三表与财务指标、估值、分红送转、股本股东、股权质押、IPO 与再融资、研报与一致预期、以及基本面数据工程工具。
> **颗粒度到端点**：每条都是具体的公告检索页 / F10 财务页 / 数据接口，而不是"某门户"。

### 2.1 公告与定期报告原文（一手信披）

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 1 | 巨潮资讯-公告检索<br><sub>公告原文 · 网页 + 全量文件下载</sub> | 证监会指定信披平台，沪深京全部公告 PDF 原件检索，做文本挖掘与事件抽取的首选 | https://www.cninfo.com.cn/new/commonUrl?url=disclosure/list/notice |
| 2 | 巨潮资讯-搜索页（按代码/关键词）<br><sub>公告原文 · 网页</sub> | 按股票代码、公告类型、日期区间组合检索，批量下载定期报告的入口 | http://www.cninfo.com.cn/new/commonUrl/pageOfSearch?url=disclosure/list/search |
| 3 | 上交所-上市公司最新公告<br><sub>公告原文 · 网页 + 文件</sub> | 沪市公告按时间流展示，官方口径、更新最快 | http://www.sse.com.cn/disclosure/listedinfo/announcement/ |
| 4 | 深交所-上市公司公告<br><sub>公告原文 · 网页 + 文件</sub> | 深市公告披露页，可按公司与类型筛选 | http://www.szse.cn/disclosure/listed/notice/index.html |
| 5 | 上交所-股票与存托凭证列表<br><sub>基础信息 · 网页 + 文件</sub> | 沪市全部股票/存托凭证清单与状态（ST、停牌），做证券主数据底表 | https://www.sse.com.cn/assortment/stock/list/share/ |
| 6 | 上交所-股票数据总貌<br><sub>市场统计 · 网页</sub> | 沪市市值、市盈率、换手率总貌，做市场温度与估值锚 | http://www.sse.com.cn/market/stockdata/statistic/ |
| 7 | 证监会-官网<br><sub>监管信息 · 网页</sub> | 行政处罚、问询、监管措施与制度文件，做合规风险排雷 | https://www.csrc.gov.cn/csrc/tjsj/index.shtml |
| 8 | 东财-年报季报数据大全<br><sub>定期报告 · 网页</sub> | 按报告期汇总全市场业绩，可直接按行业/板块比对 | https://data.eastmoney.com/bbsj/ |
| 9 | 东财-业绩预告<br><sub>业绩预告 · 网页</sub> | 预告类型（预增/扭亏/首亏）与变动幅度，做业绩超预期事件研究 | https://data.eastmoney.com/bbsj/yjyg.html |
| 10 | 东财-业绩快报<br><sub>业绩快报 · 网页</sub> | 比正式财报更早的营收利润数据，做抢先版业绩因子 | https://data.eastmoney.com/bbsj/yjkb.html |
| 11 | 东财-预约披露时间<br><sub>事件日历 · 网页</sub> | 财报预约披露日期，做披露前后的事件驱动与波动率策略 | https://data.eastmoney.com/bbsj/yysj.html |

### 2.2 结构化财务报表与指标

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 12 | 东财 F10-新财务分析（三表+指标）<br><sub>财务报表 · 网页</sub> | 资产负债表/利润表/现金流量表 + 成长/盈利/营运指标同页切换，替换 code 即可取任意个股 | https://emweb.securities.eastmoney.com/PC_HSF10/NewFinanceAnalysis/Index?type=web&code=SH600519 |
| 13 | 东财 F10-财务分析（同口径镜像）<br><sub>财务报表 · 网页</sub> | 旧版入口，部分字段展示更直观，与新版互为备份 | https://emweb.securities.eastmoney.com/PC_HSF10/FinanceAnalysis/Index?type=web&code=SH600519 |
| 14 | 东财 F10-公司概况<br><sub>基础信息 · 网页</sub> | 主营业务、所属行业、上市日期、实控人，做公司底表 | https://emweb.securities.eastmoney.com/PC_HSF10/CompanySurvey/Index?type=web&code=SH600519 |
| 15 | 同花顺 F10-财务分析<br><sub>财务报表 · 网页</sub> | 同花顺口径的财务指标（含单季数据），与东财交叉验证口径差异 | http://basic.10jqka.com.cn/600519/finance.html |
| 16 | 新浪财经-财务摘要<br><sub>财务报表 · 网页</sub> | 老牌财务摘要页，字段少但稳定，适合做第三方校验 | https://money.finance.sina.com.cn/corp/go.php/vFD_FinanceSummary/stockid/600519/displaytype/4.phtml |
| 17 | 雪球-个股财务页<br><sub>财务报表 · 网页</sub> | 财务数据可视化 + 讨论，快速看市场对财报的解读 | https://xueqiu.com/S/SH600519 |
| 18 | Tushare-利润表文档（income）<br><sub>数据 API · API 文档</sub> | 标准三表接口之一，按报告期取全市场利润表，适合批量落库 | https://tushare.pro/document/2?doc_id=33 |
| 19 | Tushare-资产负债表文档（balancesheet）<br><sub>数据 API · API 文档</sub> | 资产负债结构（含商誉、有息负债），做偿债与商誉风险排查 | https://tushare.pro/document/2?doc_id=36 |
| 20 | Tushare-现金流量表文档（cashflow）<br><sub>数据 API · API 文档</sub> | 经营/投资/筹资现金流，做"利润含金量"与自由现金流因子 | https://tushare.pro/document/2?doc_id=44 |
| 21 | Tushare-财务指标文档（fina_indicator）<br><sub>数据 API · API 文档</sub> | ROE/毛利率/周转率等现成指标，省去自己算的时间 | https://tushare.pro/document/2?doc_id=79 |
| 22 | AkShare-财务数据接口区<br><sub>开源库文档 · 在线文档</sub> | stock_financial_* 系列函数说明，东财/新浪/同花顺多源可选 | https://akshare.akfamily.xyz/data/stock/stock.html |
| 23 | 理杏仁<br><sub>基本面平台 · 网页</sub> | 结构化财务 + 估值分位 + 行业对比，指标口径清晰，做估值分位最省事（部分付费） | https://www.lixinger.com/marketing/price-history |
| 24 | 价值大师网（GuruFocus 中文）<br><sub>基本面平台 · 网页（部分付费）</sub> | ROIC/WACC、财务强度、巴菲特式指标，做质量因子与长期基本面筛选 | https://www.gurufocus.cn/insider/summary |
| 25 | 九斗<br><sub>基本面平台 · 网页</sub> | 轻量基本面与估值工具站，适合快速看关键指标（部分功能付费） | https://www.joudou.com/ |

### 2.3 分红、股本、股东与股权结构

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 26 | 东财-分红送配<br><sub>分红 · 网页</sub> | 分红方案、股息率、除权除息日，做高股息策略与红利指数成分筛选 | https://data.eastmoney.com/yjfp/ |
| 27 | 同花顺 F10-分红融资<br><sub>分红 · 网页</sub> | 单只个股历年分红与融资记录，替换 code 即取任意公司 | http://basic.10jqka.com.cn/600519/bonus.html |
| 28 | 东财-股东分析<br><sub>股东结构 · 网页</sub> | 十大股东/十大流通股东、机构持仓与户数变化，做筹码与机构行为研究 | https://data.eastmoney.com/gdfx/ |
| 29 | 东财-股权质押<br><sub>股权质押 · 网页</sub> | 质押比例、质押方与预警线，做爆仓风险排雷 | https://data.eastmoney.com/gpzy/ |
| 30 | 东财-高管持股<br><sub>内部人 · 网页</sub> | 董监高持股与增减持，做内部人交易信号 | https://data.eastmoney.com/executive/ |
| 31 | 同花顺-股东研究<br><sub>股东结构 · 网页</sub> | 股东户数、机构持股变动，口径与东财互补 | http://basic.10jqka.com.cn/600519/holder.html |
| 32 | 巨潮-股本结构<br><sub>股本 · 网页</sub> | 总股本/流通股本/限售股结构，官方信披口径 | https://www.cninfo.com.cn/new/commonUrl?url=data/public-information |
| 33 | 上交所-股本变动<br><sub>股本 · 网页</sub> | 沪市公司股本变动与限售解禁安排 | https://www.sse.com.cn/assortment/stock/list/share/ |

### 2.4 IPO、再融资与市场统计

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 34 | 东财-新股申购<br><sub>IPO · 网页</sub> | 新股申购日历、发行价与中签率，做打新收益测算 | https://data.eastmoney.com/xg/xg/ |
| 35 | 东财-IPO 审核信息<br><sub>IPO · 网页</sub> | 在审企业状态（受理/问询/过会/注册），做新股供给与板块扩容预判 | https://data.eastmoney.com/xg/ipo/ |
| 36 | 北交所-官网<br><sub>IPO · 网页</sub> | 北交所发行上市、审核与挂牌公司信息 | https://www.bse.cn/issue/issue_disclosure.html |
| 37 | 中国结算-统计月报<br><sub>市场统计 · 网页 + 月报下载</sub> | 投资者数量、新增开户、持仓结构，做增量资金与散户情绪底稿 | https://www.chinaclear.cn/zdjs/zqsfw/about_blist.shtml |
| 38 | 上交所-股票数据总貌<br><sub>市场统计 · 网页</sub> | 沪市总市值、平均市盈率，做估值中枢跟踪 | http://www.sse.com.cn/market/stockdata/statistic/ |

### 2.5 研报、一致预期与估值输入

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 39 | 东财-研报中心<br><sub>研报 · 网页</sub> | 个股/行业/策略研报全文与评级变动，做一致预期与情绪跟踪 | https://data.eastmoney.com/report/ |
| 40 | 东财-盈利预测<br><sub>一致预期 · 网页</sub> | 卖方 EPS/净利润预测与评级分布，算预期差（SUE）与评级上调因子的直接输入 | https://data.eastmoney.com/report/profitforecast.jshtml |
| 41 | 新浪-最新研报<br><sub>研报 · 网页</sub> | 研报列表按时间流，适合做研报发布的"事件时间戳" | http://stock.finance.sina.com.cn/stock/go.php/vReport_List/kind/lastest/index.phtml |
| 42 | 慧博投研资讯<br><sub>研报 · 网页（部分付费）</sub> | 卖方深度报告全文聚合，产业链框架建立最快（部分付费） | https://www.hibor.com.cn/gj.html?a=2&b=%e8%a1%8c%e4%b8%9a%e6%95%b0%e6%8d%ae |
| 43 | 发现报告<br><sub>研报 · 网页</sub> | 按主题/行业检索研报，适合横向对比不同券商观点 | https://www.fxbaogao.com/detail/5938577 |
| 44 | 萝卜投研<br><sub>研报 · 网页</sub> | 研报 + 图谱 + 财务对比，一屏看完公司与同业 | https://robo.datayes.com/v2/landing/yanbao |
| 45 | 巨潮-公告与研报检索<br><sub>信披 · 网页</sub> | 公告原文与部分研究资料统一检索，官方权威 | http://www.cninfo.com.cn/new/commonUrl?url=disclosure/list/notice |
| 46 | 雪球-个股讨论<br><sub>预期观察 · 网页</sub> | 投资者对财报与估值的讨论，做市场预期差的定性线索 | https://xueqiu.com/S/SH600519 |

### 2.6 财务数据工程与解析工具

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 47 | AkShare（仓库）<br><sub>开源库 · 开源库 pip</sub> | 财务三表、指标、分红、股东等接口一站式，字段已对齐东财/新浪 | https://github.com/akfamily/akshare |
| 48 | Tushare（仓库）<br><sub>开源库 · 开源库 pip</sub> | 结构化财经数据 API 的官方 SDK，字段规范、适合生产 | https://github.com/waditu/tushare |
| 49 | BaoStock<br><sub>开源库 · 开源库 pip</sub> | 免注册取季频财务数据（盈利能力/营运/成长），教学场景友好 | http://baostock.com/baostock/index.php/%E9%A6%96%E9%A1%B5 |
| 50 | pdfplumber<br><sub>解析工具 · 开源库 pip</sub> | PDF 表格与文本精确提取，财报 PDF 转结构化数据的常用底座 | https://github.com/jsvine/pdfplumber |
| 51 | camelot<br><sub>解析工具 · 开源库 pip</sub> | 专门抽 PDF 表格，对财报里的三表页面识别效果优于通用 OCR | https://github.com/camelot-dev/camelot |
| 52 | PyPDF2<br><sub>解析工具 · 开源库 pip</sub> | 轻量 PDF 文本抽取与拆分，适合批量预处理公告文件 | https://github.com/py-pdf/pypdf |
| 53 | 巨潮资讯网-公告下载器思路<br><sub>采集 · HTTP 接口 + 自建脚本</sub> | 以"代码 + 公告类型 + 日期"拼查询参数请求 hisAnnouncement/query，需自行处理分页与请求参数 | https://www.cninfo.com.cn/new/commonUrl?url=disclosure/list/notice |
| 54 | jqdatasdk<br><sub>官方 SDK · 官方 SDK</sub> | 聚宽财务数据本地 SDK（income/balance/cash_flow），字段与聚宽环境一致 | https://github.com/JoinQuant/jqdatasdk |
| 55 | rqdatac<br><sub>官方 SDK · 官方 SDK</sub> | 米筐财务与估值数据 API，机构级口径，适合做多因子基础库 | https://github.com/ricequant/rqdatac |

---

<a name="c03"></a>

## 03 · 产业链与题材 · Industry chain & themes · 102 条

> 收录范围：概念/题材板块、涨停与连板情绪、资金流向与龙虎榜、产业链上下游图谱、商品现货价格（成本端）、政策与事件催化。
> **颗粒度到端点**：每一条都是一个可直接打开或直接请求的页面 / 接口，而不是"某个网站首页"。

### 3.1 概念板块与题材标签

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 1 | 东财-概念板块行情页<br><sub>概念板块 · 网页</sub> | 概念板块人工浏览页（涨跌家数、领涨股），复盘中截图留档用 | https://quote.eastmoney.com/center/boardlist.html#concept_board |
| 2 | 东财-板块资金流（概念）<br><sub>板块资金 · 网页</sub> | 概念板块资金净流入排行，判断题材是否被资金认可 | https://data.eastmoney.com/bkzj/gn.html |
| 3 | 东财-板块资金流（行业）<br><sub>板块资金 · 网页</sub> | 行业资金净流入排行与历史，做行业轮动信号 | https://data.eastmoney.com/bkzj/hy.html |
| 4 | 同花顺-概念板块列表<br><sub>概念板块 · 网页</sub> | 概念划分比东财更细、新题材上线更快，做"新概念首次出现"捕捉 | http://q.10jqka.com.cn/gn/ |
| 5 | 同花顺-行业板块列表<br><sub>行业板块 · 网页</sub> | 同花顺行业口径（区别于申万/东财），做多口径交叉校验 | http://q.10jqka.com.cn/thshy/ |
| 6 | 同花顺-概念资金流<br><sub>板块资金 · 网页</sub> | 概念板块资金净流入排行，与东财口径互补 | http://data.10jqka.com.cn/funds/gnzjl/ |
| 7 | 同花顺-行业资金流<br><sub>板块资金 · 网页</sub> | 行业资金流排行，做当日主线判断 | http://data.10jqka.com.cn/funds/hyzjl/ |
| 8 | 问财-自然语言选股（PC）<br><sub>条件筛选 · 网页 + pywencai</sub> | "人形机器人概念 昨日涨停 市值小于100亿"这类复合条件直接出名单，配 pywencai 可批量落库 | https://www.iwencai.com/unifiedwap/home/index |
| 9 | 问财-移动端<br><sub>条件筛选 · 网页</sub> | 移动端问财，页面轻量，适合临时条件筛选取数 | http://m.iwencai.com/ |
| 10 | 雪球-行情中心<br><sub>概念板块 · 网页</sub> | 自选/板块/讨论一体，看散户叙事与题材关注度 | https://xueqiu.com/hq |
| 11 | 开盘啦<br><sub>打板工具 · 网页 + App</sub> | 小众但极实用的打板工具：涨停原因、封单、板块联动、题材梯队一屏看完 | https://www.kaipanla.com/download-app |
| 12 | 选股宝-题材库<br><sub>题材库 · 网页</sub> | 题材时间线 + 受益标的拆解，做题材扩散路径与首日识别 | https://xuangubao.cn/topics |

### 3.2 涨停、连板与情绪周期

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 13 | 东财-涨停池接口（getTopicZTPool）<br><sub>涨停数据 · 非官方 API（JSON）</sub> | 当日涨停股全量：封单额、首次/最后封板时间、连板数、涨停原因，打板研究核心接口 | https://push2ex.eastmoney.com/getTopicZTPool?ut=7eea3edcaed734bea9cbfc24409ed989&dpt=wz.ztzt&Pageindex=0&pagesize=10&sort=fbt%3Aasc&date=20261211 |
| 14 | 东财-跌停池接口（getTopicDTPool）<br><sub>跌停数据 · 非官方 API（JSON）</sub> | 跌停股与封单，配合涨停池算涨跌停比，判断情绪冰点 | https://push2ex.eastmoney.com/getTopicDTPool?ut=7eea3edcaed734bea9cbfc24409ed989&dpt=wz.ztzt&Pageindex=0&pagesize=10&sort=fund%3Aasc&date=20261211 |
| 15 | 东财-炸板池接口（getTopicZBPool）<br><sub>涨停数据 · 非官方 API（JSON）</sub> | 曾涨停但未封住的股票，炸板率是最灵敏的情绪转向指标 | https://push2ex.eastmoney.com/getTopicZBPool?ut=7eea3edcaed734bea9cbfc24409ed989&dpt=wz.ztzt&Pageindex=0&pagesize=10&sort=fbt%3Aasc&date=20261211 |
| 16 | 东财-涨停板行情页<br><sub>涨停数据 · 网页</sub> | 涨停/炸板/跌停三个池子的人工浏览页，可直接看到涨停原因文字与封单 | https://quote.eastmoney.com/ztb/detail |
| 17 | 乐咕乐股-A股赚钱效应分析<br><sub>情绪指标 · 网页</sub> | 上涨家数占比、涨停/跌停家数、赚钱效应曲线，A 股版的"贪婪/恐慌"量化面板 | https://legulegu.com/stockdata/market-activity |
| 18 | 韭圈儿-恐贪指数（投研工作台）<br><sub>情绪指标 · 网页</sub> | 网页端"投研工作台 → 恐贪指数"页（`?tab=fg`）直接看 A 股恐贪指数曲线与历史分位，散户情绪的独立视角 | https://funddb.cn/indicators?tab=fg |
| 19 | 韭研公社<br><sub>情绪社区 · 网页 + App</sub> | 游资视角的每日涨停复盘与情绪周期划分，题材推演质量高 | https://www.jiuyangongshe.com/plan |
| 20 | 淘股吧<br><sub>情绪社区 · 网页</sub> | 打板选手实盘与复盘帖，情绪面的"一手体感" | https://www.tgb.cn/bbs/ |
| 21 | 财联社-电报<br><sub>事件驱动 · 网页 + 非官方 API</sub> | 7×24 快讯，带精确时间戳，做"消息→涨停"时序对齐 | https://www.cls.cn/telegraph |
| 22 | 财联社-话题/主题库<br><sub>题材库 · 网页</sub> | 主题与个股映射表，事件到标的的现成链路 | https://www.cls.cn/subject |
| 23 | 财联社-深度<br><sub>题材解读 · 网页</sub> | 重大政策与事件的深度拆解，适合做题材逻辑的二次确认 | https://www.cls.cn/depth |
| 24 | 同花顺-涨跌幅排行<br><sub>情绪数据 · 网页</sub> | 涨跌幅/换手/量比多维度排行，快速定位当日异动 | http://data.10jqka.com.cn/market/zdfph/ |
| 25 | 大智慧<br><sub>情绪数据 · 客户端</sub> | 老牌终端，封单结构与板块联动视图，作为第三方交叉验证 | https://www.gw.com.cn/ |
| 26 | 通达信<br><sub>情绪数据 · 客户端</sub> | 本地公式筛涨停/连板并导出，可完全离线复盘 | https://www.tdx.com.cn/data_center.html |

### 3.3 资金流向、龙虎榜与交易行为

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 27 | 东财-龙虎榜每日列表<br><sub>龙虎榜 · 网页</sub> | 当日全部上榜个股、上榜原因、净买入额，龙虎榜研究的第一入口 | https://data.eastmoney.com/stock/lhb.html |
| 28 | 东财-龙虎榜个股详情<br><sub>龙虎榜 · 网页</sub> | 单只个股买卖前五营业部与金额，看清是游资还是机构 | https://data.eastmoney.com/stock/tradedetail.html |
| 29 | 东财-龙虎榜明细接口（RPT_DAILYBILLBOARD_DETAILSNEW）<br><sub>龙虎榜 · 非官方 API（JSON）</sub> | 结构化龙虎榜明细（营业部名称+买卖金额），可每日落库做游资画像与胜率统计 | https://datacenter-web.eastmoney.com/api/data/v1/get?sortColumns=SECURITY_CODE&sortTypes=1&pageSize=50&pageNumber=1&reportName=RPT_DAILYBILLBOARD_DETAILSNEW&columns=ALL&source=WEB&client=WEB |
| 30 | 东财-营业部排行<br><sub>游资画像 · 网页</sub> | 活跃营业部成交额排行，找当下最活跃的游资席位 | https://data.eastmoney.com/stock/yybph.html |
| 31 | 东财-营业部详情（活跃营业部跟踪）<br><sub>游资画像 · 网页</sub> | 单个营业部的历史上榜记录与偏好个股，做席位风格刻画 | https://data.eastmoney.com/stock/hyyyb.html |
| 32 | 同花顺-龙虎榜<br><sub>龙虎榜 · 网页</sub> | 游资/机构席位统计与关联个股，口径与东财互补 | http://data.10jqka.com.cn/market/longhu/ |
| 33 | 同花顺-营业部排行<br><sub>游资画像 · 网页</sub> | 营业部上榜次数与金额排行，交叉验证东财口径 | http://data.10jqka.com.cn/market/longhu/yyb/ |
| 34 | 同花顺-机构席位（机构专用）<br><sub>游资画像 · 网页</sub> | 机构专用席位买卖明细，区分"真机构"与"游资借道" | http://data.10jqka.com.cn/market/longhu/jgzy/ |
| 35 | 同花顺-龙虎榜个股排行<br><sub>龙虎榜 · 网页</sub> | 按上榜次数/净买入排序，快速找出持续被资金关注的个股 | http://data.10jqka.com.cn/market/longhu/ggph/ |
| 36 | 上交所-交易公开信息<br><sub>龙虎榜（官方） · 网页 + 文件</sub> | 沪市异动与龙虎榜原始披露，数据校准的唯一权威源 | https://www.sse.com.cn/disclosure/diclosure/public/ |
| 37 | 深交所-交易公开信息<br><sub>龙虎榜（官方） · 网页 + 文件</sub> | 深市龙虎榜原始披露，与上交所合并即全市场官方口径 | https://www.szse.cn/disclosure/deal/public/ |
| 38 | 东财-个股资金流排行<br><sub>资金流 · 网页</sub> | 主力/超大单/大单净流入排序，构建当日强势股池 | https://data.eastmoney.com/zjlx/list.html |
| 39 | 东财-个股资金流明细<br><sub>资金流 · 网页</sub> | 单只个股逐日主力净流入曲线，看资金是否持续而非一日游 | https://data.eastmoney.com/zjlx/detail.html |
| 40 | 东财-大盘资金流<br><sub>资金流 · 网页</sub> | 全市场主力净流入趋势，做仓位与风险偏好参考 | https://data.eastmoney.com/zjlx/dpzjlx.html |
| 41 | 同花顺-个股资金流<br><sub>资金流 · 网页</sub> | 含 DDE 大单动向，与东财主力口径互相校验 | http://data.10jqka.com.cn/funds/ggzjl/ |
| 42 | 同花顺-大单追踪<br><sub>资金流 · 网页</sub> | 实时大单买卖流水，做盘中资金异动捕捉 | http://data.10jqka.com.cn/funds/ddzz/ |
| 43 | 东财-千股千评<br><sub>资金强度 · 网页</sub> | 综合评分、主力参与度、资金关注度，短线强弱排序现成指标 | https://data.eastmoney.com/stockcomment/ |
| 44 | 东财-大宗交易<br><sub>交易行为 · 网页</sub> | 折溢价成交明细，看机构/大股东减持与接盘方 | https://data.eastmoney.com/dzjy/default.html |
| 45 | 同花顺-大宗交易<br><sub>交易行为 · 网页</sub> | 大宗交易明细与折溢价统计，与东财交叉验证 | http://data.10jqka.com.cn/market/dzjy/ |
| 46 | 东财-融资融券明细<br><sub>杠杆资金 · 网页</sub> | 两融余额与个股融资买入额，做杠杆情绪与拥挤度 | https://data.eastmoney.com/rzrq/total.html |
| 47 | 东财-融资融券个股<br><sub>杠杆资金 · 网页</sub> | 逐票融资净买入与余额，筛杠杆加仓标的 | https://data.eastmoney.com/rzrq/ |
| 48 | 同花顺-融资融券<br><sub>杠杆资金 · 网页</sub> | 两融余额与个股明细，口径互为备份 | http://data.10jqka.com.cn/market/rzrq/ |
| 49 | 同花顺-个股融资融券详情<br><sub>杠杆资金 · 网页</sub> | 单只个股的融资余额变化曲线（替换 code 即可），做杠杆拥挤度 | http://data.10jqka.com.cn/market/rzrqgg/code/002371/ |
| 50 | 东财-沪深港通持股<br><sub>外资 · 网页</sub> | 北向持股比例与变动（盘后披露），做外资偏好跟踪 | https://data.eastmoney.com/hsgtcg/ |
| 51 | 东财-股东户数<br><sub>筹码结构 · 网页</sub> | 户数变化与户均持股，判断筹码集中还是分散 | https://data.eastmoney.com/gdhs/ |
| 52 | 东财-机构调研<br><sub>交易行为 · 网页</sub> | 调研记录与参与机构名单，做机构关注度事件驱动 | https://data.eastmoney.com/jgdy/ |

### 3.4 产业链图谱与上下游关系

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 53 | 同花顺-F10 主营构成<br><sub>主营拆解 · 网页</sub> | 按产品/地区拆营收与毛利，定量验证"这条业务到底占多少" | http://basic.10jqka.com.cn/600519/operate.html |
| 54 | 东财-F10 主营构成<br><sub>主营拆解 · 网页</sub> | 同口径主营拆解，字段更细（收入占比、毛利率） | https://emweb.securities.eastmoney.com/PC_HSF10/BusinessAnalysis/Index?type=web&code=SH600519 |
| 55 | 东财-F10 行业对比<br><sub>行业对比 · 网页</sub> | 同业关键指标横向对比，看产业链环节内的竞争格局 | https://emweb.securities.eastmoney.com/PC_HSF10/IndustryAnalysis/Index?type=web&code=SH600519 |
| 56 | 巨潮资讯-公告与行业分类<br><sub>行业映射 · 网页</sub> | 证监会指定信披平台的公告检索与行业分类，做成分底表官方来源 | http://www.cninfo.com.cn/new/commonUrl?url=disclosure/list/notice |
| 57 | 申万宏源研究-行业分类<br><sub>行业映射 · 网页</sub> | 申万一级/二级/三级行业与成分，A 股行业研究通用口径 | https://www.swsresearch.com/ |
| 58 | 企查查<br><sub>企业图谱 · 网页 + 付费 API</sub> | 工商、股权、对外投资穿透，找产业链上非上市的关键环节公司 | https://www.qcc.com/web_assets?type=zhuanli |
| 59 | 中国招标投标公共服务平台<br><sub>订单验证 · 网页</sub> | 中标公告检索，验证订单落地与产能释放节奏 | http://www.cebpubservice.com/system/explain20/index.shtml |
| 60 | 中国政府采购网<br><sub>订单验证 · 网页</sub> | 政府采购中标信息，做 To G 需求与财政投向验证 | http://www.ccgp.gov.cn/gpsr/ |
| 61 | 国家知识产权局<br><sub>技术验证 · 网页</sub> | 专利公开公告入口，验证技术卡位与研发进度 | https://www.cnipa.gov.cn/col/col62/index.html |
| 62 | 智慧芽 PatSnap<br><sub>技术验证 · 网页</sub> | 专利地图与技术洞察（部分免费），做技术路线对比 | https://www.zhihuiya.com/products/analytics-ai |
| 63 | 慧博投研资讯<br><sub>产业链研究 · 网页（部分付费）</sub> | 卖方深度报告全文聚合，最快建立上中下游框架 | https://www.hibor.com.cn/gj.html?a=2&b=%e8%a1%8c%e4%b8%9a%e6%95%b0%e6%8d%ae |
| 64 | 发现报告<br><sub>产业链研究 · 网页</sub> | 按产业链/主题检索研报，适合横向对比阅读 | https://www.fxbaogao.com/detail/5938577 |
| 65 | 萝卜投研<br><sub>产业链研究 · 网页</sub> | 图谱化产业链 + 相关标的 + 财务对比，一屏看完环节格局 | https://robo.datayes.com/ |
| 66 | 集邦咨询 TrendForce<br><sub>科技产业链 · 网页</sub> | 半导体/面板/LED/新能源的产能、价格与出货量，科技链景气验证的稀缺口径 | https://www.trendforce.cn/price/ |
| 67 | 中国光伏行业协会 CPIA<br><sub>行业数据 · 网页</sub> | 光伏装机、产量、价格与产能利用率，做光伏链景气与产能出清判断 | https://www.chinapv.org.cn/StaticPage/Association/list7.html |
| 68 | 中国稀土行业协会<br><sub>行业数据 · 网页</sub> | 稀土价格指数与运行报告，做稀土/磁材链成本与配额跟踪 | http://www.ac-rei.org.cn/ |
| 69 | 乘联会（乘用车市场信息联席分会）<br><sub>行业数据 · 网页</sub> | 周度/月度乘用车零售与批发销量，汽车链最高频的景气锚 | http://www.cpcaauto.com/ |

### 3.5 商品与现货价格（成本端验证）

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 70 | 生意社-大宗商品价格榜<br><sub>现货价格 · 网页</sub> | 全品类大宗现货价与涨跌榜，化工/有色/农产品覆盖最全 | http://www.100ppi.com/mprice/ |
| 71 | 生意社-商品与证券<br><sub>涨价题材 · 网页</sub> | 商品价格与对应概念股映射，涨价题材挖掘的直接入口 | https://www.100ppi.com/stock/ |
| 72 | 上海有色网 SMM<br><sub>金属价格 · 网页</sub> | 铜铝锌镍锂钴等现货报价与升贴水，新能源金属链最常用的免费口径 | https://hq.smm.cn/copper/category/202011200001 |
| 73 | 百川盈孚<br><sub>化工价格 · 网页</sub> | 化工品价格、价差与开工率，比生意社更细的产业口径（部分免费） | https://www.baiinfo.com/qitashiyouchanpin/liqing |
| 74 | 卓创资讯<br><sub>现货价格 · 网页（部分付费）</sub> | 化工/能源/农产品现货与开工率（部分免费），产业口径更细 | https://www.sci99.com/about/advertisement.aspx |
| 75 | 上海钢联 Mysteel<br><sub>钢铁价格 · 网页</sub> | 钢材价格指数、社会库存与产量，做钢铁板块成本-利润测算 | https://index.mysteel.com/price/indexPrice.ms |
| 76 | 隆众资讯<br><sub>能化价格 · 网页</sub> | 石化产品价格与装置动态，做炼化/化纤产业链景气 | https://www.oilchem.net/report/price-daily/detail?id=29244&reportTime=2026-12-11 |
| 77 | 中国化工网<br><sub>化工价格 · 网页</sub> | 化工品报价与行情快讯，覆盖面广、更新快 | https://china.chemnet.com/trade/list--12--------bj--1.html |
| 78 | 中国煤炭市场网<br><sub>煤价 · 网页</sub> | 动力煤/焦煤价格与港口库存，做煤电与煤化工成本 | https://www.cctd.com.cn/index.php?m=content&c=index&a=lists&catid=520 |
| 79 | 中国有色金属工业协会<br><sub>金属价格 · 网页</sub> | 有色金属产量、价格与运行报告，行业官方口径 | https://www.chinania.org.cn/html/hangyetongji/chanyeshuju/ |
| 80 | 上海航运交易所<br><sub>运价 · 网页</sub> | SCFI/CCFI 集装箱运价指数，做航运与出口链景气 | https://www.sse.net.cn/index/singleIndex?indexType=scfi |
| 81 | 中国水泥网<br><sub>建材价格 · 网页</sub> | 水泥价格与产能利用率，做基建/地产链高频验证 | https://www.ccement.com/db/ |
| 82 | 数字水泥网<br><sub>建材价格 · 网页</sub> | 水泥价格指数与区域价差，与水泥网互为校验 | https://jg.dcement.com/price/index/cn.aspx |
| 83 | 我的农产品网<br><sub>农产品价格 · 网页</sub> | 粮油粕类现货与库存，做养殖/食品成本端 | https://ncp.mysteel.com/crops/ |
| 84 | 金联创<br><sub>能化价格 · 网页</sub> | 塑料、橡胶、芳烃价格与开工率，做化工品价差 | https://rm.315i.com/common/goArticleList?productIds=014001002&columnIds=002015,001075,003005 |
| 85 | 上期所-每日行情文件（.dat）<br><sub>期货行情 · 文件下载（JSON）</sub> | 按日期直取全品种日行情 JSON（kxYYYYMMDD.dat），无频率限制，适合批量落库 | https://www.shfe.com.cn/data/tradedata/future/dailydata/kx20261211.dat |
| 86 | 上期所-仓单日报<br><sub>期货库存 · 网页 + 文件</sub> | 铜铝锌等注册仓单与增减，判断现货紧张程度 | https://www.shfe.com.cn/reports/tradedata/datadownload/ |
| 87 | 中国棉花信息网<br><sub>农产品价格 · 网页</sub> | 棉花价格指数与供需报告，做纺服链成本 | https://www.cottonchina.org.cn/stat/index.php |

### 3.6 政策、事件与题材催化

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 88 | 中国政府网-政策文件库<br><sub>政策催化 · 网页</sub> | 国务院及部委政策原文全库，可按主题/发文机关检索，做政策驱动研究 | https://www.gov.cn/zhengce/xxgk/ |
| 89 | 中国政府网-最新政策<br><sub>政策催化 · 网页</sub> | 当日新增政策列表，做"政策首日"事件研究的抓取入口 | https://www.gov.cn/zhengce/zuixin/ |
| 90 | 国家发改委-政策发布<br><sub>政策催化 · 网页</sub> | 产业政策、价格政策与项目批复，做基建/能源/新兴产业催化 | https://www.ndrc.gov.cn/xxgk/zcfb/ |
| 91 | 工业和信息化部-政策文件<br><sub>政策催化 · 网页</sub> | 制造业、AI、新能源等产业政策与规范条件 | https://www.miit.gov.cn/zwgk/zcwj/index.html |
| 92 | 国家能源局-能源要闻<br><sub>政策催化 · 网页</sub> | 电力、新能源、储能政策与装机数据发布 | http://www.nea.gov.cn/xwzx/nyyw.htm |
| 93 | 证监会-新闻发布<br><sub>政策催化 · 网页</sub> | 资本市场制度与监管动向，做券商/制度红利题材 | http://www.csrc.gov.cn/csrc/c100028/common_list.shtml |
| 94 | 国务院国资委<br><sub>政策催化 · 网页</sub> | 央企重组、市值管理与考核政策，做中特估/央企改革 | http://www.sasac.gov.cn/n2588035/n2588320/index.html |
| 95 | 财政部-财政新闻<br><sub>政策催化 · 网页</sub> | 财政政策、专项债与税优，做财政发力方向 | http://www.mof.gov.cn/zhengwuxinxi/caizhengxinwen/ |
| 96 | 中国人民银行-货币政策司<br><sub>政策催化 · 网页</sub> | 货币政策、降准降息与结构性工具，做流动性拐点 | http://www.pbc.gov.cn/zhengcehuobisi/125207/125213/index.html |
| 97 | 东财-财经日历<br><sub>事件日历 · 网页</sub> | 宏观数据、财报、解禁、股东大会日历，做事件驱动排期 | https://data.eastmoney.com/cjrl/ |
| 98 | 东财-新股日历<br><sub>事件日历 · 网页</sub> | 申购、上市、缴款日期，做打新与次新股节奏 | https://data.eastmoney.com/xg/xg/ |
| 99 | 东财-限售解禁<br><sub>事件日历 · 网页</sub> | 解禁时间表与解禁市值，做减持压力预警 | https://data.eastmoney.com/dxf/ |
| 100 | 同花顺-限售解禁<br><sub>事件日历 · 网页</sub> | 解禁明细与批次，与东财交叉验证解禁规模 | http://data.10jqka.com.cn/market/xsjj/ |
| 101 | 东财-股东大会<br><sub>事件日历 · 网页</sub> | 股东大会日期与议案，做重组/激励等事项跟踪 | https://data.eastmoney.com/gddh/ |
| 102 | 同花顺-股东大会<br><sub>事件日历 · 网页</sub> | 股东大会预告与议案摘要，口径互补 | http://data.10jqka.com.cn/market/ggsd/ |

---

<a name="c04"></a>

## 04 · 宏观与行业 · Macro & industry · 53 条

> 收录范围：货币与社融、财政、统计、外贸、物价、行业景气（协会口径）、区域经济，以及高频景气与另类宏观代理变量。
> **颗粒度到端点**：直接给到"统计局数据查询入口 / 央行调查统计司 / 中电联统计"这一级，而不是部委首页。

### 4.1 货币、社融与利率

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 1 | 中国人民银行-调查统计司<br><sub>货币统计 · 网页 + 文件</sub> | 社融、货币供应量（M0/M1/M2）、信贷收支表的官方发布口，做流动性拐点判断 | http://www.pbc.gov.cn/diaochatongjisi/116219/index.html |
| 2 | 中国人民银行-货币政策司<br><sub>货币政策 · 网页</sub> | 降准降息、MLF/LPR 与结构性工具公告，做政策事件驱动 | http://www.pbc.gov.cn/zhengcehuobisi/125207/125213/index.html |
| 3 | 中国人民银行-官网<br><sub>货币统计 · 网页</sub> | 货币政策执行报告、金融统计数据报告的全站入口 | http://www.pbc.gov.cn/diaochatongjisi/116219/116319/index.html |
| 4 | 中国货币网（CFETS）<br><sub>利率汇率 · 网页 + 下载</sub> | Shibor、银行间回购利率、人民币中间价与 CFETS 指数，做资金面与汇率 | https://www.chinamoney.com.cn/chinese/bkshibor/ |
| 5 | 中国债券信息网-中债收益率<br><sub>利率曲线 · 网页 + 下载</sub> | 国债/国开收益率曲线与债券估值，做股债性价比（ERP）与久期 | https://yield.chinabond.com.cn/cbweb-mn/yield_main?locale=zh_CN |
| 6 | 国家外汇管理局<br><sub>外汇 · 网页 + 文件</sub> | 外汇储备、银行结售汇、跨境资金流动，做外资与汇率压力判断 | https://www.safe.gov.cn/safe/whcb/index.html |
| 7 | 财政部-国库司<br><sub>财政 · 网页 + 文件</sub> | 财政收支、国债发行与地方债数据，做财政发力与利率供给 | http://gks.mof.gov.cn/tongjishuju/ |
| 8 | 中国货币网-Shibor 报价<br><sub>利率 · 网页</sub> | 银行间同业拆借利率（隔夜/1周/1月）的官方报价页，做资金面松紧判断 | https://www.chinamoney.com.cn/chinese/bkshibor/ |
| 9 | 财政部-官网<br><sub>财政 · 网页</sub> | 财政政策、专项债、减税降费政策原文 | http://www.mof.gov.cn/gkml/caizhengshuju/ |

### 4.2 统计、财政、外贸与物价

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 10 | 国家统计局-数据频道<br><sub>统计数据 · 网页</sub> | 统计数据的网页版入口，含图表与解读，配合 easyquery 使用 | https://www.stats.gov.cn/sj/ |
| 11 | 国家统计局-官网<br><sub>统计数据 · 网页</sub> | 月度新闻发布会、统计公报与指标解读原文 | https://www.stats.gov.cn/sj/ |
| 12 | 商务部-官网<br><sub>内外贸 · 网页</sub> | 消费、外贸、外资政策与运行数据 | https://data.mofcom.gov.cn/zhtj/cpi.shtml |
| 13 | 国家发改委-政策发布<br><sub>产业政策 · 网页</sub> | 产业政策、价格政策与项目批复，做基建/能源/新兴产业链催化 | https://www.ndrc.gov.cn/xxgk/zcfb/ |
| 14 | 中国人民银行-政策发布<br><sub>货币政策 · 网页</sub> | 货币政策委员会例会、公开市场操作公告 | http://www.pbc.gov.cn/zhengcehuobisi/125207/125213/index.html |
| 15 | 国家金融与发展实验室（NIFD）<br><sub>宏观研究 · 网页 + 报告</sub> | 杠杆率、资产负债表、金融风险季报，做债务周期与风险研究 | http://www.nifd.cn/Research/Index?categoryGuid=72a80495-58d6-4f9c-bdd9-f2c834560f21 |
| 16 | 上交所-股票数据总貌<br><sub>市场统计 · 网页</sub> | 沪市市值与平均市盈率，做市场估值中枢 | http://www.sse.com.cn/market/stockdata/statistic/ |
| 17 | 中国结算-统计月报<br><sub>市场统计 · 网页 + 月报下载</sub> | 投资者数量与持仓结构，做增量资金与散户参与度 | https://www.chinaclear.cn/zdjs/zqsfw/about_blist.shtml |
| 18 | 中国证券投资基金业协会<br><sub>资管统计 · 网页 + 下载</sub> | 公募/私募规模与产品备案，做机构资金供给侧 | https://www.amac.org.cn/sjtj/ |
| 19 | 中国证券业协会<br><sub>行业统计 · 网页</sub> | 证券公司经营数据与行业排名，做券商板块基本面 | https://www.sac.net.cn/xxgk/hysj/jjsj/ |
| 20 | 中国期货业协会<br><sub>行业统计 · 网页</sub> | 期货公司经营数据与品种成交统计 | https://www.cfachina.org/servicesupport/researchandpublishin/statisticalsdata/ |

### 4.3 行业协会与产业景气（中观验证）

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 21 | 中国物流与采购联合会（PMI 发布方）<br><sub>PMI · 网页</sub> | 官方制造业/非制造业 PMI 原始发布，含分项（新订单、库存、购进价格） | http://www.chinawuliu.com.cn/xsyj/tjsj/ |
| 22 | 中国电力企业联合会<br><sub>电力景气 · 网页</sub> | 全社会用电量、发电量与电力投资，最硬的工业生产代理变量 | https://www.cec.org.cn/detail/index.html?3-300458 |
| 23 | 国家能源局-能源要闻<br><sub>能源景气 · 网页</sub> | 装机容量、发电量与新能源消纳数据发布 | http://www.nea.gov.cn/xwzx/nyyw.htm |
| 24 | 交通运输部<br><sub>运输景气 · 网页</sub> | 货运量、客运量与港口吞吐量，做经济活跃度的高频验证 | https://www.mot.gov.cn/shuju/ |
| 25 | 国家邮政局<br><sub>快递景气 · 网页</sub> | 快递业务量与收入，电商消费最直接的高频代理 | https://www.spb.gov.cn/gjyzj/c100276/common_list.shtml |
| 26 | 农业农村部<br><sub>农业景气 · 网页</sub> | 农产品批发价格指数、生猪存栏与粮食产量 | https://www.moa.gov.cn/gk/ |
| 27 | 中国钢铁工业协会<br><sub>钢铁景气 · 网页</sub> | 粗钢产量、钢材价格指数与重点企业利润 | https://www.chinaisa.org.cn/gxportal/xfgl/portal/list.html?columnId=2e3c87064bdfc0e43d542d87fce8bcbc |
| 28 | 中国煤炭工业协会<br><sub>煤炭景气 · 网页</sub> | 原煤产量、库存与行业运行报告 | https://www.coalchina.org.cn/list-72-1.html |
| 29 | 中国水泥协会<br><sub>建材景气 · 网页</sub> | 水泥产量与行业运行，做基建地产链中观验证 | http://www.chinacement.org/ |
| 30 | 中国石油和化学工业联合会<br><sub>化工景气 · 网页</sub> | 石化行业运行报告、主要产品产量与价格，做化工链整体景气 | http://www.cpcif.org.cn/list/40288043661da1b701661dbaec5a0003 |
| 31 | 中国半导体行业协会（CSIA）<br><sub>半导体景气 · 网页</sub> | 集成电路销售额与行业运行，做半导体周期定位 | https://web.csia.net.cn/hydsjpt |
| 32 | 中国有色金属工业协会<br><sub>有色景气 · 网页</sub> | 十种有色金属产量与价格运行报告 | https://www.chinania.org.cn/html/hangyetongji/chanyeshuju/ |
| 33 | 中国光伏行业协会（CPIA）<br><sub>光伏景气 · 网页</sub> | 装机、产量、价格与产能利用率，做光伏产能出清判断 | https://www.chinapv.org.cn/StaticPage/Association/list7.html |
| 34 | 中国稀土行业协会<br><sub>稀土景气 · 网页</sub> | 稀土价格指数与配额相关运行数据 | http://www.ac-rei.org.cn/ |
| 35 | 乘联会（乘用车市场信息联席分会）<br><sub>汽车景气 · 网页</sub> | 周度/月度乘用车零售与批发销量，汽车链最高频的景气锚 | http://www.cpcaauto.com/ |
| 36 | 中国棉花信息网<br><sub>纺织景气 · 网页</sub> | 棉花价格指数与供需报告，做纺服链成本端 | https://www.cottonchina.org.cn/stat/index.php |
| 37 | 上海航运交易所<br><sub>航运景气 · 网页</sub> | SCFI/CCFI 运价指数，做出口链与航运板块景气 | https://www.sse.net.cn/index/singleIndex?indexType=scfi |
| 38 | 集邦咨询 TrendForce<br><sub>科技景气 · 网页</sub> | 半导体/面板/LED 产能与价格，科技链景气验证的稀缺口径 | https://www.trendforce.cn/price/ |

### 4.4 高频景气与另类宏观代理

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 39 | 中指研究院（中指云）<br><sub>地产高频 · 网页 + 报告</sub> | 百城房价、土地成交与商品房成交面积，地产链最高频的公开口径 | https://www.cih-index.com/data/index/newHouse.html |
| 40 | 猫眼专业版-实时票房<br><sub>消费高频 · 网页</sub> | 实时票房与观影人次，服务消费与院线板块的日频代理 | https://piaofang.maoyan.com/dashboard |
| 41 | 艺恩娱数<br><sub>内容消费 · 网页</sub> | 剧集/综艺/电影播放与热度数据，做传媒板块景气 | https://ys.endata.cn/ |
| 42 | 飞常准（VariFlight）<br><sub>出行高频 · 网页</sub> | 航班执行率与机场旅客量，商务出行与经济活跃度代理 | https://www.variflight.com/en/products/VariFlight-map |
| 43 | 百度指数<br><sub>搜索热度 · 网页（免费注册）</sub> | 关键词搜索热度时间序列，做消费趋势与舆情的前瞻代理 | https://index.baidu.com/v2/main/index.html |
| 44 | 巨量算数（抖音趋势）<br><sub>内容热度 · 网页</sub> | 抖音/头条的内容与商品热度指数，做新消费与爆品追踪 | https://trendinsight.oceanengine.com/arithmetic-index |
| 45 | 上海有色网 SMM<br><sub>金属高频 · 网页</sub> | 铜铝锂钴现货报价与升贴水，日频成本端信号 | https://hq.smm.cn/copper/category/202011200001 |
| 46 | 生意社-大宗榜<br><sub>商品高频 · 网页</sub> | 全品类现货价与涨跌榜，做涨价题材的日频扫描 | http://www.100ppi.com/mprice/ |
| 47 | 百川盈孚<br><sub>化工高频 · 网页</sub> | 化工品价格、价差与开工率，产业口径比综合站更细 | https://www.baiinfo.com/qitashiyouchanpin/liqing |
| 48 | 上期所-每日行情文件<br><sub>期货高频 · 文件下载（JSON）</sub> | 全品种日行情 JSON（kxYYYYMMDD.dat），批量落库无频率限制 | https://www.shfe.com.cn/data/tradedata/future/dailydata/kx20261211.dat |
| 49 | 中债-收益率曲线<br><sub>利率高频 · 网页 + 下载</sub> | 国债收益率曲线日频数据，做 ERP 与股债性价比 | https://yield.chinabond.com.cn/cbweb-mn/yield_main?locale=zh_CN |

### 4.5 宏观数据聚合与开源接口

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 50 | AkShare-宏观数据接口<br><sub>开源库 · 开源库 pip</sub> | macro_china_* 系列几十个宏观接口（CPI/PPI/PMI/社融/用电量），统一成 DataFrame | https://akshare.akfamily.xyz/data/macro/macro.html |
| 51 | Tushare-宏观经济文档<br><sub>数据 API · API 文档</sub> | GDP/CPI/PPI/社融/利率等宏观接口与积分要求说明 | https://tushare.pro/document/2?doc_id=227 |
| 52 | 中国货币网-统计数据<br><sub>官方数据 · 网页 + 下载</sub> | 银行间市场成交量、利率与汇率统计数据下载 | https://www.chinamoney.com.cn/disclosure/foregroundUserManager/toLogin.action |
| 53 | 中国人民银行-统计数据下载<br><sub>官方数据 · 文件下载</sub> | 金融统计报表的 Excel 批量下载入口 | http://www.pbc.gov.cn/diaochatongjisi/116219/index.html |

---

<a name="c05"></a>

## 05 · 海外与跨市场 · Overseas & cross-market · 41 条

> 收录范围：港股与中概股、沪深港通与跨境资金、人民币汇率、全球商品与指数、跨境 ETF 与 A/H 溢价、海外宏观的国内镜像。
> **颗粒度到端点**：给到具体的行情接口 / 通道数据页 / 溢价率页，而不是"某财经站首页"。

### 5.1 港股与中概股

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 1 | 港交所-官网<br><sub>港股行情 · 网页 + 文件</sub> | 港股行情、公司公告与市场统计的官方入口 | https://www.hkex.com.hk/Market-Data/Statistics?sc_lang=zh-HK |
| 2 | 港交所-披露易（HKEXnews）<br><sub>港股公告 · 网页 + 文件</sub> | 港股公告原文检索，做港股与 A 股同一集团的信息对照 | https://www1.hkexnews.hk/search/titlesearch.xhtml?lang=zh |
| 3 | 腾讯-港股实时接口<br><sub>港股行情 · 非官方 API（文本）</sub> | q=hk00700 取港股快照，与 A 股同一套接口，做 A/H 实时对比 | https://qt.gtimg.cn/q=hk00700 |
| 4 | 东财-港股行情列表<br><sub>港股行情 · 网页</sub> | 港股全市场列表与涨幅榜，做港股通标的筛选 | https://quote.eastmoney.com/center/gridlist.html#hk_stocks |
| 5 | 恒生指数公司<br><sub>港股指数 · 网页</sub> | 恒生系列指数成分、权重与行情，做 A/H 与港股风格 | https://www.hsi.com.hk/schi |
| 6 | 东财-美股行情<br><sub>美股 · 网页</sub> | 美股与中概股行情页，做中概映射与 ADR 对照 | https://quote.eastmoney.com/center/gridlist.html#us_stocks |
| 7 | 富途牛牛-行情<br><sub>跨市场终端 · 网页 + OpenAPI</sub> | 免费 L1 港美股行情 + OpenAPI，做跨市场联动监控 | https://www.futunn.com/quote/cn |
| 8 | 雪球-港股/美股<br><sub>跨市场终端 · 网页</sub> | 港股美股行情与讨论，看国内投资者对中概的情绪 | https://xueqiu.com/hq |
| 9 | 巨潮-港股公告对照<br><sub>信息对照 · 网页</sub> | A+H 公司的 A 股公告，与披露易对照可发现披露差异 | http://www.cninfo.com.cn/new/commonUrl?url=disclosure/list/notice |
| 10 | 雪球-港股行情<br><sub>港股行情 · 网页</sub> | 港股列表与讨论，做港股通标的情绪观察 | https://xueqiu.com/hq#exchange=HK |
| 11 | 新加坡交易所 SGX<br><sub>跨市场指数 · 网页</sub> | 富时中国 A50 期货行情，A 股开盘前的隔夜情绪定价锚 | https://www.sgx.com/zh-hans/derivatives/products/china-a50 |

### 5.2 沪深港通与跨境资金

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 12 | 东财-沪深港通资金流向<br><sub>北向资金 · 网页</sub> | 北向/南向成交额与净买入（盘后口径），做外资行为跟踪 | https://data.eastmoney.com/hsgt/index.html |
| 13 | 东财-沪深港通持股<br><sub>北向持股 · 网页</sub> | 个股北向持股比例与变动，做外资偏好与持仓变动因子 | https://data.eastmoney.com/hsgtcg/ |
| 14 | 港交所-沪深港通专题<br><sub>官方通道 · 网页 + 文件</sub> | 沪深港通官方规则、额度使用与每日成交统计，口径最权威 | https://www.hkex.com.hk/Mutual-Market/Stock-Connect?sc_lang=zh-HK |
| 15 | 中国结算-跨境结算统计<br><sub>跨境结算 · 网页 + 月报</sub> | 跨境资金结算与投资者结构统计 | https://www.chinaclear.cn/zdjs/zqsfw/about_blist.shtml |
| 16 | 国家外汇管理局-跨境资金<br><sub>跨境资金 · 网页 + 文件</sub> | 银行结售汇与跨境收支，做外资流向的宏观验证 | https://www.safe.gov.cn/safe/tjsj1/index.html |
| 17 | 东财-港股通持股<br><sub>南向资金 · 网页</sub> | 南向资金持股与净买入，做内资南下偏好 | https://data.eastmoney.com/hsgt/index.html |
| 18 | 东财-沪深港通十大成交股<br><sub>北向资金 · 网页</sub> | 每日十大成交活跃股与净买入，做外资当日重点标的识别 | https://data.eastmoney.com/hsgt/top10.html |

### 5.3 汇率

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 19 | 中国外汇交易中心-人民币中间价<br><sub>汇率 · 网页 + 下载</sub> | 官方人民币中间价与 CFETS 指数，出口链敏感性分析的基准 | https://www.chinamoney.com.cn/chinese/bkccpr/ |
| 20 | 国家外汇管理局-统计数据<br><sub>汇率 · 网页 + 文件</sub> | 外汇储备、结售汇与跨境资金流动数据 | https://www.safe.gov.cn/safe/whcb/index.html |
| 21 | 腾讯-汇率接口<br><sub>汇率 · 非官方 API（文本）</sub> | qt.gtimg.cn 支持 fx 代码（如 hkUSDCNY），盘中取汇率快照 | https://qt.gtimg.cn/q=hkUSDCNY |
| 22 | 东财-外汇行情<br><sub>汇率 · 网页</sub> | 主要货币对行情与走势，做汇率与出口链联动 | https://quote.eastmoney.com/center/gridlist.html#forex |
| 23 | 中债-收益率曲线<br><sub>利率 · 网页 + 下载</sub> | 中美利差是汇率与外资流向的核心变量，中债口径最规范 | https://yield.chinabond.com.cn/cbweb-mn/yield_main?locale=zh_CN |

### 5.4 全球商品、指数与黄金

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 24 | 上期所-黄金白银行情<br><sub>贵金属 · 网页 + 文件</sub> | 沪金沪银主力合约，做内外盘价差与套利 | https://www.shfe.com.cn/reports/tradedata/datadownload/ |
| 25 | 上期所-每日行情文件<br><sub>商品 · 文件下载（JSON）</sub> | 全品种日行情 JSON，批量落库无频率限制 | https://www.shfe.com.cn/data/tradedata/future/dailydata/kx20261211.dat |
| 26 | 上海国际能源交易中心<br><sub>原油 · 网页 + 文件</sub> | 原油期货（INE）行情，做能化链成本与内外盘价差 | https://www.ine.cn/reports/tradedata/dailyandweeklydata/ |
| 27 | 广州期货交易所<br><sub>新能源金属 · 网页 + 文件</sub> | 工业硅、碳酸锂期货，新能源链最直接的定价锚 | http://www.gfex.com.cn/gfex/index.shtml |
| 28 | 中金所-股指期货<br><sub>股指期货 · 网页 + 文件</sub> | IF/IC/IM 基差与持仓，做对冲成本与市场情绪 | http://www.cffex.com.cn/ccpm/ |
| 29 | 上海有色网 SMM<br><sub>有色 · 网页</sub> | 铜铝锂钴现货与升贴水，做内外盘比价 | https://hq.smm.cn/copper/category/202011200001 |
| 30 | 上海航运交易所<br><sub>运价 · 网页</sub> | SCFI 与欧线运价，红海/关税等事件冲击的直接观测 | https://www.sse.net.cn/index/singleIndex?indexType=scfi |
| 31 | 东财-期货行情<br><sub>商品 · 网页</sub> | 国内外期货品种行情聚合页，做快速对照 | https://quote.eastmoney.com/center/gridlist.html#futures |
| 32 | 上海黄金交易所<br><sub>黄金 · 网页 + 文件</sub> | Au99.99 等现货合约与延期交收，做内外盘金价与黄金股映射 | https://www.sge.com.cn/sjzx/mrhq |
| 33 | 东财-全球指数<br><sub>全球指数 · 网页</sub> | 道指/纳指/日经/恒指等全球指数行情，做隔夜映射一键对照 | https://quote.eastmoney.com/center/gridlist.html#global_index |

### 5.5 跨境 ETF 与 A/H 溢价

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 34 | 集思录-ETF 数据<br><sub>跨境ETF · 网页</sub> | ETF 溢价率、份额与规模，跨境 ETF 溢价套利的必备表 | https://www.jisilu.cn/data/etf/ |
| 35 | 同花顺-A/H 股比价<br><sub>A/H 溢价 · 网页</sub> | A/H 比价与溢价率排序，做 A+H 套利与折溢价跟踪 | http://data.10jqka.com.cn/market/ahgbj/ |
| 36 | 同花顺-A+B 股比价<br><sub>A/B 溢价 · 网页</sub> | A/B 股比价，小众但对做 B 股折价的策略有用 | http://data.10jqka.com.cn/market/abgbj/ |
| 37 | 中证指数-跨境指数<br><sub>指数 · 网页 + 文件</sub> | 中证海外系列指数（中概互联等）成分与行情，做跨境 ETF 基准 | https://www.csindex.com.cn/#/indices/family/list |
| 38 | 天天基金-基金排行（QDII）<br><sub>QDII · 网页</sub> | QDII 基金净值与溢价，做跨境资产配置 | https://fund.eastmoney.com/data/fundranking.html |
| 39 | 东财-可转债数据<br><sub>转债 · 网页</sub> | 转债与正股联动，与 A/H 溢价对照看跨品种定价 | https://data.eastmoney.com/kzz/ |
| 40 | 集思录-QDII 基金<br><sub>QDII · 网页</sub> | QDII 基金溢价率与限额状态，做跨境 ETF/LOF 溢价套利 | https://www.jisilu.cn/data/qdii/ |
| 41 | 集思录-LOF 基金<br><sub>LOF · 网页</sub> | LOF 折溢价与成交额，做场内场外套利 | https://www.jisilu.cn/data/lof/ |

---

<a name="c06"></a>

## 06 · 指标与因子 · Indicators & factors · 42 条

> 收录范围：技术指标实现、Alpha 因子库与表达式引擎、回测框架、因子评价与组合优化、因子挖掘与机器学习、因子数据获取。
> **颗粒度到仓库/文档页**：每条给出可直接 `pip install` 或直接查阅的仓库 / 官方文档地址。

### 6.1 技术指标实现库

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 1 | MyTT<br><sub>技术指标 · 开源库 pip</sub> | 通达信公式的 Python 移植（MACD/KDJ/RSI/BOLL），一行出指标，与行情软件完全对齐 | https://github.com/mpquant/MyTT |
| 2 | funcat<br><sub>技术指标 · 开源库</sub> | 把通达信/同花顺公式语法翻译为 Python，指标复现成本极低 | https://github.com/cedricporter/funcat |
| 3 | TA-Lib<br><sub>技术指标 · 开源库 pip</sub> | 150+ 技术指标的 C 实现，速度快、口径通用，量化圈事实标准 | https://ta-lib.org/contribute/ |
| 4 | pandas-ta<br><sub>技术指标 · 开源库 pip</sub> | 纯 pandas 实现 130+ 指标，无需编译，适合快速原型 | https://github.com/twopirllc/pandas-ta |
| 5 | finta<br><sub>技术指标 · 开源库 pip</sub> | 轻量指标库，API 简洁，适合教学与小型项目 | https://github.com/peerchemist/finta |
| 6 | TA-Lib 官方文档<br><sub>文档 · 在线文档</sub> | 每个指标的定义与参数说明，做口径核对 | https://ta-lib.org/contribute/ |
| 7 | AkShare-技术指标相关接口<br><sub>数据 · 开源库文档</sub> | 部分接口直接返回技术指标（如均线、强弱），减少自算 | https://akshare.akfamily.xyz/data/stock/stock.html |

### 6.2 Alpha 因子库与表达式引擎

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 8 | Qlib（微软开源量化平台）<br><sub>因子平台 · 开源框架</sub> | 内置 Alpha158/Alpha360 因子集与完整研究流程，A 股量化最主流的开源底座 | https://github.com/microsoft/qlib |
| 9 | Qlib 官方文档<br><sub>文档 · 在线文档</sub> | 数据准备、因子表达式、模型与回测的完整说明 | https://qlib.readthedocs.io/en/latest/advanced/server.html#qlib-server |
| 10 | Alpha101（WorldQuant 101 Alphas）<br><sub>因子集 · 论文 + 社区实现</sub> | 101 个量价 Alpha 定义，做因子研究的标准题库 | https://github.com/yli188/WorldQuant_alpha101_code |
| 11 | alphalens-reloaded<br><sub>因子评价 · 开源库 pip</sub> | 因子 IC、分层收益、换手分析的标准工具（原 alphalens 社区维护版） | https://github.com/stefan-jansen/alphalens-reloaded |
| 12 | AlphaGen<br><sub>因子挖掘 · 开源库</sub> | 用遗传规划自动生成 Alpha 表达式的研究框架 | https://github.com/RL-MLDM/alphagen |
| 13 | JQFactor（聚宽因子库）<br><sub>因子库 · 平台 API</sub> | 聚宽内置因子库文档，覆盖估值/成长/质量/动量，可直接在研究环境调用 | https://www.joinquant.com/help/api/ |
| 14 | 米筐-因子与数据文档<br><sub>因子库 · 在线文档</sub> | 米筐因子库与数据 API 文档，机构级口径 | https://www.ricequant.com/doc/ |

### 6.3 回测与量化框架

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 15 | Backtrader<br><sub>回测框架 · 开源框架</sub> | 事件驱动回测老牌框架，文档丰富、扩展灵活，适合中低频策略 | https://www.backtrader.com/blog/posts/2017-04-01-bracket/bracket/ |
| 16 | VectorBT<br><sub>回测框架 · 开源库 pip</sub> | 向量化回测，参数扫描极快，适合做因子与大类参数寻优 | https://vectorbt.dev/api/ |
| 17 | RQAlpha<br><sub>回测框架 · 开源框架</sub> | 米筐开源回测引擎，A 股规则（涨跌停/停牌/复权）处理较完整 | https://github.com/ricequant/rqalpha |
| 18 | vn.py（VeighNa）<br><sub>交易框架 · 开源框架</sub> | 国内最成熟的开源交易框架，回测与实盘同源，支持 CTP/券商接口 | https://www.vnpy.com/docs/ |
| 19 | QUANTAXIS<br><sub>全链路框架 · 开源框架</sub> | 数据采集 + 回测 + 可视化一体，适合自建研究平台 | https://github.com/QUANTAXIS/QUANTAXIS |
| 20 | qteasy<br><sub>回测框架 · 开源库 pip</sub> | 内置数据下载与本地缓存，多源行情 + 策略回测 | https://github.com/shepherdpp/qteasy |
| 21 | Zipline-reloaded<br><sub>回测框架 · 开源框架</sub> | Quantopian Zipline 的社区维护版，适合美股与因子研究范式迁移 | https://github.com/stefan-jansen/zipline-reloaded |

### 6.4 因子评价与组合优化

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 22 | QuantStats<br><sub>绩效分析 · 开源库 pip</sub> | 收益/回撤/夏普/月度热力图一键生成 HTML 报告 | https://github.com/ranaroussi/quantstats |
| 23 | PyPortfolioOpt<br><sub>组合优化 · 开源库 pip</sub> | 均值方差、Black-Litterman、HRP 等组合优化，API 友好 | https://pyportfolioopt.readthedocs.io/en/latest/Citing.html |
| 24 | Riskfolio-Lib<br><sub>组合优化 · 开源库 pip</sub> | 风险预算、CVaR、层次风险平价等进阶优化，做风险平价最全 | https://riskfolio-lib.readthedocs.io/en/latest/riskfoliolib/index.html |
| 25 | cvxpy<br><sub>凸优化 · 开源库 pip</sub> | 组合约束（行业中性、换手约束）建模的标准工具 | https://github.com/cvxpy/cvxpy |
| 26 | Alphalens-reloaded 文档<br><sub>因子评价 · 在线文档</sub> | IC/分层/换手分析的用法说明与输出解读 | https://github.com/stefan-jansen/alphalens-reloaded |
| 27 | empyrical<br><sub>风险指标 · 开源库 pip</sub> | 夏普/索提诺/最大回撤等指标的标准实现 | https://github.com/quantopian/empyrical |
| 28 | pandas 官方文档<br><sub>数据处理 · 在线文档</sub> | 时间序列对齐、rolling、groupby 的权威手册，因子计算的底座 | https://pandas.pydata.org/docs/ |
| 29 | SciPy<br><sub>数值计算 · 开源库 pip</sub> | 统计检验（IC 显著性 t 检验）、优化与插值，因子研究必备 | https://scipy.org/citing-scipy |
| 30 | arch<br><sub>波动率建模 · 开源库 pip</sub> | GARCH/EGARCH 等波动率模型，做风险预测与波动率因子 | https://arch.readthedocs.io/en/latest/univariate/univariate_volatility_modeling.html |
| 31 | statsmodels<br><sub>统计建模 · 开源库 pip</sub> | 回归与多重共线性检验，做因子中性化与显著性分析 | https://www.statsmodels.org/stable/regression.html |

### 6.5 因子挖掘与机器学习

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 32 | gplearn<br><sub>因子挖掘 · 开源库 pip</sub> | 遗传规划符号回归，做量价因子自动构造的经典入口 | https://github.com/trevorstephens/gplearn |
| 33 | LightGBM<br><sub>机器学习 · 开源库 pip</sub> | 表格数据首选模型，Qlib 官方基线就用它做收益预测 | https://github.com/microsoft/LightGBM |
| 34 | tsfresh<br><sub>特征工程 · 开源库 pip</sub> | 时序特征自动提取（几百个统计量），做高频因子候选池 | https://github.com/blue-yonder/tsfresh |
| 35 | scikit-learn<br><sub>机器学习 · 开源库 pip</sub> | 预处理、交叉验证与模型评估底座，做因子中性化与降维 | https://github.com/scikit-learn/scikit-learn |
| 36 | Optuna<br><sub>超参搜索 · 开源库 pip</sub> | 贝叶斯超参优化，做策略参数搜索时避免暴力网格 | https://github.com/optuna/optuna |

### 6.6 因子数据获取与标注

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 37 | AkShare<br><sub>数据源 · 开源库 pip</sub> | 量价、财务、资金流全都有，做因子原料最省事 | https://github.com/akfamily/akshare |
| 38 | Tushare-每日指标（daily_basic）<br><sub>数据源 · API 文档</sub> | 换手率、量比、PE/PB、市值，流动性/估值因子直接来源 | https://tushare.pro/document/2?doc_id=32 |
| 39 | Tushare-复权因子（adj_factor）<br><sub>数据源 · API 文档</sub> | 复权因子表，自己算复权比调用现成 K 线更可控 | https://tushare.pro/document/2?doc_id=28 |
| 40 | BaoStock<br><sub>数据源 · 开源库 pip</sub> | 免注册取复权因子与日线，适合做因子回测的干净底库 | http://baostock.com/baostock/index.php/%E9%A6%96%E9%A1%B5 |
| 41 | jqdatasdk<br><sub>数据源 · 官方 SDK</sub> | 聚宽因子与行情本地化 SDK，字段与研究环境一致 | https://github.com/JoinQuant/jqdatasdk |
| 42 | rqdatac<br><sub>数据源 · 官方 SDK</sub> | 米筐因子库 SDK，含行业/风格因子暴露 | https://github.com/ricequant/rqdatac |

---

<a name="c07"></a>

## 07 · 平台与工具链 · Platforms & tooling · 53 条

> 收录范围：可视化、采集与爬虫、存储与数据工程、调度与自动化、部署运维、AI/LLM 金融应用、社区与学习资源、交易执行接入。
> **颗粒度到仓库/文档**：给到能直接 `pip install`、`docker run` 或直接查阅的文档地址。

### 7.1 可视化与图表

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 1 | pyecharts<br><sub>可视化 · 开源库 pip</sub> | ECharts 的 Python 封装，K 线与板块热力图开箱即用，中文文档全 | https://pyecharts.org/#/zh-cn/intro |
| 2 | Plotly（Python）<br><sub>可视化 · 开源库 pip</sub> | 交互式图表库，支持 K 线/多轴/联动缩放，做研究看板首选 | https://plotly.com/python/ |
| 3 | Streamlit<br><sub>看板 · 开源库 pip</sub> | 纯 Python 写 Web 应用，几行代码出一个行情看板，无需前端 | https://streamlit.io/why-streamlit |
| 4 | Dash<br><sub>看板 · 开源库 pip</sub> | Plotly 出品，回调机制适合做多组件联动的专业看板 | https://plotly.com/dash/ |
| 5 | mplfinance<br><sub>K线图 · 开源库 pip</sub> | matplotlib 的金融图表扩展，K 线 + 成交量 + 指标叠加快 | https://github.com/matplotlib/mplfinance |
| 6 | Apache Superset<br><sub>BI · 开源系统</sub> | 开源 BI 平台，接 DuckDB/ClickHouse 做数据探索与看板 | https://superset.apache.org/docs/intro/ |
| 7 | KLineChart<br><sub>前端图表 · 开源库 npm</sub> | 轻量专业 K 线图库（JS），前端自建行情页时用 | https://github.com/klinecharts/KLineChart |
| 8 | Grafana<br><sub>监控看板 · 开源系统</sub> | 接时序库做实时行情/任务监控大屏 | https://grafana.com/products/cloud/?pg=hp&plcmt=txt-img-alternating |

### 7.2 采集与爬虫

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 9 | requests<br><sub>HTTP · 开源库 pip</sub> | 非官方行情接口调用的标准库，配 Session + 重试即可稳定取数 | https://requests.readthedocs.io/en/latest/api/#request-sessions |
| 10 | httpx<br><sub>HTTP · 开源库 pip</sub> | 支持 HTTP/2 与异步，抓部分只认 h2 的站点比 requests 更容易过 | https://www.python-httpx.org/compatibility/ |
| 11 | Scrapy<br><sub>爬虫框架 · 开源框架</sub> | 大规模公告/研报抓取的框架，自带去重、限速与管道 | https://www.scrapy.org/companies |
| 12 | Playwright（Python）<br><sub>浏览器自动化 · 开源库 pip</sub> | 处理 JS 渲染页面（巨潮、统计局）最有效的手段 | https://playwright.dev/python/ |
| 13 | Selenium<br><sub>浏览器自动化 · 开源库 pip</sub> | 老牌方案，兼容性好，适合需要登录态的站点 | https://www.selenium.dev/documentation/ |
| 14 | pywencai<br><sub>问财取数 · 开源库 pip</sub> | 把问财自然语言查询变成 DataFrame，题材/条件选股批量取数神器 | https://github.com/zsrl/pywencai |
| 15 | AkShare<br><sub>数据聚合 · 开源库 pip</sub> | 几百个数据接口，省去自己维护爬虫的工作量 | https://github.com/akfamily/akshare |
| 16 | adata<br><sub>数据聚合 · 开源库 pip</sub> | 多源聚合 + 容灾切换，接口不稳定时的兜底方案 | https://github.com/1nchaos/adata |

### 7.3 存储与数据工程

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 17 | DuckDB<br><sub>分析库 · 开源库 pip</sub> | 单文件列存分析库，直接 SQL 查 Parquet，个人量化最优解 | https://duckdb.org/docs/2.0/data/parquet/overview.html |
| 18 | ClickHouse<br><sub>时序/OLAP · 开源系统</sub> | 高频行情与逐笔落库的国产实践标准，压缩比与查询速度都强 | https://clickhouse.com/cloud |
| 19 | Apache Parquet<br><sub>文件格式 · 文件格式</sub> | 按日期分区的列存文件格式，做历史行情归档的事实标准 | https://parquet.apache.org/docs/ |
| 20 | Apache Arrow<br><sub>内存格式 · 开源库</sub> | 零拷贝跨语言数据交换，pandas/polars/duckdb 之间的桥梁 | https://arrow.apache.org/docs/ |
| 21 | Polars<br><sub>数据处理 · 开源库 pip</sub> | Rust 实现的 DataFrame，比 pandas 快且省内存，适合全市场因子计算 | https://pola.rs/nanook/ |
| 22 | pandas<br><sub>数据处理 · 开源库 pip</sub> | 事实标准，因子计算与对齐的基础工具 | https://pandas.pydata.org/about/ |
| 23 | TimescaleDB<br><sub>时序库 · 开源系统</sub> | PostgreSQL 时序扩展，做分钟级行情的 SQL 化存储 | https://docs.timescale.com/getting-started/latest/ |
| 24 | InfluxDB<br><sub>时序库 · 开源系统</sub> | 写入吞吐高的时序库，做实时行情缓存 | https://www.influxdata.com/get-influxdb/ |
| 25 | dbt<br><sub>数据建模 · 开源工具</sub> | SQL 版数据建模与测试，把"取数逻辑"工程化、可版本管理 | https://www.getdbt.com/product/dbt |

### 7.4 调度与自动化

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 26 | Apache Airflow<br><sub>调度 · 开源系统</sub> | DAG 编排标准方案，做每日行情/财报落库与补数重跑 | https://airflow.apache.org/docs/ |
| 27 | Dagster<br><sub>调度 · 开源系统</sub> | 以"数据资产"为中心的编排，血缘与类型检查更友好 | https://dagster.io/university |
| 28 | Prefect<br><sub>调度 · 开源库 pip</sub> | Python 原生编排，本地脚本改造成流水线成本最低 | https://www.prefect.io/how-it-works |
| 29 | APScheduler<br><sub>定时任务 · 开源库 pip</sub> | 单机定时任务库，盘中每 3 秒轮询/盘后落库足够用 | https://github.com/agronholm/apscheduler |
| 30 | Celery<br><sub>任务队列 · 开源库 pip</sub> | 分布式任务队列，做批量财报下载与解析 | https://docs.celeryq.dev/en/stable/userguide/testing.html |
| 31 | n8n<br><sub>低代码自动化 · 开源系统</sub> | 可视化工作流，做"抓数据 → 发飞书/邮件"这类胶水层 | https://n8n.io/sap-partnership/ |

### 7.5 部署与运维

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 32 | Kubernetes<br><sub>编排 · 开源系统</sub> | 多服务编排，团队化后再考虑，个人项目不必上 | https://kubernetes.io/docs/home/ |
| 33 | Prometheus<br><sub>监控 · 开源系统</sub> | 采集任务成功率/接口延迟等指标，做数据管道健康度监控 | https://prometheus.io/docs/introduction/overview/ |
| 34 | Grafana<br><sub>监控 · 开源系统</sub> | 与 Prometheus 搭配做监控面板与告警 | https://grafana.com/docs/ |

### 7.6 AI / LLM 金融应用

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 35 | Qlib<br><sub>AI 量化 · 开源框架</sub> | 微软开源 AI 量化平台，含数据、因子、模型、回测全链路 | https://github.com/microsoft/qlib |
| 36 | FinGPT<br><sub>金融大模型 · 开源项目</sub> | 开源金融 LLM 项目，做研报摘要、情绪分类的起点 | https://github.com/AI4Finance-Foundation/FinGPT |
| 37 | FinNLP<br><sub>金融 NLP · 开源项目</sub> | 金融文本数据集与模型聚合，做舆情因子原料 | https://github.com/AI4Finance-Foundation/FinNLP |
| 38 | LangChain<br><sub>LLM 应用 · 开源库 pip</sub> | 把 LLM 接到公告/研报/数据库上做问答与抽取 | https://www.langchain.com/langchain |
| 39 | Dify<br><sub>LLM 平台 · 开源系统</sub> | 国产 LLM 应用编排平台，做投研 Copilot 落地快 | https://docs.dify.ai/zh/home |
| 40 | HanLP<br><sub>中文 NLP · 开源库 pip</sub> | 中文分词/实体识别，抽取公告中的公司、金额、事件 | https://hanlp.hankcs.com/docs/ |

### 7.7 社区、列表与学习资源

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 41 | 聚宽-社区<br><sub>社区 · 网页</sub> | 策略分享与数据讨论，A 股量化最大的中文社区 | https://www.joinquant.com/community |
| 42 | 米筐-文档中心<br><sub>文档 · 网页</sub> | 数据 API 与因子文档，口径说明写得很细 | https://www.ricequant.com/doc/ |
| 43 | VeighNa 社区（vn.py）<br><sub>社区 · 网页</sub> | 交易框架与实盘接入讨论，CTP/券商接口经验集中 | https://www.vnpy.com/docs/cn/index.html |
| 44 | 量化课堂（bbs.quantclass.cn）<br><sub>社区 · 网页</sub> | 面向个人的量化学习与实战社区，配套数据和课程 | https://bbs.quantclass.cn/category/1?search_ids=1 |
| 45 | Tushare 社区<br><sub>社区 · 网页</sub> | 积分规则、接口变更与数据问题答疑的官方社区 | https://tushare.pro/document/2 |
| 46 | OSCHINA 开源社区<br><sub>社区 · 网页</sub> | 国产开源项目索引，找中文量化项目与其文档 | https://www.oschina.net/project |
| 47 | PyPI<br><sub>包索引 · 网页</sub> | 查包版本与依赖，确认库是否仍在维护（看最后发布时间） | https://pypi.org/search/?q=quant |
| 48 | SnowNLP<br><sub>中文情感 · 开源库 pip</sub> | 中文情感分析/文本处理，做股吧与新闻情绪的快速基线 | https://pypi.org/project/snownlp/ |

### 7.8 交易执行与账户工具

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 49 | easytrader<br><sub>客户端自动化 · 开源库 pip</sub> | 模拟券商客户端下单，仅限个人研究，稳定性与合规风险自负 | https://github.com/shidenggui/easytrader |
| 50 | 迅投知识库（QMT/xtquant）<br><sub>券商 SDK · 官方文档 + SDK</sub> | QMT 与 xtquant 的官方文档，券商开通后可取行情与实盘下单 | https://dict.thinktrader.net/dictionary/stock.html |
| 51 | 迅投 ThinkTrader<br><sub>券商终端 · 客户端</sub> | QMT 客户端下载与功能说明 | https://dict.thinktrader.net/freshman/rookie.html |
| 52 | 掘金量化<br><sub>实盘 SDK · 官方 SDK</sub> | 免费 SDK + 仿真/实盘交易，分钟级数据与下单打通 | https://www.myquant.cn/ |
| 53 | vn.py（VeighNa）<br><sub>交易框架 · 开源框架</sub> | 开源交易框架，回测与实盘同源，支持期货与券商接口 | https://www.vnpy.com/docs/ |

---

<a name="c08"></a>

## 08 · 另类与舆情 · Alternative & sentiment · 53 条

> 收录范围：财经快讯与资讯源、股吧与社交舆情、第三方研究与行研机构、消费/电商/渠道数据、招聘与人力数据、企业信息与合规边界、中文文本处理与情绪分析工具。
> **颗粒度到端点**：快讯给到具体频道页，股吧给到个股页，电商/招聘给到可检索的数据入口。

### 8.1 财经资讯与快讯（事件时间戳）

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 1 | 财联社-电报<br><sub>快讯 · 网页 + 非官方 API</sub> | 7×24 快讯，带精确到秒的时间戳，做"消息→涨停"时序对齐的第一源 | https://www.cls.cn/telegraph |
| 2 | 财联社-话题<br><sub>主题 · 网页</sub> | 主题聚合与个股映射，做事件到标的的现成链路 | https://www.cls.cn/subject |
| 3 | 证券时报网<br><sub>权威资讯 · 网页</sub> | 证监会指定信披媒体，政策与监管报道权威 | https://www.stcn.com/article/list/kx.html |
| 4 | 中证网（中国证券报）<br><sub>权威资讯 · 网页</sub> | 官方媒体视角的政策解读与市场评论 | https://www.cs.com.cn/xwzx/ |
| 5 | 上海证券报-中国证券网<br><sub>权威资讯 · 网页</sub> | 上交所指定信披媒体，沪市公司报道密度高 | https://www.cnstock.com/ |
| 6 | 第一财经<br><sub>财经媒体 · 网页</sub> | 财经资讯与直播，事件驱动研究的重要补充 | https://www.yicai.com/news/ |
| 7 | 21 世纪经济报道<br><sub>财经媒体 · 网页</sub> | 产业与公司深度报道，做产业链事件的二次验证 | http://www.21jingji.com/2024/4-11/zMMDE0MTFfMTYyNzgzMw.html |
| 8 | 财新网<br><sub>深度媒体 · 网页（部分付费）</sub> | 深度调查与政策解读（部分付费），做重大事件背景理解 | http://www.caixin.com/announcement/ |
| 9 | 界面新闻<br><sub>财经媒体 · 网页</sub> | 公司新闻与行业观察，覆盖消费与科技较多 | https://www.jiemian.com/lists/154.html |
| 10 | 澎湃新闻-财经<br><sub>财经媒体 · 网页</sub> | 时政与产业新闻，政策落地跟踪快 | https://www.thepaper.cn/channel_25951 |
| 11 | 36 氪<br><sub>科技媒体 · 网页</sub> | 一级市场与新经济报道，做题材早期线索（AI/机器人/新消费） | https://36kr.com/information/ |
| 12 | 钛媒体<br><sub>科技媒体 · 网页</sub> | 科技产业深度，做技术路线与竞争格局判断 | https://www.tmtpost.com/tag/topic/6124710 |
| 13 | 虎嗅<br><sub>商业媒体 · 网页</sub> | 商业模式与公司分析，做定性研究补充 | https://www.huxiu.com/ |
| 14 | 全景网<br><sub>资本市场 · 网页</sub> | 路演、投资者关系与资本市场综合服务，做公司交流记录 | https://rs.p5w.net/roadshow/ |

### 8.2 股吧与社交舆情

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 15 | 东财-个股股吧<br><sub>股吧 · 网页</sub> | 按股票代码进股吧（list,600519.html），做散户情绪与讨论量因子 | https://guba.eastmoney.com/list,600519.html |
| 16 | 东财-股吧总入口<br><sub>股吧 · 网页</sub> | 全市场股吧列表与热帖，做舆情热度排行 | https://guba.eastmoney.com/default,1.html |
| 17 | 雪球-个股讨论<br><sub>社区 · 网页</sub> | 相对理性的投资者讨论，做预期差与分歧度观察 | https://xueqiu.com/S/SH600519 |
| 18 | 淘股吧<br><sub>短线社区 · 网页</sub> | 打板与游资讨论，情绪面一手体感 | https://www.tgb.cn/bbs/ |
| 19 | 韭研公社<br><sub>复盘社区 · 网页 + App</sub> | 每日涨停复盘与题材推演，游资视角的情绪周期划分 | https://www.jiuyangongshe.com/plan |
| 20 | 开盘啦<br><sub>打板工具 · 网页 + App</sub> | 涨停原因、封单与题材梯队，小众但极实用 | https://www.kaipanla.com/download-app |

### 8.3 第三方研究与行研生态

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 21 | 慧博投研资讯<br><sub>研报聚合 · 网页（部分付费）</sub> | 卖方深度报告全文聚合，最快建立行业框架（部分付费） | https://www.hibor.com.cn/gj.html?a=2&b=%e8%a1%8c%e4%b8%9a%e6%95%b0%e6%8d%ae |
| 22 | 发现报告<br><sub>研报聚合 · 网页</sub> | 按主题/行业检索研报，横向对比不同券商观点 | https://www.fxbaogao.com/detail/5938577 |
| 23 | 萝卜投研<br><sub>投研平台 · 网页</sub> | 研报 + 产业链图谱 + 财务对比，一屏看完公司与同业 | https://robo.datayes.com/v2/landing/yanbao |
| 24 | 东财-研报中心<br><sub>研报 · 网页</sub> | 个股/行业/策略研报与评级变动，做预期与情绪跟踪 | https://data.eastmoney.com/report/ |
| 25 | 东财-盈利预测<br><sub>一致预期 · 网页</sub> | 卖方 EPS/净利润预测与评级分布，算预期差 | https://data.eastmoney.com/report/profitforecast.jshtml |
| 26 | 智研咨询<br><sub>产业研究 · 网页</sub> | 细分行业规模、竞争格局报告（大量免费摘要），做行业空间测算 | https://www.chyxx.com/industry/ |
| 27 | 前瞻产业研究院<br><sub>产业研究 · 网页</sub> | 产业地图与行业研究，做赛道规模与玩家梳理 | https://www.qianzhan.com/analyst/ |
| 28 | 中商情报网<br><sub>产业研究 · 网页</sub> | 产业情报与统计数据汇编，做快速摸底 | https://www.askci.com/news/ |
| 29 | 集邦咨询 TrendForce<br><sub>科技研究 · 网页</sub> | 半导体/面板/新能源产能与价格，科技链景气验证 | https://www.trendforce.cn/price/ |

### 8.4 消费、电商与渠道数据

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 30 | CBNData（第一财经商业数据中心）<br><sub>消费数据 · 网页 + 报告</sub> | 消费趋势报告与品类洞察，做新消费赛道验证 | https://www.cbndata.com/report |
| 31 | 七麦数据<br><sub>App 数据 · 网页（部分付费）</sub> | App 排名、下载与关键词热度，做互联网公司用户增长代理 | https://www.qimai.cn/rank |
| 32 | 巨量算数<br><sub>内容热度 · 网页</sub> | 抖音/头条内容与商品热度指数，做爆品与新品追踪 | https://trendinsight.oceanengine.com/arithmetic-index |
| 33 | 大淘客<br><sub>电商选品 · 网页</sub> | 淘系商品与选品数据，做消费品销量与价格带观察 | https://www.dataoke.com/top_sell2 |
| 34 | 猫眼专业版<br><sub>文娱消费 · 网页</sub> | 实时票房与观影人次，院线/影视板块日频景气 | https://piaofang.maoyan.com/dashboard |
| 35 | 艺恩娱数<br><sub>文娱消费 · 网页</sub> | 剧集/综艺播放与热度，做传媒板块景气 | https://ys.endata.cn/ |
| 36 | 百度指数<br><sub>搜索热度 · 网页（免费注册）</sub> | 关键词搜索热度时间序列，消费与舆情的前瞻代理 | https://index.baidu.com/v2/main/index.html |

### 8.5 招聘与人力数据（扩产/研发代理）

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 37 | BOSS 直聘<br><sub>招聘 · 网页 + App</sub> | 按公司检索在招岗位，岗位数量与薪资变化可做扩产与研发投入代理 | https://www.zhipin.com/c100010000-p100104/ |
| 38 | 猎聘<br><sub>招聘 · 网页</sub> | 中高端岗位密度，做新业务线/技术团队扩张信号 | https://www.liepin.com/career/shujukukaifa/ |
| 39 | 前程无忧 51job<br><sub>招聘 · 网页</sub> | 岗位存量与行业分布，做制造业招聘景气 | https://arts.51job.com/cls/class_0505.html |
| 40 | 智联招聘<br><sub>招聘 · 网页</sub> | 行业招聘报告与岗位指数 | https://www.zhaopin.com/ |

### 8.6 企业信息、招投标与合规边界

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 41 | 企查查<br><sub>企业信息 · 网页 + 付费 API</sub> | 工商、股权、司法与招投标信息，做公司穿透与风险排查 | https://www.qcc.com/web_assets?type=zhuanli |
| 42 | 天眼查<br><sub>企业信息 · 网页 + 付费 API</sub> | 股权穿透与关联关系网络，做供应链与关联交易排查 | https://www.tianyancha.com/data |
| 43 | 风鸟（RiskBird）<br><sub>企业信息 · 网页</sub> | 免费额度较大的企业查询，适合批量初筛与风险扫描 | https://www.riskbird.com/ent/北京慧辰资道资讯股份有限公司.html?entid=7aT40J5RNgE |
| 44 | 剑鱼标讯<br><sub>招投标 · 网页</sub> | 全国招标采购信息检索与订阅，验证订单落地节奏 | https://www.jianyu360.com/ |
| 45 | 中国招标投标公共服务平台<br><sub>招投标 · 网页</sub> | 官方中标公告，做 To G/To B 订单验证 | http://www.cebpubservice.com/system/explain20/index.shtml |
| 46 | 中国政府采购网<br><sub>招投标 · 网页</sub> | 政府采购中标信息，验证财政投向与需求 | http://www.ccgp.gov.cn/gpsr/ |
| 47 | 全国 12315 平台<br><sub>消费投诉 · 网页</sub> | 投诉与维权数据，做产品质量与品牌风险观察 | https://www.12315.cn/cuser/portal/tscase/notice |

### 8.7 中文文本处理与情绪分析

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 48 | jieba<br><sub>分词 · 开源库 pip</sub> | 中文分词事实标准，做公告/股吧文本预处理 | https://pypi.org/project/jieba/ |
| 49 | SnowNLP<br><sub>情感分析 · 开源库 pip</sub> | 中文情感打分，做股吧/新闻情绪基线的快速方案 | https://pypi.org/project/snownlp/ |
| 50 | HanLP<br><sub>NLP 工具包 · 开源库 pip</sub> | 分词/词性/实体识别，抽取公告中的公司名、金额、事件 | https://pypi.org/project/hanlp/ |
| 51 | HanLP 官网<br><sub>文档 · 网页</sub> | 模型与 API 文档，做金融领域微调的起点 | https://www.hanlp.com/zh/latest/api/hanlp.html |
| 52 | pkuseg<br><sub>分词 · 开源库 pip</sub> | 北大分词工具，领域自适应分词效果优于通用分词 | https://pypi.org/project/pkuseg/ |
| 53 | LangChain<br><sub>LLM 应用 · 开源库 pip</sub> | 把 LLM 接到公告/研报上做抽取与摘要，构建投研 Copilot | https://python.langchain.com/docs/ |

---

<a name="c09"></a>

## 09 · 行业垂直 · Industry verticals · 255 条

> 收录范围：**行业研究者真正会去翻的数据**——创新药 BD 与临床进度、光模块/半导体的海关进出口与产业链价格、新能源车的月度产销与电池装机、光伏硅料价格、生猪与农产品现货、化工品价差、地产成交与土地、航运运价、游戏流水与票房。
> **颗粒度到端点**：每条都是具体的数据库、公示平台、月度统计页或价格页面，不是"某行业门户首页"。

### 9.1 创新药 · BD 交易 · 临床进度

> 这一节是医药研究的信息差核心：BD 首付款、临床阶段推进、审评审批节点，往往比财报早 2~4 个季度反映在股价上。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 1 | CDE-受理品种目录（药品审评中心）<br><sub>审评进度 · 网页 + 分页</sub> | 药审中心受理号、品种名称、申请类型、承办日期全量公示，判断"谁在报产、报临床"的第一手入口 | https://www.cde.org.cn/main/xxgk/listpage/9f9c74c73e0f8f56a8bfbc646055026d |
| 2 | CDE-审评任务公示<br><sub>审评进度 · 网页</sub> | 在审品种的审评状态（药理毒理/临床/药学/审批），跟踪重点品种是否临近获批 | https://www.cde.org.cn/main/xxgk/listpage/2f78f37a19d1c4d1a3a8b0c9e2b5f9d9 |
| 3 | 药物临床试验登记与信息公示平台<br><sub>临床进度 · 网页 + 检索</sub> | 国内所有已登记临床试验的适应症、分期、入组人数、牵头单位，比公司公告早且全 | https://www.chinadrugtrials.org.cn/clinicaltrials.index.dhtml |
| 4 | 中国临床试验注册中心（ChiCTR）<br><sub>临床进度 · 网页 + 检索</sub> | WHO 一级注册机构，可查研究者发起的 IIT 试验，抓早期信号 | https://www.chictr.org.cn/countryproj.html |
| 5 | 国家医保局-药品目录查询<br><sub>医保准入 · 网页查询</sub> | 国家医保药品目录与谈判药协议期内品种，判断放量弹性的前提 | https://fuwu.nhsa.gov.cn/nationalHallSt/ |
| 6 | 国家医保局-药品集中采购（集采）<br><sub>医保准入 · 网页</sub> | 历次国采中选结果与价格降幅，直接测算仿制药/耗材的收入冲击 | http://www.nhsa.gov.cn/col/col104/index.html |
| 7 | 医药魔方-官网<br><sub>BD 交易 · 网页</sub> | 交易月报、靶点格局、临床进度的一站式入口，中文语境里更新最快 | https://www.pharmcube.com/product/consulting/index |
| 8 | 药智网-药品注册与临床试验数据库<br><sub>审评进度 · 网页（部分免费）</sub> | 注册申报、临床、一致性评价的横向检索，适合按企业维度拉管线 | https://www.yaozh.com/openapi/introduce?ga_source=www&ga_name=home_nav |
| 9 | 药渡-全球药物研发数据库<br><sub>研发管线 · 网页（部分免费）</sub> | 靶点-药物-适应症-临床阶段的网状检索，做"同靶点竞争格局"最省事 | https://www.pharmacodia.com/data-customization.html |
| 10 | 丁香园 Insight 数据库<br><sub>研发管线 · 网页（部分免费）</sub> | 国内申报/临床/上市全链条，界面友好，适合快速拉一个适应症的玩家名单 | https://db.dxy.cn/v5/home |
| 11 | 药融云-药品与器械数据<br><sub>研发管线 · 网页（部分免费）</sub> | 原料药、制剂、注册、市场的综合库，做原料药-制剂一体化验证好用 | https://www.pharnexcloud.com/data |
| 12 | 米内网-医药经济数据库<br><sub>市场格局 · 网页（部分免费）</sub> | 样本医院与零售终端销售额，判断品种实际放量而非"口头放量" | https://www.menet.com.cn/data |
| 13 | 中国医药工业信息中心<br><sub>行业统计 · 网页</sub> | 医药工业百强、产值与利润总额等年度权威口径 | http://www.cpiic.com/ |
| 14 | 生物谷<br><sub>研发情报 · 网页</sub> | 基础研究与临床结果的中文快讯，抓"早期机制验证"类催化 | https://www.bioon.com/policy |
| 15 | 医麦客<br><sub>研发情报 · 网页</sub> | 细胞与基因治疗（CGT）垂直媒体，CAR-T/干细胞管线的进度追踪 | https://www.emedclub.com/information/ |
| 16 | 药时代<br><sub>BD 交易 · 网页</sub> | BD 交易深度解读与跨国药企管线拆解，交易条款讲得比公告细 | https://www.drugtimes.cn/bd-news/ |
| 17 | 动脉网-医疗健康产业数据库<br><sub>BD 交易 · 网页</sub> | 投融资、BD、IPO 事件流，创新药与器械的一级市场温度计 | https://www.vbdata.cn/home/linkIndex |
| 18 | 火石创造-生物医药产业地图<br><sub>产业地图 · 网页</sub> | 按城市看生物医药企业数量、管线、园区分布，做区域产业比较 | https://www.hsmap.com/news/news |
| 19 | 众成医械-医疗器械数据<br><sub>器械注册 · 网页（部分免费）</sub> | 器械注册证、生产企业、创新器械审批的结构化库，器械股必备 | https://innomd.com/news.html |
| 20 | 中国医药创新促进会（PhIRDA）<br><sub>行业组织 · 网页</sub> | 创新药政策解读与行业报告，判断政策风向的准官方口径 | https://www.phirda.com/news_10.html |
| 21 | 国家药品不良反应监测中心<br><sub>风险监测 · 网页</sub> | 不良反应报告与警戒信息，排雷"安全性事件"类黑天鹅 | https://www.cdr-adr.org.cn/center_1/ |
| 22 | 智慧芽-全球专利数据库<br><sub>专利情报 · 网页（部分免费）</sub> | 按靶点/企业检索专利族与法律状态，验证"专利悬崖"与仿制时点 | https://www.zhihuiya.com/products/analytics-ai |
| 23 | 药明康德-行业洞察（公开内容）<br><sub>研发情报 · 网页</sub> | 全球新药研发趋势与交易盘点，做年度回顾时省大量检索 | https://www.wuxiapptec.cn/news/ |

### 9.2 半导体 · 光模块 · 电子元器件

> 光模块、存储、面板这类行业的股价，往往跟着"海关出口量 + 现货价格 + 大厂月度营收"三件事走，这三类数据都能免费拿到。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 24 | TrendForce 集邦咨询-研究文章<br><sub>产业链价格 · 网页</sub> | 存储、面板、LED、光通讯的月度价格与供需判断，产业界引用率最高的中文源 | https://www.trendforce.cn/price/ |
| 25 | TrendForce-DRAM 现货价格<br><sub>产业链价格 · 网页</sub> | DDR4/DDR5 颗粒现货价与涨跌幅，存储周期最灵敏的日频指标 | https://www.trendforce.cn/price/dram |
| 26 | TrendForce-面板价格<br><sub>产业链价格 · 网页</sub> | TV/MNT/NB 面板月度报价与稼动率，面板双雄的盈利前瞻 | https://www.trendforce.cn/price/ |
| 27 | CFM 闪存市场<br><sub>产业链价格 · 网页</sub> | NAND/eMMC/UFS 现货与合约价，国内最细的存储价格跟踪站 | https://www.chinaflashmarket.com/news |
| 28 | 中国半导体行业协会（CSIA）<br><sub>行业统计 · 网页</sub> | 集成电路产量、销售额与设计/制造/封测结构数据 | https://web.csia.net.cn/hyyhfx |
| 29 | 集微网<br><sub>行业媒体 · 网页</sub> | 半导体产业链新闻与产能、扩产、砍单的一手快讯 | https://www.laoyaoba.com/staticpages/mediaservice |
| 30 | 爱集微-产业数据库<br><sub>产业链数据 · 网页（部分免费）</sub> | 企业库、产能库与投融资事件，做"谁给谁供货"的供应链验证 | https://www.ijiwei.com/staticpages/mediaservice |
| 31 | 芯查查-元器件数据<br><sub>元器件 · 网页</sub> | 型号-厂商-替代料-库存与价格的检索，做缺货/涨价题材的实证 | https://www.xcc.com/data/introduce |
| 32 | 群智咨询（Sigmaintell）<br><sub>面板/显示 · 网页</sub> | 全球电视/手机面板出货与尺寸结构，判断大尺寸化趋势 | http://www.sigmaintell.com/news.php?cid=44&id=17766 |
| 33 | 中国信通院-白皮书与研究报告<br><sub>行业研究 · 网页 + PDF</sub> | 算力、5G、数据中心、AI 的官方研究口径，做 TMT 主题的"权威引用" | http://www.caict.ac.cn/kxyj/qwfb/bps/ |
| 34 | C114 通信网<br><sub>行业媒体 · 网页</sub> | 运营商集采、光网络招标、算力网络建设的一手信息 | https://www.c114.com.cn/news/550.html |
| 35 | 讯石光通讯网<br><sub>光模块 · 网页</sub> | 光模块与光器件垂直站，800G/1.6T 迭代节奏与大厂扩产消息最集中 | http://www.iccsz.com/Site/CN/ArticleList.aspx?ColumnType_id=2&column_id=58c951efbf8048579988759b8d4c4a99 |
| 36 | 光纤在线<br><sub>光模块 · 网页</sub> | 光纤光缆与光模块的市场价格与运营商招标信息 | https://www.c-fol.net/focus/data_center/ |
| 37 | 通信世界网<br><sub>行业媒体 · 网页</sub> | 运营商资本开支与集采解读，做通信设备链的景气验证 | https://www.cww.net.cn/ |
| 38 | 电子发烧友<br><sub>元器件 · 网页</sub> | 设计方案与拆解报告，做终端 BOM 与芯片选型的实证参考 | https://www.elecfans.com/mycenter/ |
| 39 | 华强电子网<br><sub>元器件 · 网页</sub> | 现货报价与库存指数，缺货/涨价行情的第一现场 | http://www.hqew.com/about/help/ |
| 40 | 中国电子元件行业协会<br><sub>行业统计 · 网页</sub> | 被动元件、连接器、PCB 的行业运行数据 | http://www.ic-ceca.org.cn/tongji.html |
| 41 | 中国印制电路行业协会（CPCA）<br><sub>行业统计 · 网页</sub> | PCB 产值与产能分布，覆盖 AI 服务器/汽车电子的需求结构 | https://www.cpca.org.cn/notice.html |
| 42 | 中国光学光电子行业协会<br><sub>行业统计 · 网页</sub> | LED、红外、光学元件的行业数据与标准信息 | http://www.coema.org.cn/research/sum |
| 43 | 工信部-电子信息制造业运行情况<br><sub>行业统计 · 网页</sub> | 官方月度电子信息制造业增加值与出口交货值，做总量锚 | https://www.miit.gov.cn/gxsj/tjfx/dzxx/index.html |
| 44 | 工信部-软件业经济运行情况<br><sub>行业统计 · 网页</sub> | 软件业务收入与利润月度数据，覆盖信创与工业软件 | https://www.miit.gov.cn/gxsj/tjfx/rjy/index.html |
| 45 | 中国台湾地区上市柜月营收（公开信息）<br><sub>产业链验证 · 网页</sub> | 台系供应链（代工、封测、光模块）月度营收，是 A 股同链公司景气的领先印证 | https://mopsov.twse.com.tw/mops/web/index |

### 9.3 AI · 软件 · 研究机构与报告库

> 算力、模型、应用三条线的数据源差别很大：算力看运营商与 IDC，模型看榜单，应用看月活与下载量。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 46 | OpenCompass 大模型评测榜单<br><sub>AI 模型 · 网页</sub> | 上海 AI Lab 的中文权威榜单，按能力维度排名，做"模型代际"判断 | https://rank.opencompass.org.cn/leaderboard-llm |
| 47 | SuperCLUE-中文大模型基准<br><sub>AI 模型 · 网页</sub> | 中文能力专项评测与月度榜单，国产模型对比最常用 | https://www.superclueai.com/#/leaderboard |
| 48 | AI 产品榜（aicpb）<br><sub>AI 应用 · 网页</sub> | 国内 AI 应用访问量与增速榜，判断哪类 Agent 真在被使用 | https://www.aicpb.com/ai-rankings/products/ai-agent-rankings |
| 49 | 七麦数据-应用榜与下载量<br><sub>AI 应用 · 网页（部分免费）</sub> | App Store 排名、下载与收入估算，做 AI 应用/游戏/工具类公司的先行指标 | https://www.qimai.cn/rank |
| 50 | 点点数据<br><sub>AI 应用 · 网页（部分免费）</sub> | 全球 App 下载与流水估算，覆盖出海应用 | https://www.diandian.com/reports |
| 51 | CNNIC-中国互联网络发展统计报告<br><sub>用户数据 · 网页 + PDF</sub> | 网民规模、结构、应用渗透的官方半年报，宏观底数 | https://www.cnnic.net.cn/11/38/330/index.html |
| 52 | 中国信通院-算力发展指数<br><sub>算力 · 网页</sub> | 算力规模与结构（通用/智能）的年度指数，做算力需求的官方口径 | http://www.caict.ac.cn/xwdt/ |
| 53 | 机器之心<br><sub>AI 媒体 · 网页</sub> | 模型发布、论文解读、产业落地的一手快讯 | https://www.jiqizhixin.com/data/ |
| 54 | 量子位<br><sub>AI 媒体 · 网页</sub> | AI 产业与产品侧的快讯，适合盘中事件驱动扫描 | https://www.qbitai.com/category/%e8%b5%84%e8%ae%af |
| 55 | 智东西<br><sub>AI 媒体 · 网页</sub> | 智能硬件与 AI 终端拆解，做端侧 AI 产业链验证 | https://zhidx.com/p/tag/%E6%99%BA%E4%B8%9C%E8%A5%BF |
| 56 | 36氪-快讯与创投<br><sub>一级市场 · 网页</sub> | 融资事件流，做"赛道是否有钱进来"的早期信号 | https://pitchhub.36kr.com/ |
| 57 | 钛媒体<br><sub>科技媒体 · 网页</sub> | 产业深度与公司调研，适合补充商业逻辑 | https://www.tmtpost.com/tag/topic/6124710 |
| 58 | 虎嗅<br><sub>科技媒体 · 网页</sub> | 公司与行业分析，消费与互联网方向质量较高 | https://www.huxiu.com/ |
| 59 | 199IT-中文互联网数据资讯<br><sub>报告聚合 · 网页</sub> | 海量报告的索引站，可按行业翻历史报告，找数据极快 | http://www.199it.com/archives/category/199itdata |
| 60 | 艾瑞咨询-研究报告<br><sub>报告库 · 网页 + PDF</sub> | 互联网、消费、AI 的行业报告，图表可直接引用 | https://www.iresearch.com.cn/report.shtml |
| 61 | 易观分析<br><sub>报告库 · 网页</sub> | 数字用户与行业洞察报告，做 App 与赛道格局 | https://www.analysys.cn/article/analysis |
| 62 | 头豹研究院<br><sub>报告库 · 网页</sub> | 细分行业（含大量"小赛道"）的标准化研究报告，覆盖度极广 | https://www.leadleo.com/report/search |
| 63 | 前瞻产业研究院<br><sub>报告库 · 网页</sub> | 产业规划与市场规模测算，做"行业空间"测算的参考 | https://www.qianzhan.com/analyst/profile/16705.html |
| 64 | 中商产业研究院<br><sub>报告库 · 网页</sub> | 细分行业数据与排行榜，适合快速拿一份行业概览 | https://www.askci.com/search/report/大数据/ |
| 65 | 华经产业研究院<br><sub>报告库 · 网页</sub> | 产业链拆解与区域分析报告，图文密度高 | https://www.huaon.com/channel/industrydata/ |
| 66 | 智研咨询<br><sub>报告库 · 网页</sub> | 产销量、进出口、价格走势的整理型报告，适合做初筛 | https://www.chyxx.com/shuju/news/ |
| 67 | 观研报告网<br><sub>报告库 · 网页</sub> | 行业报告聚合，可按关键词找细分赛道 | https://www.chinabaogao.com/free/ |
| 68 | 三个皮匠报告<br><sub>报告库 · 网页</sub> | 券商与咨询报告聚合下载，免费额度较高 | https://www.sgpjbg.com/user/295723.html |
| 69 | 发现报告<br><sub>报告库 · 网页</sub> | 研报全文检索（含图表），做"某公司历史预期变化"回溯 | https://www.fxbaogao.com/detail/5938577 |
| 70 | 报告厅<br><sub>报告库 · 网页</sub> | 行业报告按主题归档，适合系统性补一个行业的认知 | https://www.baogaoting.com/ |
| 71 | 慧博投研资讯<br><sub>研报库 · 网页（部分免费）</sub> | 卖方研报最全的免费聚合之一，支持按行业/作者/评级检索 | https://www.hibor.com.cn/gj.html?a=2&b=%e8%a1%8c%e4%b8%9a%e6%95%b0%e6%8d%ae |
| 72 | 萝卜投研<br><sub>投研工具 · 网页（免费注册）</sub> | 研报 + 财务 + 产业链图谱的免费投研平台，适合个人研究者 | https://robo.datayes.com/v2/landing/yanbao |
| 73 | 国家网信办-生成式 AI 服务备案清单<br><sub>AI 合规 · 网页</sub> | 已备案大模型与服务名单，判断哪些公司具备合规上线资格 | https://www.cac.gov.cn/hdfw/A0938index_1.htm |
| 74 | 工信部-互联网与数据统计<br><sub>行业统计 · 网页</sub> | 互联网业务收入、数据中心与算力相关运行数据 | https://www.miit.gov.cn/gxsj/index.html |

### 9.4 汽车 · 新能源车 · 锂电

> 汽车链的月度数据是全 A 股最透明的：乘联会周度零售、中汽协批发、电池联盟装机量，三者交叉就能算出渠道库存与真实需求。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 75 | 乘联会-乘用车市场信息（周度/月度）<br><sub>汽车销量 · 网页 + 报告</sub> | 周度零售/批发/上险的厂家口径快报，汽车股最高频的景气指标 | http://www.cpcaauto.com/ |
| 76 | 中汽协-汽车工业产销数据<br><sub>汽车销量 · 网页</sub> | 官方口径的月度产销与出口，比乘联会覆盖商用车 | http://www.caam.org.cn/chn/4/cate_39/list_1.html |
| 77 | 汽车之家-销量排行榜<br><sub>车型销量 · 网页</sub> | 按车型/品牌/级别的零售榜，验证"某款新车是否爆款" | https://www.autohome.com.cn/rank/ |
| 78 | 懂车帝-销量榜<br><sub>车型销量 · 网页</sub> | 分能源类型与价格带的销量榜，新能源细分更细 | https://www.dongchedi.com/sales |
| 79 | 易车-销量排行<br><sub>车型销量 · 网页</sub> | 厂商/品牌/车型三层销量榜，与上两家交叉校验 | https://car.yiche.com/xiaoliangbang/ |
| 80 | 电池中国网<br><sub>锂电产业链 · 网页</sub> | 电池与材料（正极/负极/隔膜/电解液）的产业新闻与价格 | http://www.cbea.com/yjbg/index.html |
| 81 | 鑫椤锂电<br><sub>锂电价格 · 网页</sub> | 锂电材料现货报价与周度行情，做成本传导测算 | https://www.iccsino.com/marketinfo |
| 82 | 中国充电联盟（EVCIPA）<br><sub>充电基础设施 · 网页</sub> | 公共充电桩保有量与月度新增，充电运营与桩企的先行指标 | http://www.evcipa.org.cn/ |
| 83 | 中国汽车流通协会<br><sub>渠道库存 · 网页</sub> | 经销商库存预警指数与二手车数据，判断渠道压力 | https://www.cada.cn/Data/list_86_1.html |
| 84 | 车质网-投诉排行<br><sub>质量口碑 · 网页</sub> | 车型投诉量与典型问题，做"爆款翻车"风险监测 | https://www.12365auto.com/all/index.shtml |
| 85 | 精真估-保值率报告<br><sub>残值 · 网页</sub> | 品牌/车型保值率，影响融资租赁与二手车业务估值 | https://www.jingzhengu.com/ |
| 86 | 盖世汽车-产业资讯<br><sub>行业媒体 · 网页</sub> | 整车与零部件配套关系、产能与订单新闻 | https://auto.gasgoo.com/auto-news/C-103-106-107-108-109-110-303-409-501-601 |
| 87 | 第一电动网<br><sub>行业媒体 · 网页</sub> | 新能源车销量与产品节奏，新势力跟踪密集 | https://www.d1ev.com/app/download |
| 88 | 佐思汽研<br><sub>智能汽车 · 网页</sub> | 智能座舱/智驾的装机量与方案商份额，做智能化渗透率 | https://www.rosenauto.com/ |
| 89 | 中汽中心（CATARC）<br><sub>行业标准 · 网页</sub> | C-NCAP 测评与行业标准信息，做安全性维度的对比 | https://www.catarc.ac.cn/detail/25eb9c8210c24c2dbe904491ce79ecf3 |
| 90 | 中国汽车报<br><sub>行业媒体 · 网页</sub> | 政策与产业趋势的官方媒体口径 | https://www.cnautonews.com/yjbg/list_446_1.html |
| 91 | 工信部-道路机动车辆生产企业及产品公告<br><sub>准入 · 网页</sub> | 新车申报与准入公告，比发布会早 1~2 个季度看到在研车型 | https://www.miit.gov.cn/gxsj/tjfx/ndsj/index.html |

### 9.5 电力 · 光伏 · 风电 · 储能 · 氢能

> 新能源链的关键是"价格 + 装机 + 出口"三件事。硅料、组件、电芯的现货价都能免费查到日频或周频。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 92 | 中国光伏行业协会（CPIA）<br><sub>光伏 · 网页 + 报告</sub> | 月度装机、产量、出口与成本结构，行业最权威的官方口径 | https://www.chinapv.org.cn/StaticPage/Association/list7.html |
| 93 | 索比光伏网<br><sub>光伏 · 网页</sub> | 组件/电池片/硅料报价与招标信息，价格跟踪最勤 | https://www.solarbe.com/meeting |
| 94 | 北极星太阳能光伏网<br><sub>光伏 · 网页</sub> | 产业链新闻与项目备案信息，做国内装机落地验证 | https://guangfu.bjx.com.cn/ |
| 95 | InfoLink Consulting<br><sub>光伏价格 · 网页（部分免费）</sub> | 硅料/硅片/电池/组件周度价格与供需，全球公认的价格基准之一 | https://www.infolink-group.com/event/latest-event |
| 96 | 上海有色网-硅价与光伏材料<br><sub>光伏价格 · 网页</sub> | 多晶硅、硅片现货报价的日频更新，与 InfoLink 互为校验 | https://hq.smm.cn/silicon |
| 97 | 上海有色网-现货行情中心<br><sub>金属价格 · 网页</sub> | 铜铝锌镍锡、锂钴、稀土等现货价与升贴水，有色/新能源成本端总入口 | https://hq.smm.cn/aidc/151339 |
| 98 | 长江有色金属网<br><sub>金属价格 · 网页</sub> | 长江现货铜铝等报价，国内现货贸易的常用基准 | https://www.ccmn.cn/priceinfo/ |
| 99 | 中国风能协会（CWEA）<br><sub>风电 · 网页</sub> | 风电装机、吊装量与整机商份额的年度统计 | http://www.cwea.org.cn/magazine_down_2025.html |
| 100 | 中国储能网<br><sub>储能 · 网页</sub> | 储能项目中标价格（元/Wh）与招标规模，储能链最直接的价格信号 | https://www.escn.com.cn/news/605.html |
| 101 | 北极星储能网<br><sub>储能 · 网页</sub> | 储能政策与项目清单，含独立储能与工商业储能 | https://chuneng.bjx.com.cn/sjzx/ |
| 102 | 中关村储能产业技术联盟（CNESA）<br><sub>储能 · 网页</sub> | 全球储能装机与厂商排名的权威数据源 | https://www.cnesa.org/periodical/?column_id=54 |
| 103 | 中国电力企业联合会（中电联）<br><sub>电力 · 网页</sub> | 全社会用电量、发电结构与电力供需形势分析 | https://www.cec.org.cn/detail/index.html?3-300458 |
| 104 | 国家能源局<br><sub>电力 · 网页</sub> | 电力工业统计、装机与发电量月度数据，能源政策的发布源 | https://www.nea.gov.cn/hudong/lytongji.htm |
| 105 | 北极星电力网<br><sub>电力 · 网页</sub> | 电价政策、电力现货市场与电改动态 | https://news.bjx.com.cn/ |
| 106 | 电力规划设计总院<br><sub>电力规划 · 网页</sub> | 电力发展报告与规划研究，做中长期装机与电量预测 | https://www.eppei.com/art/2021/9/29/art_50165_2511779.html |
| 107 | 中国核能行业协会<br><sub>核电 · 网页</sub> | 核电装机、发电量与在建机组进度 | https://www.china-nea.cn/site/term/6945.html |
| 108 | 国际能源网<br><sub>能源 · 网页</sub> | 电力、光伏、风电、储能的价格与项目信息聚合 | https://www.in-en.com/tag/%E7%A1%85%E7%89%87%E4%BB%B7%E6%A0%BC |
| 109 | 中国可再生能源学会<br><sub>行业组织 · 网页</sub> | 可再生能源学术与产业统计，做技术路线的权威引用 | https://www.cres.org.cn/zk/yjbg/index.html |

### 9.6 化工 · 有色 · 钢铁 · 煤炭 · 建材

> 周期股的胜负手是"价差"：原料价、产品价、库存三者的组合。这几家资讯商的日频报价是国内最接近实时的。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 110 | 百川盈孚<br><sub>化工价格 · 网页（部分免费）</sub> | 化工品价格、价差、开工率与库存的日频数据库，做化工盈利测算最直接 | https://www.baiinfo.com/impexp |
| 111 | 卓创资讯<br><sub>化工价格 · 网页（部分免费）</sub> | 大宗商品价格与开工率，覆盖化工/能源/农产品/金属 | https://www.sci99.com/spas |
| 112 | 隆众资讯<br><sub>化工价格 · 网页</sub> | 石化产业链（原油→烯烃→聚酯）价格与装置动态 | https://www.oilchem.net/report/price-daily/detail?id=29244&reportTime=2026-12-11 |
| 113 | 金联创<br><sub>化工价格 · 网页（部分免费）</sub> | 能源与化工品现货报价，油气链数据较全 | https://rm.315i.com/common/goArticleList?productIds=014001002&columnIds=002015,001075,003005 |
| 114 | 生意社-大宗商品价格<br><sub>化工价格 · 网页</sub> | 商品现货价格与涨跌榜（免费额度高），做月度均价最省事 | http://www.100ppi.com/price/ |
| 115 | 生意社-商品分析与指数<br><sub>化工价格 · 网页</sub> | 行业指数与商品对比，快速判断板块整体涨跌 | https://www.100ppi.com/cindex/nyzs.html |
| 116 | 中国钢铁工业协会<br><sub>钢铁 · 网页</sub> | 重点钢企产量、库存、钢材价格指数（CSPI） | https://www.chinaisa.org.cn/gxportal/xfgl/portal/list.html?columnId=197422a82d9a09b9cc86188444574816 |
| 117 | 我的钢铁网（Mysteel）<br><sub>钢铁 · 网页（部分免费）</sub> | 钢材现货价格、社会库存与高炉开工率，钢铁链核心数据 | https://index.mysteel.com/price/indexPrice.ms |
| 118 | 兰格钢铁网<br><sub>钢铁 · 网页</sub> | 钢材价格指数与区域库存，与 Mysteel 互校 | https://www.lgmi.com/TheList/HQ_List_PA_A.htm |
| 119 | 钢之家<br><sub>钢铁 · 网页</sub> | 钢厂调价与库存数据，做成本与利润测算 | https://www.steelhome.cn/data/ |
| 120 | 中国联合钢铁网<br><sub>钢铁 · 网页</sub> | 钢铁产业链数据与产能置换信息 | http://www.custeel.com/newDataPage/z-price/priceXlData.shtml |
| 121 | 中国煤炭工业协会<br><sub>煤炭 · 网页</sub> | 煤炭产量、消费与行业运行数据 | https://www.coalchina.org.cn/index.php?m=content&c=index&a=lists&catid=165 |
| 122 | 中国煤炭资源网<br><sub>煤炭 · 网页（部分免费）</sub> | 动力煤/焦煤/焦炭现货价格与港口库存 | https://www.sxcoal.com/data/detail/FW1001I |
| 123 | 秦皇岛煤炭网<br><sub>煤炭 · 网页</sub> | 秦皇岛港动力煤价格与环渤海指数，电煤长协的定价参考 | https://www.cctd.com.cn/index.php?m=content&c=index&a=lists&catid=520 |
| 124 | 中国水泥网<br><sub>建材 · 网页</sub> | 水泥价格指数、熟料价格与区域发货率 | https://www.ccement.com/db/ |
| 125 | 数字水泥网<br><sub>建材 · 网页</sub> | 水泥行业运行与错峰生产政策，做供给端变化 | http://www.dcement.com/Category_3661/Index.aspx |
| 126 | 中国稀土行业协会<br><sub>稀土 · 网页</sub> | 稀土价格指数与出口数据，稀土永磁链的核心指标 | http://www.ac-rei.org.cn/ |
| 127 | 亚洲金属网<br><sub>金属价格 · 网页（部分免费）</sub> | 小金属（钨/钼/锑/锗/镓）与稀土的国际报价，小众金属必查 | https://www.asianmetal.cn/database/index.am |
| 128 | 中国有色金属工业协会<br><sub>有色 · 网页</sub> | 十种有色金属产量与行业运行官方数据 | https://www.chinania.org.cn/html/hangyetongji/chanyeshuju/ |
| 129 | 中国铁矿石现货交易平台（COREX）<br><sub>铁矿石 · 网页</sub> | 铁矿石现货成交与价格指数，钢铁成本端最上游 | https://www.corex.cn/news.php |
| 130 | 中国橡胶工业协会<br><sub>化工 · 网页</sub> | 轮胎与橡胶制品产量、出口与原料价格 | https://www.cria.org.cn/c/id/1760911647140003841 |
| 131 | 中国农药工业协会<br><sub>化工 · 网页</sub> | 农药产量、出口与价格，农化周期跟踪 | https://www.ccpia.org.cn/article/13_0_0_0.html |
| 132 | 中国造纸协会<br><sub>轻工 · 网页</sub> | 纸浆与纸品产量、价格，做纸周期与成本传导 | http://www.chinappi.org/member_center.html |
| 133 | 中国纺织工业联合会<br><sub>轻工 · 网页</sub> | 纺织行业运行、棉花与化纤价格、出口数据 | http://news.ctei.cn/domestic/zx_gn_jjyx/ |
| 134 | 中国氮肥工业协会<br><sub>化工 · 网页</sub> | 尿素产量与开工率，化肥价格与农业景气联动 | http://www.cnfia.cn/archives/category/hangyetongji/tongjishuju |
| 135 | 上期所-每日行情文件（.dat）<br><sub>期货行情 · 文件下载</sub> | 按日期直取全品种日行情 JSON，适合批量落库做基差与展期收益 | https://www.shfe.com.cn/data/tradedata/future/dailydata/kx20261211.dat |

### 9.7 农业 · 食品 · 消费渠道

> 农业看现货（猪价、粮价、棉价），消费看渠道（社零、线上 GMV、门店数）。前者日频可查，后者要靠第三方监测。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 136 | 农业农村部-全国农产品批发市场价格<br><sub>农产品价格 · 网页</sub> | "农产品批发价格 200 指数"与分品种日频批发价，菜篮子链的官方口径 | http://pfsc.agri.cn/#/price |
| 137 | 农业农村部-数据查询（监测预警）<br><sub>农产品价格 · 网页查询</sub> | 生猪、玉米、大豆等分品种价格与供需平衡表 | http://zdscxx.moa.gov.cn:8080/nyb/pc/index.jsp |
| 138 | 农业农村部-市场信息栏目<br><sub>农业政策 · 网页</sub> | 月度供需形势分析与政策发布，做农产品定价逻辑 | https://www.moa.gov.cn/gk/ |
| 139 | 中国饲料行业信息网<br><sub>饲料养殖 · 网页</sub> | 饲料原料（豆粕/玉米）价格与养殖利润，猪周期成本端 | https://www.feedtrade.com.cn/data-products |
| 140 | 猪易网-生猪价格<br><sub>养殖 · 网页</sub> | 全国生猪/仔猪/猪肉日频报价与涨跌，猪周期最灵敏的日更数据 | https://cj.zhue.com.cn/zhushixingqing/zhujiazhangdie/ |
| 141 | 搜猪网<br><sub>养殖 · 网页</sub> | 猪价走势与养殖盈亏平衡点测算，判断产能去化节奏 | https://www.soozhu.com/c/hangqing/ |
| 142 | 我的农产品网<br><sub>农产品价格 · 网页</sub> | 油脂油料、谷物、软商品的现货与期货基差 | https://ncp.mysteel.com/crops/ |
| 143 | 布瑞克农业数据<br><sub>农业数据 · 网页（部分免费）</sub> | 农产品供需平衡表与价格预测，做中长期定价 | https://www.agdata.cn/data-catalog.html |
| 144 | 中国棉花网（中储棉）<br><sub>纺织原料 · 网页</sub> | 棉花储备、进口配额与价格指数 | https://www.cncotton.com/ |
| 145 | 中国糖业协会<br><sub>软商品 · 网页</sub> | 食糖产销、进口与价格，糖周期核心数据 | http://www.chinasugar.org.cn/l,48,0.html |
| 146 | 泛糖科技<br><sub>软商品 · 网页</sub> | 白糖现货报价与贸易流，日频更新 | https://www.bdsugar.com/ |
| 147 | 中国粮油信息网<br><sub>粮油 · 网页</sub> | 小麦/稻谷/玉米/大豆的收购价与拍卖成交 | https://www.chinagrain.cn/market/ |
| 148 | 中国玉米网<br><sub>粮油 · 网页</sub> | 玉米深加工与饲料需求、港口库存 | http://www.yumi.com.cn/ |
| 149 | 中国酒业协会<br><sub>食品饮料 · 网页</sub> | 白酒/啤酒/葡萄酒产量与行业运行数据，做量价拆分 | https://www.cada.cc/channels/6.html |
| 150 | 酒业家<br><sub>食品饮料 · 网页</sub> | 白酒渠道库存、批价与动销调研，白酒股基本面跟踪首选 | https://www.jiuyejia.com/ |
| 151 | 中国乳制品工业协会<br><sub>食品饮料 · 网页</sub> | 乳制品行业运行与标准信息 | http://www.cdia.org.cn/cate/389.html |
| 152 | 中国调味品协会<br><sub>食品饮料 · 网页</sub> | 调味品百强与行业增速，做必选消费的结构变化 | http://www.chinacondiment.com/activity/1177 |
| 153 | 中国茶叶流通协会<br><sub>食品饮料 · 网页</sub> | 茶叶产销与价格指数 | https://www.ctma.com.cn/xiehuidongtai/85553.html |
| 154 | 中华全国商业信息中心<br><sub>零售 · 网页</sub> | 全国重点大型零售企业销售统计，社零的先行样本 | https://www.cncic.org/category/%e4%b8%ad%e5%bf%83%e5%8a%a8%e6%80%81/ |
| 155 | 魔镜洞察（魔镜市场情报）<br><sub>电商数据 · 网页（部分免费）</sub> | 天猫/京东/抖音的品类销售额与份额监测，做新消费品牌的量化验证 | https://www.mktindex.com/privacy/ |
| 156 | 蝉妈妈<br><sub>直播电商 · 网页（部分免费）</sub> | 抖音带货 GMV、达人榜与品类趋势，做直播渠道弹性 | https://www.chanmama.com/tikShopRank/tikShop/ |
| 157 | 飞瓜数据<br><sub>直播电商 · 网页（部分免费）</sub> | 抖音/快手/视频号的商品与达人数据 | https://www.feigua.cn/StudyReport |
| 158 | 灰豚数据<br><sub>直播电商 · 网页（部分免费）</sub> | 多平台直播带货与店铺销量监测 | https://www.huitun.com/report/ |
| 159 | 中国商业联合会<br><sub>零售 · 网页</sub> | 零售百强与行业景气指数 | https://www.cgcc.org.cn/hyfz/zglsyfzzs/ |
| 160 | 国家统计局-社会消费品零售总额<br><sub>宏观消费 · 网页</sub> | 社零总额与分品类增速，消费总量的官方锚 | https://www.stats.gov.cn/sj/zxfb/ |

### 9.8 地产 · 建筑 · 基建

> 地产链的数据分三层：成交（城市日频）、土地（财政前置）、开工（水泥钢铁需求）。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 161 | 中指研究院-中指数据<br><sub>地产数据 · 网页（部分免费）</sub> | 百城房价、房企销售榜、土地成交，地产研究最常用的免费库 | https://www.cih-index.com/data/index/newHouse.html |
| 162 | 克而瑞（CRIC）<br><sub>地产数据 · 网页（部分免费）</sub> | 房企销售/拿地/融资榜单与城市库存，月度必看 | https://www.cric.com/ |
| 163 | 贝壳研究院<br><sub>地产数据 · 网页</sub> | 二手房挂牌量与成交量、租赁指数，存量市场的先行指标 | https://research.ke.com/ResearchResults |
| 164 | 诸葛找房-数据研究中心<br><sub>地产数据 · 网页</sub> | 城市二手房挂牌价与成交周期 | https://www.zhuge.com/ |
| 165 | 深圳房地产信息网<br><sub>城市成交 · 网页</sub> | 深圳新房成交与预售项目公示 | http://www.szhome.com/ |
| 166 | 中国土地市场网<br><sub>土地 · 网页</sub> | 全国土地出让公告与成交结果，地方政府性基金收入的前置指标 | https://www.landchina.com/ |
| 167 | 自然资源部<br><sub>土地 · 网页</sub> | 土地供应计划与土地利用统计 | https://www.mnr.gov.cn/sj/sjfw/ |
| 168 | 住建部<br><sub>政策 · 网页</sub> | 房地产政策、城市建设统计年鉴 | https://www.mohurd.gov.cn/zhengcefabu/index.html |
| 169 | 全国建筑市场监管公共服务平台（四库一平台）<br><sub>建筑 · 网页</sub> | 施工企业资质、项目与人员信息，做建筑公司订单与资质验证 | https://jzsc.mohurd.gov.cn/data/ |
| 170 | 中国建筑业协会<br><sub>建筑 · 网页</sub> | 建筑业总产值与新签合同额统计 | http://www.zgjzy.org.cn/newsList/46/1.html |
| 171 | 中国工程机械工业协会<br><sub>工程机械 · 网页</sub> | 挖掘机/装载机月度销量（含出口），基建与地产开工的硬指标 | http://www.cncma.org/col/zuixtz |
| 172 | 中国房地产业协会<br><sub>行业组织 · 网页</sub> | 行业运行与政策建议，做政策预期判断 | http://www.fangchan.com/policy/ |
| 173 | 国家统计局-70 个大中城市住宅销售价格<br><sub>宏观地产 · 网页</sub> | 官方 70 城房价指数月度发布，房价拐点的权威口径 | https://www.stats.gov.cn/sj/zxfb/ |

### 9.9 交运 · 物流 · 航运 · 港口

> 航运运价是最纯粹的供需函数，SCFI/BDI 的周度变化几乎直接映射到航运股盈利。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 174 | 上海航运交易所-SCFI 上海出口集装箱运价指数<br><sub>航运运价 · 网页</sub> | 每周五发布的即期运价指数与分航线报价，集运股的核心变量 | https://www.sse.net.cn/index/singleIndex?indexType=scfi |
| 175 | 上海航运交易所-指数总览<br><sub>航运运价 · 网页</sub> | SCFI/CCFI/东南亚/日韩等多条运价指数入口 | https://www.sse.net.cn/index/singleIndex?indexType=scfi |
| 176 | 宁波航运交易所-海上丝路指数<br><sub>航运运价 · 网页</sub> | NCFI 等指数，与上海航交所互校 | https://www.nbse.net.cn/col/hsslzs/index.html |
| 177 | 上海国际航运研究中心<br><sub>航运研究 · 网页</sub> | 运力供需、港口吞吐与航运景气报告 | http://www.sisi-smu.org/zxld/list.htm |
| 178 | 国际船舶网<br><sub>船舶 · 网页</sub> | 新船订单、二手船价格与运力交付，造船周期的先行数据 | http://www.eworldship.com/data/ |
| 179 | 中国港口协会<br><sub>港口 · 网页</sub> | 港口吞吐量与集装箱量的月度统计 | http://www.port.org.cn/site/term/48.html |
| 180 | 交通运输部-统计数据<br><sub>交运 · 网页</sub> | 公路/水路/铁路货运量与客运量的官方月度数据 | https://www.mot.gov.cn/shuju/ |
| 181 | 国家铁路局<br><sub>铁路 · 网页</sub> | 铁路货运量、装车数与铁路投资统计 | https://www.nra.gov.cn/xwzx/zlzx/hytj/ |
| 182 | 中国国家铁路集团-货运数据<br><sub>铁路 · 网页</sub> | 国铁货运量与电煤运输数据，做煤炭与大宗物流验证 | http://www.china-railway.com.cn/zyyw/ |
| 183 | 中国民用航空局-统计数据<br><sub>航空 · 网页</sub> | 民航运输总周转量、客座率与航班量月度数据 | http://www.caac.gov.cn/XXGK/XXGK/TJSJ/ |
| 184 | 飞常准（VariFlight）<br><sub>航空 · 网页 + App</sub> | 航班执行率、准点率与航线数据，航空股日频景气 | https://www.variflight.com/en/products/VariFlight-map |
| 185 | 航班管家<br><sub>航空 · 网页 + App</sub> | 航班量与票价监测，做出行需求与票价弹性 | https://www.133.cn/hbgjapp.html?type=hlzc |
| 186 | 国家邮政局-快递业务量<br><sub>快递 · 网页</sub> | 快递业务量与收入月度数据，电商景气的直接映射 | https://www.spb.gov.cn/gjyzj/c100001/c100007/202112/6bee63f6c25a4e66beedf607f65991ae.shtml#zfs |
| 187 | 中国物流与采购联合会<br><sub>物流 · 网页</sub> | 物流业景气指数（LPI）与公路运价指数 | http://www.chinawuliu.com.cn/xsyj/tjsj/ |
| 188 | 中国物流信息中心<br><sub>物流 · 网页</sub> | 社会物流总额与物流成本统计 | http://www.clic.org.cn/center.html?code=center |
| 189 | 国家发改委-价格监测中心<br><sub>运价 · 网页</sub> | 成品油、运价与重要商品价格监测 | https://www.ndrc.gov.cn/xwdt/tzgg/ |
| 190 | 港口圈<br><sub>港口 · 网页</sub> | 港口生产与集运市场快讯 | https://www.gangkouquan.com/newsList |
| 191 | 中国交通新闻网<br><sub>交运媒体 · 网页</sub> | 交通基建投资与政策动态 | https://www.zgjtb.com/node_15621.html |

### 9.10 传媒 · 游戏 · 影视 · 广告

> 内容行业的数据最容易被"感觉"替代，但票房、流水、播放量都是可量化的，且基本免费。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 192 | 猫眼专业版-实时票房<br><sub>影视 · 网页 + App</sub> | 分影片日票房、排片占比与预测总票房，影视股最直接的日频指标 | https://piaofang.maoyan.com/dashboard |
| 193 | 灯塔专业版（阿里影业）<br><sub>影视 · 网页</sub> | 票房与宣发数据，含网络电影分账票房 | https://ys.endata.cn/Details/Data?type=movie |
| 194 | 艺恩数据<br><sub>影视 · 网页</sub> | 电影/剧集/综艺的播放与广告数据 | https://www.endata.com.cn/datasets.html |
| 195 | 云合数据<br><sub>剧集 · 网页</sub> | 剧集/综艺有效播放市占率，判断平台内容竞争力 | https://www.enlightent.cn/reports.html |
| 196 | 国家电影局<br><sub>影视 · 网页</sub> | 全国电影票房与银幕数的官方月度/年度数据 | https://www.chinafilm.gov.cn/xwzx/hyzx/ |
| 197 | 中国电影数据信息网<br><sub>影视 · 网页</sub> | 影片备案、发行与票房官方公示 | https://www.zgdypw.cn/hyzx/ |
| 198 | 国家新闻出版署-游戏审批（版号）<br><sub>游戏 · 网页</sub> | 国产/进口游戏版号发放名单，游戏股的事件驱动源头 | https://www.nppa.gov.cn/xxgk/fdzdgknr/tjxx/ |
| 199 | 中国音数协游戏工委（GPC）<br><sub>游戏 · 网页</sub> | 中国游戏产业报告与月度市场收入 | https://www.cgigc.com.cn/report.html |
| 200 | DataEye-买量数据<br><sub>游戏买量 · 网页（部分免费）</sub> | 手游买量素材与投放公司榜，做发行侧竞争强度 | https://www.dataeye.com/cloud.html |
| 201 | AppGrowing-移动广告情报<br><sub>广告投放 · 网页（部分免费）</sub> | 各行业 App 投放素材与媒体分布，验证营销投入 | https://appgrowing.cn/page/pricing |
| 202 | CTR 央视市场研究<br><sub>广告 · 网页</sub> | 广告市场刊例花费月度数据，做广告行业景气 | https://www.ctrchina.cn/report |
| 203 | 酷云互动<br><sub>电视 · 网页</sub> | 电视直播收视与点播数据 | https://www.kunyong.com/ |
| 204 | 艾媒咨询<br><sub>行业研究 · 网页</sub> | 新消费与文娱的行业报告与用户调研 | https://www.iimedia.cn/c1081 |
| 205 | 中国音像与数字出版协会<br><sub>行业组织 · 网页</sub> | 数字出版与音乐产业年度数据 | https://www.cadpa.org.cn/3277/index.html |
| 206 | TapTap-预约与评分榜<br><sub>游戏 · 网页</sub> | 新游戏预约量与评分，判断产品上线初期表现 | https://www.taptap.cn/data/ |
| 207 | 文旅部-文化和旅游统计<br><sub>文旅 · 网页</sub> | 国内旅游人次与收入、演出市场数据 | https://www.mct.gov.cn/zwgk/tjsj/ |
| 208 | 澳门博彩监察协调局<br><sub>博彩 · 网页</sub> | 澳门月度博彩毛收入，做出境游与高端消费代理 | https://www.dicj.gov.mo/web/cn/information/DadosEstat_mensal/index.html |

### 9.11 金融 · 资管 · 保险（行业侧）

> 这一节只收"行业侧"数据（机构数量、产品规模、费率），个股与行情数据在 01/02/03。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 209 | 中国证券投资基金业协会-官网<br><sub>公募私募 · 网页</sub> | 私募基金管理人公示与自律规则，验证机构是否合规备案 | https://www.amac.org.cn/sjtj/ |
| 210 | 中国理财网（银行业理财登记托管中心）<br><sub>银行理财 · 网页</sub> | 理财产品登记信息与存续规模，做理财替代与财富迁移 | https://www.chinawealth.com.cn/lc_gywm/zxjs/ |
| 211 | 中国信托业协会<br><sub>信托 · 网页</sub> | 信托资产规模与投向统计，非标融资的温度计 | http://www.xtxh.net/xtyxh/hyyj/tjsj/index.html |
| 212 | 中国保险行业协会<br><sub>保险 · 网页</sub> | 保费收入、赔付与产品条款信息 | https://www.iachina.cn/col/col44/index.html |
| 213 | 中国银行业协会<br><sub>银行 · 网页</sub> | 银行业运行与百强榜单，做银行分化研究 | https://www.china-cba.net/Index/lists/catid/268.html |
| 214 | 中国证券业协会<br><sub>券商 · 网页</sub> | 证券公司经营业绩排名与从业人员信息 | https://www.sac.net.cn/xxgk/hysj/jjsj/ |
| 215 | 私募排排网<br><sub>私募 · 网页（部分免费）</sub> | 私募基金净值、策略指数与排名，做私募仓位与风格观察 | https://www.simuwang.com/tag/71545.html |
| 216 | 好买基金网<br><sub>公募 · 网页</sub> | 基金评级、组合与基金经理数据 | https://www.howbuy.com/fund/fundranking/ |
| 217 | 天天基金网<br><sub>公募 · 网页</sub> | 基金净值、规模、持仓与费率，公募研究最全的免费入口 | http://fund.eastmoney.com/data/ |
| 218 | 中国外汇交易中心（CFETS）<br><sub>银行间 · 网页</sub> | 人民币汇率中间价、Shibor、债券成交与机构名录 | https://www.chinamoney.com.cn/chinese/rmbFxzhuanqu/ |
| 219 | 中央结算公司（中债）<br><sub>债券 · 网页</sub> | 中债估值、收益率曲线与债券托管数据，固收定价基准 | https://www.chinabond.com.cn/yjfx/ |

### 9.12 军工 · 航空航天 · 船舶

> 军工数据不透明是常态，但"订单—产能—交付"三段里，产能（招标、扩产、招聘）与交付（集团公告、阅兵/航展节点）是可查的。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 220 | 国家国防科技工业局<br><sub>军工 · 网页</sub> | 军工行业政策、许可与军民融合信息，官方口径 | https://www.sastind.gov.cn/n10086167/n10086221/index.html |
| 221 | 中国军网-军事频道<br><sub>军工 · 网页</sub> | 装备列装与演训报道，做"新型号是否入列"的事件跟踪 | http://www.81.cn/ss_208539/index.html |
| 222 | 中国航空工业集团<br><sub>航空 · 网页</sub> | 军机/民机型号进展与交付信息 | https://www.avic.com/sycd/ywly/xdfwy/ |
| 223 | 中国航天科技集团<br><sub>航天 · 网页</sub> | 运载火箭发射计划与卫星工程进展 | https://www.spacechina.com/n25/n2014789/index.html |
| 224 | 中国电子科技集团<br><sub>军工电子 · 网页</sub> | 雷达、电子对抗与军工电子资产整合动态 | https://www.cetc.com.cn/zgdk/1593022/1592495/2110804/index.html |
| 225 | 中国兵器工业集团<br><sub>军工 · 网页</sub> | 陆军装备与外贸军贸信息 | https://www.norincogroup.com.cn/norincogroup/news/memnews/A073003003Gone1.html |
| 226 | 中国船舶集团<br><sub>船舶 · 网页</sub> | 造船完工、接单与海工装备交付，民船周期的核心主体 | http://www.cssc.net.cn/n5/index.html |
| 227 | 中国船级社（CCS）<br><sub>船舶 · 网页</sub> | 船舶入级与检验信息，验证新船交付进度 | https://www.ccs.org.cn/ccswz/articleDetail?id=202004291296079856 |
| 228 | 全球防务装备出口（SIPRI 军贸数据库）<br><sub>军贸 · 网页</sub> | 各国军贸流量统计（需外网），做军贸出口趋势 | https://www.sipri.org/databases/armstransfers |

### 9.13 环保 · 公用事业 · 碳市场

> 公用事业看"量价"：发电量、用气量、水价、电价；环保看"订单+回款"，而碳市场是新增的定价变量。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 229 | 生态环境部<br><sub>环保 · 网页</sub> | 环保政策、排污许可与环保督察通报，做环保订单的政策驱动 | https://www.mee.gov.cn/ywgz/zcghtjdd/ |
| 230 | E20 环境平台<br><sub>环保 · 网页</sub> | 水务与固废项目的市场化信息、企业榜单 | https://www.h2o-china.com/research/report |
| 231 | 北极星环保网<br><sub>环保 · 网页</sub> | 环保项目招标与政策解读，订单线索密集 | https://huanbao.bjx.com.cn/ |
| 232 | 全国碳排放权交易市场（上海环交所）<br><sub>碳市场 · 网页</sub> | 全国碳配额挂牌成交价与成交量，做碳成本与 CCER 逻辑 | https://www.cneeex.com/ysqjy/xx/tjsj/ |
| 233 | 南方电网<br><sub>电网 · 网页</sub> | 南方五省售电量与电网投资数据 | https://www.csg.cn/shzr/zrbg/ |
| 234 | 中国核能行业协会-运行数据<br><sub>核电 · 网页</sub> | 核电机组发电量与利用小时，核准与开工节奏 | https://www.china-nea.cn/site/term/6945.html |

### 9.14 家电 · 家居 · 纺服 · 黄金珠宝

> 家电看排产（产业在线）与零售监测（奥维云网），纺服看原料与出口，珠宝看金价与门店。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 235 | 产业在线（冷暖资讯）<br><sub>家电 · 网页（部分免费）</sub> | 空调/冰箱/洗衣机月度排产与产销数据，家电链最硬的先行指标 | http://www.chinaiol.com/Report/index.html |
| 236 | 中国家用电器协会<br><sub>家电 · 网页</sub> | 家电行业运行与出口统计 | https://www.cheaa.org/channels/116.html |
| 237 | 奥维云网（AVC）<br><sub>家电零售 · 网页（部分免费）</sub> | 家电线上/线下零售监测与均价，验证以旧换新效果 | https://www.avc-mr.com/data/ |
| 238 | 中国服装协会<br><sub>纺服 · 网页</sub> | 服装行业运行、内销与出口数据 | http://www.cnga.org.cn/data/ |
| 239 | 中国化纤协会<br><sub>纺服 · 网页</sub> | 化纤产量与价格，涤纶/锦纶链的成本基础 | https://www.ccfa.com.cn/19/index.html |
| 240 | 中国黄金协会<br><sub>黄金珠宝 · 网页</sub> | 黄金消费量（首饰/金条）与产量统计，金店同店的前置指标 | https://www.cngold.org.cn/news-333.html |
| 241 | 上海黄金交易所<br><sub>黄金 · 网页</sub> | Au99.99 现货与延期交收价格、白银报价，金饰成本基准 | https://www.sge.com.cn/sjzx/mrhq |
| 242 | 中国珠宝玉石首饰行业协会<br><sub>珠宝 · 网页</sub> | 珠宝零售与品类结构数据 | https://www.jewellery.org.cn/jewelleryorgwebsite/sub/element_detail_index_new?label_id=511 |
| 243 | 中国五金制品协会<br><sub>轻工 · 网页</sub> | 五金制品产量与出口数据 | https://www.chinahardware.org.cn/loop-data.jsp?mid=21&pnum=1&psize=15 |

### 9.15 美妆 · 医美 · 宠物 · 教育

> 这几条线的共同点是"监管数据最硬"：化妆品备案、医疗器械注册证、学科培训白名单，都能直接数出企业动作。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 244 | 中国香料香精化妆品工业协会<br><sub>化妆品 · 网页</sub> | 化妆品行业运行与市场规模数据 | https://www.caffci.org/feeds/rb2ZxNbW |
| 245 | 美丽修行<br><sub>化妆品 · 网页 + App</sub> | 成分库与产品备案查询，做产品力与成分营销分析 | https://www.bevol.cn/bea/index.html |
| 246 | 新氧<br><sub>医美 · 网页 + App</sub> | 医美机构与项目价格，做终端价格战与渗透率观察 | https://www.soyoung.com/search/product?menu1_id=10007&cityId=0 |
| 247 | 中国畜牧业协会-宠物产业<br><sub>宠物 · 网页</sub> | 宠物行业白皮书与犬猫数量、食品市场规模 | https://www.caaa.cn/html/hd/hybg/ |
| 248 | 宠物行业白皮书（公开摘要）<br><sub>宠物 · 网页</sub> | 年度宠物消费结构，做宠物食品/医疗赛道测算 | https://www.petfairasia.com/czsq.html |
| 249 | 教育部-教育统计数据<br><sub>教育 · 网页</sub> | 在校生数、学校数与教育经费，做教育信息化与职教需求 | http://www.moe.gov.cn/jyb_sjzl/ |
| 250 | 教育部-校外培训监管<br><sub>教育 · 网页</sub> | 学科类培训机构白名单与政策，做教培合规边界 | http://www.moe.gov.cn/jyb_xwfb/s271/ |

### 9.16 造纸 · 包装 · 电池 · 自行车（轻工细分）

> 轻工细分行业的协会数据往往免费且更新稳定，是被卖方报告"二次加工"的原始出处。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 251 | 中国包装联合会<br><sub>包装 · 网页</sub> | 包装工业产值与细分品类数据 | http://www.cnppa.org/ |
| 252 | 中国电池工业协会<br><sub>电池 · 网页</sub> | 铅酸/锂电/钠电产量与出口数据 | http://www.chinabattery.org/channel2/1308/1308/1.html |
| 253 | 中国缝制机械协会<br><sub>轻工机械 · 网页</sub> | 缝制设备产销与出口，纺织资本开支的先行指标 | http://www.chinasewing.com/ |
| 254 | 中国塑料加工工业协会<br><sub>塑料 · 网页</sub> | 塑料制品产量与出口，改性塑料与管材需求 | https://www.cppia.com.cn/front/articleList/2 |
| 255 | 中国玩具和婴童用品协会<br><sub>玩具 · 网页</sub> | 玩具行业出口与内销数据，IP 衍生品链 | https://www.wjyt-china.org/report/exports |

---

---

<a name="c10"></a>

## 10 · 区域产业 · Regional · 100 条

> 收录范围：**省 / 市统计局与工信厅的月度数据、专业市场指数、园区与开发区**。
> 为什么值得单列：A 股大量公司的产能、订单、补贴都锁定在特定城市（苏州的生物医药、武汉的光电子、宜春的锂、包头的稀土、义乌的小商品），**地方数据往往比行业数据更早、更细**。

### 10.1 全国与跨区域对比

> 先有全国口径的"分母"，才能判断某个省市的数据是好还是差。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 1 | 国家发改委-地区经济<br><sub>区域政策 · 网页</sub> | 区域重大战略、城市群规划与地方经济形势分析 | https://www.ndrc.gov.cn/xwdt/tzgg/ |
| 2 | 工信部-各省工业增加值<br><sub>分省数据 · 网页</sub> | 分省工业与信息化运行数据，做区域制造业景气对比 | https://www.miit.gov.cn/gxsj/index.html |
| 3 | 财政部-地方财政收支<br><sub>地方财政 · 网页</sub> | 各省一般公共预算收入与政府性基金收入，城投与基建的关键约束 | https://www.mof.gov.cn/gkml/caizhengshuju/ |
| 4 | 中国人民银行-区域金融运行报告<br><sub>区域金融 · 网页 + PDF</sub> | 分地区社融、贷款与信贷投向的结构分析 | https://www.pbc.gov.cn/diaochatongjisi/116219/116319/index.html |
| 5 | 中国区域经济数据库（国家信息中心）<br><sub>区域经济 · 网页</sub> | 区域经济与产业的综合指标库 | https://www.sic.gov.cn/sic/93/552/zjsj/list/index_pc_1.html |
| 6 | 自然资源部-省级国土空间规划<br><sub>区域规划 · 网页</sub> | 各省国土空间规划与用地指标，判断产业用地供给 | https://www.mnr.gov.cn/sj/sjfw/ |
| 7 | 中国开发区网<br><sub>园区 · 网页</sub> | 国家级经开区/高新区名录与运行数据 | http://www.cadz.org.cn/ |
| 8 | 商务部-国家级经济技术开发区<br><sub>园区 · 网页</sub> | 经开区考核排名与进出口、利用外资数据 | https://www.mofcom.gov.cn/zwgk/index.html |
| 9 | 科技部-国家高新区<br><sub>园区 · 网页</sub> | 高新区评价与创新能力排名 | https://www.most.gov.cn/xxgk/xinxifenlei/fdzdgknr/kjtjbg/ |

### 10.2 长三角：江苏 · 苏州 · 浙江 · 上海 · 安徽

> 长三角是 A 股制造业密度最高的区域：苏州的电子与生物医药、无锡的集成电路、常州的锂电、宁波的石化与港口、合肥的"芯屏汽合"。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 10 | 江苏省统计局<br><sub>省级统计 · 网页</sub> | 江苏月度工业、投资、消费与分市数据，制造业大省的总量锚 | http://tj.jiangsu.gov.cn/col/col85666/index.html |
| 11 | 江苏省工信厅<br><sub>省级产业 · 网页</sub> | 江苏重点产业集群、专精特新与工业运行数据 | https://gxt.jiangsu.gov.cn/col/col6282/index.html |
| 12 | 苏州统计局<br><sub>市级统计 · 网页</sub> | 苏州规上工业、进出口与外资产值，电子/装备链的核心区域 | http://tjj.suzhou.gov.cn/sztjj/sjfbyjd/list.shtml |
| 13 | 苏州市工信局<br><sub>市级产业 · 网页</sub> | 苏州重点产业链（生物医药、纳米、光子）推进情况 | https://gxj.suzhou.gov.cn/szeic/zcfgs/lists.shtml |
| 14 | 苏州工业园区<br><sub>园区 · 网页</sub> | 园区经济运行、产业招商与企业名单，生物医药与半导体重镇 | https://www.sipac.gov.cn/szgyyq/sjkf/sjkf.shtml |
| 15 | 苏州生物医药产业园（BioBAY）<br><sub>园区 · 网页</sub> | 园内创新药企业管线与融资动态，创新药 BD 的"苏州线索" | https://www.biobay.com.cn/news/park |
| 16 | 常州市统计局<br><sub>市级统计 · 网页</sub> | 常州新能源之都的产销与投资数据（锂电、光伏、整车） | http://tjj.changzhou.gov.cn/class/OPOEMFCL |
| 17 | 南京市统计局<br><sub>市级统计 · 网页</sub> | 南京工业与软件业运行数据 | https://tjj.nanjing.gov.cn/tjxx/ |
| 18 | 南通市统计局<br><sub>市级统计 · 网页</sub> | 南通船舶海工与家纺产业数据 | https://tjj.nantong.gov.cn/ntstj/bmdt/content/ab5f9404-d795-40d3-8d56-f6130035e48d.html |
| 19 | 浙江省统计局<br><sub>省级统计 · 网页</sub> | 浙江民营经济、数字经济与出口数据 | http://tjj.zj.gov.cn/col/col1229129205/index.html |
| 20 | 浙江省经信厅<br><sub>省级产业 · 网页</sub> | 浙江"415X"先进制造业集群与专精特新数据 | https://jxt.zj.gov.cn/col/col1562839/index.html |
| 21 | 杭州市统计局<br><sub>市级统计 · 网页</sub> | 杭州数字经济核心产业增加值与平台经济数据 | https://tjj.hangzhou.gov.cn/col/col1229453592/index.html |
| 22 | 宁波市统计局<br><sub>市级统计 · 网页</sub> | 宁波石化、汽车零部件与外贸数据 | http://tjj.ningbo.gov.cn/col/col1229042838/index.html |
| 23 | 温州市统计局<br><sub>市级统计 · 网页</sub> | 温州电气、鞋服与民间投资数据 | https://wztjj.wenzhou.gov.cn/col/col1243853/art/2026/art_54c9f134338d46a09a3bacecacbac9eb.html |
| 24 | 绍兴市统计局<br><sub>市级统计 · 网页</sub> | 绍兴纺织、化工与集成电路（中芯集成）相关数据 | http://tjj.sx.gov.cn/col/col1229361945/index.html |
| 25 | 嘉兴市统计局<br><sub>市级统计 · 网页</sub> | 嘉兴化工新材料与光伏产业数据 | https://tjj.jiaxing.gov.cn/col/col1512299/art/2026/art_8869f8881ed544098e3793e5afe9d444.html |
| 26 | 上海市统计局<br><sub>省级统计 · 网页</sub> | 上海工业、金融业与外资数据，含战略性新兴产业产值 | https://tjj.sh.gov.cn/sjfb/index.html |
| 27 | 上海市经信委-工业经济数据统计<br><sub>省级产业 · 网页</sub> | 上海规上工业产值、工业投资、重点产业月度统计表；同站"产业地图"（map.sheitc.sh.gov.cn）看集成电路/生物医药/人工智能三大先导产业的空间分布 | https://app.sheitc.sh.gov.cn/shgyzyjjzb/index.htm |
| 28 | 安徽省统计局-数说安徽<br><sub>省级统计 · 网页</sub> | 安徽规上工业增加值、新能源汽车产量等可视化月度数据，"芯屏汽合"四条链的省级口径都在这里 | https://tjj.ah.gov.cn/ssah/index.html |
| 29 | 安徽省经信厅-信息公开目录<br><sub>省级产业 · 网页</sub> | 十大新兴产业行动方案、产业政策与公示原文（产量与增速以省统计局月度发布为准，见上条） | https://jx.ah.gov.cn/public/column/6991?type=4&action=list&nav=3 |

### 10.3 珠三角：广东 · 深圳 · 东莞 · 佛山 · 广州

> 珠三角看三件事：出口（消费电子）、制造业投资（设备与厂房）、以及"小巨人"密度（细分龙头）。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 30 | 广东省统计局<br><sub>省级统计 · 网页</sub> | 广东规上工业、进出口与分市数据，外贸第一大省 | http://stats.gd.gov.cn/tjsj186/index.html |
| 31 | 广东省工信厅<br><sub>省级产业 · 网页</sub> | 广东 20 个战略性产业集群运行数据 | https://gdii.gd.gov.cn/tpxw987/index.html |
| 32 | 深圳市统计局<br><sub>市级统计 · 网页</sub> | 深圳规上工业、进出口与"20+8"产业集群数据 | https://tjj.sz.gov.cn/zwgk/zfxxgkml/zcfgjzcjd/tjflfggz/content/post_10693677.html |
| 33 | 深圳市工信局<br><sub>市级产业 · 网页</sub> | 深圳工业与信息化运行、专精特新名单 | http://gxj.sz.gov.cn/xxgk/xxgkml/tjsj/sjfb |
| 34 | 广州市统计局<br><sub>市级统计 · 网页</sub> | 广州汽车、电子与商贸业数据 | http://tjj.gz.gov.cn/stats_newtjyw/sjfb/index.html |
| 35 | 东莞市统计局<br><sub>市级统计 · 网页</sub> | 东莞电子制造与外贸数据，消费电子链的风向标 | http://tjj.dg.gov.cn/sjfb/index.html |
| 36 | 珠海市统计局<br><sub>市级统计 · 网页</sub> | 珠海集成电路与海工装备数据 | https://tjj.zhuhai.gov.cn/tjsj/zhgl/index.html |
| 37 | 福建省统计局<br><sub>省级统计 · 网页</sub> | 福建民营经济、锂电与纺织服装数据 | http://tjj.fujian.gov.cn/xxgk/tjxx/ |
| 38 | 福建省工信厅<br><sub>省级产业 · 网页</sub> | 福建石化、锂电新能源与纺织鞋服产业运行 | https://gxt.fujian.gov.cn/zwgk/ |
| 39 | 厦门市统计局<br><sub>市级统计 · 网页</sub> | 厦门电子与航运物流数据 | http://tjj.xm.gov.cn/tjzl/ |
| 40 | 泉州市统计局<br><sub>市级统计 · 网页</sub> | 泉州鞋服、建材与食品产业数据 | http://tjj.quanzhou.gov.cn/tjzl/tjgb/ |
| 41 | 海南省统计局<br><sub>省级统计 · 网页</sub> | 海南离岛免税、旅游与自贸港政策相关数据 | http://stats.hainan.gov.cn/tjsu/ |

### 10.4 京津冀 · 山东 · 东北

> 京津冀看政策与央企，山东看化工与家电，东北看装备与农业。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 42 | 北京市统计局<br><sub>省级统计 · 网页</sub> | 北京数字经济、金融业与科技服务业数据 | https://tjj.beijing.gov.cn/tjsj_31433/ |
| 43 | 北京市经信局<br><sub>省级产业 · 网页</sub> | 北京高精尖产业与专精特新名单 | https://jxj.beijing.gov.cn/jxsj/ztsjk/ |
| 44 | 天津市统计局<br><sub>省级统计 · 网页</sub> | 天津工业与港口经济数据 | https://stats.tj.gov.cn/tjsj_52032/ |
| 45 | 河北省统计局<br><sub>省级统计 · 网页</sub> | 河北钢铁、化工与雄安相关投资数据 | http://tjj.hebei.gov.cn/hbstjj/sj/tjgb |
| 46 | 雄安新区<br><sub>区域规划 · 网页</sub> | 雄安建设进度与重点项目清单 | https://www.xiongan.gov.cn/zwgk/zfxxgk/zfxxgkzn/index.html |
| 47 | 山东省统计局<br><sub>省级统计 · 网页</sub> | 山东化工、装备与农业数据，传统工业大省 | http://tjj.shandong.gov.cn/art/2017/9/6/art_6160_411569.html |
| 48 | 山东省工信厅<br><sub>省级产业 · 网页</sub> | 山东"十强产业"运行与化工园区整治信息 | http://gxt.shandong.gov.cn/col/col15165/index.html |
| 49 | 济南市统计局<br><sub>市级统计 · 网页</sub> | 济南信息技术与生物医药数据 | https://jntj.jinan.gov.cn/col/col18279/art/2026/art_92f12c318b0217b58838a27322ece0d7.html |
| 50 | 辽宁省统计局<br><sub>省级统计 · 网页</sub> | 辽宁装备制造与冶金数据 | http://tjj.ln.gov.cn/tjj/tjsj/index.shtml |
| 51 | 吉林省统计局<br><sub>省级统计 · 网页</sub> | 吉林汽车（一汽）与农业数据 | http://tjj.jl.gov.cn/tjsj/ |
| 52 | 黑龙江省统计局<br><sub>省级统计 · 网页</sub> | 黑龙江粮食产量与能源数据 | https://tjj.hlj.gov.cn/tjj/c106777/common_zfxxgk.shtml?tab=tjxx |
| 53 | 山西省统计局<br><sub>省级统计 · 网页</sub> | 山西煤炭产量、价格与转型投资数据 | http://tjj.shanxi.gov.cn/sxsj-show/month/month |

### 10.5 中部：湖北 · 湖南 · 河南 · 江西

> 湖北的光电子与生物医药、湖南的工程机械与消费电子、河南的食品与装备、江西的铜与锂电，都在本地统计里能查到比全国口径更细的数。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 54 | 湖北省统计局<br><sub>省级统计 · 网页</sub> | 湖北光电子信息、汽车与生物医药产业运行数据 | http://tjj.hubei.gov.cn/tjsj/ |
| 55 | 湖北省经信厅<br><sub>省级产业 · 网页</sub> | 湖北五大优势产业（光芯屏端网、汽车、大健康等）推进数据 | http://jxt.hubei.gov.cn/sjkf/ |
| 56 | 武汉市统计局<br><sub>市级统计 · 网页</sub> | 武汉光电子信息与汽车产业数据，"光谷"口径 | http://tjj.wuhan.gov.cn/tjfw/tjgb/ |
| 57 | 武汉东湖新技术开发区（光谷）<br><sub>园区 · 网页</sub> | 光谷光电子信息产业集群动态与重点企业名单 | https://www.wehdz.gov.cn/2022/ztzl_75799/jrggdzzz_75802/ |
| 58 | 湖南省统计局<br><sub>省级统计 · 网页</sub> | 湖南工程机械、轨道交通与消费电子数据 | http://tjj.hunan.gov.cn/hntj/tjfx/tjgb/index.html |
| 59 | 湖南省工信厅<br><sub>省级产业 · 网页</sub> | 湖南"4+6"产业集群与工程机械运行数据 | http://gxt.hunan.gov.cn/gxt/xxgk_71033/index.html |
| 60 | 长沙市统计局<br><sub>市级统计 · 网页</sub> | 长沙工程机械与电子信息数据 | http://tjj.changsha.gov.cn/tjxx/tjsj/ |
| 61 | 河南省统计局<br><sub>省级统计 · 网页</sub> | 河南食品加工、装备制造与外贸数据 | https://tjj.henan.gov.cn/tjfw/zxfb/sjfbs/ |
| 62 | 河南省工信厅<br><sub>省级产业 · 网页</sub> | 河南七大先进制造业集群运行数据 | https://gxt.henan.gov.cn/zwdt/ |
| 63 | 郑州市统计局<br><sub>市级统计 · 网页</sub> | 郑州电子信息（富士康链）与汽车数据 | https://tjj.zhengzhou.gov.cn/tjsj/index.jhtml |
| 64 | 郑州航空港经济综合实验区<br><sub>园区 · 网页</sub> | 航空港区手机产量与进出口数据 | https://www.zzhkgq.gov.cn/2025/06-26/3529980.html |
| 65 | 江西省统计局<br><sub>省级统计 · 网页</sub> | 江西铜产业、锂电与电子信息数据 | http://tjj.jiangxi.gov.cn/jxstjj/col/col38773/index.html |
| 66 | 江西省工信厅<br><sub>省级产业 · 网页</sub> | 江西"1269"行动计划与锂电新能源产业数据 | http://gxt.jiangxi.gov.cn/jxsgyhxxht/xwdt/index.html |
| 67 | 南昌市统计局<br><sub>市级统计 · 网页</sub> | 南昌电子信息与航空制造数据 | http://tjj.nc.gov.cn/ncstjj/tjgb/nav_list.shtml |

### 10.6 西部与西南：四川 · 重庆 · 陕西 · 云贵 · 西北

> 西部的数据价值集中在"资源+算力"：锂、稀土、绿电、数据中心，以及成都/重庆的电子制造。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 68 | 四川省统计局<br><sub>省级统计 · 网页</sub> | 四川电子信息、白酒与清洁能源数据 | http://tjj.sc.gov.cn/scstjj/c112124/sjcx.shtml |
| 69 | 四川省经信厅<br><sub>省级产业 · 网页</sub> | 四川六大优势产业与晶硅光伏、锂电材料数据 | https://jxt.sc.gov.cn/scjxt/sjfw/sjfw2025.shtml |
| 70 | 重庆市统计局<br><sub>省级统计 · 网页</sub> | 重庆汽车、电子与笔电产量数据 | http://tjj.cq.gov.cn/zwgk_233/fdzdgknr/tjxx/ |
| 71 | 陕西省统计局<br><sub>省级统计 · 网页</sub> | 陕西能源化工、光伏与半导体数据 | https://tjj.shaanxi.gov.cn/tjsj/ |
| 72 | 西安市统计局<br><sub>市级统计 · 网页</sub> | 西安半导体、航空航天与新能源数据 | http://tjj.xa.gov.cn/zmhd/sjtj/1.html |
| 73 | 广西壮族自治区统计局<br><sub>省级统计 · 网页</sub> | 广西铝业、糖业与东盟贸易数据 | http://tjj.gxzf.gov.cn/tjsj/tjgb/ |
| 74 | 新疆维吾尔自治区统计局<br><sub>省级统计 · 网页</sub> | 新疆煤炭、棉花与多晶硅产能数据 | https://tjj.xinjiang.gov.cn/tjj/tjfw/list_tjfw.shtml |
| 75 | 西藏自治区统计局<br><sub>省级统计 · 网页</sub> | 西藏矿产（铜/锂）与旅游数据 | https://tjj.xizang.gov.cn/xxgk/tjxx/tjsj/ |
| 76 | 攀枝花市统计局<br><sub>市级统计 · 网页</sub> | 攀枝花钒钛磁铁矿与钒电池产业数据 | http://tjj.panzhihua.gov.cn/index.shtml |
| 77 | 榆林市统计局<br><sub>市级统计 · 网页</sub> | 榆林煤炭与煤化工数据，能源价格的地方样本 | http://tjj.yl.gov.cn/xwdt/tjfx/ |
| 78 | 包头市统计局<br><sub>市级统计 · 网页</sub> | 包头稀土与钢铁产业数据，稀土链核心城市 | https://tjj.baotou.gov.cn/tjxx/ |
| 79 | 鄂尔多斯市统计局<br><sub>市级统计 · 网页</sub> | 鄂尔多斯煤炭、煤化工与新能源数据 | http://tjj.ordos.gov.cn/dhtjsj/tjgb_78354/ |

### 10.7 专业市场指数与地方特色产业

> 这一组是本册最"小众但有效"的部分：由义乌、柯桥、余姚等专业市场每日采集的成交价格指数，很多付费资讯商其实在二次引用它们。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 80 | 义乌小商品指数<br><sub>专业市场指数 · 网页</sub> | 小商品价格、景气与订单指数，出口型轻工与消费的先行指标 | https://www.ywindex.com/about |
| 81 | 永康五金指数<br><sub>专业市场指数 · 网页</sub> | 五金制品价格与外贸景气，小家电与工具链的出口温度 | https://www.ykindex.com/indexes |
| 82 | 丹阳眼镜指数<br><sub>专业市场指数 · 网页</sub> | 眼镜镜片价格指数，视光产业链的地方口径 | http://www.dyoptics.com/ |
| 83 | 临沂商城指数<br><sub>专业市场指数 · 网页</sub> | 临沂批发市场商品价格与景气指数，北方商贸物流样本 | http://www.linshang.com.cn/ |
| 84 | 寿光蔬菜价格指数<br><sub>专业市场指数 · 网页</sub> | 蔬菜批发价格指数，农业与 CPI 食品项的微观样本 | http://www.sgvegetable.com/ |
| 85 | 康美中药网-中药材价格指数<br><sub>专业市场指数 · 网页</sub> | 中药材大宗品种价格指数，中药股成本端的日频数据 | https://www.kmzyw.com.cn/jiage/today_price.html |
| 86 | 中国稀土产品交易所（包头）<br><sub>要素市场 · 网页</sub> | 稀土产品挂牌与成交价格，稀土定价的市场化参考 | https://www.reht.com/index/newscenter.do?TYPE_CODE=020204 |
| 87 | 中国（舟山）大宗商品交易中心<br><sub>要素市场 · 网页</sub> | 油品、煤炭等大宗商品挂牌与成交信息 | http://www.zzbce.com/ |
| 88 | 中国（上海）石油天然气交易中心<br><sub>要素市场 · 网页</sub> | LNG/管道气挂牌成交价格，燃气与城燃成本参考 | https://www.shpgx.com/html/hyzq/ |
| 89 | 广州碳排放权交易所<br><sub>要素市场 · 网页</sub> | 碳配额成交价格与成交量，做碳成本与 CCER 逻辑 | https://www.cnemission.com/xwzx/jyzxgg/ |
| 90 | 湖北碳排放权交易中心<br><sub>要素市场 · 网页</sub> | 中部碳市场试点价格，全国碳市场的地方参照 | http://www.hbets.cn/list_1.html |
| 91 | 中国水权交易所<br><sub>要素市场 · 网页</sub> | 水权交易与水价改革信息，公用事业定价线索 | https://www.cwex.org.cn/publiccms/webfile/difang/index.html |

### 10.8 园区、开发区与产业集群

> 园区的产值、企业与项目清单，是"这家公司到底在不在这个产业链上"的最直接证据。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 92 | 上海张江科学城<br><sub>园区 · 网页</sub> | 张江生物医药与集成电路企业名录与产业数据 | https://www.zjpark.com/ |
| 93 | 无锡高新区<br><sub>园区 · 网页</sub> | 无锡高新区集成电路与物联网产业数据 | http://www.wnd.gov.cn/ztzl/sjkf/index.shtml |
| 94 | 杭州高新区（滨江）<br><sub>园区 · 网页</sub> | 滨江数字经济与安防、集成电路产业动态 | https://www.hhtz.gov.cn/col/col1487003/index.html |
| 95 | 广州开发区（黄埔区）<br><sub>园区 · 网页</sub> | 广州开发区生物医药与新型显示产业数据 | https://www.gdd.gov.cn/xwzx/index.html |
| 96 | 天津滨海新区<br><sub>园区 · 网页</sub> | 滨海新区石化、航空航天与融资租赁数据 | https://www.tjbh.gov.cn/channels/11814.html |
| 97 | 青岛西海岸新区<br><sub>园区 · 网页</sub> | 西海岸新区港口、家电与化工产业数据 | https://www.xihaian.gov.cn/ywdt/ |
| 98 | 南京江北新区<br><sub>园区 · 网页</sub> | 江北新区集成电路与生物医药产业动态 | https://njna.nanjing.gov.cn/xwzx/bmdt/ |
| 99 | 昆山经济技术开发区<br><sub>园区 · 网页</sub> | 昆山电子信息与外贸数据，笔电产业链核心区 | https://www.ks.gov.cn/kss/xwdt/xwdt.shtml |
| 100 | 海南自由贸易港<br><sub>园区 · 网页</sub> | 自贸港政策、零关税清单与离岛免税数据 | https://www.hnftp.gov.cn/zczdtx/hxzc/ |

<a name="c11"></a>

## 11 · 炒股雷达 · Trader radar · 84 条

> 收录范围：**每天开盘前到收盘后真正会翻的那批页面**——解禁与增减持、业绩预告与预约披露、互动易与问询函、龙虎榜与两融、股吧与搜索热度、股指期货持仓与期权 PCR、财经日历与新股日历。
> 与 03 的分工：03 收"题材与产业链"，本册收"**交易行为与事件时间表**"。

### 11.1 交易日历与事件日历

> 一个页面把"哪天休市、哪天解禁、哪天开股东大会"看完，能省掉大量临场翻找。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 1 | 上交所-交易日历（休市安排）<br><sub>交易日历 · 网页</sub> | 官方休市安排与年度交易日，做定时任务与回测日历的基准 | http://www.sse.com.cn/disclosure/dealinstruc/closed/ |
| 2 | 东财-财经日历<br><sub>事件日历 · 网页</sub> | 宏观数据发布、财报披露、股东大会与解禁的聚合日历 | https://data.eastmoney.com/cjrl/ |
| 3 | 东财-新股日历<br><sub>事件日历 · 网页</sub> | 申购、缴款、上市日期一屏看完，打新必看 | https://data.eastmoney.com/xg/xg/ |
| 4 | 东财-解禁日历<br><sub>事件日历 · 网页</sub> | 按日期看限售股解禁规模与股东名单，做解禁前的风险规避 | https://data.eastmoney.com/dxf/ |
| 5 | 东财-分红送配<br><sub>事件日历 · 网页</sub> | 股权登记日、除权除息日与分红方案，做高股息策略的落地 | https://data.eastmoney.com/yjfp/ |
| 6 | 同花顺-财经日历<br><sub>事件日历 · 网页</sub> | 宏观/行业事件日历，与东财口径互补 | http://data.10jqka.com.cn/financial/ |
| 7 | 东财-股东大会<br><sub>事件日历 · 网页</sub> | 股东大会召开日期与议案，重组/激励类事件的前置节点 | https://data.eastmoney.com/gddh/ |
| 8 | 东财-期货交易日历与交割<br><sub>事件日历 · 网页</sub> | 期货最后交易日与交割日，做基差与展期安排 | https://data.eastmoney.com/ifdata/ |

### 11.2 财报与业绩披露节奏

> 业绩预告的"披露时间"本身就是信息：越早披露的往往越好。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 9 | 东财-业绩预告<br><sub>业绩披露 · 网页</sub> | 预增/预减/扭亏名单与幅度，做超预期筛选的第一张表 | https://data.eastmoney.com/bbsj/yjyg.html |
| 10 | 东财-业绩快报<br><sub>业绩披露 · 网页</sub> | 未出正式财报前的营收与净利快报，比预告更准 | https://data.eastmoney.com/bbsj/yjkb.html |
| 11 | 东财-业绩报表<br><sub>业绩披露 · 网页</sub> | 已披露财报的关键指标汇总，按增速/毛利率排序 | https://data.eastmoney.com/bbsj/yjbb.html |
| 12 | 东财-财报数据总入口<br><sub>业绩披露 · 网页</sub> | 预告/快报/报表/预约四张表的导航页 | https://data.eastmoney.com/bbsj/ |
| 13 | 上交所-定期报告预约披露<br><sub>业绩披露 · 网页</sub> | 沪市公司定期报告预约时间表（官方） | http://www.sse.com.cn/disclosure/listedinfo/periodic/ |
| 14 | 深交所-定期报告预约<br><sub>业绩披露 · 网页</sub> | 深市公司定期报告预约与披露进度（官方） | https://www.szse.cn/disclosure/listed/notice/index.html |
| 15 | 巨潮资讯-公告检索<br><sub>公告 · 网页</sub> | 证监会指定披露平台的公告全文检索，做原文核对 | http://www.cninfo.com.cn/new/commonUrl?url=disclosure/list/notice |
| 16 | 东财-财务分析（F10）<br><sub>财报 · 网页</sub> | 单只个股的三表与同比环比，替换 code 即可批量取 | https://emweb.securities.eastmoney.com/PC_HSF10/NewFinanceAnalysis/Index?type=web&code=SH600519 |
| 17 | 东财-财报可视化（数据图解）<br><sub>财报 · 网页</sub> | 营收/利润/现金流的趋势图，适合快速判断质量 | https://data.eastmoney.com/bbsj/yjbb/600519.html |
| 18 | 同花顺-业绩预告<br><sub>业绩披露 · 网页</sub> | 同花顺口径的业绩预告与预披露节奏，与东财互校 | http://data.10jqka.com.cn/financial/yjyg/ |

### 11.3 股东行为与筹码结构

> 增减持、回购、质押、解禁、机构持仓，这五件事合起来就是"谁在买、谁在卖、谁被套"。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 19 | 东财-股东增减持<br><sub>股东行为 · 网页</sub> | 重要股东与高管增减持明细与进度，做"产业资本态度"判断 | https://data.eastmoney.com/executive/gdzjc.html |
| 20 | 东财-高管持股变动<br><sub>股东行为 · 网页</sub> | 董监高持股变化与薪酬，做治理与激励观察 | https://data.eastmoney.com/executive/ |
| 21 | 东财-股票回购<br><sub>股东行为 · 网页</sub> | 回购预案、实施进度与金额，回购注销才是真利好 | https://data.eastmoney.com/gphg/ |
| 22 | 东财-股权质押<br><sub>筹码风险 · 网页</sub> | 质押比例与质押率，高质押是暴雷的高发区 | https://data.eastmoney.com/gpzy/ |
| 23 | 东财-限售解禁<br><sub>筹码 · 网页</sub> | 解禁批次、解禁市值与股东类型，定增解禁压力最直接 | https://data.eastmoney.com/dxf/ |
| 24 | 东财-机构持仓（主力持仓）<br><sub>筹码 · 网页</sub> | 基金/社保/QFII/保险的持仓与变动，做机构拥挤度 | https://data.eastmoney.com/zlsj/ |
| 25 | 东财-基金持仓明细（按报告期）<br><sub>筹码 · 网页</sub> | 按季度看基金重仓股与增减仓，替换日期即可回溯 | https://data.eastmoney.com/zlsj/2025-06-30-1-2.html |
| 26 | 东财-定向增发<br><sub>再融资 · 网页</sub> | 定增预案、发行价与认购方，做折价与解禁套利 | https://data.eastmoney.com/other/gkzf.html |
| 27 | 巨潮资讯-权益变动报告<br><sub>股东行为 · 网页</sub> | 举牌与权益变动公告原文，确认"谁真的举牌了" | http://www.cninfo.com.cn/new/index |

### 11.4 打新 · 可转债 · 基金发行

> 低风险套利的三件套：新股、可转债、ETF 申赎。这三块的数据都能免费拿到明细。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 28 | 东财-新股申购<br><sub>打新 · 网页</sub> | 发行价、市盈率、申购上限与中签率，打新收益率测算的底表 | https://data.eastmoney.com/xg/xg/default.html |
| 29 | 东财-新股申购与中签<br><sub>打新 · 网页</sub> | 中签号与缴款提示，实操层页面 | https://data.eastmoney.com/xg/xg/ |
| 30 | 集思录-新股申购<br><sub>打新 · 网页</sub> | 打新收益率与申购建议的社区化整理，适合快速看"值不值得打" | https://www.jisilu.cn/data/new_stock/ |
| 31 | 集思录-可转债<br><sub>可转债 · 网页</sub> | 全市场转债的转股溢价率、纯债溢价率、双低排序，转债策略核心表 | https://www.jisilu.cn/data/cbnew/ |
| 32 | 集思录-套利数据总入口<br><sub>套利 · 网页</sub> | 转债、打新、分级、封闭基金折价的合集 | https://www.jisilu.cn/data/ |
| 33 | 东财-可转债<br><sub>可转债 · 网页</sub> | 转债行情、转股价值与强赎提示，与集思录交叉校验 | https://data.eastmoney.com/kzz/ |
| 34 | 东财-可转债申购<br><sub>可转债 · 网页</sub> | 新债申购与上市首日表现，做转债打新收益统计 | https://data.eastmoney.com/kzz/default.html |
| 35 | 天天基金-新发行基金一览<br><sub>基金发行 · 网页</sub> | 正在发行/新成立基金的档期、募集规模与类型，做增量资金与风格偏好 | https://fund.eastmoney.com/data/xinfund.html |
| 36 | 天天基金-基金排行<br><sub>基金 · 网页</sub> | 按类型/期限排序的基金业绩榜，做风格轮动验证 | https://fund.eastmoney.com/data/fundranking.html |
| 37 | 东财-ETF 行情中心<br><sub>ETF · 网页</sub> | 全部 ETF 的涨跌、溢价率与成交额，做场内配置 | https://quote.eastmoney.com/center/gridlist.html#fund_etf |
| 38 | 上交所-ETF 申购赎回清单<br><sub>ETF · 网页 + 文件</sub> | 每日申赎清单（PCF 文件），做一二级套利与成分跟踪 | http://www.sse.com.cn/disclosure/fund/etf/ |
| 39 | 东财-基金公司规模榜<br><sub>基金 · 网页</sub> | 基金公司管理规模与非货规模排名，做渠道与产品力对比 | https://fund.eastmoney.com/company/default.html |

### 11.5 风险 · 监管 · 诉讼

> 排雷比选股更重要：立案、问询、处罚、被执行，任何一条都能让持仓归零。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 40 | 证监会-行政处罚决定<br><sub>监管 · 网页</sub> | 行政处罚与市场禁入的官方公示，做合规风险排查 | http://www.csrc.gov.cn/csrc/c101971/zfxxgk_zfxxgkml.shtml |
| 41 | 证监会-立案调查与监管措施<br><sub>监管 · 网页</sub> | 立案告知与监管函，黑天鹅的第一时间来源 | https://www.csrc.gov.cn/csrc/tjsj/index.shtml |
| 42 | 上交所-纪律处分与监管措施<br><sub>监管 · 网页</sub> | 沪市公司纪律处分、通报批评与公开谴责 | http://www.sse.com.cn/disclosure/credibility/supervision/measures/ |
| 43 | 深交所-纪律处分<br><sub>监管 · 网页</sub> | 深市公司处分与监管函 | https://www.szse.cn/disclosure/supervision/measure/index.html |
| 44 | 中国裁判文书网<br><sub>诉讼 · 网页（免费注册）</sub> | 涉诉判决全文检索，做重大诉讼与担保风险核实 | https://wenshu.court.gov.cn/website/wenshu/181217BMTKHNT2W0/index.html |
| 45 | 全国法院被执行人信息查询<br><sub>诉讼 · 网页</sub> | 被执行与失信信息，做资金链与信用风险排查 | http://zxgk.court.gov.cn/zhzxgk/ |
| 46 | 东财-公告全文检索<br><sub>公告 · 网页</sub> | 按公司/关键词检索公告，做问询函、诉讼、担保的快速定位 | https://data.eastmoney.com/notices/ |
| 47 | 东财-风险警示板<br><sub>风险 · 网页</sub> | ST/*ST 名单与涨跌幅限制，做退市风险规避 | https://quote.eastmoney.com/center/gridlist.html#st_board |
| 48 | 东财-停复牌<br><sub>风险 · 网页</sub> | 停牌原因与复牌时间，做流动性风险预判 | https://data.eastmoney.com/tfpxx/ |
| 49 | 东财-商誉减值<br><sub>风险 · 网页</sub> | 商誉规模与减值计提，并购后遗症的量化 | https://data.eastmoney.com/sy/ |

### 11.6 资金、杠杆与衍生品情绪

> 这一组是"市场温度"的量化代理：基差、持仓、PCR、两融、ETF 申赎，比任何主观描述都可靠。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 50 | 中金所-股指期货持仓排名<br><sub>衍生品 · 网页</sub> | 前 20 席位多空持仓与增减，做机构对冲与情绪方向 | http://www.cffex.com.cn/ccpm/ |
| 51 | 中金所-成交持仓快报<br><sub>衍生品 · 网页 + 文件</sub> | IF/IC/IM/IH 与国债期货的成交持仓日报 | http://www.cffex.com.cn/ccpm/ |
| 52 | 上交所-期权每日行情<br><sub>期权 · 网页</sub> | 50ETF/300ETF 期权 T 型报价与隐含波动率，做 PCR 与波动率 | http://www.sse.com.cn/assortment/options/price/ |
| 53 | 深交所-ETF 期权行情<br><sub>期权 · 网页</sub> | 创业板 ETF 期权合约与持仓 | http://www.szse.cn/option/ |
| 54 | 东财-股指期货行情<br><sub>衍生品 · 网页</sub> | 期指主力合约与基差（含升贴水），做对冲成本与情绪 | https://quote.eastmoney.com/center/gridlist.html#futures_qqzs |
| 55 | 中国结算-投资者统计月报<br><sub>资金 · 网页 + PDF</sub> | 新增投资者数量与持仓结构，做增量资金与散户情绪 | https://www.chinaclear.cn/zdjs/zqsfw/about_blist.shtml |
| 56 | 东财-沪深港通持股（每日）<br><sub>资金 · 网页</sub> | 北向持股比例与变动（盘后披露），做外资流向跟踪 | https://data.eastmoney.com/hsgtcg/ |

### 11.7 热度、搜索与社区情绪

> 热度类数据只做"异常检测"：平静时没人看，突然放量才是信号。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 57 | 东财-股吧人气榜<br><sub>社区热度 · 网页</sub> | 个股人气排名与关注度变化，散户情绪的日频代理 | https://guba.eastmoney.com/rank/ |
| 58 | 百度指数<br><sub>搜索热度 · 网页（免费注册）</sub> | 关键词搜索指数与地域分布，做题材"出圈程度"与 C 端公司热度 | https://index.baidu.com/v2/main/index.html |
| 59 | 微博热搜榜<br><sub>社交热度 · 网页</sub> | 实时热搜词与热度值，做情绪事件的分钟级捕捉 | https://s.weibo.com/top/summary |
| 60 | 百度热搜榜<br><sub>社交热度 · 网页</sub> | 全网热搜聚合，做事件驱动的题材映射 | https://top.baidu.com/board?tab=realtime |
| 61 | 抖音热榜<br><sub>社交热度 · 网页</sub> | 短视频热点，做消费与文娱题材的传播速度 | https://www.douyin.com/hot |
| 62 | B 站排行榜<br><sub>社交热度 · 网页</sub> | 二次元与游戏内容热度，做游戏/动漫 IP 的早期信号 | https://www.bilibili.com/ranking |
| 63 | 新榜<br><sub>内容数据 · 网页（部分免费）</sub> | 公众号/视频号/抖音账号排行与内容数据 | https://www.newrank.cn/rankmore?l=sq_main-t_bd |
| 64 | 清博智能<br><sub>舆情 · 网页（部分免费）</sub> | 舆情监测与指数，做负面事件传播量评估 | https://www.gsdata.cn/news |
| 65 | 知微数据<br><sub>舆情 · 网页</sub> | 热点事件传播路径与影响力分析 | https://www.zhiweidata.com/ |
| 66 | 微热点<br><sub>舆情 · 网页</sub> | 全网热点与舆情指数 | https://www.wrd.cn/home.shtml |
| 67 | 淘股吧-实盘与复盘<br><sub>社区热度 · 网页</sub> | 短线选手实盘与复盘帖，情绪周期的一手体感 | https://www.tgb.cn/bbs/ |

### 11.8 机构观点、研报与财经媒体

> 研报的价值不在结论，而在"一致预期的位置"——预期太低时上调才有效。

| # | 资源（分类 · 获取方式） | 核心特点/适用场景 | 链接 |
| --- | --- | --- | --- |
| 68 | 东财-研报中心<br><sub>研报 · 网页</sub> | 个股/行业/策略研报的免费聚合，可按评级与机构筛选 | https://data.eastmoney.com/report/ |
| 69 | 东财-盈利预测<br><sub>一致预期 · 网页</sub> | 机构对 EPS/净利的预测与评级分布，做预期差测算 | https://data.eastmoney.com/report/profitforecast.html |
| 70 | 东财-行业研报<br><sub>研报 · 网页</sub> | 按行业看卖方最新观点与个股推荐 | https://data.eastmoney.com/report/industry.html |
| 71 | 财联社-电报<br><sub>快讯 · 网页 + 非官方 API</sub> | 7×24 快讯，带精确时间戳，做"消息→价格"对齐 | https://www.cls.cn/telegraph |
| 72 | 华尔街见闻<br><sub>快讯 · 网页</sub> | 宏观与市场快讯，海外事件的中文同步较快 | https://wallstreetcn.com/live/global |
| 73 | 格隆汇<br><sub>财经媒体 · 网页</sub> | 港股与 A 股深度内容，做跨市场叙事 | https://www.gelonghui.com/live/ |
| 74 | 智通财经<br><sub>财经媒体 · 网页</sub> | 港股与美股快讯，做隔夜映射 | https://www.zhitongcaijing.com/content/recommend.html |
| 75 | 证券时报<br><sub>财经媒体 · 网页</sub> | 官方媒体口径的监管与市场新闻 | https://www.stcn.com/article/list/kx.html |
| 76 | 中国证券报<br><sub>财经媒体 · 网页</sub> | 政策解读与市场评论，机构引用率高 | https://www.cs.com.cn/yh/04/2026/12/11/detail_2026121110058339.html |
| 77 | 上海证券报<br><sub>财经媒体 · 网页</sub> | 交易所与监管动态的一手报道 | https://www.cnstock.com/ |
| 78 | 第一财经<br><sub>财经媒体 · 网页</sub> | 公司与产业深度，适合做基本面补充 | https://www.yicai.com/news/ |
| 79 | 每日经济新闻<br><sub>财经媒体 · 网页</sub> | 公司与行业快讯，覆盖中小企业较广 | https://www.nbd.com.cn/columns/3/ |
| 80 | 21 世纪经济报道<br><sub>财经媒体 · 网页</sub> | 产业与政策深度，区域经济报道质量高 | http://www.21jingji.com/2024/4-11/zMMDE0MTFfMTYyNzgzMw.html |
| 81 | 经济观察报<br><sub>财经媒体 · 网页</sub> | 宏观与产业评论，做中长期判断 | https://www.eeo.com.cn/jg/tuijian/zhengcejiedu/ |
| 82 | 界面新闻<br><sub>财经媒体 · 网页</sub> | 公司与消费产业报道 | https://www.jiemian.com/lists/154.html |
| 83 | 财新网<br><sub>财经媒体 · 网页（部分付费）</sub> | 金融监管与深度调查（部分付费） | http://www.caixin.com/announcement/ |
| 84 | 新浪财经<br><sub>财经媒体 · 网页</sub> | 行情+新闻+研报的综合入口 | https://finance.sina.com.cn/stock/ |

---

---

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
