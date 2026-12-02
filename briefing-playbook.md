# 每日简报生成手册（Daily Briefing Playbook）

> 本手册写给任何新的 agent。读完全文即可独立完成「订阅 + HN + Polymarket 融合简报」的生成与发布。它总结了用户明确提出的偏好与踩过的坑，**优先级高于一般直觉**；用户贴出本手册且未指定其他任务时，即为执行本手册。
> **简报正文绝不出现 miniflux EntryID**：任何形如 `（306681）` 的 6 位纯数字括注都要删掉。id 只在本地核对与草稿里用，落盘 HTML 里一个都不许留。

---

## 0. 任务概述

用户每天会要求：「总结我订阅最近两天的消息，结合 HN 简报，生成一份简报 HTML 以便发布。」

- **三个数据源**：订阅聚合 + Hacker News + Polymarket，按主题彻底融合（§4.2），不做来源分节。
- **交付物**：自包含、可直接发布的 HTML（内联 CSS，无外部依赖），`briefing-playbook/briefing-YYYY-MM-DD.html`。
- **发布**：推送到服务器 b 的 `~/base/NGPM/data/briefing/`，远端 `index.html` 软链始终指向最新一篇（§8.1）。
- **一次操作**：数据获取 → 写作 → 标记已读 → 质量检查 → 发布校验 → 经验沉淀（§8.2）中间不请求确认；只有抓取/推送失败才停下报告。

---

## 1. 环境准备

三个技能是唯一入口，位于项目级 `.agents/skills/`（`/root/pi-playbook/.agents/skills/`，只在项目目录内运行时加载）：

```bash
export PATH="/root/pi-playbook/.agents/skills/miniflux/bin:$PATH"
export PATH="/root/pi-playbook/.agents/skills/hn-briefing/bin:$PATH"
export PATH="/root/pi-playbook/.agents/skills/polymarket/bin:$PATH"

miniflux healthcheck                  # 应输出 healthy
miniflux me                           # 当前用户
polymarket events --open --limit 1    # 应输出 {count, events}
```

- 首次执行前**先读三个 SKILL.md**（polymarket 详细字段见其 `references/usage.md`）。所有命令输出 JSON 到 stdout。
- **项目信任**：项目技能只在项目被信任后被加载（非交互 `-p` 默认不信任）。`run-briefing.sh` 用 `--no-skills --skill <绝对路径>` 显式加载三个技能，**不受门控影响**。

---

## 2. 数据获取

### 2.1 订阅数据（miniflux）

```bash
# 最近两天，必须包含已读（昨日简报已把前两天标为已读）
miniflux entries --status read,unread --after <绝对日期> --order published_at --direction desc --limit 200 --compact
```

**关键坑：**

1. **不用相对时间 `--after 2d`**（实测返回 0），一律用绝对 ISO 日期「今天减 2 天」。
2. **必须带 `--status read,unread`**，否则只查 unread，漏掉昨天已读的消息。
3. **不用 `--fields`**（会丢 feed 信息），要精简用 `--compact`。
4. **先探 `total` 再按 offset 分页拉满**：`total` 含已读，窗口常在数百到数千条，只拉前几页会漏窗口早段。标已读前务必拉全窗口。
5. 条目超 200 时先按 feed 统计分布（`collections.Counter`）。
6. **`--after`/`--before` 按 UTC 零点解释（= 本地 08:00）**：本地 08:00 前发布的条目落在窗外。Nature 工作日 08:00 那一批正好被排除——两日窗落在周末时窗口内没有 Nature 属正常；需要它时把起点再前移一天（这批条目会以未读滞留在更早窗口，标已读时顺带清掉）。

### 2.2 HN 数据

```bash
hn-briefing top 100 > /tmp/hn_top.json
hn-briefing content "<url>"    # 抓头条正文，返回 {title, text}
```

- **头条选择**：`top` 输出是首页排序（`rank`），与分数无关（实测 rank 1 得 167 分、rank 13 得 430 分）。挑高分帖要本地按 `score` 排序（或 `--by-score`）。按三标准重选：**实质内容优先于纯分数**、正文可抓取、与订阅可交叉印证，并在 stats 行说明理由。规则见 §7「头条选择与分数复核」。
- **Mastodon 帖优先改抓其链出的独立站点**（实例页面 JS 渲染抓不到，但帖里常链有独立站点，实测 `mathandai.org` 拿到完整公开信）。stats 标明来源站点。
- 正文抓不到按 §7「正文抓取」退回，**不要编造**。

### 2.3 Polymarket 热点数据

```bash
polymarket events --open --order volume24hr --exclude-tag sports --min-liquidity 50000 --limit 20 > /tmp/pm_hot.json
polymarket event <event-slug|id> --fields id,title,slug,volume24hr,liquidity,endDate,closed,markets
polymarket price <market-slug> --outcome Yes     # bid/ask/midpoint/spread/lastTradePrice
polymarket history <market-slug> --interval 1w  # 只取 first/last
polymarket search "<关键词>" --limit 5           # events[].markets[] 直接带赔率
```

**关键坑：**

1. **默认按 `volume24hr` 排序会被体育盘口霸榜**（单场足球/棒球/Dota2 24h 成交数百万美元）。必须 `--exclude-tag sports --min-liquidity 50000`；按主题看用 `--tag politics|crypto|geopolitics`。
2. **不要给 `events` 加 `--fields`/`--brief`**：会丢掉 `markets[]`，拿不到赔率。用默认输出，或 `event <slug> --fields ...,markets`。
3. **`search --fields` 会返回 `{}`**：信封是 `{events,tags,profiles}`，投影不存在的顶层字段会把内容全丢。要精简在本地 python 取字段。
4. **赔率是 0–1 概率**：`outcomeTokens[].price` 是最近成交价，`bestBid`/`bestAsk` 是挂单价，两者可能不一致；精确中点用 `price` 的 `midpoint`，简报里注明口径。**三者都可能为 `null`**（薄盘无成交无挂单），`null` 不能写成 0、也不能参与算术。
5. **多市场事件不能直接 `price <event>`，`history <event-slug>` 同样报错**：一律先用 `search` 拿到带时间戳后缀的完整市场 slug，再用 `event <slug>` 列全部子市场，或 `--market <n|slug>` 指定。
6. **引用前检查 `closed`/`endDate`**：只写仍在交易的市场；已结算盘口只在它本身是当天新闻时作为「结果」引用。
7. **复核**：发布前重跑热点榜，逐条核对文中引用的赔率/成交量（§7「Polymarket 数据」）。
8. 只读、无 API key、零依赖；限流 IP 级（Gamma `/events` 500 请求/10 秒），正常用量远低于阈值。
9. **BTC / USDT.D 收盘价可用 `tradingview` CLI 交叉印证**（`.agents/skills/tradingview/bin/tradingview`，不属于三个数据源）：`tradingview candles BTCUSD --tf 1d --count 8`、`tradingview candles "CRYPTOCAP:USDT.D" --tf 1d --count 8`。两个坑：输出前有一行非 JSON 表头（先截到第一个 `{`）；数据键是 `candles` 不是 `bars`。日线最后一根是已收盘的上一交易日（看 `coverage.last`），写「现价」用小时线（`--tf 1h --count 2`）或订阅端快讯。
10. **AI 主题有现成同题盘口**：`polymarket search "AI model"` 返回「哪家公司月底/年底拥有最佳 AI 模型」系列（候选 Google、Anthropic、OpenAI、xAI、DeepSeek），可直接进 AI 段的 `.odds`；另有「Anthropic IPO by __?」阶梯盘，`polymarket event <id> --fields markets` 一次列出全部时间档。
11. **同题盘口的完整取法（本次实测）**：AI 模型盘要走 `search "best AI model"`（不是 `"AI model"`），返回「月底 / 年底」两个事件 + 「Best AI model on November 23/30」逐日盘；`search "NVIDIA"` 一次给回归阶梯盘、继任盘、内外候选盘四个事件。**`search` 输出里同题事件可能同时存在旧年份与当年，一律按 `endDate` 判断。**
12. **`search "Anthropic"` 一次给四组同题盘**（本次实测）：`Anthropic closes below IPO price ($83) by...?`（逐日/逐月阶梯）、`Anthropic announces a Millennium Prize solution by...?`、`Anthropic announces bankruptcy by...?`、`When will Anthropic be added to the S&P 500?`；配合 `search "best AI model"` 的模型盘，金融与科研两条线都能落到 `.odds`。同一事件的 IPO 首日成交量盘若显示 `closed` 且某档 100%，是已结算档，不进活跃行。
  - **地缘段有现成的「海峡通行」盘口（本次实测）**：`polymarket search "Hormuz"` 一次给出六组同题阶梯——「Strait of Hormuz traffic returns to normal by 11 月 30 / 12 月 15 / 12 月 31 / 2027 年 1 月 31 日」，以及逐周「最多几艘船通过」「11 月底日均通行艘数」。这是把「封锁」写成可核对概率最省事的入口：本次「12 月 31 日前恢复正常」报价 <span>2.8%</span>、「11 月 30 日前」仅 <span>0.2%</span>，与订阅端「约 300 艘船滞留海峡」同一方向。`12 月 15 日` 那一档会显示 50.0%——**无成交时开盘值就是 50%，不能当活跃概率写**，先看该档 `history` 的 `pointCount` 是否为 0。
  - **算力租金盘是 AI 段最直接的「市场怎么定价」**：`polymarket search "NVIDIA"` 之外，本次热点榜直接给出 Ornn 的 B300 / B200 / H100 三组逐档租金盘（事件级 24 小时成交 29 万–44 万美元，正好过 `--min-liquidity 50000` 门槛）。取 `event <id> --fields volume24hr,title,markets` 后按档位写成「2027 年 1 月 B300 高于每小时 11.50 美元 = <span>45.5%</span>」，与订阅端「B300 租金较高点回落约 6%、NAND 现货跌近 18%」拼成同一条成本线。
