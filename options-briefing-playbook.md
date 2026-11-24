# 期权与加密日报生成手册（Options & Crypto Briefing Playbook）

> 本手册写给任何新的 agent。读完全文即可独立完成一份《期权日报（Markdown）》的抓取、分析、写作与自检。
> 它总结了首次实操以来确认的口径、命令行为与踩过的坑，**优先级高于一般直觉**；用户贴出本手册、或定时任务 `@` 本手册且未指定其他任务时，即为执行本手册（生成当日 `briefing-playbook/options-briefing-YYYY-MM-DD.md`）。
> 三个技能全部**只读**：只查数据，不下单、不改账户状态。

---

## 0. 任务概述

- **一句话任务**：抓 GLD / IBIT / TLT / SPY / QQQ 的**本周五到期**期权结构，加 USDT.D / BTCUSD 走势，写成一份 Markdown 日报，供下游「每日简报 agent」二次分析。
- **交付物**：`briefing-playbook/options-briefing-YYYY-MM-DD.md`
  - `YYYY-MM-DD` = **生成本地日期（Asia/Shanghai）**，与同日 `briefing-YYYY-MM-DD.html` 对齐；文件内单独注明覆盖的**美东交易日**（两者可能差一天）。
- **一次操作**：抓取 → 分析 → 写作 → 自检 → 落盘，中间不问用户；只有抓取失败/数据缺失才停下报告。
- **三条硬规则（违反即返工）**：
  1. **期权结论只给周五到期日**。所有 GEX / 墙位 / max pain / 剧本都锁定在「最近的、尚未到期的那个周五」（§2）；0DTE 与月中月期权只在内部用于期限结构判断，**不进结论、不进表格**。
  2. **GLD / IBIT / TLT 只作为传导腿**：从美债、黄金、加密/流动性三个角度分析它们**对 SPY、QQQ 的影响**，不写这三个标的自己的独立方向性结论或交易建议。
  3. **USDT.D + BTCUSD 单独成节**（第二部分），这一节允许有自己的走势结论与关键位。
- **下游契约**：简报 agent 只读 §5 模板里的两个稳定锚点——`## 摘要卡` 和 `## 供简报引用（通俗结论）`。写这两块时**假设读者不懂期权**：不出现 GEX / gamma flip / max pain 之类术语，只给「哪里是压力、哪里可能破、偏上还是偏下」。

---

## 1. 数据源与入口

| 技能 | 入口（相对仓库根） | 用来拿什么 |
|---|---|---|
| `options-gex` | `.agents/skills/options-gex/bin/options-gex` | 单到期日的 `net_gex` / `gamma_flip` / `call_wall` / `put_wall` / `max_pain` / `implied_move_pct` / `stm_iv` / `pc_oi_ratio` / `bullish_score`；`scan` 出多标的到期日简表与 `sign_flips` |
| `optioncharts` | `.agents/skills/optioncharts/bin/optioncharts` | 链统计（`volume_total`、`volume_pcr`、`oi_total`、`iv_pct`、`expected_move_abs/pct`）、逐行权价 `oi` / `volume`、`--gex` 的 ±1EM 归一化字段；`spot` 出实时价（交叉核对用，见 §6①） |
| `tradingview` | `.agents/skills/tradingview/bin/tradingview` | USDT.D / BTCUSD / US10Y / GOLD / DXY / VIX 的已收盘 K 线与**大道至简**指标（kc1 / kc2 / kc_low / ema_high·low / median_200 / MACD） |

```bash
export PLAYBOOK_DIR=/root/pi-playbook          # 定时任务里由 run-options-briefing.sh 设置；手动执行用仓库根
export PATH="$PLAYBOOK_DIR/.agents/skills/options-gex/bin:$PLAYBOOK_DIR/.agents/skills/optioncharts/bin:$PLAYBOOK_DIR/.agents/skills/tradingview/bin:/root/micromamba/envs/pi/bin:$PATH"
node -v            # 需要 ≥ 22.13（skills 直接跑 TypeScript）
```

- **`tradingview` 首次使用必须先 `npm install`**（`cd .agents/skills/tradingview && npm install`），否则所有命令只报 `dependencies missing`。
- `.agents/` 被 `.gitignore` 忽略 → 技能不随 git 同步，**换机器要手动拷**（§9.3）。
- 两套期权数据源、三套口径，**同一张表里绝不混源**（§7）。

---

## 2. 目标到期日：只锁「本周五」

- 日报的唯一天期权 = **最近的、尚未到期的那个周五**：美东周一至周五且周五未过 16:00 ET → **本周五**；美东周五收盘后、或周六周日 → **顺延到下周五**。边界一律按**美东**算（本机 CST 差 12 小时，**别用 `date -d "next friday"`**）。

```bash
# 目标周五（美东口径，含"周五已收盘就顺延"）
FRIDAY=$(python3 - <<'PY'
from datetime import date, datetime, timedelta
from zoneinfo import ZoneInfo
et = datetime.now(ZoneInfo("America/New_York"))
d = et.date()
off = (4 - d.weekday()) % 7                      # 0=Mon … 4=Fri
if off == 0 and et.hour >= 16:                   # 周五已收盘 → 顺延一周
    off = 7
print((d + timedelta(days=off)).isoformat())
PY
)
echo "$FRIDAY"
```

- **到期日后缀必须查一次**：`optioncharts` 的 `--exp` 要带 `:w` / `:m`（**第三个周五是月度到期 `:m`**），裸日期会触发解析（默认 exit 5）。用 `optioncharts expiries <T> --dte 20` 看后缀，按 `date` 定位目标周五那一行（现在也会列出周一～周四的日到期，`--dte N` 是上限不是精确值）。
- `options-gex` 的 `--exp` 用**裸日期**（如 `--exp 2026-10-09`），并回读 `provenance.selected_exp` 核对；**服务端不会因非法/过期日期报错，而是静默回落到最近到期日**。
- **两种特殊快照**：
  - **周末/节假日**：DTE 常为 5–6 且很可能是月期权，行情全部冻结在上一交易日收盘 → 报告要写清"覆盖美东交易日"与 DTE 口径差异。
  - **到期日当天（周五收盘前）**：目标周五 = 当天、两源 `dte` = 0、`market_session = "pre"`、价格是前一交易日收盘/盘前读数；`±1EM` 与关键位明显收窄，剧本围绕**钉子位 + max pain** 写，并在标题与 §0 显式注明 **DTE 0**。
- 报告标题/摘要卡写清：目标到期日（周几、DTE）、快照时刻（UTC + 美东）。

---

## 3. 抓取配方（一份日报的完整命令序列）

设 `FRIDAY=2026-10-09`（示例）。

```bash
SK="$PLAYBOOK_DIR/.agents/skills"

# ① 五个标的的周五结构：一次拿 spot / net_gex / flip / walls / max_pain / EM / IV / PCR
"$SK/options-gex/bin/options-gex" scan GLD IBIT TLT SPY QQQ --exp "$FRIDAY" --concurrency 2 --format compact > /tmp/og_scan.json

# ①b 期限结构 / sign_flips：必须**不带 --exp**（带 --exp 会把 scan 钉在单到期日上，
#     直接返回 sign_flips: [] 并给 warning "--exp pins the scan to ..."，全周对比就没了）
"$SK/options-gex/bin/options-gex" scan SPY QQQ --dte 21 --max-exp 8 --concurrency 2 --format compact > /tmp/og_term.json

# ② 墙位与墙位 OI、到现价的距离（单标的、token 小；报告里的墙位数字一律以这次为准）
for t in SPY QQQ GLD IBIT TLT; do
  "$SK/options-gex/bin/options-gex" walls $t --exp "$FRIDAY" --no-insights --format compact
done

# ②b 现价交叉核对（**必做**：`options-gex` 的 spot 常整日滞后，见 §6①）
"$SK/optioncharts/bin/optioncharts" spot GLD IBIT TLT SPY QQQ --format csv
#     → 实时价（Polygon），带 change_pct / market_status / options_delay；只吃 pretty|compact|csv（json 报 usage 错）
#     ⚠️ 该命令会失效（11-24：SPY 印 500、TLT 印 20，change/as_of 全 null、from_cache=true 的占位值）
#        → fallback：从 stock_price_widget 的文本里取真实价，并用"前收盘 × (1+change_pct)"反推核对
"$SK/optioncharts/bin/optioncharts" raw SPY --endpoint stock_price_widget --no-cache --format compact \
  | python3 -c "import json,sys;print(json.load(sys.stdin)['tickers'][0]['text_preview'])"

# ③ 链统计 + ±1EM 归一化（跨标的比较、成交量/OI 结构、per-expiry EM 都从这里取）
"$SK/optioncharts/bin/optioncharts" scan GLD IBIT TLT SPY QQQ --exp "$FRIDAY:w" --gex --format csv --units

# ④ 关键行权价的 OI 密集度（SPY/QQQ 必查，其余按需）
for t in SPY QQQ; do
  "$SK/optioncharts/bin/optioncharts" oi $t --exp "$FRIDAY:w" --format csv | tail -n +2 | sort -t, -k5 -gr | head -14
done

# ⑤ 逐行权价的 GEX 阶梯（找正/负 gamma 节点，以及"正负分界"到底在哪一格）
#    必须用 --top 300+：默认 --top 40 只给最厚的格，会把区间内的薄格漏掉（曾漏 SPY 747/751/754），
#    而"正负分界"、"垫子/井交替"恰恰由这些薄格决定。落盘前存盘，逐档读：
for t in SPY QQQ GLD IBIT TLT; do
  "$SK/optioncharts/bin/optioncharts" gex $t --exp "$FRIDAY:w" --top 400 --format csv > /tmp/gex_$t.csv
done
awk -F, '$3>=735 && $3<=770' /tmp/gex_SPY.csv | sort -t, -k3 -g    # 只看现价附近那段阶梯
#    `--strike-range PCT` 不可用（parse_error: chart_exposure_data not found），只能用 --top + awk

# ⑥ 加密与宏观腿（tradingview，多周期各跑一次；只取 stdout，别用 2>&1）
for tf in W 1D 4h; do
  "$SK/tradingview/bin/tradingview" indicators BTCUSD --tf $tf --count 12 \
    --select time_iso,open,high,low,close,kc1_mid,kc1_lower,kc_low_lower,median_200,macd,macd_hist --format csv
done
"$SK/tradingview/bin/tradingview" indicators USDT.D --tf W --count 10 --select time_iso,close,kc1_mid,kc1_lower,median_200,macd,macd_hist --format csv
"$SK/tradingview/bin/tradingview" indicators USDT.D --tf 1D --count 25 --select time_iso,close,kc1_lower,median_200,macd,macd_hist --format csv
# 宏观背景（各 1~2 条即可，别倒几百根）
"$SK/tradingview/bin/tradingview" indicators US10Y --tf W --count 12 --select time_iso,close,median_200,macd_hist --format csv
"$SK/tradingview/bin/tradingview" indicators US10Y --tf 4h --count 6  --select time_iso,close --format csv   # 长端"当天值"
"$SK/tradingview/bin/tradingview" indicators GOLD  --tf 1D --count 12 --select time_iso,close,kc1_mid,median_200,macd_hist --format csv
"$SK/tradingview/bin/tradingview" indicators DXY   --tf 1D --count 12 --select time_iso,close,kc1_mid,median_200,macd_hist --format csv
"$SK/tradingview/bin/tradingview" indicators VIX   --tf 1D --count 8  --select time_iso,close,median_200,macd_hist --format csv
"$SK/tradingview/bin/tradingview" indicators VIX   --tf 1h --count 6  --select time_iso,close --format csv     # 恐慌"当天值"
```

