# 每日简报生成手册

仅提供本手册、未指定其他任务时，按下列流程生成并发布简报。若用户指定编辑手册等其他任务，只做指定任务。

**交付物**：`briefing-playbook/briefing-YYYY-MM-DD.html`，自包含 HTML，内联 CSS，无外部资源。写作融合 Miniflux、HN、Polymarket，不按来源分节。**发布版不得留下 Miniflux EntryID**，包括 `（306681）` 一类六位数字括注。

## 1. 准备与取数

在 `/root/pi-playbook` 运行。首次执行先读 `.agents/skills/{miniflux,hn-briefing,polymarket}/SKILL.md`；参数细节见各技能。非交互运行由 `run-briefing.sh` 通过 `--no-skills --skill <绝对路径>` 加载技能。

```bash
for skill in miniflux hn-briefing polymarket; do
  export PATH="$PWD/.agents/skills/$skill/bin:$PATH"
done
miniflux healthcheck
miniflux me
```

### Miniflux

```bash
miniflux entries --status read,unread --after <今天减两天的ISO日期> --order published_at --direction desc --limit 200 --compact
```

- 不用 `--after 2d` 或 `--fields`；日期边界按 UTC 零点算（本地 08:00）。若需补窗口边界的 Nature 批次，可将素材查询起点前移一天，不扩大默认标记范围。
- 响应为 `{total, entries}`。先探 `total`，再按 `--offset` 分页到真实空页；请求或 JSON 解析失败重试同一页，不能当空页。按 ID 去重并与 `total` 对账；发现漂移或漏页重拉；若 `total` 和原始行数稳定、去重后仍少于 `total`，可能是同一发布时间的条目跨页顺序不稳定，改用 `--order id` 分页，仍用相同日期条件，取全后在本地按 `published_at` 排序。周窗口即使 `total` 看似封顶也继续翻页。落盘后按 `feed.title` 分组输出，避免终端截断。
- 一周回顾另取一周窗口；可只拉一周前到两天窗起点（`--before`），再与两天窗合并去重。用 `--compact --plain-text` 获取两窗正文供本地检索，必要时 `miniflux entry <id>` 查全文、链接或 `created_at`。不要用 `miniflux search` 的空结果判定没有其他来源。
- 昨日终点取窗口中已读条目的最新 `published_at`，不要假定是 06:00。重点看终点之后的未读；更早的未读按 feed 复查，深度稿读正文并对照昨日 HTML，补未覆盖的实质内容；迟入库的 Nature 等用 `created_at` 判断。快讯和聚合旧稿先扫标题。历史成品不在本地时，从远端取回最近两篇。
- 快讯通常扫标题；科研、深度报道、监督稿及金十的科技/中东/俄乌每日综述读正文，提取一两个硬事实。跳过金十模板、图示和提醒。综述未到点或节假日缺期，用最新一期加即时快讯；仅有导语或标题就按可证内容写。单源断更先看 `miniflux feeds` 的 `parsing_error_count`，确属解析故障就在对应段及 footer 注明最后入库日期，并换源印证。

### Hacker News

```bash
hn-briefing top 100 > /tmp/hn_top.json
hn-briefing content '<从榜单复制完整 URL>'
```

- `rank` 是首页顺序，高分需另按 `score` 排。头条从当日新帖中选：有实质内容、能抓正文、能与订阅互证。用 `time`、URL 和昨日 HTML 排除已经写过的旧帖；旧帖若未覆盖且当日有新增印证，可并入主题。头条 stats 写分数、评论、来源、入选理由及更高分帖去向；同题多帖合写。HN 人文、科研帖也纳入相应主题。
- 正文为空、只有导航或报错，先等两秒重试；再按完整 URL 用 `curl -s -m 30` 核实，必要时用标题定位导航后的正文。社交帖优先读链出的原站，PDF/付费页可用作者说明或订阅报道互证。仍无正文只写可证标题、讨论走向并注明缺失（视频注明视频），不猜。榜单反复拉取失败可用 HN 官方 API 补取。
- 发布前重拉 `top 100`，按 URL 对齐所有引用（无 URL 的文本帖用 ID 或独特标题）；正文和头条均用最终分数、评论及引用到的 rank。掉榜用首次读数并注明，不因改标题误判掉榜。