12. **周末与非交易时段：指数只有日线可用，且日线最后一根就是上周五收盘**（本次 2026-11-22 周日 06:00 实测：`SP:SPX`/`NASDAQ:NDX`/`DJ:DJI`/`NASDAQ:IXIC`/`TVC:VIX`/`TVC:GOLD`/`TVC:SILVER` 的 `--tf 30` 全部返回 `NO_DATA`，`--tf 1d` 最后一根停在 11-20）。`BTCUSD`/`ETHUSD`/`CRYPTOCAP:USDT.D` 周末照常每小时一根，写「现价」用 `--tf 1h`。周日简报的行情段因此只能写「上一交易日收盘 + 加密实时」，不要在指数上写「今日」或「收盘」以外的措辞。
13. **同一批指数在同一时点取到的最后一根 K 线可能不是同一时刻（11-25 实测）**：`--tf 15` 下 `SP:SPX`/`DJ:DJI`/`TVC:VIX` 最后一格是美东 `16:00`（收盘那格），而 `NASDAQ:NDX`/`NASDAQ:IXIC`/`NASDAQ:NVDA`/`NASDAQ:ANT` 停在美东 `15:30`，差半小时。写「收盘」要与 `coverage.last` 逐个对齐，不能假定同一批指数时间戳相同。个股 `--tf 5` 在美东收盘后数小时返回无 `candles`（`KeyError: 'candles'`），要当天值用 `--tf 15/30/60`。
14. **指数收盘/盘中点位用 `tradingview` 取时要注意周期与延迟（本次实测）**：`SP:SPX`、`NASDAQ:NDX`、`DJ:DJI`、`NASDAQ:IXIC`、`TVC:VIX` 的 `--tf 1d` 最后一根在盘中仍是**上一交易日**（`coverage.last` 停在 11-19），要拿当日收盘/当前值必须走 `--tf 15|30|60 --count 200~400`；`--tf 5` 对指数返回 `NO_DATA`（只有日线可用），`TVC:GOLD`/`TVC:SILVER`/`BTCUSD`/`CRYPTOCAP:USDT.D` 则 5 分钟到日线都能取。个股（`NASDAQ:NVDA`、`NASDAQ:ANT` 等）`--tf 1d` 与 `15m` 都能当天取到。一律加 `--no-cache` 拿最新值，`as_of` 字段是数据时间戳。
14b. **周日 06:00 起跑时加密可用小时线、指数只有上一交易日收盘**（本次 2026-11-29 周日实测）：`BTCUSD`/`ETHUSD`/`CRYPTOCAP:USDT.D` 的 `--tf 1h` 正常返回（`coverage.last` 为 1 小时前），`TVC:GOLD`/`TVC:USOIL` 的 `--tf 1d` 停在 11-27（周五），`SP:SPX` 停在 11-27T14:30Z。写加密用小时线、写商品与指数用上一交易日收盘，不要在同一段里混用「现价」与「收盘」两个口径。
15. **`tradingview` 只用来交叉印证，不替代订阅端口径**：金十的「纳指跌幅扩大至 5%」这类盘中快讯与指数实际收盘可能差几百点，写正文以最后一次 `--tf 15/30` 读数为准，并在 footer/统计里不写「收盘」二字；「抹平全年涨幅」这类定性说法必须同时有订阅端文字报道（如 `NBC` 标题）与指数读数两条支撑。
15. **公开市场假日（11-26 感恩节）的取数口径（本次实测）**：`tradingview` 的 `SP:SPX`/`NASDAQ:NDX`/`DJ:DJI`/`TVC:VIX`/`TVC:GOLD`/`TVC:SILVER`/`TVC:USOIL`/`TVC:DXY` 在假日当天 `--tf 1d` 最后一根就是**上一个交易日（11-25）收盘**，`coverage.last` 停在 11-25T14:30Z；此时写「今日收盘」只能写 11-25 的值并注明「上一交易日」，加密货币侧（`BTCUSD`/`ETHUSD`/`CRYPTOCAP:USDT.D`）照常每小时一根、可写「现值」。期权日报在这种日子会明确写「与上一份同一张链、同一个收盘价，变的只有剩余时间」，引用时不要把这组价格写成当天的涨跌。
16. **半天交易日（11-27 感恩节次日）的取数口径（本次实测）**：`--tf 1d` 的 `coverage.last` 全部停在 11-25（`SP:SPX` 等），**必须改走 `--tf 30`** 才拿到当天 13:00 ET 收盘那一格（`SP:SPX` 停在 11-27T18:30Z、`TVC:VIX` 停在 18:00Z、`NASDAQ:IXIC` 停在 17:30Z，三个指数差半小时以上，逐个对齐 `coverage.last` 再写「收盘」）；`--tf 15/5` 对指数返回 `NO_DATA`。当天涨跌幅的直接来源是订阅端金十的收盘快讯（道指 +1.18% / 标普 +1.70% / 纳指综合 +2.31%），比 K 线自己算更可靠且能拿到点数。写这句话时必须同时交代「只覆盖三个半小时」，否则读者会把半分日涨幅当全天。
17. **半天交易日的期权日报口径（11-28 那份实测）**：它覆盖的是 11-27 这个 3.5 小时交易时段，摘要卡会把预期波幅**折成「每整日」**再与前一份比较（五只分别降 40%–56%），引用时要注明这是折算值；`max pain` / 墙位全新一档、可以直接写；恐慌指标可用「从 11-25 的 28.28 降到今天收盘的 23.87」这种跨日对比。它同时给出 `USDT.D`（8.516）与 BTC（59.9k），供加密段交叉印证。
18. **周一 06:00 起跑：美股周日无交易，商品与指数都停在周五收盘**（本次 2026-11-30 周一实测）：`SP:SPX`/`NASDAQ:IXIC`/`DJ:DJI` 的 `--tf 1d` 最后一格是 `2026-11-27T14:30Z`（上周五），`TVC:VIX` 是 11-27T08:15Z、`TVC:DXY`/`TVC:US10Y` 是 11-27T00:00Z、`TVC:GOLD`/`TVC:SILVER`/`TVC:USOIL` 停在 11-25T23:00Z（11-26 感恩节、11-27 半天交易，商品没成交）。写「一周的市场」时全部标注为 11 月 25 日至 27 日的最后成交，并在句中说明「周日没有指数交易」；加密三件套（`BTCUSD`/`ETHUSD`/`CRYPTOCAP:USDT.D`）`--tf 1h` 照常返回、可写现值。
19. **周涨跌幅要拿「本周最后交易日」比「上周最后交易日」，别拿本周第一根比**（本次实测）：`--tf 1d --count 8` 打印出 `11-17 … 11-27` 的收盘序列后，标普 11-27 的 7297.49 对比上一周周五（11-20）的 6910.39 才是「全周涨 5.6%」（与订阅端口径一致）；若误用本周第一根 11-17 的 7340.53 去比，会得出 −0.6% 的反向结论。同理纳指综合 24129.50 对 11-20 的 22617.73 是 +6.7%、道指 50774.94 对 48147.33 是 +5.5%。取周涨跌幅一律先打印日期+收盘序列，人工把两端对齐到「上一周最后交易日」。
20. **周二 06:00 起跑（前一日周一为交易日）时，指数日线仍停在上周五，必须改用 `--tf 30` 取周一收盘**（本次 2026-12-01 周二实测）：`--tf 1d` 的 `SP:SPX`/`NASDAQ:IXIC`/`DJ:DJI`/`TVC:VIX` 全部停在 `2026-11-27T14:30`，而 `--tf 30 --count 30` 拿到 `2026-11-30T21:00`（美东 16:00 收盘格）：标普 7344.73、纳指综合 24477.42、道指 50823.73、VIX 21.95，与订阅端金十收盘快讯（+0.65% / +1.45% / +0.10%）逐项对上。个股 `NASDAQ:NVDA`/`NASDAQ:ANT` 同批 `--tf 30` 只到 `20:30`（收盘前最后一格），写收盘价要用 `--tf 1d` 或注明盘中。`TVC:GOLD`/`TVC:SILVER`/`TVC:USOIL` 仍停在 11-25（节假日两日无成交），`TVC:DXY` 到 11-29T22:00。
21. **「周涨跌幅」在周二简报复用时要重算窗口**：上周五收盘（11-27）与本周一收盘（11-30）分属两周，不能把 11-27→11-30 当成「这周」。周二写「一周回顾」时，指数区间仍是「上一周最后交易日 vs 上上周最后交易日」（11-27 对 11-20），周一的单日涨跌另起一句，两段口径在文中要各自注明日期。
22. **周三 06:00 起跑且周二是完整交易日时，`--tf 30` 拿到的是当天收盘格，`--tf 1d` 才停在前一日**（本次 2026-12-02 周三实测）：`SP:SPX`/`NASDAQ:IXIC`/`DJ:DJI`/`TVC:VIX` 的 `--tf 30` 全部停在 `2026-12-01T21:00`（美东 16:00 收盘格）：标普 7404.20、纳指综合 24801.08、道指 50935.33、VIX 19.25；同批 `--tf 1d` 停在 `11-30T14:30`（7344.73 / 24479.21 / 50823.73 / 21.95），两套数**差一整个交易日**，写「收盘」前先确认用的是哪一套。个股 `NASDAQ:NVDA`/`NASDAQ:ANT` 的 `--tf 30` 只到 `20:30`（收盘前最后一格），可写「收盘前最后一格」但不能称收盘价。分钟级 `--tf 5` 对这些指数仍是 `NO_DATA`，`--tf 15/30/60` 都可用。**当天涨跌幅要用「今日收盘 ÷ 昨日收盘 −1」自己算**（本次标普 +0.81%、纳指综合 +1.31%、道指 +0.22%），订阅端当时还没有「美股收盘」快讯（06:00 起跑时金十只有 WTI/布伦特结算价），只在正文注明数据口径、不写「据金十收盘快讯」。
23. **写「周涨跌幅」时，周三起跑的窗口是「上周五收盘 → 昨天收盘」两天**，只要 06:00 前没有第三个交易日就是两个交易日、不是五个；此时写「一周回顾」要在句子里说明「这一周走了两个交易日」，否则读者会把两天的涨幅当整周。费城半导体指数用 `NASDAQ:SOX`（`TVC:SOX` 同值、`AMEX:SOX` 无数据），本次 9186.71 → 9883.19（+7.6%）是全周最陡的一条。
24. **周四 06:00 起跑：`--tf 30` 拿到的是「昨日收盘格」，但不同标的的最后格相差半小时**（本次 2026-12-03 周四实测）：`SP:SPX`/`DJ:DJI`/`TVC:VIX`/`NASDAQ:SOX` 的 `--tf 30` 停在 `2026-12-02T21:00Z`（美东 16:00），而 `NASDAQ:IXIC`/`NASDAQ:NVDA` 停在 `20:30`（收盘前最后一格），`--tf 15` 对 `NASDAQ:NVDA`/`IXIC`/`NDX` 也停在 `20:45`。写「收盘」要么逐个对齐 `coverage.last`、要么指数收盘优先取订阅端金十 05:05 那条（本次道指 51257.38 / 标普 7401.41 / 纳指综合 24689.01，与 `--tf 30` 的 51257.32 / 7401.26 / 24691.24 差 0.06–2 点，属 tick 级差异）。`--tf 1d` 仍停在前一日（12-01），不能当当天收盘。`TVC:GOLD`/`TVC:SILVER`/`TVC:USOIL` 的 `--tf 1d` 停在 11-30（当日无结算），改用 `--tf 1h/4h` 取现值；`TVC:DXY`/`TVC:US10Y` 的 `--tf 4h` 到 `16:00Z`（本次 104.836 / 5.076%）。
25. **周涨跌幅的「起点」要按「上一周最后交易日」的日线取，别拿盘中值拼**（本次 2026-12-03 周四实测）：写「上周五收盘 → 昨天收盘」时，起点用 `--tf 1d` 的 `11-27` 收盘（标普 7297.49、纳指综合 24129.50、道指 50774.94、费半 9186.71、VIX 23.81），终点用 `--tf 30` 或订阅端收盘快讯的 `12-02` 值（7401.41 / 24689.01 / 51257.38 / 9626.80 / 18.37）。若把 `TVC:GOLD` 这类「日线停在 11-30」的标的混进来当起点（3576.51），会得出完全不同的金价周涨幅——贵金属一律用 `--tf 1h/4h` 的同一时点两端，或直接写「本周从 X 到 Y」不写百分比。
### 2.4 阅读正文的策略

| feed 类型 | 做法 |
|---|---|
| 快讯类（金十数据、联合早报、风向旗、竹新社） | **看标题即可**，偶尔读正文 |
| 深度类（MIT 科技评论、cnBeta、AI 聚合、小众软件、中国数字时代） | **读正文**，提取 1–2 个硬事实 |
| 科研前沿（Nature、MIT 科技评论） | **必须读正文**：生物/医学/物理/能源/太空等硬科学进展单独成段 |
| 地缘政治与人文 | 战争/贸易/能源/社会事件看标题；深度评论与特稿读正文 |
| HN | 不只看科技：教育制度、职业意义、社会议题等高分人文帖同样纳入 |

**金十数据（feed 63）去噪**：模板噪音（`https://www.jin10.com/`、「金十图示」「期货热点追踪」「A股温度计」「XX价格追踪」「VIP事件提醒」）直接跳过。有信息量的是带具体数字的快讯，以及三类每日综述——「每日科技要闻速递 / 中东局势跟踪 / 俄乌冲突跟踪」，一条顶十条，**必须读正文**。发布时点：中东/俄乌跟踪约 05:30–05:50 发当天内容，科技要闻速递约次日 07:30 发前一日内容（06:00 执行时拿到的最新一期仍是前一天的，不算漏抓）。

**综述缺失不算抓取失败**，不要写成漏抓，用已有最新一期加当天即时快讯成稿。正常情形：周末与长假发布更晚甚至整期不出；午夜到 05:30 之间当天版还没到点；06:00 前后也可能尚未入库；节假日当天同理。**判断标志是「窗口里根本没有这个标题」**：本次两天窗 476 条金十里「每日科技要闻速递 / 中东局势跟踪 / 俄乌冲突跟踪」三个都缺席，而一周窗里有 `每日科技要闻速递（11月17日）`，说明当天版尚未发布、上一期就是最新的；直接按当天即时快讯（金十的「冲突情况」「重要新闻」合并快讯、伊朗/胡塞/沙特单条）成稿即可。

**剔除存疑内容**：AI 聚合里离谱的传闻不写；已被官方或多源印证以官方口径为准。真实存在的人文故事不算传闻。**批判性内容（中国数字时代、风声 OPINION、知识分子）必须直面**，按可交叉验证的事实写入，不因敏感略过——剔除只针对标题党/离谱传闻与单一来源的情绪化极端指控。

**导语型深度稿**：联早/金十部分正文只有导语（`--plain-text` 也拿不到全文），按导语 + 标题成稿，不为补全而编造。

读正文命令：

```bash
miniflux entries --status unread --limit 100 --order published_at --direction desc --compact --plain-text
miniflux entry <id>    # 单篇全文（HTML），正则去标签
```

### 2.5 一周回顾的数据

`--after <一周前日期>` 再拉一次，看深度 feed 的周度主线（模型发布、安全事件、组织变动、硬件动向、科研进展），兼顾地缘与国内批判的周线。

可加一段「市场预期的一周变化」：对本周主线相关盘口跑 `history --interval 1w`，取 `first`/`last` 写成「从 X% 到 Y%」，并入对应主题，不单开一节。

**推荐做法**：把一周拆成「前半周 + 今天的两天窗」——先拉两天窗（§9.1），再拉 `--after <一周前> --before <今天窗口起点>`，两段按 id 合并去重。落盘 `/tmp/mf_week.json` 后按 `feed_id` 分组，**只打印需要的**：金十用标题关键词（`整理`/`速递`/`跟踪`/`汇总`）过滤出每日综述（必须读正文）；吴说用 `ETF`/`法案`/`监管`/`攻击`/`稳定币`/`代币化` 过滤；其余深度 feed 全量打印但 `title[:60]` 截断。这样不会撞 50KB 静默截断。

**注意**：`--limit 200` 只返回窗口内最新 200 条，必须 offset 分页到最早条目；周窗口 `total` 可能被服务端截到某个上限（数值不固定），仍按 offset 翻页拉满，不要因 total 是整数就以为漏页。

### 2.6 期权日报输入（可选，存在就必须用）


`briefing-playbook/options-briefing-YYYY-MM-DD.md`（由 `options-briefing-playbook.md` + `run-options-briefing.sh` 生成，通常 05:00 执行）固定含 `## 摘要卡` 与 `## 供简报引用（通俗结论）` 两个锚点。