**请求预算**：`options-gex` REST 限流 **30 次/IP**（60 秒本地缓存吸收同一 `(ticker, exp)` 的重复调用），① ② 合计约 10 次；`optioncharts` 实测无限流、TTFB ~2s，②b③④⑤ 约 10 次。一天一轮足够，**不要跑 `raw`**。

---

## 4. 分析框架

### 4.1 期权读数顺序（每个标的都照这个顺序说）

1. **口径**：这是 `selected_exp` 单到期日的数据，不是多日汇总；`net_gex` 假设全部合约由 dealer 中介。
2. **现价 vs `gamma_flip`**：上方 = 正 gamma（dealer 高抛低吸、压波动）；下方 = 负 gamma（助涨助跌）。
3. **`net_gex` 正负**：正 = 波动被压制（区间行情）；负 = 单边容易被放大。
4. **墙位 + OI**：`call_wall`（上方卖压）、`put_wall`（下方支撑）；数字优先取 `walls` 命令，带上墙位 OI 与到现价的百分比距离。**墙位一律按几何位置读，见 §7.2。**
5. **`max_pain`**：到期日引力位；给「距现价 %」（只影响到期日附近漂移，不是日内目标）。
6. **EM 与聚集度**：`implied_move_pct`/`expected_move_abs`（**per-expiry 口径**）给 ±1EM 区间；`net_exposure_within_1em_share_pct` / `abs_share_within_1em_pct` 说明 gamma 有多集中（>60% = 强钉住）。
7. **资金流**：`volume_pcr`（当日量）与 `pc_oi_ratio`/`oi_pcr`（持仓），四象限读法见 §7.4。
8. **期限结构（内部用）**：`scan` 的 `sign_flips` 判断「周五是不是被单独压/独独撑」——**只写进分析过程，结论仍只落周五**。

### 4.2 三条传导腿（TLT / GLD / IBIT）—— 每条四句话，缺一不可

| 腿 | 宏观腿（tradingview） | 期权腿（options-gex / optioncharts） | 必须给出的触发位 | 必须回答的问题 |
|---|---|---|---|---|
| **TLT（美债）** | US10Y 周线方向 + MACD 柱、DXY 强弱 | 周五 `net_gex`/flip/walls/max_pain/OI PCR | 跌破 flip → 长端利率压力；收复并黏在 max pain | 对 QQQ（高估值成长）是**减压还是加压**？QQQ 的哪个位对应？ |
| **GLD（黄金/实际利率）** | GOLD 周线与日线 kc1_mid/median_200、DXY | 同上（GLD 常是全表唯一负 gamma） | 跌破 put wall 与收复 flip 各自意味着什么 | 与收益率上行是否共振？风偏收缩还是缓解？ |
| **IBIT（加密/流动性）** | BTC 周线、USDT.D 方向 | IBIT 周五 gamma 堆积区（正/负节点） | 墙位破/守 → 风偏外溢 | 给 QQQ 的是「托底」还是「退潮」？ |

- **IBIT ↔ BTC 换算**：用**当日** `IBIT spot` ÷ BTCUSD **最近一根已收盘的 1h（或 4h）K 线收盘价**得到比值（实测约 1764–1790，随日漂移，**不要写死**），把 IBIT 墙位翻译成 BTC 价位。**别用日线 close**（日线最新一根只到前一交易日，会把比值抬高 ≈1.4%）。
- **只输出传导含义**：可以写「TLT 跌破 75.9 会把长端压力传导到 QQQ 的 749/742」，**不要**写「TLT 可以做多/做空」。

### 4.3 SPY / QQQ

每个标的按固定四段写：**结构 → 关键位 → 剧本 A/B/C → 与另一指数的分歧**。

- 结构：`net_gex` 量级与本周位置、正/负 gamma 节点分布（带 `share_of_abs_total_pct`）、OI 密集度、资金流。
- 关键位表：`±1EM 区间` / 钉子位 / 上方硬顶 / 下方破位触发 / 偏向。
- 剧本：**A 基准**（概率最高，给区间与收敛方向）、**B 风险**（触发条件 → 目标位）、**C 上破**（触发条件 → 目标位，并说明为何概率低）。
- 分歧：SPY 净买 call 而 QQQ 净买 put 这类背离，必须写「若风偏回落谁跌得多」。

### 4.4 加密（第二部分，允许独立结论）

- **USDT.D**：周线趋势（kc1_mid/median_200/MACD 柱）+ 日线（kc1_lower 超卖、MACD 柱转向）→ 箱体区间 → 关键位 → 一句话结论（下行使风险资产顺风）。
- **BTCUSD**：周线（趋势与 MACD 柱是否扩张）+ 日线（是否贴外轨、MACD 柱收敛）+ 4h（动能是否降温）→ 阻力/支撑 → 未来一周「震荡消化」还是「续涨」。
- **合成**：USDT.D 下 + BTC 上 = 流动性宽松/risk-on；再与 **IBIT 周五期权堆积区**互证，写成「托底但不推升」这类可验证的表述。
- **反向共振**要写出来：USDT.D 箱体底部止跌反弹 → 加密回调 → IBIT 丢关键支撑 → 与黄金/美债的看空腿合流。

### 4.5 跨标的比较必须归一化

- `net_exposure` 是**每 1% 标的变动的美元 gamma/delta**（`usd_per_1pct_move`），量级随合约名义额变化（TLT ≈ \$7.7k/张，SPY/QQQ ≈ \$75k/张）。**直接比大小会系统性低估 TLT**。
- 正确做法：同桶内用 `share_of_abs_total_pct` 定位墙位；跨标的用**按 `sigma_pos`（±EM）对齐**或比较 `net_exposure_within_1em_share_pct` / `abs_share_within_1em_pct`。

---

## 5. 报告模板（.md 骨架）

文件名：`briefing-playbook/options-briefing-YYYY-MM-DD.md`。**标题层级与锚点不要改名**（简报 agent 依赖 `## 摘要卡` 与 `## 供简报引用（通俗结论）`）：

```markdown
# 期权日报 · YYYY-MM-DD（覆盖美东 MM-DD 周X）

## 摘要卡
- 目标到期日：2026-10-09（周五，DTE 4）
- 数据快照：2026-10-05 19:20 UTC（美东 15:20，盘中/盘后要写明）
- 来源：options-gex（Sell The News）· optioncharts（OPRA 15 分钟延迟）· tradingview
- SPY 周五：中性偏下，区间 769–783，硬顶 787，破 767 看 760
- QQQ 周五：偏下，区间 746–766，钉住 754–760，破 749 看 742
- 传导腿：美债（TLT 76.04 上方=减压）· 黄金（GLD 负 gamma，破 375=加压）· 加密（IBIT 48–49 上方=托底）
- 加密：USDT.D 6.28–6.56 弱震荡；BTC 83.8k–87.2k 高位消化

## 0. 数据口径与快照
（表格：抓取时刻、来源、目标到期日、现价，以及"OI 为上一交易日收盘值 / 期权 15 分钟延迟 / 第三方聚合"等口径声明；滞后标的在此声明）

## 1. 周五（MM-DD）一览
（五标的 × 列：spot / net GEX / flip / spot vs flip / call wall(OI) / put wall / max pain / IV / ±1EM / 量PCR · OI PCR）
（末尾一段：±1EM 上下沿与其两侧节点的差值、两端节点符号、失效条件）

## 2. 跨资产三条腿如何传导到 SPY / QQQ
### 2.1 TLT / 美债
### 2.2 GLD / 黄金
### 2.3 IBIT / 加密
（每条 = 宏观腿 + 期权腿 + 触发位 + 对 SPY/QQQ 的含义）
（一句话合成：几空几多 + 结论）

## 3. SPY（周五 MM-DD）
## 4. QQQ（周五 MM-DD）
（每个含：结构 / 关键位表 / 剧本 A·B·C / 与另一指数的分歧）

## 5. 周五剧本总表
（列：±1EM 区间 / 钉子 / 上方硬顶 / 下方破位触发 / 偏向；行：SPY QQQ TLT GLD IBIT）

## 6. 加密：USDT.D 与 BTCUSD
### 6.1 USDT.D
### 6.2 BTCUSD
### 6.3 合成与互证

## 7. 与上一份报告的差异
（没有上一份就写"本日为首份"；有就逐条写变化——墙位挪动、flip 翻面、剧本切换；换链或跨多日时显式声明，见 §7.5）

## 供简报引用（通俗结论）
（3–6 句，无术语，可直接抄进每日简报；含关键位与偏向；结论反转要明说）

## 数据来源与免责
（口径段落，见 §6）
```