### Polymarket

```bash
polymarket events --open --order volume24hr --exclude-tag sports --min-liquidity 50000 --limit 20
polymarket search '<同题关键词>' --limit 5
polymarket event <事件ID> --fields id,title,volume24hr,endDate,closed,markets
polymarket price <完整子市场slug> --outcome Yes
polymarket history <完整子市场slug> --interval 1w
```

- `events` 不用 `--fields`/`--brief`，`search` 不用 `--fields`。缓存事件 ID；用 `markets[].slug` 原样查单档，不猜后缀。核对年份、问题方向、截止日及 `description` 判定规则；同名档只取能唯一确认的活跃档。
- 活跃档须事件和子市场均未关闭、有效截止日未过、子档 `umaResolutionStatus` 为空或缺失。日期缺失用另一层核验；两层冲突以具体档的真实截止时间为准，无法确认就不用。剔除争议/提议结算/已结算、事后待结算、占位档及无成交的 50% 初始值。极端报价须复核。当天有新闻价值的已结算档写「结算为是/否」及规则，不作活跃概率。
- 默认用子档 `lastTradePrice` 写 Yes 最近成交隐含概率；若与 `outcomeTokens[].price` 不同，按完整 slug 调 `price --outcome Yes` 核验，勿把与挂单中点一致的 `outcomeTokens[].price` 当成交价。也可用 `price` 的 `midpoint` 并明确标口径；`bestBid`/`bestAsk` 是挂单，`null` 不是 0。24 小时成交量若用事件级 `volume24hr`，明确注明事件级。周变化只用 `history` 的 `first`/`last`，核对 `timestamp`（Unix 秒）和 `pointCount`；无历史不写，新盘开盘值不能冒充一周前。
- 发布前重拉热点榜，并按已引用的事件 ID 一次取回 `volume24hr,title,markets`，避免掉榜漏核；临到期或高波动盘临推再复核。正文、赔率块、周回顾的数字与结论一起更新，成交量与档位用同次快照。

### 行情与期权（补充）

- 用 TradingView 交叉印证：`.agents/skills/tradingview/bin/tradingview candles <symbol> --tf <周期> --count <N> --no-cache`。取首个 `{` 之后的 JSON，读 `candles`，逐标的核对 `coverage.last`、`as_of` 和交易日历。交易日晨间日线可能滞后一日，改试 `--tf 30`（或 15/60 分钟）；确认到收盘才称收盘，缺收盘格优先用可信收盘快讯，否则注明盘中。休市按各自最近交易日收盘；早收注明实际时长。加密用 `--tf 1h` 标时点，勿混同收盘。贵金属周涨幅用可比时点，不混用滞后日线和现值。
- 单日涨跌用相邻两交易日的收盘比；完整周用两周最后交易日收盘比，本周截至目前则以上周末为起点、最新已确认收盘为终点，并标日期及已交易天数。盘中快讯与收盘数字不混算。
- 查当天 `briefing-playbook/options-briefing-YYYY-MM-DD.md`。有就读「摘要卡」「供简报引用（通俗结论）」，合成一个段落，紧邻一周回顾前；讲标普/纳指关键位及触发后的走势，用 BTC/USDT.D 与加密段交叉核对，不重复期权结构。不放点位表或期权行话；同一结论只写变化，注明快照时点、休市沿用的收盘价及整日折算波幅。
- 期权 cron 周二至周六 05:00 运行，可能晚于简报起跑。文件暂缺且 `fuser` 显示当天 `run-options-YYYY-MM-DD.log` 仍在使用，就先写其他段，临写前再查。以文件及日志末行 `产物: 缺失` 为准，不拿日志总结或前一天产物冒充。缺失跳过、顺延编号；footer 说明未运行或无产物。

## 2. 写作与 HTML