- 读法：只读这两个锚点；需要细节看它的 §2（美债/黄金/加密三条传导腿）与 §5（周五剧本表）。
- 用法：汇总进 ⑨ 期权与市场走势（通俗版）**一个主题段**（一个 plain 引入 + 一个 card 分析），用最易懂的话讲清「今天标普/纳指关键位在哪、偏向哪边」与 USDT.D/BTC 走势；**不单开点位表、不出现 GEX / gamma flip / max pain / PCR / ±1EM**。`USDT.D`+`BTCUSD` 的结论同时供 ⑧ 区块链段与吴说、Polymarket 的 BTC 盘口交叉印证，⑧ 只写加密消息面、不重复期权结构。关键位写成因果句（「标普跌破 767 就会先去 760」）。
- **先查存在性，再决定等不等**：05:00 起跑不保证 06:00 前落盘（实测有 06:19 才写出的）。写作前 `ls briefing-playbook/options-briefing-$(date +%F).md`；不存在且 `fuser` 仍显示持有者，就先写别的主题、临写 ⑨ 前再查。
- **确实不存在就跳过**，不为它停下、也不当异常（周末节假日、cron 未跑、provider 侧失败都算）。此时主题编号顺延，一周回顾编为最后一段。**判定「它是否失败」看 `briefing-playbook/run-options-$(date +%F).log` 的末行**：`产物: 缺失（… 未生成，已尝试 2 次）` 即当天没有期权日报，直接跳过、不必再等。首跑与重试的失败形态都可能出现：`read ECONNRESET`、Cloudflare 5xx 错误 JSON（实测 525 SSL handshake failed），以及重试轮次报 `File not found: …/options-briefing-playbook.md`——**该文件其实存在**，是重试提示注入后模型的误报，一律按末行「产物缺失」判定。**本次（2026-12-01 周二）实测的第三种形态**：第 1 次执行 `exit=0` 但把全部输出用在推理上、只交了一段「已完成 2026-11-30 期权日报」的总结（那条总结本身写得很好，可直接当交叉印证材料读，但它作的是**前一交易日**的日报），第 2 次执行报同一条 `File not found` 后 `exit=1`，末行仍是「产物缺失」。结论：日志里出现漂亮的总结不等于产物存在，**一律以 `ls options-briefing-$(date +%F).md` 与末行为准**；当天确认缺失就跳过 ⑨ 段、主题顺延，不要用第 1 次执行那段总结冒充当期期权日报（它覆盖的是另一天）。
- **周一按设计没有期权日报**：cron 是 `0 5 * * 2-6`（周二至周六），周日与周一两个清晨都不跑，所以周一的简报天然缺 ⑨ 段，主题顺延到 ⑨ 一周回顾。不要为它等待或当成异常。**周日同理**（本次 2026-11-15 周日 06:00 起跑，`ls options-briefing-2026-11-15.md` 与 `run-options-2026-11-15.log` 都不存在，不是失败），此时段落编号整体顺延（没有 ⑨ 期权段，加密段与一周回顾各往前挪一位；实测 2026-11-29 为 10 个主题段：①–⑧ 主题、⑨ 直面批判、⑩ 一周回顾），footer 写明「期权日报本日不运行（cron 为周二至周六），故无期权与市场走势段」。
- 同一结论昨天已引用过：只写变化（翻转/触发/兑现），不复述。
- **期权日报比简报晚落盘也照常引用**：本次 05:51 写出、06:00 起跑的会话直接可用；`ls` 时已在就不必再等。引用时注意它自身的时间戳口径（如「稳定币占比 7.62」是 11-13 收盘快照），与订阅端盘中的 <span>7.67</span> 不完全一致，两处并存时各自注明口径，不要互相替换。
- **05:00 的期权日报可能 06:11–06:30 才落盘，起跑时 `fuser` 仍持有日志**：本次 06:00 起跑、`options-briefing-2026-11-19.md` 不存在且 `fuser` 显示 `bash→npm exec→sh→pi` 持有 `run-options-2026-11-19.log`，06:11 日志才写（11-24 又一次：06:00 起跑时文件不存在、`fuser` 仍持有，06:07 落盘 67.6K，写成 ③–⑧ 后再 `ls` 即可用） `产物: … (86821 bytes) / 执行结束 脚本 exit=0`（11-25 再晚一档：06:00 起跑、06:27 文件仍不存在、06:30 才落盘 69.4K，说明 05:00 起跑的期权日报最晚可到 06:30）。**改法：先写 ①–⑩（与期权无关的主题），临写 ⑨ 前再 `ls` 一次**；只要末行已是 `产物: …bytes` 就直接引用，不必再等第二轮。引用时用它自己的口径（如 10 年期「5.066%」），正文里的同指标先于它抓取的部分要回改成它的值，两处不混算。
- **美股休市日的期权日报是「同一张链、同一个收盘价」，只有剩余时间变了**：本次 11-27 那篇覆盖美东 11-26（感恩节，全天无交易），摘要卡直接写「这五个数与上一份是同一个收盘价，唯一真实的变化是从『还有 2 天』变成『只剩明天一个 3.5 小时的早收时段』」，并把 3.5 小时折成整日重算预期波幅（与前一份差 −4.8% 到 +6.5%）。引用时：① 不要把这组指数/ETF 价格写成当天的涨跌幅，要写「上一交易日收盘」；② 「预期波幅」要注明是折算到整日后的数；③ 「恐慌指标停在 28 附近（比 11-24 的 26.37 高约 7%）」这类跨日对比可直接用。

---

## 3. 标记已读

读完并写进简报的未读条目全部标记已读：

```bash
miniflux mark <id1> <id2> ... --status read
```

- **只标窗口内 unread 的 id**（`status == 'unread'`），一条 argv 可放数百个 id，输出 `Marked N entries as read` 即成功；上千条按 300 一批（§9.3）。
- **不要用 `mark --all`**（会误标窗口外旧未读）。
- **「新增素材」与「待标已读」是两个集合**：写作只看 `unread 且 published_at > 昨日终点`；标已读时标窗口内**全部** unread（昨日终点前仍可能有上轮漏标）。
- **漏标 unread 要过一遍内容**：其中可能含上轮没覆盖的实质内容（实测有 6 篇 Nature 当天批次）。**先按 feed 分组**：深度 feed（MIT 科技评论 / Nature / 中国数字时代）逐条读正文并 grep 昨日 HTML，未覆盖就补写；博客聚合类只看标题决定是否值得一句；金十快讯、联早即时只标记。
- **标记前重新拉一次**：写作期间快讯不断进新条目，用第一次的 id 清单会漏标。footer 的「已读 N 条」以本次实际 `Marked N` 为准。
- **昨日终点之前仍有 unread 时，先分两类**：① `published_at` 晚于昨日终点 = 新素材；② 早于昨日终点 = 上轮窗口里没标掉的（本次 10 条：MIT 科技评论一篇量子材料访谈、竹新社一条科威特袭击死亡通报、7 篇博客聚合、1 篇打工人日报）。第 ② 类照样按 §3「漏标 unread 要过一遍内容」逐条过：深度 feed 读正文并 grep 昨日 HTML（本次蔡家麒的 AI 原生实验室访谈昨日未写入，已补进科研段），金十/联早/博客聚合只标记。**别因为「在新窗口里」就把它们当成新发布**，也别直接标了不读。
- **窗口内 unread 已为 0 属正常**（同日另有运行已标完）：不空转不重造数据，footer 改写为「窗口内 N 条均为已读；本次运行无待标记的未读条目」并在汇报里说明。
- **上次声称已标完、这次仍拉出 unread**：多为 Miniflux 入库时点晚于上次运行，不是漏标——用 `created_at` 区分（`--compact` 只有 `id/title/feed_id/published_at/status/starred/feed` 七个字段，要看入库时点得 `miniflux entry <id>` 取全量）。Nature 每日批次 `published_at` 固定标 08:00、入库可晚到深夜乃至次日凌晨，次日窗口里出现更早的 Nature unread 属正常，按新素材处理。同样逐条过内容、读正文、grep 补写。

---

## 4. 写作规范（用户核心要求，逐条遵守）

### 4.1 结构（自上而下）

```
1. 顶部一句话（lead，深色块）        —— 全文唯一总述
2. ①~⑨ 主题部分（8–9 个）           —— 科技科研前沿 + 地缘政治 + 人文 + 批判监督 + 区块链/加密 + 期权与市场走势，三源完全融合
3. 头条黑卡（Headline of the Day）    —— 放在最相关的主题段之后
4. ⑩ 一周回顾                        —— 最后，对最近一周的总结
5. footer                            —— 数据来源 + 数据窗口 + 已读标记说明
```

### 4.2 融合规则

- **三源彻底融合**：每个主题内部同时编织订阅消息、HN 热度、同题盘口赔率，**不要**出现「一、我的订阅」「二、Hacker News 简报」这类来源分节。
- **Polymarket 按主题融入**：地缘段写战争/台海/封锁盘，经济政策段写降息/停摆/选举，加密段写 BTC/ETH 与 ETF 盘，AI 段写模型发布与公司存续，科研监管盘进 ④⑦。找不到同题市场不硬塞。赔率用来回答「市场怎么定价」「新闻与市场预期是否背离」。**唯一例外**：盘口事件本身是当天新闻时（大额异动被媒体引用、重要市场临时上线或结算），可单列「预测市场」段，段内同样编织订阅与 HN。
- **主题不限于科技**：地缘政治（战争/贸易/能源）与人文社会（教育/文化/数字生活/社会事件）必须成段，素材来自金十、联早、竹新社、风向旗、中国数字时代、博客聚合；HN 人文向高分帖纳入对应主题。
- **科技科研前沿必须成段**：Nature、MIT 科技评论的硬科学进展（生物/医学/物理/能源/太空，含 AI 研究本身）单独一段；HN 科研向高分帖进这段。
- **批判内容直面原则**：监督性报道按事实写入对应主题或单列「直面批判」段，不因敏感略过；只对单一来源、情绪化的极端指控略写或不展开。
- **期权与市场走势单独成段（⑨）**：见 §2.6；当天没有期权日报就不出现这段。

### 4.3 每部分内部格式：引入段 + 分析段

每个主题 = **plain 引入段**（浅橙块）+ **card 分析段**（白底块）。

**引入段（plain）**：初中生能读懂、**不放数字**；必须落具体事实（谁、干了什么），不许空泛感慨；与分析段互补不重复（引入讲故事线，分析给数字细节）；不用空泛比喻。

**分析段（card）**：逻辑连贯不跳跃（明确因果/并列关系词）；**禁止「不是…而是…」句式**（含「没有…而是…」等变体）与任何空泛对比；直接陈述事实 + 数字（`<span class="num">` 高亮）；可读正文的给 1–2 个硬事实，绝不编造；有同题盘口时在分析段之后加 `.odds` 块（§5，1–4 条），`.odds` 属于该主题，不算新分节。

### 4.4 语言风格（去 AI 腔）

- 用平实的因果陈述，不用修辞性总结。
- 反面例子（曾犯过，不要重复）：「它把…表层问题，连到了…更深的结构性焦虑上」「脱钩与能源安全是同一枚硬币的两面」「把镜头拉远一点看这一周」「AI 的钱与人都在从『做大模型』转向…」「模型不再只是更快地计算，而是开始适应个体与场景」「作者没有停留在…的判断上，而是把机制完整拆开」。
- 正确示范：「德国上半年对华出口同比降逾 12%，中国从 2021 年的第二大出口市场跌至第九大。」「德国在承受减少对华依赖的代价，中国在增加自己的能源储备，两件事在本周同时发生。」

### 4.5 数字使用

- 只在分析段出现，用 `<span class="num">` 高亮；只标注原文给出的数字，不编造。
- HN 帖子标注 `（772 分）` 或 `（928 分/694 评论）`。
- **Polymarket 赔率**：0–1 换算成百分比写「隐含概率 <span class="num">7.5%</span>」，注明口径（最近成交价或 midpoint）；成交量写「24 小时成交 <span class="num">$25.2 万</span>」，全文货币单位统一。
- 一周变化写成可核对的两点对比（「从 3.9% 升到 15.5%」）；市场截止日写成日期；英文标题译为中文；赔率本身已是事实，不叠加「暴涨」「崩盘」这类判断。

---