写作要求：

- **术语只出现在 §0–§5 的分析部分**；`摘要卡` 与 `供简报引用` 必须零术语。
- 数字**带来源与时刻**（`net_gex ≈ +\$6.4B（19:17 UTC）`、PCR 标 `optioncharts`）；同一张表不混两个快照。
- 数字**取整到合理精度**（`$6.35B` 而非 `$6350000000.0`），spot 两位小数，百分比一位小数。
- 区间用 `±1EM`（per-expiry），**不要**用 `em` 锥形的 `em_amt`（spot-anchored 曲线）；锥形日期读 `et_date` 不读 `iso`。
- 写报告前**重跑一次 `scan` 与 `walls`**（实测 2 分钟内 SPY `net_gex` 可漂移 +\$4.84B → +\$6.35B），全文只引用这一次的数。
- 报告里**不要**出现第三方 insights 的英文原文；要引用就翻译改写。

---

## 6. 口径与免责（报告 §0 与末节必须照抄的要点）

- **GEX 定义（第三方口径，勿自算）**：`GEX_contract = gamma × OI × 100 × spot² × 0.01`，call 为正、put 为负。正 `net_gex` = dealer 多头 gamma（高抛低吸、压制波动），负值反之。
- **单到期日口径**：`gamma_flip` / `max_pain` / walls / `net_gex` 全部只属于 `selected_exp` 这一个到期日。
- **OI 是上一交易日收盘值**，不代表盘中持仓变化；`net_gex` 假设全部合约由 dealer 中介。
- **数据源为第三方聚合**（Sell The News / optioncharts），非交易所原始数据；`updated_at` 是服务端计算时刻，**不是行情时间戳**。
- **期权报价为 OPRA 15 分钟延迟**（不适合盘中执行级信号），`spot` 为实时（Polygon.io）。
- **`bullish_score` 由上游定义、组成未公开**，只作横向参考。
- **`gamma_flip` 与 `zero_gamma_estimate`** 是两个口径：后者是行权价网格上的线性插值交叉校验，相差几美元属正常，**报告以 `gamma_flip` 为准**。
- **`oi_source` 若不是 `"oi"`**，说明统计口径可能变成成交量，必须在报告里说明。
- **tradingview 只返回已收盘 K 线**：日线在其收盘后还要等满 24 小时才出现；报告里写 `coverage.last` / `as_of` / `stale`，并按 `coverage.last` 写「截至 MM-DD」。`USDT.D` / `US10Y` / `GOLD` / `DXY` / `VIX` 是**指数/百分比序列**（`volume_reliable: false`、`volume = null`），**不要用它们的量能做推断**。
- 免责：本报告是公开持仓结构的读数，不构成投资建议。

### 6① 判「链是否陈旧」—— 每天必做，唯一硬判据

`options-gex` 的 spot 与整条链常年滞后（IBIT 已连续多日复现，TLT 也中过招）。每天抓完 ② 立刻跑 ②b，然后按下面顺序判：

1. **比对四项是否与上一份报告逐字相同**：`墙位(含墙位 OI)` / `flip` / `max_pain` / **`levels.total_oi`（最灵敏：一条链几乎不可能两天都不变）**。任一逐字相同 → 整条链未更新。
2. **比对 spot**：`options-gex` spot vs `optioncharts spot`。
   - 差 ≤0.3%（阈值是软的，≤0.4% 且链已换新 → 良性）、**且**四项已换新 → **同日盘中滞后（良性）**：按真实价重算「距现价」，正文注明打印时点即可，**不必降级整行**。
   - 差 ≥0.5%，**或** 四项逐字相同 → **整条链陈旧**：整行标注「只作结构参考」。
3. **`updated_at` 与 `cf_cache` 都不能当新鲜证据**：`--no-cache` 会把 `updated_at` 刷成当次时刻（`cf_cache` 由 `EXPIRED` → `REVALIDATED`）而数值一字不变；`updated_at` 是当天也可能整条链是旧的；`updated_at` 比同批早数小时（IBIT 常落在 ~15:5xZ）也可能仍是新链。
4. **两天的收盘价几乎相同时 spot 比对完全失效**（IBIT 10-30 收 43.36 vs 11-02 收 43.34，差 0.05%）→ 只认第 1 条的总 OI / 四项。
5. **最快的判据是「og 的 `total_oi` vs oc 的 `oi_total` 是否逐字相等」**（实测 11-10：SPY 817,618 / QQQ 670,614 / GLD 87,605 / TLT 294,144 两源逐字一致；IBIT og 242,450 vs oc 255,570 对不上 → 果然陈旧）。**四个数一次比对就能定位陈旧的标的，比逐只 spot 快且不受"两天收盘价接近"干扰** —— 建议作为第 1 条之外的独立快手，两源数值相等 = 同一张链，不等 = 至少一方没换新。
6. **`IBIT` 会连续多日停留在"落后一个交易日"的状态（实测 11-10、11-11 连续两天）**：它的 `total_oi` 恰好等于**上一份 oc 的 `oi_total`**（11-11：og 255,570 = 11-10 那天的 oc 255,570，而今日 oc 已是 266,869）。**别把它当"今天又陈旧了一轮"的新情况重复分析** —— 一句「连续第 N 天滞后一个交易日」带过，把篇幅留给"两条链唯一一致的是上下边界、中间数字不可信"这条可操作结论（11-11：og 与 oc 一致在 43.5 最厚正格 +$7.96M / 41 最大负格 −$5.82M，而 put wall 一个在 41 一个在 42.5）。**同样地，`max_pain` 这种整数位指标两源常差 0.5（og 43.5 / oc 43），而当 1EM 上沿正好是 42.99 时，43 就在边界上（+0.02%）而 43.5 在界外 1.19% —— 这种"刚好跨在阈值上"的分歧必须两句都写，不能只挑一个数。*。**11-13 再次复现（连续第三天），而且这次给了最快的判据：og 的 `spot` 直接等于前一交易日的收盘价**（og 40.35 vs oc 用 `change_pct −3.52%` 反推的 40.36，差 0.02%）—— **只要 og spot ≈ 上一交易日收盘价而当天有明确涨跌，就是落后一天，不必等四项比对。** **另注意：同一天里 `max_pain` 的两源分歧可能比 ±0.5 更大（11-13 IBIT：og 44 / oc 42.5，差 1.5 = 现价的 3.9%）**，这种量级的分歧不能并列引用，按 §6① 处置——**取 oc 新链、og 只作结构参考**。**

7. **【11-17 新增，最重要的一条流程结论】滞后标的可能在"抓取途中"自己刷新，所以 §5 的"落盘前重跑 scan/walls"之后必须再做一次两源 `total_oi` 比对。** 实测 11-17 IBIT：**首轮 21:01Z 拿到的仍是 11-13 旧链**（og `total_oi` 983,351 = 上一份 oc 的 `oi_total`，og spot 38.94 = 11-13 收盘价，与 handbook 第 6 条完全吻合）；**落盘前按 §5 重跑一次 `scan`（21:40Z）时，og 已自行换成新链**：spot 36.79、`total_oi` 979,237 = oc `oi_total` 逐字相等、`flip` 39.45（旧 41.18）、`put_wall` 36（旧 38）、`max_pain` 41.5（旧 42.5）。→ **差别是方向性的：旧链的 put wall 38 在现价上方（磁铁）、新链的 36 在现价下方（真支撑），正是第 8 段警告的"支撑被错判成压力"。** **所以：判旧链不是"抓完判一次"，而是"每次重跑后重判一次"；重跑把链换掉时，报告里所有基于旧链算出的距现价、σ 位置、方向性结论都要重算，不能只改 spot。**（11-17 因此把 IBIT 从"连续第四天滞后"改判为"通过"，并把 8 处依赖旧链的数字全部重算。）

8. **【11-18 新增】"链陈旧"与"spot 陈旧"是两种不同的失效，判别顺序必须固定为「先比 `total_oi` 定链、再比 spot 定价」。** 实测 11-18 IBIT：`total_oi` 912,711 两源**逐字相等**、四项全部换新（墙位 40/36→37/35、flip 39.45→38.57、max_pain 41.5→40），**但 og 自己的 `spot` 印 35.895，而 oc 实时价 35.32（当日 −2.26%，反推前收盘 36.12）—— 那是一个盘中快照，既非昨收也非今收。** → **这是本系列第一次出现"链已换新、价还是旧的"的分离态**：**链新价旧时只重算距离、不降级整行；链旧时必须整行标注并改写方向性结论。** 若反过来（先看 spot 差 1.63% 就判"陈旧"），会把一张已经换新的链误标成旧链，并把 put wall 35 的距离从 −0.91% 错写成 −2.49%（**决定它是"脚下薄垫"还是"半格之外"，是方向性错误**）。同一天 SPY/QQQ/GLD/TLT 的 spot 差只有 0.009%–0.088% —— **spot 差幅不能单独当判据，必须先看 `total_oi`。**
**陈旧时的处置**：① 表 1A 保留 og 值并标「滞后」；② 现价与「距现价」用 `optioncharts spot` 重算；③ **同步改写墙位方向与传导结论**（滞后 spot 会把「支撑」错判成「压力」，结论可能整个翻转）；④ 用 `optioncharts gex/oi --exp <FRIDAY>:w` 的新链判断「近端钉子到底是哪个价」，但**不把两源墙位并列进同一张表**；⑤ 新链每天重读，别沿用昨天的钉子。 ⑥ **重跑之后若两源已对齐，就把「滞后」标记去掉** —— 不要为了叙事连贯而保留已经修好的降级标注（11-17 踩过：首轮判滞后，重跑后忘了改，差点写出与数据相反的结论）。