- 顺序：一句话 `.lead`（全文唯一总述）→ 编号主题 → 最后「一周回顾」→ footer。HN 头条黑卡放在最相关主题之后，不计主题编号。有期权日报时，期权段紧邻一周回顾之前。
- 科技科研前沿、地缘政治、人文社会、批判监督、区块链/加密各至少一段。按主题融合三源；监督报道即使敏感也按可验事实写，剔除标题党、离谱传闻和无法核验的极端指控。盘口只进同题主题，盘口自身构成当天新闻才可单列；正文至少 3 条同题赔率、覆盖至少 2 个主题，勿硬塞，素材不足如实说明。
- 每主题一个浅橙 `.plain` 引入和一个白底 `.card` 分析。引入初中生可读、落具体事实、不放数字（含版本号）；分析讲因果与增量，用 `<span class="num">` 突出核实后的数字。禁用「不是……而是……」及变体、空泛比喻和修辞总结。有同题赔率，在 `.card` 后加 `.odds`（1–4 条，中文问题、截止日、隐含概率、成交量与口径）。HN 正文引用标分数，能取评论数时一并标注。
- 不复述昨天，只补变化。前瞻与已公布结果分开；重大科研宣称区分作者主张、已验证部分与待验证部分；口径冲突注明来源、日期、币种或统计范围。数字存疑在两窗正文用短关键词检索（先处理空格和千分位差异），找不到出处就改成可证表述。
- footer 报实际 feed 数、窗口、HN 前 100、Polymarket 榜单筛选口径、期权日报状态和实际标记结果。

### HTML 模板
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

## 3. 标记已读与发布前检查

1. 写完重拉完整两天窗，快速检查新入库素材；只取窗口内全部 `status == 'unread'` 的 ID，按 300 个一批执行 `miniflux mark <id1> <id2> ... --status read`，不用 `--all`。以各批实际 `Marked N entries as read` 合计填 footer；本次无待标记条目就如实写。周回顾额外取的历史条目不标。
2. 按 §1 复核 HN 及盘口最新数据；抽查数字、日期、来源和结论，检查活跃档及事件级成交量口径。按 §2 核主题覆盖、编号连续、头条位置、期权位置、赔率实际条数（footer 不计）和一周回顾是否在最后。逐段读一遍，避免一句话被拆进两个 `<p>`。
3. 检查标签配对、无外部资源、无 `__MARKED__` 占位、无禁句、`.plain` 无数字。发布前用 `(?<![\d.])\d{6}(?!\d)` 扫六位 EntryID 候选，并检查六位数字括注；业务数字用千分位或「万/亿」改写，不让内部 ID 混入 HTML。

## 4. 发布与收尾

- 整套流程无需逐步确认。必要数据拉取或推送重试后仍失败，停止并报告；可选来源缺期按上文处理。
- 先查同日成品、`briefing-playbook/run-YYYY-MM-DD.log` 与 `fuser -v <日志文件>`。若本次由 `run-briefing.sh` 拉起、锁已由自己持有，直接执行。若另一个 cron 在跑，不抢写、不抢推；等它结束再核成品与远端一致性。日志里的「已存在」或「已完成」不能代替实际文件。
- 同日已有完整成品仍需重拉窗口、补增量并复核后覆盖；若成品残留 `__MARKED__` 且日志未正常结束，先逐项核事实、刷新榜单与盘口、补标已读和 footer，通过检查后续推，不必从头写。
- 将文件推送到 `b:~/base/NGPM/data/briefing/`，保留历史 HTML，远端只保留 `index.html` 软链。确认当前日期是最新一期再切换入口；两端 MD5 必须一致。首次 `scp` 瞬断可先 `ssh b 'echo ok'`，再重试一次。

```bash
file=briefing-YYYY-MM-DD.html  # 换成成品文件名
remote='~/base/NGPM/data/briefing'
timeout 60 scp -q "briefing-playbook/$file" "b:$remote/" &&
  timeout 60 ssh b "cd $remote && find . -maxdepth 1 -type l -delete && ln -s '$file' index.html && readlink index.html && md5sum '$file'" &&
  md5sum "briefing-playbook/$file"
```

向用户汇报文件与发布校验、主题数、头条选择理由、引用盘口的价格口径、标记结果及剔除的存疑内容。遇到值得保留的新经验，只把可复用的结论和判断条件并入对应章节，不添加逐日流水；有更新才提交实际修改的手册或脚本。