## 5. HTML 模板（直接套用）

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>每日简报 · YYYY-MM-DD</title>
<style>
  :root { --bg:#faf9f7; --card:#fff; --ink:#1a1a1a; --muted:#6b6b6b; --line:#e8e5e0; --accent:#b5492e; --accent-soft:#f6e8e2; }
  * { margin:0; padding:0; box-sizing:border-box; }
  body { font-family:"PingFang SC","Hiragino Sans GB","Noto Sans CJK SC","Microsoft YaHei",sans-serif; background:var(--bg); color:var(--ink); line-height:1.8; padding:40px 16px; }
  .wrap { max-width:720px; margin:0 auto; }
  header { border-bottom:3px solid var(--ink); padding-bottom:18px; margin-bottom:24px; }
  header .kicker { font-size:13px; letter-spacing:.2em; color:var(--muted); text-transform:uppercase; }
  header h1 { font-size:30px; font-weight:800; margin:6px 0 2px; }
  header .meta { font-size:13px; color:var(--muted); }
  .lead { background:var(--ink); color:#fff; border-radius:10px; padding:18px 22px; font-size:15px; margin-bottom:36px; }
  .lead b { color:#f0b09a; }
  h3 { font-size:18px; font-weight:800; margin:40px 0 12px; padding-left:12px; border-left:4px solid var(--accent); }
  .plain { background:var(--accent-soft); border-radius:10px; padding:14px 20px; font-size:14.5px; color:#5c3a2b; margin-bottom:12px; }
  .card { background:var(--card); border:1px solid var(--line); border-radius:10px; padding:20px 24px; font-size:14.5px; }
  .card p { margin-bottom:12px; } .card p:last-child { margin-bottom:0; }
  .card .num { color:var(--accent); font-weight:700; }
  .odds { background:var(--card); border:1px solid var(--line); border-radius:10px; padding:14px 20px; font-size:13.5px; margin-bottom:12px; }
  .odds .cap { font-size:12px; letter-spacing:.08em; color:var(--muted); margin-bottom:6px; }
  .odds .row { display:flex; justify-content:space-between; gap:12px; padding:5px 0; border-bottom:1px dashed var(--line); }
  .odds .row:last-child { border-bottom:none; }
  .odds .row b { color:var(--accent); font-weight:700; white-space:nowrap; }
  .hn-headline { background:var(--ink); color:#fff; border-radius:10px; padding:22px; margin-top:12px; }
  .hn-headline .rank { font-size:12px; letter-spacing:.15em; color:#d9a08d; text-transform:uppercase; }
  .hn-headline h4 { font-size:19px; font-weight:800; margin:6px 0 4px; line-height:1.4; }
  .hn-headline .stats { font-size:12.5px; color:#c9c9c9; }
  .hn-headline p { font-size:14px; color:#e8e8e8; margin-top:10px; }
  footer { margin-top:48px; padding-top:16px; border-top:1px solid var(--line); font-size:12px; color:var(--muted); }
</style>
</head>
<body>
<div class="wrap">
  <header>
    <div class="kicker">Daily Briefing</div>
    <h1>每日简报</h1>
    <div class="meta">YYYY 年 M 月 D 日 · 周X · 订阅聚合 + Hacker News + Polymarket 融合</div>
  </header>

  <div class="lead"><b>一句话：</b>……（全文唯一总述，纯事实，无修辞）</div>

  <h3>① 主题一</h3>
  <div class="plain">……（引入：无数字、初中生可读、落具体事实）</div>
  <div class="card">
    <p>……（分析：带数字、融合订阅+HN、逻辑连贯）</p>
    <p>……</p>
  </div>

  <div class="odds">
    <div class="cap">Polymarket 隐含概率 · 24 小时成交 … · 口径：最近成交价</div>
    <div class="row"><span>市场问题（英文标题译为中文）</span><b>42%</b></div>
    <div class="row"><span>另一条同题市场</span><b>7.5%</b></div>
  </div>

  <!-- 更多主题部分 ②③④⑤⑥⑦⑧ -->
  <h3>⑨ 期权与市场走势（通俗版）</h3>
  <div class="plain">……（引入：无数字、初中生可读，讲清今天市场被压在哪个区间、偏向哪边）</div>
  <div class="card">
    <p>……（分析：带数字、汇总期权日报「供简报引用（通俗结论）」；关键位写成因果句，无期权术语）</p>
    <p>……</p>
  </div>

  <div class="hn-headline">
    <div class="rank">Headline of the Day</div>
    <h4>头条标题</h4>
    <div class="stats">N points / M comments · 来源</div>
    <p>……（2–3 句实质摘要，不复述标题）</p>
  </div>

  <h3>⑩ 一周回顾</h3>
  <div class="plain">……</div>
  <div class="card">
    <p><b>小标题。</b>……</p>
    <p><b>小标题。</b>……</p>
    <p><b>小标题。</b>……</p>
  </div>

  <footer>
    数据来源：Miniflux 订阅聚合（…，覆盖 M 月 D–D 日，含已读与未读）· Hacker News 前 100 名 · Polymarket 热点榜（24 小时成交量前 20，剔除体育盘）。<br>
    由 pi 自动生成 · 今日未读 N 条已全部标记为已读。
  </footer>
</div>
</body>
</html>
```

**常用主题划分（参考，按当天素材调整；科技科研前沿 + 地缘政治 + 人文 + 批判监督各至少一段）**：① AI 军备竞赛与人才洗牌 ② 写代码的人在想什么 ③ 电脑越来越贵 ④ 科技科研前沿 ⑤ 地缘政治与世界大事 ⑥ 人文与社会 ⑦ 直面批判 ⑧ 区块链与加密市场（用户明确要求必须有）⑨ 期权与市场走势（通俗版，当天有期权日报时必有）⑩ 一周回顾。**顺序只是参考**：段落数按素材定，5–9 个主题段都正常，编号顺延。**改编号时一定要整段改**：本次起草时把期权段误写成「④」、一周回顾留成「⑩」，脚本只改了后两处标题，结果同一份 HTML 里出现两个「④」。收尾务必 `grep -o '<h3>[^<]*</h3>'` 把编号列出来对一遍。硬约束只有两条——**一周回顾永远是最后一段**；有期权日报时**期权段紧邻一周回顾之前**。

**Polymarket 不单列**：赔率写进对应段的 `.odds` 块，紧跟该主题 card；只有盘口本身构成当天新闻时才新增「预测市场」段。

---

## 6. 质量检查清单（发布前逐项过）

- [ ] 顶部有一句话（lead），纯事实、无修辞
- [ ] 没有来源分节，三个数据源已彻底融合
- [ ] Polymarket 至少 3 条同题赔率，分布在 ≥2 个主题（`.odds` 块或 card 内），每条标注隐含概率与 24 小时成交量；找不到同题的主题没硬塞
- [ ] 主题覆盖到位：地缘政治、人文/社会、科技科研前沿、直面批判、区块链与加密各至少一段；有期权日报时 ⑨ 必须成段；均未因「不够热」省略
- [ ] 每个主题 = plain 引入 + card 分析；引入无数字、初中生可读、落具体事实
- [ ] 全文无「不是…而是…」（含变体）、无空泛比喻、无 AI 腔总结句；分析段每句有明确因果/并列关系
- [ ] 正文没有任何 6 位 miniflux id（§9.4 硬断言）；溯源靠 §7「全窗口正文语料 grep」
- [ ] 数字全部来自原文，HN 标注 points/comments，Polymarket 赔率与成交量取自 CLI 并注明口径；无编造；标题党/存疑传闻已剔除
- [ ] 头条是有实质内容、正文可抓、与订阅可交叉印证的新帖（不盲从 rank 1），stats 注明更高分帖的去向
- [ ] 一周回顾在最后，基于一周窗口数据
- [ ] 有期权日报时其两个锚点已汇总进 ⑨ 一整段，无术语泄漏；USDT.D/BTC 已与 ⑧ 交叉印证；footer 已补「期权日报」
- [ ] 未读条目已全部标记，footer 注明
- [ ] 段落完整：没有把一句话拆成两个 `<p>`（`grep -o "。</p>"` 与逐段读一遍，实测曾把「要在 90 天内取得许可」拆断在 `</p><p>` 两侧）
- [ ] HTML 标签配对，自包含无外部资源
- [ ] footer 数据来源与窗口正确，feed 数与窗口内实际一致；Polymarket 行注明榜单口径
- [ ] 引用的盘口均 `closed=false` 且 `endDate` 未过期；赔率/成交量已用最后一次热点榜拉取复核
- [ ] 已推送至 `b:~/base/NGPM/data/briefing/`，两端 MD5 一致；远端无多余软链接，`index.html` 指向最新

---

## 7. 常见问题

### 数据拉取

| 问题 | 处理 |
|---|---|
| 参数类坑（`--after 2d` 返回 0、漏已读、`--fields` 丢 feed、total 分页） | 见 §2.1「关键坑」，四条都必须遵守 |
| `miniflux entries` 输出不是数组 | 返回 `{total, entries}`，取 `["entries"]`；stdout 是 str，用 `json.loads` |
| `--compact` 里 feed 不是字符串 | 用 `e['feed']['title']` |
| `--compact` 输出 `url` 为空 | 紧凑字段丢链接。要链接就 `miniflux entry <id>` 取完整 JSON（`url`/`external_url` 齐全），再交给 `hn-briefing content` |
| 分页偶发 `fetch failed` / offset 漂移 / 空页 | 瞬时错误重试该页；判空看 entries 非空。分页期间新条目会让 offset 错位，白天执行需在标已读前重拉取 unread 并集，或把两天窗与一周窗按 id 合并去重。offset 超出 total 的空页是正常终点 |
| 分页只拿到 total 的一半（实测 1611 条只回 811 条） | 某页偶发返回残缺 JSON、`json.loads` 抛异常被 `except` 吞掉后按 `es=[]` 跳过，导致静默丢页且不报错。**分页循环必须把解析失败与空页分开**：解析失败重试同一 offset（最多 6 次），只有 `entries` 真的为空才 break；跑完拿 `len(all_e)` 与 `total` 对一次账，不等就重拉 |
| `miniflux feed-entries` 默认按时间升序 | 必须显式 `--order published_at --direction desc`，否则返回最早十条、误判「没更新」。窗口素材一律以窗口 dump 为准 |
| 聚合源个别条目 `content` 为空 | 金十《AI前沿日报》这类正文是外链/图片，`--plain-text` 与 `entry <id>` 都为空。读不到就按标题成稿，不算抓取失败 |
| 两天窗 dump 直接带 `--compact --plain-text` 一次拉完 | 窗口 1400 条量级时，一次带 `--plain-text` 的分页拉取（8 次请求、几秒）就同时满足「按 feed 统计」「看标题」「本地 grep 溯源」三件事，省掉再拉第二份语料。总字节大，但只落 `/tmp` 不打印。**仅在需要正文时才分两趟**（`--plain-text` 会把输出撑大，逐条打印仍要按 feed 分批） |
| 一次性打印数百条被截断 | 输出约 50KB 静默截断、较旧条目被丢弃。**按 feed 分批打印**，`title[:60]` 缩短；单 feed 超 300 条（如金十 479 条）再按时间切两段或从断点 id 续打 |
| `hn-briefing top` 偶发 fetch failed / Connect Timeout | 先重试一次；CLI 反复失败就自写 node 脚本直连 HN API（每请求 5 次重试、15s 超时、8 并发，输出结构同 CLI） |
| 周窗口 `total` 被截到上限 | 数值不固定（实测 3000、3359、3476），仍按 offset 翻页拉满，再与两天窗按 id 合并去重 |
| `miniflux search` 查不到明明存在的条目 | search 不覆盖全部聚合源条目，**不能用它的 0 结果反推「只有单一来源」**，也不能靠 search 找素材。博客聚合里的讣告/死讯类单来源标题按存疑处理、不写入 |
| 某个 feed 的条目在某天突然停止 | 先 `miniflux feeds` 看该源的 `parsing_error_count`。本次实测吴说（feed 65）的 `parsing_error_count` 已累积 **167**（11-27 时 94、11-29 时 118、12-03 时 167，仍按每天十几条的速度往上走），最新条目停在 11-24，而 `checked_at` 仍在正常刷新——**这不是抓取失败，而是该源正文解析持续报错、条目无法入库**。处理：在 footer 与对应段落里写明「该源解析报错、最新条目停在 N 日」，加密段改用已入库条目 + TradingView 读数 + 期权日报交叉印证，不要为它停下，也不要当成自己漏抓 |

### Polymarket 数据

| 问题 | 处理 |
|---|---|
| 热点榜被体育盘口霸榜 | `--exclude-tag sports --min-liquidity 50000`；按主题用 `--tag politics|crypto|geopolitics` |
| `events --fields` / `--brief` 拿不到赔率 | 投影丢掉 `markets[]`，用默认输出或 `event <slug> --fields ...,markets` |
| `search --fields` 返回 `{}` | 信封被投影掉；去掉 `--fields`，本地取字段 |
| `price <event>` 报 "has N markets" | 用 `--market <序号或 slug>`，或 `event <slug>` 一次取全 |
| 赔率读错 | `0.0255` = 2.6%（不是 0.0255%）。`price` 是最近成交价、`bestBid/bestAsk` 是挂单价；中点用 `midpoint` 并注明口径 |
| 输出里的 `null` | `price`/`bestBid`/`bestAsk` 都可能为 `null`，不能写成 0、不能做算术；个别 `search` 事件没有 `volume24hr` 键，本地一律 `e.get('volume24hr')`；`events`/`search` 里混有**占位市场**（问句以 `Company A…`/`Person X…` 命名、价格恰为 50%），必须过滤；某些榜单事件**整组由占位候选构成**（实测 `Next CEO of NVIDIA?` 24h 成交 $50 万、107 个档位全是 `Candidate X…` 与 `Other`，价格一律 50%），这类事件只能引事件级成交量或直接弃用，写不出任何单档概率 |
| 选举类「Build Your Map」组合盘霸榜且几乎全是 0.1% | 子市场是各种席次组合（实测 128 个里只有两档不是 0.1%）。只取事件级成交量或极端组合作背景，不逐档列赔率；单档盘（如某党席次）可以取 |
| 子市场 `volume24hr` 常为 0 | `events` 榜单只填事件级成交量。`.odds` 写事件级 `volume24hr` 并注明「事件级」；要子市场精确量走 `price <ref>` |
| `history` 输出巨大 | 只取 `first`/`last`；末桶 `resolutionSeconds: 0` 表示该桶未走完 |
| `history` 的时间字段不是 `t` | `first`/`last` 里是 `timestamp`（unix 秒，要转日期自己 `datetime.utcfromtimestamp`），写 `p.get('t')` 会一律拿到 `None`，误判成「无时间信息」 |
| 新开的个人事件盘开盘就是 50% 左右 | 名人丑闻类盘（实测「黄仁勋 12-31 前辞职或被免职」与「黄仁勋离婚」当日新开）开盘 <span>49.5%</span> 只是无流动性时的 50/50 初始值，几小时内被交易到 14.5%–24.5%。这类盘 **`history` 的 `first` 是开盘值、`last` 是当前值**，写法是「开盘 X% → 现在 Y%」，不能当成「一周前 X%」；`pointCount` 只有几十到两百多个也要注明 |
| 复核时同一事件的成交量与档位一次跳很多（实测黄仁勋盘 24h 成交 36.7 万→203.4 万、12-31 档 63.0%→73.5%） | 这不是错读，而是该类新开名人盘在调查/听证会消息期流动性暴涨。**复核一律用 `event <id> --fields volume24hr,markets` 一次取回 volume 与档位**，cap 与各行同源；差值超 20 个百分点就整篇重写该段（正文、`.odds`、一周回顾三处一起改），别只改 `.odds` |
| 事件 `closed=false`、`endDate` 也未过，但某档已进入 `umaResolutionStatus=proposed`，price 停在 0.1 / 100 | 实测「Anthropic IPO Closing Market Cap」在上市首日盘中的八档里，「1.25T–1.5T」显示 <span>100%</span>、其余全显示 <span>0.1%</span>，看着像已结算、实际尚未 `closed`。**这类「接近确定答案但还没结算」的阶梯盘不要当活跃概率引用**：同一主题改用口径明确的另一组盘（本例用「Anthropic 年底估值触及 ___」阶梯），并在 cap 里写清用的是哪一组。判定方式：`polymarket event <id> --fields markets` 看 `umaResolutionStatus`，`proposed`/`resolved` 都不算活跃档 |
| 事件只有一个子市场、`price` 恰为 100%，且 `umaResolutionStatus=disputed` | 实测「New NVIDIA CEO named by December 31, 2026?」（24 小时成交 552 万美元、居热点榜首）整个事件只有一个子市场、显示 <span>100%</span>，看着像「董事会已宣布继任者」，实际是争议中。**任何单价 100% 或 0% 的子市场都先看 `umaResolutionStatus`，`disputed`/`proposed`/`resolved` 一律不进活跃行**；这类事件只能引事件级成交量，或直接弃用（本例改用「Jensen Huang out as NVIDIA CEO again by...?」阶梯盘写概率） |
| 事件的 `endDate` 为 `null` | 实测「Jensen Huang out as NVIDIA CEO again by...?」事件级 `endDate` 为空，但各子市场 `endDate` 齐全、均未过期。**事件级日期缺失时改看子市场日期**，不要因为顶层 `null` 就把整组当过期弃用 |
| 阶梯盘里「未来日期档」显示 0.0% 实际已关闭 | 事件 `closed=false` 时其阶梯档仍可能 `markets[].closed == true`、price 归零（整条阶梯随事件结算）。**只引用 `markets[].closed == false` 的子市场**，归零档不能写成「市场认为 0%」 |
| 打印子市场时漏掉 `closed` 字段，把已结算档当活跃档 | 本次起草用的临时脚本只打了 question 与 price，结果「比特币 11 月内重回 65,000 美元（已结算 100%）」「跌破 65,000 已结算为是」都被写成活跃行。**任何列子市场的脚本都必须同时打印 `closed` 与 `price`**，引用行只取 `closed == false`；确要提已结算档时写成「已结算为是」，不给百分比 |
| 下跌阶梯盘（dip-to）在窗口内逐档结算成 Yes | 价格一路下探时，`markets[].closed == true` 且 `price == 1` 的档是**已经发生的当场结算**，不能当活跃盘引用（实测 11/9–15 周盘口里 74,000、72,000、70,000、68,000 四档全部结算为 Yes，只剩 66,000 及以下还在交易）。写法是「本周已经跌到 68,000，下一档 66,000 的市场定价是 19.4%」，`.odds` 里逐档过滤 `closed` 再取，别把已结算的 1 当 100% 概率写进活跃行 |
| 整条阶梯已结算为 No，只剩最早的几档停在 Yes | 这不是「无数据」，而是**事件已发生**的硬证据（实测美伊「有效停火」系列 11-08/15/30、12-31 四档全结算为 No，仅 11-05、11-06 停在 Yes）。确认方式：`polymarket market <子市场 slug>` 读 `umaResolutionStatus=resolved` 与 `description`（本例：No = 美国对伊朗发动空袭或地对地导弹打击）。写法是「某系列从某档起全部结算为 No，结算规则把 No 定义为……」——引结算规则，不替它下因果结论；`.odds` 里该组行写 `0%` 并注明「已结算」 |
| 选举/计票类盘在结果公布后仍是 `closed=false`、价格 95–99%（实测台湾九合一开票后「国民党赢得 11 席」95.5%、「民进党赢得 10 席」96.0%、「国民党席次最多」97.2%） | 这类盘不是活跃预测，是**开票已落定、尚未结算**。写法要标清时点：「开票前定价」或「开票后已定价为 X%」，别写成「市场仍认为只有 95%」。同题还有更细的盘可用：`search "Taipei"`/`"Taiwanese"` 给出「台北市长胜选差距」档位盘（实测 8–12 个百分点档 99.0%，与报纸的领先 8.03 个百分点正好同档），比「谁赢」这种 99% 的盘信息量大得多 |
| `closed=false`、价格也不是 0/100，但 `umaResolutionStatus=disputed`（实测「AI 在 2026 年内证明黎曼猜想」） | 8 月那份价格的判断不够用：这一档 `closed=false`、`price` 从一周前 73.5% 落到 42.5%，看着像正常活跃盘，实际已在结算争议中。**判据要加一条：`umaResolutionStatus` 非 `null` 就不进活跃行**，`event <id> --fields markets` 一次读 `closed` + `umaResolutionStatus` + `price` 三列再筛。确要提就写成「已进入结算争议状态，价格回落到四成上下」，并在 `.odds` 里换成同事件内判定清楚的另一档（本例换霍奇猜想 / P vs NP / 杨–米尔斯 / Ramsey 数） |
| 同一主题下并列着几组判定标准不同的阶梯盘 | 别把「美伊有效停火」与「以色列—伊朗停火」当成同一个盘（实测同一天前者从 11-08 档起全结算为 No，后者 11-15 档仍有 86.5% 定价 Yes，一周前是 66.5%）。引用前先读 `description` 里的判定主体（美方对伊朗 / 以伊互相），两组方向相反本身就是可写的新闻点：一场冲突越线，另一场还在维持。**非地缘盘同样存在**（实测「Anthropic IPO Date」的 11-19 档 92.0% 与「Anthropic IPO by __?」的 11-19 前完成 93.2% 是两个判定，另有 11-30 前 98.6%、12-31 前 98.2%），引用哪一组就通篇用同一组 |
| 把已结算盘口当活跃市场写 | `events --open` 只保证 `closed=false`，**不代表 `endDate` 未过**；引用前逐条核对 `endDate`。`search`/`event` 更可能返回已关闭市场 |
| 赔率/榜单一小时内变了 | 与 HN 分数同样处理：发布前重跑热点榜逐条核对（用标题子串匹配，别拿完整标题当 dict key）。地缘盘与日内/月度阶梯盘几分钟就能双向移动（实测 5–15 分钟内多个档位变动 1–12 个百分点），一次写完后整篇统一成最后一次读数，别只改 `.odds` 漏掉正文与一周回顾 |
| `events` 的 `price` 与 `history` 的 `last` 差一档 | `.odds` 统一用 `events` 的 `outcomeTokens[].price` 并注明口径；只有「一周变化」用 `history` 的 `first`/`last`，两处不要求相等 |
| 热点榜重跑时同题事件掉出前 20 / slug 带 `ptptpt` 后缀 | 不要依赖「榜单里还查得到」。稳定取法：① `polymarket event <数字 id>`（把榜单 id 缓存下来）；② 用榜单给的**完整 slug**（形如 `us-iran-ceasefire-continues-throughptptpt`），去掉 `ptptpt` 会报 not found。`event` 的 `markets[]` 会混入大量已到期历史档，按 question 里的日期精确匹配。**实测同一早上的两次榜单几乎完全换人**（缓存过的 9 个事件全部掉出前 20），所以首次拉取就把事件 `id` 抄进笔记，复核一律走 `event <id>` |
| `history <slug>` 报 `Expecting value: line 1 column 1` | 大多是 slug 不完整：阶梯盘的子市场 slug 带数字后缀（如 `israel-x-iran-ceasefire-continues-through-december-31-415`），去掉后缀就报错。**一律把 `event <id> --fields markets` 返回的 `slug` 原样传进去** |
| `history` 的 `pointCount: 0` / 猜测 slug 的非 JSON 报错 | 无成交即无历史点，`first`/`last` 为 `null`，不写「一周变化」；slug 不存在会报 `Expecting value: line 1 column 1`。**一律先 `event <id> --fields markets` 读出 `markets[].slug` 原样使用** |
| 复核时赔率整体小幅漂移（实测停火 15 日档 95.9%→96.5%、比特币 67,500 档 80.5%→83.5%、Anthropic 上市市值中档 46.8%→44.5%、Fed 12 月加息 50bp 档 8.2%→7.0%） | 半小时到一小时的正常波动，不是错读。**发布前用同一批 `event <id> --fields volume24hr,title,markets` 重取一次，cap 与每行一起改写**；同时正文里出现的同一数字（含一周回顾）也要一并对齐 |
| 复核时单档赔率二十分钟内跳十几个点（实测「比特币 12 月 2 日高于 60,000 美元」57.5%→45.5%，「本周触及 62,000」58.5%→50.5%） | 当日/当周到期盘的日内波动可以远超“小幅漂移”，不能按 §7「小幅漂移」处理。**复核一律重跑整批 `event <id> --fields volume24hr,markets`，把正文、`.odds`、一周回顾三处的同一数字一起改**（本次改动 20 处，脚本用 `(旧,新)` 列表 + `assert count==1` 一次改完）；改完再 grep 一遍旧值确认全部消失。**注意别把自己写进死胡同**：初稿把「57.5% 站上 60k、58.5% 摸到 62k、45% 跌到 58k」写成“市场认为它会站在六十以上”，复核后三个数变成 45.5/50.5/53，结论要跟着改成“五五开、往上再冲的预期被收走”——数字改了结论没改，是全篇最容易被抓到的不一致。 |
| 重跑热点榜时事件级 `volume24hr` 整体回落 | 属滚动 24 小时窗的正常现象（实测同一天内以伊停火盘 85.2 万→77.5 万、封锁盘 52.7 万→44.3 万）。**`cap` 与各行必须用同一次 `event <id> --fields volume24hr,title,markets` 取回后统一改写**，别只改行不改 cap |
| `.odds` 的 cap（事件级成交量）与各行来自不同时刻 | 用 `polymarket event <id> --fields volume24hr,title,markets` **一次取回**成交量与全部子市场赔率，cap 与行同源；分两次取（先 title/volume、再 markets）会在中间隔一两分钟，阶梯盘足以挪 1–3 个百分点 |
| `event <id> --fields ...` 里同名问句出现两行、一行已结算一行活跃 | 本次实测 `event 89502`（2026 年 BTC 价格盘）：「Will Bitcoin reach $90,000 by December 31, 2026?」同时返回 `closed=True/uma=resolved/price=1` 与 `closed=False/price=2.75%` 两行。**按 `closed` 取活跃行**；写正文时把已结算档写成「已结算为是」，不给百分比，更不要把两行混算成一个概率。另外该事件里 `dip to` 与 `reach` 两个方向共用 slug 前缀，筛活跃档要同时看 `question` 里的 dip/reach 与 `closed`。 |
| `search` 返回同名不同年份的两条事件 | 实测「Bitcoin price on November 16?」同时返回 2026 与 2025 两条，2025 那条 `volume24hr` 为 `null`、价格停在历史结算值。**按 `endDate` 年份取当年那条，`null` 成交量不进算术**（同日另可用「November 16-22」周盘给区间赔率） |
| `event <slug>` 用猜测的 slug 会静默命中旧年份市场或输出空 | 猜 slug 可能命中上一年盘口，多市场事件则输出空。**一律先用 `search "<关键词>"` 拿到当年 slug 与赔率，再核对 `endDate` 年份**；复核也用 search。AI 模型盘（事件级 24h 成交约 $10 万）不在 `--min-liquidity 50000` 的热点榜里，必须单独 search |
| 同一事件里「年底档」与「每周/每日档」价格差得离谱 | 实测以伊停火盘（`event 711714`）的 `December 31` 档报 77.5%，而同事件的 `December 1/2/3/4` 四个已到期档停在 98.3%–99.9%——前者是「停火维持到那天」，后者是「到那天为止仍维持」的近确定事件，**不是同一个问题**。同事件内引用必须写清是哪一档的日期与措辞，别把近 100% 的短期档当成「市场认为停火很稳」的证据 |
| 新开或当日到期的阶梯盘在写作的一两个小时内整批挪动 | 实测 `Bitcoin above ___ on December 3?` 的 60,000 档从 27.5% 跳到 32.5%（20 分钟），`What price will Bitcoin hit in December?` 的 65,000/55,000 两档同步各动 1 个点。**当日到期盘的复核不能只跑一次**：发布前重跑 `event <id> --fields volume24hr,markets`，把正文、`.odds`、一周回顾三处一并改（本次改了 8 处），并用 `assert count==1` 防止改漏 |
| 阶梯盘里同一问句重复出现、价格差几十个百分点 | 实测「Will Bitcoin reach $62,500 in November?」在同一事件里出现 4 次，slug 分别带 `-from-november-20`/`-from-november-23` 等后缀，是不同创建日期各自开盘的盘口：旧的几条已 `closed=true`、price 停在结算值，只有最新创建那条在活跃交易（本次 52.5%）。**取活跃档一律看 `closed == false`，并选 slug 后缀对应最新创建日期的那条**；写成「市场认为 X%」时若取错，偏差可达数十个百分点。 |
| 取当年事件用数字 id 更稳，但长周期价格盘有重复矛盾子市场 | `polymarket event <id>` 稳定拿回当年事件。但长周期盘（`what-price-will-bitcoin-hit-before-2027`）同一问句会出现两行且数值矛盾（已结算旧行与活跃行并存），事件内同一 question 出现两次即按可疑处理。只用取值唯一的问题，或改引用当日阶梯盘 |
| 子市场 `endDate` 为 null | `events` 的 `markets[].endDate` 普遍为 `null`、也有带过期旧日期的；**核对是否过期一律看事件级日期** |
| 子市场缺 `umaResolutionStatus` 键（`KeyError`） | `event <id> --fields markets` 返回的子市场字段不齐：西班牙「下一任总理」盘（id 637442）的子市场就没有 `umaResolutionStatus` 键，直接用 `m['umaResolutionStatus']` 会抛 `KeyError` 中断脚本。**一律写 `m.get('umaResolutionStatus')`、`m.get('closed')`**，再用「`closed == False` 且 `price` 不在 0/1 附近 且 `uma` 为 `None`」三条件筛活跃档 |
| 席次/席位数阶梯盘比「谁赢」信息量大 | 实测 `polymarket search "Spain seats"` 一次给 PSOE / PP / Vox 三组「赢得 N 席」盘（分别 24h 成交 $7.3 万 / $4.3 万 / $2.5 万），「人民党赢得 132–137 席」97.9%、「工人社会党 114–119 席」96.2% 这类档位比「谁赢得最多席」的 100% 更有信息量。选举类主题优先用席次区间盘，`event <id> --fields markets` 取当年那份 |

### 正文抓取（`hn-briefing content`）

失败有两类：返回空/只有导航外壳，或**直接报错而非返回空**（`Expecting value: line 1 column 1`，JS 渲染页如 `techcrunch.com`、`lesswrong.com`、`clashreport.com`、`xcancel.com`）。**两类都先 `sleep 2` 重试一次再判定抓不到**（实测普通博客首次报非 JSON、重试即拿到完整正文）。

处理顺序：① 导航壳页用 `text.find(标题关键词)` 定位正文起点截取；② 改由订阅端同日中文报道补硬数据（标题仍标 HN points/comments）；③ 都拿不到就只写标题 + 讨论走向并注明「正文未能抓取」，不编造不硬凑（视频帖标注「正文为视频」）。

**PDF 论文帖（`github.com/.../*.pdf`）的取法**：`hn-briefing content` 只回 GitHub 导航，正文取不到。可核实的替代路径有两条：① `curl -s https://api.github.com/repos/<owner>/<repo>/contents/<path>` 直接列出该目录全部文件名（实测拿到 `openai/math` 的 `preprints/` 下数百个「论文名-日期」条目，可据此核对当日新增篇数与题名）；② 找同事件的评论/博客（如 `scottaaronson.blog`）读出结论与上下界关系，两者合起来就能写出「这是什么结果、与哪一批配套」。**不要靠 PDF 文件名之外的猜测补内容**。

**通则**：HN 帖一律用 `top 100` 输出里的 `url` 字段，按标题重拼路径或改日期会 404；**本地打印时也别截断 `url`**（实测把 `url[:60]` 打印出来再拿去抓，`www1.wdr.de` 直接 404，补全 slug 才拿到正文）（实测 `quantamagazine.org` 改日期直接 404）。站点反爬会变，**任何「抓不到」的结论都只在当次有效，先试再判死**。`hn-briefing content` 报 `fetch failed` 时先 `curl -s -m 30 <url>` 复核一遍：实测 `cr.yp.to/proofs/falseccp.html`（djb 的检查器 soundness bug 清单）CLI 三次都 `fetch failed`，`curl` 一次就拿到完整 HTML（正文是 SVG 图加 `<p><b>…</b>` 分组，`re.sub(r'<svg.*?</svg>','',seg,flags=re.S)` 去图后按 `<p>` 切块就能数出每套检查器报告的 bug 条数：Coq/Rocq 116、HOL98/HOL4 27、Lean 25、Isabelle 18、Metamath 9、Mizar 7、HOL Light 3）。

- **习惯性抓不到**（付费墙/反爬/JS）：`bloomberg` `wsj` `reuters`(401) `economist` `ft.com` `cbsnews` `aljazeera` `apnews.com`(403) `forums.spacebattles.com`(403) `businessinsider.com` `fortune.com` `seattletimes.com` `niemanlab.org` `thenews`、`tomshardware` `techpowerup.com` `techspot.com` `synopsys.com` `qualcomm.com` `pcmag.com`、`newscientist` `sciencealert` `science.org`(403) `pnas.org/doi/...`(403) `*.onlinelibrary.wiley.com`、`yahoo` `reddit.com` 帖子页、`github.com` 的 `tree/<分支>/<子目录>` 页（**例外：若该目录有 README，`tree` 页会带回 README 全文**——实测 `google-research/google-research/tree/master/cogentic_research_papers` 拿到了按日期分组的完整论文清单，这类目录页因此可抓；**单条 issue 页与 `discussions/<n>` 页实测可抓**——前者用 `text.find('Issue body actions')` 定位，后者（如 `github.com/glushchenko/fsnotes/discussions/2056` 的苹果下架申诉）正文在整页导航之后，长度约 6,000 字符；仓库 README 多数可抓但部分只回仓库头）、`discourse.haskell.org` 系（Discourse 实例的帖子页只回 `<style/>` 标签串，含 `discuss.python.org`；遇讣告/公告类帖改抓同一事件的 LWN 转载或维基百科条目取硬事实）、`statmodeling.stat.columbia.edu`、`aymannadeem.com`、`thediff.co`、`substack` 付费页、`jezebel.com`、`frogandtoad.ai`、`exfilweights.org`、`1011now.com`、`woodcentral.com.au`、`cpr.dk`、`debugbear.com`、`ajmoon.com`、`classaction.org`、`radar.cloudflare.com`(403)、`status.yandex.cloud`(SmartCaptcha)、`thehistoryblog.com`、`ua.news`、`deepmind.google/models/...`、`theatlantic` 系、`www.tesla.com`(403)、`themarshallproject.org`(403)、`equator.org`(500)、`pinecoder.dev`、`religionnews.com`、`arkm.com` 实体页(403)、`data.stackexchange.com`(403)、`visitnorway.com`(403)、`nurse.org`、`binarysecurity.no`、`progressives.house.gov` 新闻稿、`huggingface.co` 模型页（只回平台 JSON）、`cve.org` 记录页（只回一行标题，技术细节在讨论区与厂商公告里，只能按分/评论写）、`pwn.college` 首页（只回平台介绍，无文章正文）、`solarpowerworldonline.com`、`theranos.world`、`apiiro.com/blog`(403)、`openai.com`(403)、`*.onlinelibrary`、`phoronix.com`、`lamont.columbia.edu`、`hy.tencent.ai/research/...`、`cnn`/`euronews` 视频页、`starlink.com` 产品页（返回 `text: ""`，只留标题与讨论）、`fly.faa.gov/adv/...` 通告页（只回「Invalid/Missing Input Data」错误页，通告内容改由 CNBC 等媒体稿补）、`status.cloud.microsoft/`（只回标题「Microsoft service health status」）、`axios.com`(403)、`freightwaves.com`（slug 不合即 404）、`x.com/i/broadcasts/...` 直播回放页（只回登录墙外壳，标题与 URL 仍可用来确认帖子主题，正文/结论必须另找）、`spacex.com/launches/...` 发射任务页（`text: ""`，与 `starlink.com` 产品页同类）、`qwen.ai/blog?id=...` 模型发布页（`text: ""`，官方参数与价格只能取订阅端金十／联早／AI 聚合的同题稿）、`revscope.co`(非 JSON，同题数字取订阅端 cnBeta/风向旗稿)、`openai.com/index/...`（按路径分开判断：芯片设计类那篇 403，只能按订阅端 AI 聚合稿写；`/index/perplexity-and-intelligence/` 本次可抓全文）、`blog.google/.../genie-4-now-available`（本次报非 JSON，Gemini 博客其它发布页仍可抓，按路径分开判断）、`github.com/microsoft/onnxruntime`（仓库首页只回非 JSON，仓库 README 的「多数可抓」不含此页）、`fastcompany.com`(403)、`globalcommercegraph.com`（返回 `text: ""`，标题正确、`sleep` 重试亦然，只能按标题与讨论写）、`element.io/blog/...`(404，博客已迁站)、`europeanbusinessmagazine.com`（只回整页栏目导航，正文不在返回里）、`alcf.anl.gov`(403)、`researchgate.net`(403)、`lemonde.fr`(402，同一站点其它稿曾可抓，按文章分开判断)、`neowin.net`(403)、`nytimes.com` 的 COP31 气候稿(403，与「预览页可抓」并存，属单篇拦截)、`ruv.is`（按 HN 的链接抓会 404，站点会改 slug；只能按标题与评论写）、`z.ai/blog/...`（模型发布页返回 `text: ""`，参数与定价只能取订阅端 AI 聚合／金十同题稿）、`spelunkr.tv`（返回 `text: ""`，只能按标题与讨论写）、`newscientist` 亦见 406（与「抓不到」同处理）、**`github.com` 的 `blob/.../*.pdf` 页**（只回导航与文件头，正文取不到）、`upi.com`(403)、`news.sky.com`(403，US Air Force Cloud One 那条即如此，细节改取订阅端金十快讯)、`guardian.com` 单篇文章亦见 403（与本条「可抓」并存，按文章分开判断）、`blog.google/technology/...` 的部分发布页（实测 `/technology/developers/deepcrossattention/` 404，研究细节改抓 `research.google/blog/...` 原文或按订阅端 AI 聚合稿写）、`unkernel.dev`（只回「Starting… Couldn't start / Reload」加载壳，WebAssembly 演示站的正文必须另找）、`ryo.lu/journal/...`（只回站名，正文为空，只能按标题与评论写）、`ganigeorgiev.com/pocketbase`（PocketBase 新主页，返回 `text: ""`，迁移原因只能按 GitHub issue #7872 的正文写）、`techxplore.com`（非 JSON；`curl` 直取也返回「400 Bad Request … blocked by our server's security policies」，正文取不到，只能按标题里给出的幅度写，并注明系统容量与成本未取得）、`piyh.github.io` 的旧路径（返回「Redirecting to …」56 字符壳，按新 slug 取仍是相同壳，只能按标题与讨论写）、`consumerrights.wiki` 的条目页（正文**可抓**，但前 1,000 字符是 MediaWiki 侧栏导航，必须用 `text.find(标题)` 或从「From Consumer Rights Wiki」之后截取）。
- **Mastodon / mathstodon 实例**：`text` 为空，优先改抓帖里链出的独立站点（§2.2）。
- **Bluesky 帖页（`bsky.app/profile/<handle>/post/<rkey>`）**：`text` 为空、只回 `title`（形如「@simon.overgrown.garden on Bluesky」），与 Mastodon 实例同类，帖内容改由讨论区或订阅端同题稿取。
- **同一站点按路径/日期分开判断的两个新例**：`weli.dev/blog/...` 的 slug 会被站点改写（HN 榜单上可能还是旧 slug，`hn-briefing content` 与 `curl` 都只回空），**一律用 `top` 输出里的 `url` 原样抓**；`blog.google/innovation-and-ai/models-and-research/google-research/cellgemma-...` 报非 JSON，而同日 `aboutamazon.com/amazon-ergo`、`astral.sh/blog/ty-1.0`、`cirg.org/statements/1/`、`usb2shell.com`、`husseinsaleh.com/2026/12/01/...`、`mediaplaynews.com/...` 全部可抓（后两者的 HN 链接若被截断或少了 slug 尾巴，`curl` 会直接回「Page not found」——**先拿 `top` 的完整 `url` 再抓，别按标题重拼**）。
- **`deepmind.google/blog/...` 可抓，但返回的 `title` 可能是另一篇文章**（实测抓 AlphaProof Code 正文时 `title` 给的是 Signal 验证那篇的标题）：正文从正文标题第二次出现处截取，标题以正文为准，别按 `title` 字段写。
- **同一站点要分开判断**：`apple.com` 产品页可抓、`newsroom` 抓不到；`blog.google` 模型发布页可抓、`research` 页只回导航；`anthropic.com` 模型/研究页可抓，而同一夜的 `openai.com` 403——不要按「官方博客一律抓不到」处理。
- **旧结论会翻转，先试再判死**：`twitter.com` 单条推文页实测能拿到约 6,700 字符正文；`guardian.com`、`wired.com`、`spectrum.ieee.org` 报道页均已从「抓不到」翻转为可抓。
- **可抓（普通博客与新闻站默认先按可抓处理）**：新闻媒体 `arstechnica.com`（偶发反爬）`cnbc.com` `theverge.com` `bbc.com` `macrumors.com` `theregister.com` `404media.co` `prospect.org` `thespacereview.com` `cbc.ca/lite/story/...` `cbc.ca/news/...` `nbcnews.com` `meduza.io` `guardian.com` `wired.com` `spectrum.ieee.org` `nytimes.com`（预览页常返回全文，实测拿到卢特尼克芯片规则稿整段正文；upshot 类稿件 2026-11-18 两次返回 403，属站点侧拦截，先重试再判死）`litnews.ai`（联邦法院判决摘要，含法官认定与案号日期）`www1.wdr.de`（州台新闻稿，事故时间线可用）`smithsonianmag.com` `semiconductor-today.com` `propublica.org` `techdirt.com` `citizenlab.ca` `noyb.eu` `restofworld.org` `worksinprogress.co` `mubi.com` `numismaticnews.net` `pv-magazine.com` `sciencenorway.no` `news.yale.edu` `uchicagomedicine.org` `electrek.co` `posthog.com/blog` `lwn.net/Articles/...`（长文上限约 20,000 字符）；博客/长文 `terrytao.wordpress.com` `quantamagazine.org` `astralcodexten.com` `dynomight.substack.com` `eoinhiggins.substack.com` `thelastsoftwareengineer.substack.com` `erictopol.substack.com` `paulfwalsh.substack.com` `readtheprofile.com` `gultsch.de` `sockpuppet.org` `lexontech.org` `mouse.dev` `ollaya.dev` `dawo.community` `sancho.bearblog.dev` `unsung.aresluna.org` `hereticpleb.vercel.app` `macanorak.com` `derekthompson.org` `calnewport.com` `blog.alexewerlof.com` `ssp.sh` `colo.to` `molily.de` `manuel.darcemont.fr` `blog.faav.net` `squareorbits.com` `gamersnexus.net` `daringfireball.net` `earendil.com` `ben.stolovitz.com` `liao.gg` `metedata.substack.com` `vale.rocks` `cactuscompute.com` `dgt.is` `nullprogram.com` `pivotlake.io` `ideolalia.com/essays/...` `jepsen.io/analyses/...` `nullpt.rs` `xice.cx` `karpathy.bearblog.dev` `piefed.world/post/...` `calif.io` `danieltemkin.com` `jakearchibald.com` `zachlandes.com` `jamesfmackenzie.com` `sandordargo.com` `karrisaarinen.com` `scotthelme.co.uk` `steveblank.com` `pwn.ai/blog` `hightouch.com/blog` `filfre.net` `chalmovsky.com/posts/...` `rhaas.blogspot.com` `github.io` 博客页 `trigger.dev/blog/...` `blog.mistys-internet.website/post/...` `blog.jsbarretto.com/post/...` `circuithub.com/post/...` `apollo.com/wealth/insights-news/...` `php.net/archive/...`（安全公告）`freenode.net/article/...` `marc.info` 邮件列表、`*.we-have-a-problem.com`、各家**状态页**（`status.northflank.com` `status.bunny.net` `githubstatus.com`，事故时间线最硬素材）；官方/机构 `diff.wikimedia.org` `nobelprize.org` `eff.org`（URL 用真实 slug）`swarmtraces.org` `authorsguild.org` `fireworks.ai/blog` `worldlabs.ai` `artificialanalysis.ai` `supabase.com/blog` `blog.gitbutler.com` `turbopuffer.com` `developer.apple.com` `deepseek.com` 产品页 `mistral.ai/news` `kimi.ai/blog/...` `minimax.io/blog/...` `cohere.com/blog` `blog.character.ai` `anthropic.com/engineering/...` `home.cern` `po-ru.com` `reflection.ai/blog` `vals.ai` `helgilibrary.com` `pola.rs` `arxiv.org/abs/...` `ourworldindata.org` `nature.com/articles/...` `springer` 系、`blog.talosintelligence.com` `wiz.io/blog` `jetstream.security/insights/...` `labs.cloudsecurityalliance.org/research/...` `phorion.io/blog/...` `atlasum.net/blog/...` `parameter.ai/labs/...` `already-clean.goodfire.com` `mercor.com/research/...` `waymo.com/blog/...` `ipinfo.io/blog/...` `strandsagents.com/blog` `neil.fraser.name/news/...` `notesbylex.com` `docodethatmatters.com` `evanxmerz.com` `notion.com/help` `blog.val.town` `connect.queenslibrary.org` `news.exeter.ac.uk`（路径必须取自 `top` 输出的 `url`，改路径会 404）`cs.cmu.edu/learn`（课程项目页，正文在导航之后）`hackerbooks.org` `labs.ycombinator.com/projects/...` `occupysaas.com` `bfl.ai` `starskirmish.com` `github.com` 仓库 README（多数可抓，完整约 7,400–11,000 字符；`about` 段之后的正文从 `README` 标题第二次出现处截取）、`nicolasbouliane.com/blog/...`（个人站长文，含流量曲线叙述）、`microsoft.ai/news/...`（Ignite/MAI 发布页，型号与定价表在导航之后，从标题第二次出现处截取）、`inside-db.com`（跨境调查专题首页，各条报道的标题与要点齐全）、`energy-based-reasoners.github.io`（论文项目页）、`techstackups.com/articles/...`、`consumerrights.wiki/w/...`（维基条目正文在目录之后）、`cam.ac.uk/news/...`（剑桥新闻稿）、`leanprover-community.github.io/blog/posts/...`（社区联合声明，正文含全部判据）、`math.mit.edu/~drew/grh/`（验证记录表，逐项结果与日志链接齐全）、`thinkingmachines.ai/news/...`（模型发布页，参数与基准在导航之后）、`kobi.music/research/...`（模型页，基准表以纯文本行给出）、`ninlive.com`、`simple-bench.com`（榜单页含人类基线分）、`pwn.ai/<产品页>`（根路径可抓；`pwn.ai/blog` 除外）、`architectlabs.com/blog/...`、`onurgumus.github.io`（项目文档首页）、`manidoraisamy.com`、`blog.harrison.page`、`curiousbits.nl/blog`、`blog.tymscar.com`（排障长文）、`betterdatacenterproject.com`（数据中心用电案例报告，机组级数据齐全，从 `Finding 1` 起截取）、`arm.jonpalmisc.com`（单个作者维护的体系结构参考站，首页即正文）、`aeon.co/essays/...`（长论文本约 20,000 字符上限）、`scientificamerican.com`（气候类报道含 Copernicus 原始数据描述）、`sciencedaily.com/releases/...`（NASA/NOAA 新闻稿转述，摘要段即结论）、`blog.kagi.com`（产品公告，正文在 `All Posts` 之后）、`robkhenderson.com/p/...`（评论类 Substack，可抓全文）、`caranddriver.com`（车厂新闻，正文在标题第二次出现处）、`osw-alliance.net`（政策倡议站首页即正文）、`jeffgeerling.com`（个人技术博客）、`stulle.app`（只回界面外壳，属小游戏站点）、`consumerrights.wiki/w/...`（维权维基条目，正文含完整的帮助页版本对照表与条款修订日期，是本轮 Audible 下架下载按钮最硬的一手）、`malspark.com/blog/...`（恶意 GGUF 扫描报告，含仓库总数与下载量，正文排在导航之后）、`1password.com/blog/...`（事故说明，`The short version` 之后是逐项受影响/未受影响清单）、`cs.stanford.edu/~knuth/...` 与 `www-cs-faculty.stanford.edu/~knuth/...`（Knuth 个人页的两个域名都可用，纯文本无导航）、`emailfa.st/blog/...`（个人技术博客，政策变动的版本对照写得最细）、`www.jannis.io/<slug>/`（创业者长文，实测拿到 NIS2 逐条法条引用与 25 国注册约束的完整论证）、`adamgreenough.net/blog/...`（WordPress/PHP 版本统计长文，含 53%/31%/14% 三档占比）、`idw-online.de/en/news<数字>`（德国科学信息服务机构新闻稿，微塑料家庭灰尘研究给出 105 户/208 份样本与每平方米每日 35 微克）、`cirg.org`（密码学事件审查组首页即正文，成员名单与「即将发布」声明齐全）、`ailately.com/articles/...`（AI 新闻聚合站，正文在整页导航之后，`Four federal cases` 一类调查稿含案件金额与当事人）`aboutamazon.com/amazon-ergo`（模型发布页，基准表是全段纯文本：DeepSWE 74.2/Kimi 77.9/Opus 5.5 71.3 等，能逐条对数）、`nextplatform.com/compute/...`（数据中心报道，PwC 的 8000 亿/1.8 万亿估值在正文中段）、`argmin.net/p/...`（Ben Recht 的批评稿，全文可抓）、`words.filippo.io/...`（密码工程解读，正文即结论，可整段引用）、`zmievsa.org/posts/...`（工作流批评长文，引用了 Dan Luu 与 Kun Chen 的实测）、`sharamp.com/personal/...`（个人随笔，可抓全文）、`blog.dera.page/posts/...`（DMCA 下架统计，四份通知与仓库数字齐全）、`cepr.harvard.edu/news/...`（教育研究通讯，样本量与 0.01 标准差结论在导语）、`today.ucsd.edu/story/...`（校园新闻稿，`Key Takeaways` 段即结论）。正文常排在整页导航之后，用标题、图片说明行、日期行或正文首句定位。
- **公司对具体事件的官方回应常以金十连续快讯形式出现**，逐条引用即可写成官方口径，比外媒转述更硬。
- **公司声明页（`nvidianews.nvidia.com` 这类 newsroom）可抓，且常是同事件最硬的一手**：实测英伟达董事会 11-08 声明拿到完整正文（调查主体、措辞、否认口径三句俱全）。同事件的外媒稿（`bbc.co.uk` 可抓）会补上声明里没有的部分——本例是当事人承认婚外情并道歉、公司市值、国会三个委员会的信件，两者合起来才成稿。`bloomberg.com` 仍抓不到。

### 头条选择与分数复核

**不要盲从 rank 1**，按三标准合看：实质内容优先于纯分数、正文可抓取、与订阅可交叉印证；通常落到 rank 2 或更高，并在 stats 行说明理由与更高分帖的去向。

| 问题 | 处理 |
|---|---|
| 前三条高分帖都已在前一日用过（旧帖仍霸榜） | 本次实测：榜首 Audible 帖 1515 分、次高「Claude 蓄意破坏 ML 任务」1009 分、「1 欧元邮箱」953 分，三条全在昨日 HTML 里出现过（分别为昨日头条与两处引用）。**判据仍是 grep 昨日 HTML**，但处理方式不是「再选一遍同一条」：在当日**新出现**的帖子（用 `top` 的 `time` 与昨日终点比较，或用 `url` 对齐新旧两份榜单）里挑实质内容最硬的一条作头条，并在 stats 行逐条写明这三条更高分帖「昨日已作头条 / 已并入第 N 段」，读者才看得出顺延的理由。本次选中的 `bannedfromgoogle.com`（933 分）与当日谷歌承认误封、撤回搜索历史训练政策构成同一条线，正文可抓、可逐项核对。 |
| rank 1 分低无正文 / 跨天榜单几乎不变 / 榜单被旧帖霸榜 | **判定昨日终点别按 cron 的 06:00 假定**：取窗口内 `status=='read'` 的最新 `published_at`。筛新帖用 `top` 输出自带的 `time`（unix 秒）与昨日终点比较，比看 rank 可靠；已当过昨日头条/背景的旧帖一律排除，即使分数继续涨。rank 1 也可能就是最优选，此时在 stats 里注明当日最高分帖为何不选 |
| 当日最高分是前一日旧帖、但昨日简报没写过 | 旧帖不等于必须排除：grep 昨日 HTML 确认未覆盖，再看订阅端当日是否有**新增**印证，两条都成立就并入对应主题段并在 stats 里注明「当日最高分帖为前一日旧帖，已并入第 N 段」。**判定「是否已写过」以 grep 昨日 HTML 为准**，不以时间先后为准（昨日 HN 快照可能早于该帖发布） |
| 同夜双发 / 同事件多帖霸榜 | 合并为一条头条叙事：取分数与讨论量更高且正文可抓的帖为题，stats 注明同事件另一帖与分值，摘要并列双方口径 |
| 榜首帖常是区块浏览器/数据查询页 | 应用外壳抓不到，只在标题里给出一个金额或曲线。金额口径并列同事件的其他帖子，统计数字改从订阅端同题报道取，并注明该页未抓取 |
| 写作耗时较长时复核要重跑两次以上 | 先把正文所有「分/N 评论」用正则列出来，对着最新榜逐条核；掉榜帖注明「刚掉出前 100，分数取首次拉取」，不要因 MISSING 就删引用；头条 stats 行同样要改 |
| 发布前复核全部分数 | 重跑 `top 100`，用「标题→(score, descendants)」字典 diff 正文引用的每条帖（含次级帖与头条 stats 行）。**同一帖在写作的一两个小时内分数可能接近翻倍**（实测 FAA 停飞帖 488→881 分、评论 199→512，rank 始终第 1；本次 Lovable 帖 485→504 分、Starship 帖 208→256 分、415 分钟内仍在爬），且两次拉取之间榜尾会整批换人：一律以发布前最后一次拉取的数为准，头条 stats 行同样改用最终值。**用标题子串匹配且子串要够独特（且大小写敏感：标题是 `Yes, 17M lines of Lean` 时用小写 `17m lines of Lean` 会误报 MISSING）**：`HackerTube` 会同时命中 `HackerBooks – HackerTube…`；被批评的帖子标题里会引用原帖全名而互为子串。改用前 15–20 字符前缀、`str.startswith` 或按 `url` 区分；HN 会改写/截断标题，全等匹配会把仍在榜的帖误报 MISSING |
| rank 号会大幅挪动 | 正文写了「第 N 位」时，rank 与分数一律按**最后一次拉取**写。**别把「首页第 1」写进 stats 行**：实测一条 590 分的帖一小时后整条掉出前 100，写法应是「最高到过第一 + 发布前分数/评论」。改动十几处时用一次性 python 脚本批量替换：`(旧子串, 新子串)` 列表，每处先 `assert h.count(old)==1` 再 `replace`，任何一处不为 1 立即报错 |
| 复核时用 `url` 对齐新旧两份 `top 100`，别用标题 | 本次 97 条里有 50 多条在一小时半内分数或评论数变化（多数 +1 到 +32 分，个别接近翻倍：Nielsen 撤书 226→258、偷卡脚本 330→342、Grok 起诉 113→143、Clareless People 访谈 67→92），同时有一条（`twitter.com/skirano/...` 97 分/20 评论）整条掉出前 100。脚本写成 `{x.get('url',''): x}` 两遍建字典、`for u,x in new.items()` 比对，比按标题匹配稳得多；掉榜帖在正文注明「发布两小时后已掉出前 100，分数取首次拉取」，不要因 MISSING 就删引用 |
| HN 帖标题被改写 / 榜尾掉榜 / 连字符被替换 | 按标题 + URL 识别同一帖，rank 仅参考。**HN 会把 ASCII 连字符换成 U+2011**，用含连字符的子串会判 MISSING，改用不含连字符的短子串。**站点标题也会被整句改写**（实测同一条 apnews 链接从「Outages reported at Bank of America…」被改成「Technical issue at JPMorgan Chase triggers…」），标题 diff 会同时报旧标题 MISSING + 新标题陌生，**复核脚本必须按 `url` 对齐**，只按标题对齐会误判成掉榜。`top 100` 偶返 99 条、个别 Ask/文本帖无 `url` 键属正常，解析用 `x.get('url','')`；已掉榜帖用首次拉取值或省略分数 |

### 内容与事实核对

| 问题 | 处理 |
|---|---|
| 具体数字/细节无法溯源 | 用「全窗口正文语料 grep」判定：同一条分页逻辑把 `--compact` 换成 `--compact --plain-text` 再拉一份（两天窗约 9 次请求、一周窗约 16 次，几秒），落盘 `/tmp/mf_pt.json`、`/tmp/mf_week_pt.json` 后本地 grep。**关键词用最短可辨识短语**，**并把两天窗与一周窗语料合并后再判**。确实搜不到就改写为可验证的等价表述 |
| 单一来源的重大科学宣称（厂商官方发布，无第三方印证） | 写成「宣称」并交代验证状态：逐项列宣称内容 + 形式化/专家审查情况 + 仍需学术界独立确认 + 配一条反对意见；不写成已确立结果 |
| 社区认证把「宣称」升级成「已核对」后，写法要分层 | 本次实测：Lean 与 Mathlib 社区 11-21 联合声明认证 Alpöge 的黎曼猜想证明（175,187 个模块零错误编译、五个主定理只依赖 propext/Classical.choice/Quot.sound、nanoda 与 con-leche 两个独立内核接受完整导出、语句经 comparator 与 con-leche --compare 双重比对）；同日 MIT 的 Sutherland 验证页仍列出未完成项（lake comparator 端到端、Lean 默认内核单线程重放）。**要写清「认证的是 Mathlib 里的哪条语句」、「哪些检查已完成、哪些仍在跑」，并把「同一作者同时声称的广义/扩展版本」与已验证的部分分开**；不要因为社区声明就写成「黎曼猜想已被证明」，也不要沿用昨天的「无独立复核」措辞 |
| 一天内出现两份同题证明 / 同一命题被两方宣称解决 | 两份都要写，并交代各自的验证状态与作者身份（本次：Alpöge 的 Lean 代码由 Claude 生成、作者自称尚未完全读懂、无独立复核；Masullo 的草稿纯人类、Brian Conrad 已审数月、Ravi Vakil 提前公开）。**同一命题的两份宣言并列，等于「未确认」，不能把其中任一份写成结果**。HN 上同题多帖并存时按分数与讨论量各取一条，并在 stats 里并列两个分数 |
| 把「机构前瞻」当结果 | 决议/数据类事实只采信**发布时点晚于事件本身**的报道，并检查措辞有无「预计/料/前瞻/机构预测」。前瞻稿只能写成「市场预期」，投票比例、决议措辞只在决议后的报道里取 |
| 选举日期、指数点位这类日历事实被写成想当然 | 中期选举投票日是 **11 月 3 日**（多数快讯写「当地时间 11 月 3 日投票结束」，也有稿子按计票/揭晓日写 11 月 4 日）；写「11 月 N 日选举」前先在全窗口语料 grep 一次投票日，别用「结果揭晓日」。同类：09:30 开盘时段发布的行情快讯是**盘中**读数，收盘点位只在标题含「收盘」的稿子里（金十的「金十图示…（美股收盘）」是图片，正文为空，取不到数） |
| 单笔支出/投入的金额在不同源里差一倍 | 政治捐款天然分层（直接捐、PAC、其他渠道），各机构估算不同。**写法是给区间并说明原因**，不要挑一个当定论，也不要写「据报约 X」含糊过去 |
| 同一条快讯的标题与正文数字不一致 | 金十的请愿快讯标题写「已超15万」、正文写「已超10万人签名」（正文模板未随标题更新）。**两处都引用并注明哪个来自标题**（「16 日 04 时 55 分的快讯标题写为超 15 万」），别只抓一处就当成事实，也不要自行判定哪个是笔误 |
| 同一经济数据在不同源里对不上 | 联早、竹新社、金十常引用同一次发布的不同口径，**先做加法再下结论**（分项之和可能正是另一家的总额）。按总额写、必要时并列出分项 |
| 同一笔罚单/支出在不同源里币种不同 | 实测意大利对 Meta 的同一笔罚款，意方机构口径 <span>8.05 亿</span>欧元、路透口径 <span>8.87 亿</span>美元，HN 同事件三条帖并存。**并列写两个数字并注明各自口径，不要自行换算成一个数** |
| 同一订阅事件跨天状态反转 / 连续剧式进展 | 写作前读昨日简报对应段落，反转写成「同一事件的最新一轮交锋」并并列双方说法；连续剧围绕新角度展开不复述。**判定「是否已写过」用全文 grep 昨日 HTML 的关键词**。中国数字时代会在不同日期重复存档同一事件（同一案不同公众号成文、同一篇隔几天以新 id 再入库），逐条过 CDT 条目时先 grep 排除重复。本地没有历史成品时先从远端取回最近两篇再比对 |
| 用户说「太 AI 了」 | 见 §4.4 |
| footer 的「N 个源」 | 与实际窗口内出现的 feed 数一致（`Counter(e['feed']['title'])` 的条数），QA 时核一遍 |

### 质量检查

| 问题 | 处理 |
|---|---|
| QA 报 "PLAIN HAS DIGITS" | 引入段出现阿拉伯数字即触发：中文量词前的数字（「2 纳米」「16 岁」）、模型/软件版本号（「Fable 5.1」「htmx 4.0」）、游戏名里的数字（「《半条命 2》」）、组织缩写（「G20」）都算。改写为「最新工艺」「未成年人」「新的大版本」「二十国集团」，数字与版本号全留给 card；中文数字可通过但尽量避免 |
| 用脚本批量改 HN 分数与赔率时，某一处 `assert count==1` 失败 | 本次实测：赔率行内的 `<span class="num">22.0 万美元</span>` 设想形态与实际不符（cap 里那段其实是纯文本）。**先把待改字符串用 `grep -o` 确认实际形态再写替换串**，或把脚本写成「先打印未命中的旧串，再退出」，避免改了一半留下不一致；一失败就整批重跑，批内不要有已改与未改混杂 |
| 头条 stats 行写成分值被 `<span class="num">` 包住 | §9.4 断言里这个字符串会匹配失败。**要么写纯文本 `905 points / 392 comments`（模板原文就是这么写的），要么断言按去掉 span 后的文本比**；批量替换 HN 分数时先 `grep -o '<x> points'` 确认实际形态再写替换串 |
| `.odds` 的 cap 与各行要按最后一次 `event <id> --fields volume24hr,markets` 重取 | 本次隔约四十分钟复核，停火 12-31 档 69.5%→70.5%、黄仁勋 12-31 回归 7.1%（不变）但 2027 档 31.5%→32.5%、Anthropic 市值档 39.2/43.3/13.2→39.1/43.4/13.1、比特币 16-22 周盘 44.5→45.5、11-19 高于 62k 61.7→62.3、Fed 不变项 2.1→2.2。**只改行不改 cap、或只改 `.odds` 不改正文与一周回顾，都算没复核**；脚本用 `(旧,新)` 列表 + `assert h.count(old)==1` 一次改完 |
| 正文数字的溯源 grep 会因写法不同误判 | 语料里是 `2.25亿`／`5.5万亿美元`／`95780.00`，正文写 `2.25 亿`／`5.5 万亿`／`95,780`，**直接 grep 全角空格+千分位会全部 0 命中**。判定「查不到」前先把数字与单位之间的空格、千分位逗号都去掉再 grep；确认命中后再看上下文 |
| 印刷的 `len(html)` | 是字符数不是 UTF-8 字节数，与 scp 文件大小对比时别误读 |
| 简报里出现 miniflux id | 任何 6 位纯数字都是泄漏的 entry id，发布前删干净；§9.4 有硬断言 |
| id 断言与金额写法 | `\d{6}` 只看连续六位数字：价格写成千分位或中文「万/亿」（`82,000 美元`、`10.79 亿`）既过断言又好读；六位业务整数（交付量 `106127 台`、CFTC 持仓 `181970 手`）会被拦，改写为「10.61 万」「18.2 万」 |
| 安全类稿件写 CVE 编号会被误拦 | 后段是六位数字的 CVE 会让断言失败。① 后段不是六位的可直写；② 六位的改写为「一个满分漏洞」或换 GHSA 编号；③ 确需写出时临时放宽断言，发布前再跑一遍确认无其他泄漏 |

### 发布与并发

| 问题 | 处理 |
|---|---|
| 远端 `index.html` 指向旧的 / 不确定是否推送成功 | 见 §8.1：先 `find -type l -delete` 清软链再 `ln -sf`，以两端 MD5 一致为成功标准 |
| 当天已有同日期成品 / cron 正在并行跑 | 先看成品时间戳、`run-YYYY-MM-DD.log`、`ps aux \| grep run-briefing`。**`ps aux` 抓不到正在跑的 cron**，用 `fuser -v <日志文件>`（本机没有 `lsof`）或 `grep "$(stat -c %i <文件>)" /proc/locks`；持有者是 `bash`→`npm exec`→`sh`→`pi` 即 cron 在跑。日志在 06:00 后仍持续增长（`wc -c` 递增）同样是证据 |
| `scp` 首次报 `Connection closed`（exit 255） | 实测 `ssh b "echo ok"` 立刻成功，而 `scp` 被关闭：属 SSH 复用/网络瞬断。**先单独跑一次 `ssh b "echo ok"` 确认链路通，再重试 `scp` 即成功**；仍失败才按 §8.1 停下报告。整条推送命令前面加 `timeout 60`，避免挂死 |
| 当天已有**完整**同日期成品 | **完整也重写，不跳过也不只重推旧的**：cron 窗口比凌晨多几小时。以已有成品为基础（保留仍成立的事实），重拉窗口、替换全部 HN 分数/rank、补入新素材，重跑 §6 与 §9.4，覆盖后按 §8.1 重推并重核 MD5 |
| 自己就是 cron 拉起的进程 | 父进程链是 `bash`→`npm exec …pi`→`pi` 且持有 `run-YYYY-MM-DD.log`，说明本次就是 `run-briefing.sh` 的 `-p @playbook` 运行（flock 已由自己持有）：直接执行到底，不要等 cron、不要重跑、不要反复核 MD5 |
| 当天成品被中断（footer 留着 `__MARKED__`、未推送） | 判定：成品 mtime 早于本次起点几十秒到几分钟、当日日志只有本次一条 header、lock 持有者是自己。**不重写，四项校验后补完**：① 用全窗口语料 grep 校验成品里每个数字/细节都有出处 ② 用最新 `top 100` 更新全部 HN 分数 ③ 跑 §9.4 QA ④ 改 footer 并推送。约十分钟，比重写快得多。**最硬的判定信号是「footer 留着 `__MARKED__` + 日志末尾没有 `执行结束 exit=` 行」同时成立**（日志可能只写到 header 或停在模型 429/overloaded）；此时窗口内 unread 常上千条（本次 1241 条），标已读按 300 一批跑满 |
| 手动会话写到一半，`run-briefing.sh` 起来接管成品 | 它会把手动半成品当「被中断的同日成品」校验补完再推送。**此时手动会话不要抢推**：等它结束再核 MD5，**并逐句复核它改过的地方**（实测曾把前瞻数据写成决议结果）。自己先推会被对方覆盖，需重推 |
| cron 日志写「今天的简报已存在，本次跳过」但成品不在 | 幂等判断看的是当时文件，日志只是快照。**一律以现在的成品文件为准**，不在就照常生成并推送 |
| cron 跑完无产出 | 多种表现都按「未执行」处理、放心手动跑：日志只有 header；日志是「你贴了手册但没说要做什么」的提问式输出；连日志都没生成；日志有 `[pi-trace-id]` 块但末尾 `Connection error.`/`Request timed out.`、`exit=1`；日志是 Cloudflare 5xx 错误 JSON（provider 侧 SSL 握手失败）；日志是一行 `401 …This API key has expired`（换密钥后重跑）；日志是一行 `410 …Model X has been deprecated`（改 `run-briefing.sh` 里写死的 `--model` 后重跑，它不持幂等文件，重跑会自动把窗口变成「昨日终点 → 现在」）。`Warning: Model "..." not found … Using custom model id` 只是警告不影响执行。**以「日志有无执行痕迹 / 成品文件」为准**。cron 失败会把新增窗口拉长（可超 30 小时、unread 上千条），昨日终点仍用窗口内已读条目的 `max(published_at)`；手动 scp 会覆盖 cron 留下的同名空文件，推送后再核一次 MD5 |

---

## 8. 交付

- 文件：`briefing-playbook/briefing-YYYY-MM-DD.html`。
- 完成后向用户简述：① 结构（几个主题+回顾）② 头条选择理由 ③ 引用的 Polymarket 盘口与价格口径 ④ 已读标记情况 ⑤ 剔除的存疑内容 ⑥ 可选调整项。

### 8.1 发布到远端（每次运行必做，一次执行到底，无需确认）

服务器 b（`~/.ssh/config` 已配 `Host b`：`b.limour.top:20022`，User root）：

```bash
scp -q briefing-playbook/briefing-YYYY-MM-DD.html b:~/base/NGPM/data/briefing/ && \
ssh b "cd ~/base/NGPM/data/briefing && find . -maxdepth 1 -type l -delete && ln -sf briefing-YYYY-MM-DD.html index.html && md5sum briefing-YYYY-MM-DD.html" && \
md5sum briefing-playbook/briefing-YYYY-MM-DD.html
```

两端 MD5 一致即推送成功（异常时才补 `ssh b "ls -la ~/base/NGPM/data/briefing"` 看软链）。

- 远端只保留一条软链接 `index.html`；历史文件全部保留，只是不再被指向。
- `scp`/`ssh` 任一步非零退出就停下报告，不静默继续。
- 若 cron 正在并行执行：推送后等它结束**再核一次两端 MD5**，被覆盖就重推（保持 `index.html` 指向最新）。

### 8.2 经验沉淀（全部执行完毕后必做）

- 有新的坑、用户新偏好、或实测验证过的命令行为，**立即写进本 playbook**（对应章节或 §7）。**沉淀只增结论与判据，不堆砌逐个日期的实测流水**——同类情形（如某站点可抓/不可抓）合并为一条清单，新证据补进清单或替换过时结论。
- 更新后提交（`briefing-playbook/` 目录被 `.gitignore` 忽略，只提交手册与脚本）：

```bash
cd /root/pi-playbook && git add briefing-playbook.md run-briefing.sh && git commit -m "docs: 更新简报 playbook（<一句本次经验>）"
```

- 无新经验则跳过。

---

## 9. 常用代码段

### 9.1 拉取两天窗口数据（探 total 全量分页）+ 按 feed 统计

```bash
export PATH="/root/pi-playbook/.agents/skills/miniflux/bin:$PATH"
```

```python
import json, subprocess, time
from collections import Counter
AFTER = "<今天减 2 天的日期>"   # 一律绝对日期，勿用相对时间；一周回顾换成一周前
base = ["miniflux", "entries", "--status", "read,unread", "--after", AFTER,
        "--order", "published_at", "--direction", "desc", "--limit", "200", "--compact"]
total = json.loads(subprocess.run(base + ["--limit", "1"], capture_output=True, text=True).stdout)["total"]  # 返回 {total, entries}；stdout 是 str，必须 json.loads
all_e = []
for off in range(0, total, 200):
    es = json.loads(subprocess.run(base + ["--offset", str(off)], capture_output=True, text=True).stdout)["entries"]
    if es: all_e += es          # 空页 = 正常终点，不重试
    time.sleep(0.3)
json.dump(all_e, open('/tmp/mf_all.json', 'w'), ensure_ascii=False)
print('total:', len(all_e))
for k, v in Counter(e['feed']['title'] for e in all_e).most_common(): print(f'{v:4d}  {k}')
```

**核正文用 `--compact --plain-text`**：上面的 dump `content` 为空，只能分组、看标题、筛 unread id。核对事实时换 `--compact --plain-text` 再拉一份落盘 `/tmp/mf_pt.json`、`/tmp/mf_week_pt.json` 后本地 grep，比逐条 `miniflux entry <id>` 快两个数量级。

### 9.2 读正文（去 HTML 标签）

```bash
miniflux entry <id> | python3 -c "
import json, sys, re
d = json.load(sys.stdin)
t = re.sub(r'<[^>]+>', ' ', d.get('content') or '')
t = re.sub(r'\s+', ' ', t)
print('TITLE:', d.get('title')); print(t[:700])
"
```

### 9.3 筛窗口内 unread id 并批量标已读（不要用 mark --all）

```bash
python3 -c "
import json
all_e = json.load(open('/tmp/mf_all.json'))
unread = [str(e['id']) for e in all_e if e['status'] == 'unread']
print(len(unread)); print(' '.join(unread))
" > /tmp/mark_ids.txt
IDS=$(cat /tmp/mark_ids.txt)
total=0
for i in $(seq 0 300 $(($(wc -w < /tmp/mark_ids.txt) - 1))); do
  chunk=$(echo $IDS | cut -d' ' -f$((i+1))-$((i+300)))
  [ -z "$chunk" ] && continue
  out=$(miniflux mark $chunk --status read)   # 输出 Marked N entries as read 即成功
  echo "$out"
  n=$(echo "$out" | grep -o '[0-9]\+' | head -1)
  total=$((total + ${n:-0}))
done
echo "TOTAL MARKED: $total"   # 用这个数写 footer 的「已读 N 条」
```

### 9.4 发布前质量检查（标签配对 / 禁句 / 外链 / 无 id 泄漏 / Polymarket 断言）

发布版 HTML 里**不得出现任何 miniflux id**；溯源靠 §7「全窗口正文语料 grep」的关键词比对。

```python
import re
html = open('briefing-YYYY-MM-DD.html').read()
for tag in ['div', 'span', 'b', 'h3', 'h4', 'p', 'footer']:
    o = len(re.findall(r'<%s[\s>]' % tag, html)); c = len(re.findall(r'</%s>' % tag, html))
    assert o == c, f'{tag} {o}/{c} MISMATCH'
for bad in ['不是…而是…', '硬币的两面', '把镜头拉远', '__MARKED__']:
    assert bad not in html, bad
assert not re.findall(r'(?:不是|没有|并非|原因不在|理由不在|起因不在)[^，。；\n]{0,20}[，,][^。；\n]{0,20}而(?:是|在于)', html), '否定式对比句式！'
# 规避写法：直接给正面陈述，不要先否定再肯定
# 技术帖正文里的 URL（如 mcp.postman.com/mcp）先去掉 scheme 再断言，或写成不带 https:// 的形式
# 正文用反引号包命令/路径时转成 <code>（可内联 style），发布版不留反引号
assert not re.findall(r'https?://[^"]+', html), '外部资源！'
# 引入段(plain)不得出现数字（允许一周回顾的日期窗口如「8 月 18 日至 25 日」）
for m in re.finditer(r'<div class="plain">(.*?)</div>', html, re.S):
    txt = re.sub(r'\d+ 月 \d+ 日至 \d+ 日', '', m.group(1))
    assert not re.findall(r'\d', txt), f'plain 含数字: {m.group(1)[:50]}'
# id 正则用 \d{6}：当前 id 是 6 位、首位 3；写成 23,875 / 10.61 万不会命中
leaked = sorted(set(re.findall(r'(?<![\d.])(\d{6})(?![\d])', html)))
assert not leaked, f'简报里出现 miniflux id，必须删除: {leaked}'
# Polymarket：正文至少引用 3 处赔率（footer 里的「Polymarket 热点榜」也算 1 处）
assert html.count('Polymarket') >= 3, 'Polymarket 引用不足 3 处'
print('OK')
```

### 9.5 拉取 Polymarket 热点榜并打印可写进简报的赔率行

```bash
export PATH="/root/pi-playbook/.agents/skills/polymarket/bin:$PATH"
# 不剔除体育会让榜单被单场比赛霸占
polymarket events --open --order volume24hr --exclude-tag sports --min-liquidity 50000 --limit 20 > /tmp/pm_hot.json
```

```python
import json
d = json.load(open('/tmp/pm_hot.json'))
for e in d['events']:
    print(f"== {e['title']}  | 24h ${e['volume24hr']:,.0f} | liq ${e['liquidity']:,.0f} | end {e['endDate'][:10]} | id {e['id']}")
    for m in e.get('markets', []):
        yes = next((t for t in (m.get('outcomeTokens') or []) if t['outcome'] == 'Yes'), None)
        if not yes or yes.get('price') is None:   # 无成交/无挂单时 price 也是 null，必须跳过
            continue
        print(f"   {yes['price']*100:5.1f}%  {m['question'][:80]}  (bid {m.get('bestBid')} / ask {m.get('bestAsk')})")
```

单市场精确口径与一周变化（只取 `first`/`last`）：

```bash
polymarket price <market-slug> --outcome Yes      # midpoint / spread / lastTradePrice
polymarket history <market-slug> --interval 1w | python3 -c "
import json, sys
d = json.load(sys.stdin)
print(d['question'], '| 1w:', d['first']['price'], '->', d['last']['price'], '| points', d['pointCount'])"
```