9. **【11-20 新增】"抓取途中自行刷新"已连续两次只发生在 IBIT，且同一份报告内 20 分钟就能完成一次换链；必须把它当成常规流程而不是偶发。** 实测 11-19：**21:00Z 首轮** og `updated_at = 11-18T21:48Z`、`spot 35.895`、`total_oi 912,711`、`flip 38.57`、`call_wall 37`、`net_gex −$20.64M`；**21:10Z 按 §5 重跑时** og 已自行换新：`updated_at 21:00:43Z`、`spot 35.08`、`total_oi 919,337`（= oc 逐字相等）、`flip 37.70`、`call_wall 36`、`net_gex −$28.99M`。→ **差别是方向性的：旧链的 call wall 37 在现价上方 5.5%，新链的 36 只在上方 2.6%（盖子距离差一倍）。** **结论：判旧链的正确计数不是"一天一次"，而是「首轮判一次 + 每次重跑后重判一次」；重跑换链后，报告里所有基于旧链的距离、σ 位置、方向性结论必须全部重算。**（与第 7 条的 11-17 是同一现象，这条把它固定成流程。）

10. **【11-20 新增】同一份报告内、两轮抓取之间的漂移不只是 `net_gex`，`expected_move_pct` 与 `net_exposure` 也会动，而且动到足以改变 σ 判读。** 实测 11-19 的 21:00Z vs 21:20Z 两轮：SPY EM 1.39% → 1.40%、**QQQ 2.08% → 2.18%（+4.8%）**、GLD 1.32% → 1.30%、**IBIT 2.27% → 2.19%（−3.5%）**、TLT 0.44% → 0.43%；QQQ 的 oc `net_exposure` 从 −$1.87B 漂到 **−$2.05B（+9.6%）**。→ **若用 21:00Z 的 EM 配 21:20Z 的墙位距离算 σ，QQQ 的 −0.37σ 会变成 −0.39σ 这类无法察觉的错。处置：全文（含逐行 `gex`、`oi`、`volume`、`scan`）必须冻结在同一个 1–2 分钟窗口内抓完，并在 §0 显式声明该窗口；抓完后不再补抓单个标的，否则就整轮重来。**

11. **【11-24 新增，第三种分离态：五只同时"价新、持仓旧"】判据顺序要再加一步 —— 先问"两源 OI 差的是口径还是日期"。** 实测 11-24：`optioncharts spot` 命令直接失效（SPY 500 / TLT 20，`from_cache: true` 的占位值），真实价只能从 `raw --endpoint stock_price_widget` 的 `text_preview` 取；而**同一轮里 og 的 spot 是实时的（五只差 0.000%–0.011%）、OI 却全停在旧快照**（SPY 579,715 vs oc 821,135、QQQ 336,743 vs 411,040、GLD 83,746 vs 115,062、IBIT 332,106 vs 387,475、TLT 114,697 vs 188,264 —— **五个标的、所有到期日同时不等，历史首次**）。**与 11-18 那次（链新、价旧）正好相反，是本系列第三种分离态。**
    - **定性三步（缺一步就会误判成"取数错误"）**：① **冷格吻合、热格差一个数量级** —— 深虚、一天不成交几笔的格两源几乎相等（SPY 775C 36,168/36,060、770C 21,882/22,010、800C 33,953/34,233，差 ≤0.8%），而 ATM 厚格差 9–100 倍（730C 2,607/26,327 = +910%、715C 195/20,833 = +10,584%）。**冷格一致证明两源是同一套合约、同一到期日，差别只在"持仓变过的格"。** ② **og 的 OI 与当日成交不自洽** —— `|ΔOI|` 一天的净变化不可能超过当天成交张数：SPY 20/80 格违反（675P og 47,076 → oc 14,962，差 32,114 张 > 当日成交 11,040 张）、QQQ 144/486 格违反；**oc 这边没有这种量级矛盾，且热格 OI 与当日成交同量级（715C 成交 22,342 / OI 20,833）—— 那是"今天新建的仓"。** ③ **og 的同一个到期日链跨越两个大波动日几乎没动**（11-19 那份记录的 og 11-27 是 SPY −$1.08B / QQQ −$85.79M，11-24 当天仍是 −$1.12B / −$83.60M，中间隔着 11-20 的 −1.95% 与 11-23 的 +4.76%）。→ **结论：oc 是今日、og 的 OI 停在旧快照。**
    - **为什么必须改成"只用 oc 出结论"**：**方向会写反**。SPY 730 在 og 是 −$190.12M（井）、在 oc 是 +$75.42M（垫）；QQQ 650 在 og 是 −$16.59M（井）、在 oc 是 +$23.26M（垫，且现价就骑在上面）。**沿用旧持仓会把"脚下有垫"写成"脚下是井"，§3/§4/§5 整个翻转。** 处置沿用 §6① ④（用 oc 的新链判断近端钉子），但**要升级成"全篇结构数字只取 oc、og 只记在表 0A"**，并守住"两源不并列进同一张表"。
    - **两源 `net_gex`/`net_exposure` 的差今天是"日期差"不是"公式口径差"**：同格 OI 一致的格量级也一致（775C og +$9.4M / oc +$8.9M）→ **单位相同**；差额全部集中在 ATM 七个厚格上，正是 OI 差得最多的位置。→ **所以本份不能写"系统性不等、属正常口径差"那句免责，必须写成数据状态。**
    - **og 这一侧当天反而极稳（21:40Z 与 21:57Z 两轮九字段逐字未变）→ 稳定不等于新鲜**，别把"没漂移"当成"是新链"的证据（与第 7、9 条"抓取途中自行刷新"是同一枚硬币的两面）。
12. **【11-24 新增】`optioncharts spot` 会返回占位值，必须准备 fallback。** 症状：`spot SPY` → `price = 500`、`spot TLT` → `price = 20`，`change`/`change_pct`/`as_of_iso` 全为 `null`，`provenance.from_cache = true`。**真实价在** `optioncharts raw <T> --endpoint stock_price_widget --no-cache --format compact` **的 `tickers[0].text_preview` 里**（形如 `SPY 722.62 USD +32.81 (+4.76%) At close: Nov 23, 4:00 PM EST`）。**处置**：① 每次跑完 ②b 若发现 `price` 与 tradingview 已收盘日线差得太远（或 `change` 是 `null`），立刻改走 `raw` + 正则取值；② 取到的价用**前收盘 + `change_pct` 反推**交叉核对（11-24：SPY 11-20 收 689.81 × 1.0476 = 722.62 ✓）。
13. **【11-24 新增】`optioncharts` 的 `net_exposure_within_1em` / `strikes_within_1em` 两个字段会挑标失真，不能无条件引用。** 实测 11-24：**SPY 报 3 格 / −$57,155（按 2.06% 的 EM 实际 30 格）、TLT 报 0 格 / 0（实际 2 格）**，而 QQQ（39 格）与 GLD（16 格）与自算一致。→ **一律自算（`--top 400` 后按 `spot ± expected_move_abs` 过滤逐格 `net_exposure`），并用"两个正常的标的"交叉验证自算方法没错。** 报告里把自算值标成"自算"。
14. **【11-25 新增】判旧链最快的写法：拿 og 的 `total_oi` 去和「**上一份报告里记的 oc `oi_total`**」对照，而不是只和"今天 oc 的数"对照。** 实测 11-25（覆盖 11-24）：og 的 `total_oi` 与上一份（11-24）报里记的 oc 数**逐字/近逐字相等**（SPY 821,165 / 821,135 差 30 张、QQQ 411,046 / 411,040 差 6 张、GLD 115,073 / 115,062 差 11 张、IBIT 与 TLT 逐字相等），而与本份 oc 全部不等（768,350 / 523,958 / 138,177 / 426,767 / 206,282）。→ **结论一步到位："og 停在上一交易日收盘那张链"。** 30 张量级不可能是当天新仓。**更硬的旁证：上一份报里引用的 5 个 SPY 厚格 OI（680P 75,231 / 660P 68,592 / 730C 26,327 / 700P 27,153 / 715C 20,833）与今天 og 的 `open_interest_by_strike` 一字不差** —— 有逐格记录就能直接对账，不必再靠"冷格吻合"那套推断。
15. **【11-25 新增】当 og 是"昨天持仓 + 今天 spot + 今天 DTE"时（价新链旧），它的 `net_gex` 反而可以当"反事实对照"用：同一 spot、同一 DTE 下两源之差 = 纯持仓差。** 实测 11-25 SPY：og −$33.72M vs oc −$603.0M，差 −$569M 全部来自持仓（价格与剩余时间都相同）。→ **写法：先按第 8 条定链、定完价，再把两源相减讲"持仓变了多少"，比只写"两源不等"有用得多。** 但**仍然不能把两者并列进同一张结论表、也不能混算**。
16. **【11-25 新增】`optioncharts gex` 会出现单格毛刺，判据 = 隐含 gamma 与相邻格比。** 实测 GLD 345：`put_exposure −$62.42M` 而该格 put OI 只有 2,119 张 → **隐含 gamma = put_exp ÷ (put_OI × 100 × spot² × 0.01) = −0.2781，相邻 344 / 346 / 350 分别是 −0.0044 / −0.0072 / −0.0057（差 40–60 倍）**；**两次相隔 30 秒的抓取给出 −$61.51M → −$64.22M（漂移 4.4%），其余各格一动不动**；og 同格只 −$1.62M（差 38 倍）。→ **处置：① 每次抓完 `gex` 用上述公式抽 3–5 个厚格算隐含 gamma，与邻居差 >10 倍即剔除；② 毛刺会污染 `scan` 的 `put_wall`（GLD 报 345，真实是 325）与全链净额（−$98.0M → −$159.5M，偏差 63%），所以"墙位"和"净额"都要用剔除后的自算值；③ 报告里必须显式披露剔除的那一格。**

---

## 7. 判据与常见坑（实测，逐条遵守）

### 7.1 数据源与命令行为

| 坑 | 处理 |
|---|---|
| 两个数据源同一指标对不上（QQQ put wall 749 vs 730；GLD EM 1.64% vs 1.52%） | **同一指标只取单一来源**：墙位/flip/max pain 取 `options-gex`，成交量/OI/PCR/±1EM 归一化取 `optioncharts`，各自标注来源与时刻，**不并列进同一张表** |
| **两源的 `net_gex` 与 `net_exposure` 数值系统性不等**（实测 11-11：SPY og `net_gex` +$315.46M vs oc `net_exposure` +$413.41M；QQQ +$209.52M vs +$267.83M；GLD −$37.39M vs −$39.23M；TLT +$226.78M vs +$204.78M） | **先确认是不是"同一张链、两套公式输入"**：用 `total_oi` 逐只比对（相等即同链），若同链则差异纯粹来自 spot/EM 输入与单位口径，**不是数据错误**。**处置：报告 §0 显式声明这条差，`net_gex` 取 og、`net_exposure` 与 `share_of_abs_total_pct` 取 oc，绝不混进同一个数字里做加减。** 特别注意 **oc 的 `net_exposure` 求和等于 `gex` 命令逐行的 `net_exposure` 之和（11-11 已验证五只全部吻合），所以逐行阶梯只能用 oc，不能用 og。** |
| `put_wall` 的两源分歧表现为「一个在现价上方、一个在下方」（QQQ 680 vs 713） | 不是矛盾而是**选档口径不同**：og 取「现价下方最近的厚 put 档」、oc 取「put gamma/持仓最大档」。墙位字形沿用 og，但表注+正文写出 oc 那一档的几何位置（在上方则是磁铁）。**oc 的 put wall 落在现价上方时，先确认它是否「最大 put OI 档」——是就按磁铁处理** |
| **`options-gex raw --max-strikes N` 的上限是 200（不是"越大越好"）** | 传 400 直接 `exit=2`：`--max-strikes must be an integer 1..200`（11-25 实测）。要全量逐格就用 `optioncharts gex/oi/volume --top 400`，og 的 `raw` 只用来取 `total_oi` 与墙位 OI |
| `options-gex` 的 `--dte` 对 `levels`/`walls`/`gex` 无效 | `--dte` 只作用于 `expiries` 与 `scan`；要钉到期日就用 `--exp` |
| `optioncharts gex --strike-range PCT` 不可用 | 实测报 `{"ok":false,"error":{"code":"parse_error","message":"inline variable chart_exposure_data not found in the fragment"}}`。要看某段行权价的完整阶梯：`--top 300`（或 400）后自己 `awk -F, '$3>=A && $3<=B'` 过滤；默认 `--top 40` 会漏掉区间内的薄格（曾漏掉 SPY 747/751/754 等，导致读错「正负分界」位置） |
| `options-gex` 输出格式只有 `pretty` / `compact` / `table` | `--format json` 直接 usage 错、`exit=2`；`pretty` 本身就是缩进 JSON（要结构化就重定向再 parse） |
| `scan` 带 `--exp` 会**关掉 `sign_flips`** | 要期限结构就单跑一次不带 `--exp` 的 `scan --dte N --max-exp M` |
| `sign_flips: []` 有两种含义 | 一是「没有相邻反号」，二是**所有到期日同号**。回看各行正负号：全负/全正本身是强信号 |
| `walls` 的 `call_wall_distance.pct` 符号反直觉 | 其口径是 `(spot − level)/spot`，call wall 在上方时 pct 为负。统一用自己的 `(level − spot)/spot` 重算 |
| `tradingview` 的 `symbol -> EXCHANGE [kind]` 解析行走在 **stderr** | `2>&1` 会污染 CSV 表头；只取 stdout 或加 `--quiet` |
| `tradingview` 偶发 `database is locked` | SQLite 缓存并发报错，`sleep 2–3` 后重试（脚本做 2–3 次重试） |
| 指数/宏观日线滞后 2–4 天，`--no-cache` 也不会变新 | `stale: false` ≠ 是当日价，一律按 `coverage.last` 写「截至 MM-DD」；想要当天值就查 `US10Y --tf 4h` / `VIX --tf 1h`（4h 柱时间戳是其**起点**，15:00Z 覆盖 15:00–19:00Z） |
| **`VIX` 的 1h 与日线会给出两个差得很远的"今天"**（11-13：1h 20:30Z 19.29，而日线最新已收盘是 11-12 的 18.69） | **不要在同一个句子里把 1h 值与"比昨天涨了 x%"混着写**（19.29 vs 18.69 是 +3.2%，vs 11-11 的 17.48 是 +10.4%，随手挑一个就会错）。写法：**「VIX 19.29（1h 20:30Z；日线 11-12 收 18.69，比 11-11 的 17.48 涨 6.9%）」** —— 当天值与日线基准各自标来源时刻 |
| **`volume` 被 OI 填充的现象是「单日出现、单日消失」的**（11-13 GLD 量 PCR 13.68、PUT 345 量 79,088 ≈ OI 78,977；11-17 同一格量 1,347 / OI 91,490，351 个共同行权价里只有 9 格差 <5%） | **判据每天独立跑**：不能因为昨天可疑就永久放弃该标的的资金流，也不能因为昨天正常就今天不验。 |
| **某个标的的 `volume` 逐格几乎等于 `oi`**（11-13 GLD：`volume_pcr 13.68`、`volume_total 287,128`，而 PUT 345 量 79,088 / OI 78,977、335/340/330 三格同样贴住 OI；345 个共同行权价里只有 24 个差 >2%） | **成交量字段被 OI 填充 → 该标的当天只做结构判读、不做资金流判读**，并在 §0/表 1B 注里明写。判据：**随机抽 3–5 个厚格，若 |volume−oi|/oi < 5% 且这类格占比 >90%，就是被填充**。**不要拿一个 13.68 的量 PCR 去套四象限**（会得出"极端买保护"的完全错误结论） |
| 宏观指数日线 `time_iso` 不是自然日历日（GOLD/DXY 是 `22:00Z`、US10Y 是 `23:00Z` ≈ 前一夜会话起点） | 同时写 `coverage.last` 原始值 + 「截至 MM-DD」（按 `time_iso` 的 UTC 日期），不做 ±1 日再解释 |
| 用日线当「今天」 | 日线最后一根常是上一交易日；读 `coverage.last` / `last_bar_age` / `stale`，必要时看 4h |

### 7.2 墙位几何（每天重判，别沿用上一份）

- **【11-25 新增】"负格"（负净敞口）在报告里必须写成「加速带 / 放大器」，不能写成「上方硬顶 / 下方支撑」**。负 gamma 的机制是 dealer 追涨杀跌、放大波动，**它不是一道会被"吃掉"的墙，而是"进去就加速"的斜坡**。实测 11-25：SPY 723–730 五格合计 −$284.59M、QQQ 635 与 640 两口坑夹住现价 —— 这些位置只适合写"破位后到哪"，不适合写"压力位在哪"。**唯一可以叫"顶/底"的是正格（吸附位）与最大 put OI 档（真实井口）。**
- **【11-25 新增】"1EM 边界恰好压在井口上"是必须单独点名的极端形态**：实测 11-25 SPY 的 1EM 上沿 729.46 与厚坑 730 只差 0.06（0.008%）。→ **写法不能是"碰到就反弹"，而是"一个标准差刚好够走到井边，碰到就开始加速"。** 与之相反的是"边界外是纸"（707 那格只有 −$3.40M）—— 两种写法必须分开。
- **【11-25 新增】"两墙同档"要再加第三种性质：最大 put OI 型真实井口。** 11-25 QQQ 的 640：call 分量 +$41.79M、put 分量 −$133.57M、净 −$91.77M（−15.56%，全链最厚），**put OI 15,719 张又是全链最大** → 这不是 §7.2 ① 的"ATM 抵消型临时钉子"，也不是 ② 的"真实堆积型钉子"，而是**"最大 put OI 的真实井口"**：价格碰到它会进入放大器。**判据：净值为负 + 该档是全链最大 put OI + 距现价 <1%。**

- **`call wall` = gamma 最大的 call 档，不是 call OI 最多的档**（IBIT 盖在 46.5 而堆积在 48；SPY 780 vs 800）。读「盖子/压力」用 gamma 口径，读「持仓堆积/到期引力」用 OI 口径，**两个数都给、但不互相校验**。
- **只有 call wall 在现价上方、put wall 在现价下方才分别是「压力/支撑」**；同侧必须显式说明，改写为「头顶磁铁」，并**另起一行给出脚下最近三格 + 下方最大 put OI 档**。月期权（`:m`）与暴跌日后同侧很常见（GLD/TLT 的 put wall 回到现价上方；暴跌后 SPY put wall 735 在现价上方 0.21%、QQQ 675 在上方 4.17%）。
- **`put_wall` 落在现价 ±1% 内 → 先怀疑 ATM gamma 尖峰**（put gamma 在 ATM 最大）：改看「最大 put OI + 最大负 gamma 节点」定位真实支撑（GLD 369 贴价但只有 2,455 张，真实支撑 363 → 360）。
- **两墙同档**（IBIT call/put 同为 48）= **双面磁铁**，只能读成头顶盖子/钉子，**绝不能读成「上有压力、下有支撑」**。**同档还要分两种性质，写法完全不同**：① **ATM 抵消型**（SPY 11-11 的 760：现价 759.68 正好压在上面，put −$798.75M 压过 call +$433.95M → 净 −$364.80M / −13.45%）= 「现价骑在钉子上」，是**临时现象**，明天现价一移开就消失；② **真实堆积型**（TLT 11-11 的 81：净 +$120.58M / 45.70%、1EM 内只 1 个行权价）= 「整条链被一格吸住」，是**结构事实**。**形状相同、结论相反（一个别当支撑、一个就是钉子），必须查那格的 call/put 分量比来区分。**
- **两墙反向贴价**（QQQ call wall 720 在下方 0.20% + put wall 725 在上方 0.49%）= **720–725 磁铁带**，真实顶/底退到最大正/负节点。
- **墙位翻转时先看那格 OI 有没有动**：OI 没动 = 现价穿过了那批持仓（几何变化），不是新建仓/撤仓（TLT 81.5 从脚下垫子变成头顶磁铁，OI 只动 <0.2%）。同时补一句「丢掉它之后下面还有没有承接」。

### 7.3 EM / IV / `net_gex` 翻面的读法

- **`EM ∝ spot × IV × √DTE`**。折算一律用**实际剩余时间**：`remaining_days = (exp 16:00 ET − snapshot_utc)/86400`，**取整的 `dte` 只用于报告标签**。同链 `理论 = 旧 1EM × √(Tn/Tp) × (IV_new/IV_old)`（IV 变化 >10% 时必须乘 IV 比例，否则误判成「恐慌消退」）。
- **偏差判据**：≤8% → 日历折算（± 小幅 IV），可直接写「IV 没动」；8–20% → 「略有定价」；>20% → IV 真的跳升。**别把日历效应写成恐慌消退/升温**（IV 涨 12 点而 1EM 只扩 4.9% 是 √DTE 抵消，不是「市场没定价」）。
- **换链（DTE 1 → 7 这类滚动到下周）不可逐字对比**：差额不是「结构恶化/翻面」。§3.1 与 §7 都要声明「换链、不可逐字对比」；可比项只留 ① spot 与当日涨跌 ② ±1EM/IV（注明 √DTE 折算）③ 当周内部纵向%。跨链量级算术只用于判「IV 有没有真的跳」，不作为结论。
- **周末顺延到"下周五月度到期"是最容易误判的一种换链**（11-13 周五收盘后 → 目标 11-20，而 11-20 恰好是月度 `:m`）：**OI 会一夜暴涨 2–9 倍，那是"月期权多了整三周行权价"，不是建仓。** 实测 11-14：SPY 908,339 → 3,717,523（+309%）、QQQ +179%、**GLD 109,251 → 979,534（+797%）**、IBIT +268%、TLT +378%。→ **必须在 §0 与 §7 各写一句"OI 暴涨是链长不是建仓"，并把跨链的 `net_gex` / `net_exposure` / OI / 成交量 绝对值全部声明为不可比**。**另一个必查项：月期权的 `call_wall` 会被远虚 call 的 gamma 撑到离谱位置**（11-14 GLD：call wall 从 368 跳到 **460，距现价 +29.43%**，是一堵废墙）→ **此时必须另找"真实盖子"（往下看最近的厚正格：GLD 是 375 +$10.15M）并在表注里把废墙标出来**，否则整段"上方压力"论述会凭空消失。
- **跨链判「恐慌退了没有」必须用 σ_daily = 1EM% ÷ √DTE**，不能用 1EM 本身：日历把 1EM 拉 √(Tn/Tp) 倍、IV 又把它压回，两者常几乎抵消（实测 DTE 1→7 时 √7 = 2.646 倍 vs IV 37.04→22.66 = 0.612 倍，1EM 只从 1.47% 变 2.46% 而不是 3.89%）。**σ_daily 跨链可比**，直接回答「尖峰退了多少、有没有退回暴跌前」，比逐字比 1EM 硬得多；报告里把「暴跌前 / 恐慌日 / 本份」三列并列。
- **同链 DTE 缩短时 `net_gex` 的绝对量会自然放大，必须按「OI × spot² × gamma(1/√T)」三段拆**（11-17 实测：SPY `−$4.19B → −$6.68B`＝×1.594，而 OI 只 ×1.0201、spot² 只 ×0.9617，两者乘积 0.981；**剩下的 1.625 倍全部来自 DTE 7→4**，理论下限 √(7/4)=1.32，实际 1.63 说明持仓还更靠近现价）。**写法：「OI × spot² = 0.981（−1.9%），实际放大 59.4%，两者之比 1.63 倍来自 1/√T」，这样既不用「结构转空」也不用「负 gamma 减轻」，直接给出可复核的算术。** **与换链区分开：换链是 OI 暴涨（行权价变多），同链是 OI 基本不动而 gamma 变胖（时间变少）—— 两者都不能读成建仓。** **【11-18 补】残差也可以**反向**小于理论，甚至整条链的绝对值下降 —— 那不是「负 gamma 减轻」，而是持仓位置移动。实测 11-18 QQQ：`−$1.66B → −$1.27B`（×0.765），而 OI ×1.1109、spot² ×0.9926（乘积 1.103，纯日历应 ×1.56）→ **残差 0.694**；原因是现价上方 2–4% 那段从负 gamma 变成正 gamma 岛（665 由 −$49.76M 翻 +$41.49M、679 新增 +$105.06M、683 由 +$23.04M 升到 +$59.04M，五格合计 +$265.5M）。**写法：「残差 0.694，来自 X 格翻正 / 新增正格（逐格列数），不是空头撤退」** —— 必须有逐格证据，不能只给倍数。同理 TLT 11-18 的残差 2.59（远高于 1.414）来自持仓向 ATM 聚集（80/80.5/81 三格占 57.2%），也不是方向性看法变了。
- **换链时 OI 会整体腰斩，那是链长不是撤仓**（DTE 1→7 实测 SPY −21%、QQQ −56%、GLD −46%、IBIT −54%、TLT −54%）：必须在 §0 显式声明「OI/成交量/`net_gex` 绝对值跨链不可比」，只留方向、几何位置、`share_of_abs_total_pct` 可比。
- **`max pain` 与 `flip` 双双落在 1EM 之外 = 本周「不可能被压住」的硬判据**：算 `(flip − 1EM 上沿)/1EM上沿` 与 `(max_pain − 上沿)/上沿`，双正 → 写「这周不是会不会被压住的问题，是往哪边加速的问题」。比只说「偏下」硬得多。
- **【11-25 新增】同链 DTE 缩短（4→3 这种只差一天）也不能省掉三段拆解 —— 实测残差可以大到 10 倍以上。** 11-25：SPY 实际 ×6.08 而理论（OI ×0.9357 × spot² ×0.9884 × 1/√T ×1.1547）= ×1.068 → **残差 ×5.69**；GLD 实际 ×13.80、理论 ×1.324 → **残差 ×10.42**；QQQ 与 IBIT 直接**符号翻转**（+ → −，残差 ×−2.82 / ×−2.64）；**只有 TLT 残差 0.96 能由日历解释。** → **写法：先列 OI / spot² / 1/√T 三列与理论倍数，再给残差，然后逐格指出"哪几格加仓、哪几格平仓"。只有这样才不会把"持仓重建"写成"结构转空"。** 尤其注意**符号翻转可能完全由下方 put 加仓造成，而非上方 call 撤仓**（11-25 QQQ：660/665 的 call OI 反而小增，敞口变小只是因为价格跌下来、同一批 call 的 gamma 缩了）。
- **【11-25 新增】下跌日里 σ_daily 全表下降 = "持仓调整式下跌"，必须与"恐慌式下跌"区分开写。** 11-25 实测：QQQ −2.02% / GLD −2.27% / IBIT −2.43%，而 σ_daily 五只全降（SPY −13.7% / QQQ −9.1% / GLD −2.8% / IBIT −6.0% / TLT −17.3%），VIX 1 小时 26.37 还低于前一日的日线收盘 26.61。→ **不要写成"恐慌升温"；也不要因为"QQQ 在买 put"就写"恐慌"，两者可以同时成立（买点位保护 ≠ 买波动率）。**
- **反向情形（flip 与 max pain 双双落在 1EM 之内）= 本周「够得着 → 能被压住」**：与上一条是同一把尺子的两端，两者必须当成**性质变化**写、不能写成「数字变小了」。实测 11-06 → 11-09 同链（DTE 7→4）做过一次完整反转：SPY 的 flip 756.37→758.61、QQQ 的 694.75→690.58，加上两个 max pain，四个数从「全部在区间外 0.15%–2.07%」变成「全部在区间内 0.39%–1.81%」，同时 1EM 两端符号从 SPY/QQQ 的「负 / 负」翻成「正 / 负」「正 / 正」。**同一天里四个数一起从外翻到内 = 报告主结论必然反转，§7 必须明写「结论反转」而不是只列数字。**
- **`net_gex` 大幅翻面（>0.5×|旧值|）先查 OI**：墙位 OI 没动 = 现价移动后的 gamma 重定价（GEX ∝ spot²），写「现价回到了变号线上」，**不要**写「结构转多/转空」。**再跑一次不带 `--exp` 的 `scan` 看整条曲线**：曲线单日翻负而其余混号 = 重定价；全负/全正 = 性质真的变了。**绝对值缩小 + 墙位从脚下搬到头顶 = 脚下保护被抽空（坏消息），不是「负 gamma 减轻」**。
- **反向翻面（负 → 正，且两边都是大数）的同一条判据要补第三个检查项**：实测 11-11 SPY `−$1.27B → +$315.46M`（摆动 +$1.58B）、QQQ `−$588.94M → +$209.52M`。三步写清：① **查 OI**（SPY +11.1% / QQQ +6.2%，有新建仓但不足以解释摆动）；② **查 spot²**（+1.30% 只放 1.0262 倍，同样不够）；③ **查位置** —— **现价从旧 flip 的「下方」穿到新 flip 的「上方」才是主因**（SPY 756.72→758.33、QQQ 686.25→687.04）。**旁证：flip 只上移 0.8–1.6 点 = 变号线没跟上现价，不是墙位重建。** 三条一起写，才能既不漏掉真信号、也不把它误报成「结构转多」。
- **"整条周度曲线全正、只有月度到期日深负"是本周的强证据，必须单列一句**：实测 11-11 SPY 八个周度到期日（11-11～11-19）全部为正、唯 11-20 月期权 −$2.69B（QQQ 同形：全正 / −$920.21M，且 `sign_flips` 两只都只在 11-19→11-20）。→ **写法：「本周五不是被单独压住或撑住，是整周都在正 gamma 里；唯一的重负在下周月期权」** —— 这比只看 `selected_exp` 一行硬得多，也直接回答了「周五的结论是不是偶然」。**注意 DTE 0 那行的 `implied_move_pct` 只有 0.07%（11-11 SPY），gamma 自然坍缩到 ATM，不能当常态引用。**
- **DTE 0 的 `net_gex` 当天剧烈变号**（QQQ −\$2.46B → +\$1.51B），只能读成「今日现价附近的 gamma 环境」，**不能外推到周五**。
- **现货收盘价落在某个行权价上（±0.1% 内）时，那一格的净敞口会塌到零附近，别误判成「撤仓」或「垫子消失」**：实测 11-10 SPY 收 749.91 → 750 从 +$84.10M 变 −$65.90M（749 仍 +$37.88M，正负分界挤在脚下 0.5 点内）；QQQ 收 674.76 → 675 从 +$15.82M 变 +$0.12M 且 671 只剩 +$5.79M，脚下整段变坡。**ATM 上 call 与 put 的 gamma 互相抵消**是算术结果。写「现价回到了变号线上」，**但必须同时写清真实后果**：脚下第一块垫子没了 → 下一格就是井（SPY 745 / QQQ 670）。
- **σ 位置必须用 σ_daily = 1EM% ÷ √DTE 算，不能用 1EM% 本身**（本人实操踩过：把 1EM% 当 σ，745 的 −0.65% 被误写成 −0.56σ，实为 −0.98σ）。SPY 11-10：σ_daily 0.670% → 745 在 −0.98σ（一个标准差内就会碰到）、740 在 −1.97σ；QQQ σ_daily 1.178% → 660.99 在 −1.73σ、650 在 −3.12σ。**「1EM 之外」与「2σ 之外」是两件事，混淆会把「边界事件」写成「极值」**。
- **`net_gex` ≈ 0 且 spot 贴在 flip 上**（GLD −\$714K、382.25 vs 382.26）：**不给方向性读数**，写「处在正负 gamma 临界点」，结论看两侧墙位。

### 7.4 ±1EM 区间与量 PCR

- **两端都要验算**：上沿对头顶节点、下沿对脚下节点，差 ≤0.5%（五只同时 ≤0.25% 更有说服力）→ 写「一个标准差刚好够碰到、不够穿过」/「跌得到破不了」，两端同时成立 → 「区间被封在一格之内」，并给出**双向失效条件**（收盘站上/跌破那一格）。这比「上方有压力」硬得多。
- **两端节点的符号必须分开判**：两端全负（SPY/QQQ 暴跌日）→「两道门，出了区间是进入更深的水」（**不是边界事件，没有保护**）；两端全正（GLD/TLT）→「盖子加垫子，真的被钉住」（一次性边界事件）；一正一负 → 分别写。别只写「区间被封在一格之内」就收尾。
- **量 PCR 四象限（先定格当日涨跌，再比量 PCR vs OI PCR）**：
  - 跌 + 量 < OI：抛压在现货/期货侧，期权侧在卖 put 收租；
  - 跌 + 量 > OI：**真的在买保护**；
  - 涨 + 量 < OI：涨着还在卖 put = 纯卖波动率；
  - 涨 + 量 > OI：**「涨着买保险」**，不能写成看多。
- **量 PCR 跳升 > 2 倍而当日价格变动 < 1% → 读作「滚保护」（保险成交）**，不是抛售；跳升 + 同向大跌才是真抛压。
- **暴跌日量 PCR 远低于 OI PCR = 抛压在现货侧**（SPY −4.35% 时 1.13 vs 1.90）：写「要现金不要合约 / 仓位被迫调整」，并说明「没有保护性买盘托市、也没有恐慌性买盘见底」；**确认恐慌要用 IV 与每日隐含幅度**（SPY IV 14.91 → 37.04、每日隐含幅度 +246%），不能用量 PCR。只有量 PCR > OI PCR 才是真在买保护。

### 7.5 流程与其他

- **多日未跑（定时任务失败）时**：§0 与 §7 必须写明「上一份是哪一天、中间哪几天缺」，逐项差额标成「N 个交易日合计」而非日变化。失败日志要区分 `pi exit=1`（网络/模型中断）与 `exit=0 但无产物`（末轮只推理不落盘），§9.1 的重试只对后者有效。**但「周末顺延那一两次失败不构成数据缺口」**：11-21 与 11-22 两次都失败（11-21 是"末轮未落盘 + 重试报 `File not found`"、11-22 无日志），而它们对应的美东交易日仍是 11-20（周五），与 11-20 那份覆盖的是同一天 → **§0/§7 只需写明"没有缺失交易日、差额就是一个交易日"，不必按多日合计处理。判据：先算每个失败日对应的美东交易日，只有落在"上一份已覆盖的日期之后"才算缺口。**
- **两源 `dte` 计数可能差 1**（og 5 / oc 6，边界是否含当天不同）：报告统一用 `options-gex` 的 DTE，或写「DTE 5（optioncharts 记 6）」。
- **禁项**：跨标的直接比 `net_exposure`（§4.5）；引用指数序列的成交量；把 `em` 锥形当某到期日 EM；报告里混入非周五的结论；给 TLT/GLD/IBIT 写独立结论；粘贴英文 insights；写成给专业读者的语气。
- **`run-options-briefing.sh` 产物缺失**（`exit=0` 不代表有产物：曾出现末轮只输出思考、没调写文件工具）：脚本已加固为产物缺失自动重试一次（第二次 prompt 要求「先建骨架再补细节、复用 /tmp 抓取结果」），两次都缺才 `exit 1`，并对 `## 摘要卡` / `## 供简报引用（通俗结论）` 做锚点告警。每次跑完仍要自己确认产物存在。
- **重试那条路在"prompt 解析失败"这一档上是无效的**（实测 11-13）：第 1 次 `terminated: read ECONNRESET`（`pi exit=1`，网络中断）；**第 2 次重试直接报 `Error: File not found: /root/pi-playbook/options-briefing-playbook.md`（也是 `exit=1`）** —— 重试 prompt 是 `@$PLAYBOOK_FILE` 后接多段说明文字，**pi 没能解析出这个 `@` 引用，把整段当字面文本去读文件，于是去找一个不存在的路径。** → **重试只对"抓完但没落盘（exit=0）"有效；对 `exit=1` 的网络/模型中断，重试时要显式把手册全文正文塞进 prompt、或干脆不带 `@` 只写路径字符串，别指望第二次自己好。** 另：**当天产物缺失时，下一天的定时任务仍会照常只跑"今天"的链路，昨天那份永远不会自动补** —— 所以要靠人（或 §10 的下游校验）先确认上一份在哪一天。

---

## 8. 质量检查清单（落盘前逐项过）

- [ ] 结论只针对**周五**那一个到期日，`selected_exp` 与标题一致；**限结构（`sign_flips`）来自不带 `--exp` 的 `scan`，且只进分析过程**
- [ ] TLT / GLD / IBIT 只写**传导含义**，无独立方向性结论与交易建议；加密（USDT.D + BTCUSD）独立成节、周/日/4h 齐备
- [ ] 每个数字都带来源与快照时刻；同一张表不混源、不混快照；全文数字来自落盘前最后一次重跑的 `scan`/`walls`
- [ ] **判旧链四项已比对**（墙位/flip/max_pain/`total_oi`）且 `optioncharts spot` 逐只交叉核对：不一致的已重算距现价、**改写墙位方向与传导结论**、整行标注「只作结构参考」；没有只靠 spot 差值或 `updated_at` 判新鲜
- [ ] `摘要卡` 与 `供简报引用（通俗结论）` 存在、零术语、可直接抄进简报
- [ ] ±1EM 来自 per-expiry EM；剧本 A/B/C 都给了触发条件与目标位
- [ ] 1EM **两端**都验算过（含与墙位差 ≤0.5% 的表述）且**两端节点符号**已判（全负=两道门 / 全正=盖子加垫子）
- [ ] 每个墙位都按**几何位置**核过；同侧、贴价（±1%）、两墙同档、两墙反向贴价四种情形已按 §7.2 改写并单列表注；若 `put_wall` 在 ±1% 内已排除 ATM gamma 尖峰
- [ ] 墙位翻转 / `net_gex` 翻面已先查 OI 与整条期限曲线；`net_gex` ≈0 未给方向性读数；DTE 0 的窄 EM 未被当成常态
- [ ] 量 PCR 已按当日涨跌做四象限判读；跳升 >2 倍、或低于 OI PCR 的大跌日已按 §7.4 固定写法处理
- [ ] 逐行权价明细（`oi`/`volume`/`gex`）用 `--top 300`（默认 40 会漏格），且 §0「快照分工」已声明明细抓取时刻与汇总量时刻的差
- [ ] **同链 DTE 缩短已按「OI × spot² × 1/√T」三段拆过 `net_gex` 的放大**（不是「新空头进场」也不是「负 gamma 减轻」），且与换链的 OI 暴涨明确区分开
- [ ] 同链 DTE 缩短时折算用了**实际剩余时间**，IV 变化 >10% 时乘了 IV 比例；偏差写对档位；**换链已声明「不可逐字对比」**；换链时已用 **σ_daily = 1EM% ÷ √DTE** 做「暴跌前 / 恐慌日 / 本份」三列并列，未拿 1EM 本身判恐慌退潮
- [ ] **所有 σ 位置（`−0.98σ` / `−1.73σ` 这类）都是用 σ_daily = 1EM% ÷ √DTE 算的，不是拿距离百分比直接当 σ**；「1EM 之外」与「2σ 之外」没有混用
- [ ] **重跑 `scan`/`walls` 之后又做了一次两源 `total_oi` 比对**（滞后标的可能在抓取途中自行刷新），若已对齐则把「滞后」标记去掉、并重算所有基于旧链的距现价与方向性结论
- [ ] **og 的 `total_oi` 与 oc 的 `oi_total` 已逐只比对过**（相等=同链、不等=至少一方没换新），陈旧的标的已按 §6① 处置并改写墙位方向
- [ ] **判别顺序是「先 `total_oi` 定链、再 spot 定价」**：链新价旧（`total_oi` 相等但 og spot 是盘中快照）只重算距离、不降级整行；链旧（`total_oi` 不等）才整行标注并改写方向性结论（11-18 IBIT 属前者：912,711 两源相等、og spot 35.895 vs oc 35.32 差 1.63%）
- [ ] **两源 OI 不等时已定性"口径差 vs 日期差"**：冷格（深虚、低成交）两源吻合而 ATM 厚格差一个数量级、且 og 的 `|ΔOI|` 超过当日成交张数 → **是日期差，必须全篇结构数字只取 oc**（11-24 五只同时，方向会写反：SPY 730 / QQQ 650 的净敞口在两源符号相反）
- [ ] **`optioncharts spot` 已核过是否返回占位值**（`price` 与日线差得远、`change`/`as_of_iso` 为 null、`from_cache: true`）→ 失效时改走 `raw --endpoint stock_price_widget` 的 `text_preview`，并用「前收盘 × (1+change_pct)」反推核对
- [ ] **`net_exposure_within_1em` / `strikes_within_1em` 没有被无条件引用**：这两列在部分标的上失真（11-24 SPY 报 3 格实际 30、TLT 报 0 格实际 2）→ 一律自算，并用两只正常的标的交叉验证自算方法
- [ ] **判旧链用的是「og `total_oi` vs 上一份报里记的 oc `oi_total`」一步对照**（11-25 五只差 0–30 张 → 直接定"og 停在上一交易日"），并且已用上一份报里的逐格 OI 做过对账
- [ ] **`optioncharts gex` 已做过单格毛刺扫描**（隐含 gamma = `put_exposure ÷ (put_OI × 100 × spot² × 0.01)`，与相邻格差 >10 倍即剔除），且毛刺没有污染 `scan` 的 `put_wall` 与全链净额（11-25 GLD 345：会造出假 put wall 345、把净额从 −$98.0M 抬到 −$159.5M）
- [ ] **`expected_move_pct` / `net_exposure` 已冻结在同一轮**：全文（`scan`、`gex`、`oi`、`volume`、`spot`）在同一个 1–2 分钟窗口内抓完并在 §0 声明；没有用一轮的 EM 配另一轮的墙位距离算 σ（11-19 实测 QQQ EM 20 分钟内 2.08% → 2.18%，混用会把 −0.37σ 写成 −0.39σ）
- [ ] **摘要卡与供简报引用已做零术语扫描**：`GEX` / `gamma` / `flip` / `max pain` / `1EM` / `call wall` / `put wall` / `PCR` / `变号线` / `σ` 一个都不出现（11-20 踩过：初稿摘要卡里留了「负 gamma」「正 gamma 岛」「变号线」「call wall」「1EM 下沿」五处）
- [ ] **两墙同档的两种性质已分清**：ATM 抵消型（现价骑在行权价上、put 分量压过 call）写成"临时钉子"，真实堆积型（净敞口占全链 >40%、1EM 内 1–2 格）写成"结构钉子"——**都没有写成"上有压力、下有支撑"**
- [ ] **`net_gex` 翻面（尤其负→正）已用"OI / spot² / 是否穿越 flip"三步拆开**，且已单列"整条周度曲线全正 vs 月度到期日深负"这一句；DTE 0 那行未被当常态
- [ ] **§0 已声明两源 `net_gex` 与 `net_exposure` 的量级差**，`net_gex` 只引 og、逐行 `net_exposure`/`share_of_abs_total_pct` 只引 oc，没有混算
- [ ] 收盘价贴在某行权价上（±0.1%）导致的「格值塌到零」已按 §7.3 写成「现价骑到变号线上」，并同时给出了「脚下垫子没了、下一格是井」的真实后果，未写成「撤仓」
- [ ] IBIT ↔ BTC 换算用了当日**最近一根已收盘 1h/4h** 的比值，没写死、没用日线 close
- [ ] **若目标是月度到期（`:m`）或换了链**：§0 与 §7 都写了「OI 暴涨是链长不是建仓」，跨链绝对值声明不可比；**`call_wall` 若离现价 >15% 已标为「废墙」并另给了最近的厚正格当真实盖子**（11-14 GLD 460 @ +29.43% → 真实盖子 375）
- [ ] **`volume` 逐格 ≈ `oi` 的标的（成交量字段被 OI 填充）已识别出来，当天只做结构判读、不做资金流判读**（判据：抽 3–5 个厚格，|vol−oi|/oi < 5% 且这类格 >90%）
- [ ] **`VIX` / 宏观指数的「当天值」与「日线基准」分开标了来源时刻**，没有把 1h 值拿去和"比昨天涨 x%"混算
- [ ] tradingview 标了 `coverage.last`/`as_of`/`stale`，宏观指数按「截至 MM-DD」写；没用量能推断
- [ ] 若前后两份跨多个交易日：§0 与 §7 写明上一份日期与缺失日，差额标「N 个交易日合计」
- [ ] §7「与上一份报告的差异」已写（或注明首份）；找上一份：`ls -t briefing-playbook/options-briefing-*.md | head -2`
- [ ] §0 口径段落与末节免责完整；无编造（所有数字都能在本次命令输出里找到出处）；文件名与路径正确

---

## 9. 定时任务与部署

### 9.1 触发方式

`run-options-briefing.sh`（本目录）就是「定时 `@` 手册」的实现：用 `pi -p "@options-briefing-playbook.md"` 非交互执行本手册。

```bash
# 与简报同机（gcp:/root/pi-playbook）时，加在 root 的 crontab：
# TZ=Asia/Shanghai 05:00 执行 —— 美东 16:00 收盘 = CST 04:00/05:00，05:00 已有当日收盘快照
0 5 * * 2-6 /root/pi-playbook/run-options-briefing.sh >> /var/log/run-options-briefing-cron.log 2>&1
```

- **时间顺序**：期权日报必须**早于**每日简报（简报 06:00 读它）。
- **`2-6`（CST 周二至周六）= 美东周一至周五收盘后**；写 `*` 也可以，但周末报告只是上一交易日的重复。
- 幂等：当天产物已存在（`-s`）就跳过；重跑先删文件。防重入：`flock` 持 `briefing-playbook/options-briefing.lock`。失败重试见 §7.5。

### 9.2 产物必须与简报 agent 同机同目录

简报 agent 在 **gcp:/root/pi-playbook** 上 06:00 执行，只读本机文件。

- 在 gcp 上跑 → 产物直接落 `/root/pi-playbook/briefing-playbook/`，无需同步。
- 在别的机器跑 → 生成后必须同步：

```bash
scp -q briefing-playbook/options-briefing-$(date +%F).md \
    gcp:/root/pi-playbook/briefing-playbook/ && \
ssh gcp "md5sum /root/pi-playbook/briefing-playbook/options-briefing-$(date +%F).md" && \
md5sum briefing-playbook/options-briefing-$(date +%F).md        # 两端一致即成功
```

### 9.3 换机器要补的东西（`.agents/` 不入 git）

1. `git clone` 仓库 → 得到本手册与两个 `run-*.sh`。
2. 拷三个技能目录到 `.agents/skills/`：`options-gex`、`optioncharts`、`tradingview`（gcp 上曾缺后两个）。
3. `cd .agents/skills/tradingview && npm install`。
4. 确认 node ≥ 22.13（cron 环境靠 `~/.config/ai-env.sh` + 脚本里显式把 `/root/micromamba/envs/pi/bin` 加进 PATH）。

---

## 10. 经验沉淀（全部执行完毕后必做）

- 本次执行有没有新的坑（命令行为、限流、字段含义、数据源改版）、用户新偏好、或实测验证过的结论？**有就立即写回本手册对应章节**（口径→§6，判据/坑→§7，检查项→§8）。沉淀**只留结论与判据**，不要堆日志与逐日流水；同类情形合并成一条。
- 更新后提交（`briefing-playbook/` 被 `.gitignore` 忽略，日报不用提交）：

```bash
cd "$PLAYBOOK_DIR" && git add options-briefing-playbook.md run-options-briefing.sh && \
  git commit -m "docs: 更新期权日报 playbook（<一句本次经验>）"
```

- 无新经验则跳过，不强行改动。
