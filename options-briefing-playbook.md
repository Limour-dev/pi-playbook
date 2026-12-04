# 期权与加密日报生成手册

## 0. 任务与交付

仅当用户或定时任务 `@` 本手册且未指定其他任务时，执行日报：取数 → 校验 → 分析 → 写作 → 自检 → 落盘。三个技能均只读，不下单、不改账户状态。中途不询问；关键数据缺失且无法回退时，报告缺项，不编造。

- 产物：`briefing-playbook/options-briefing-YYYY-MM-DD.md`。文件名按 `Asia/Shanghai` 的生成日期，与当天 HTML 简报对齐；标题另写实际覆盖的美东交易日。
- **期权表格和结论只用目标周五**。非目标到期日（含其他 0DTE、月度链）只用于内部期限结构和对账；目标周五恰为月度到期或 DTE 0 时照常使用。
- **TLT / GLD / IBIT 只解释对 SPY / QQQ 的传导**，不给独立方向或交易建议。**USDT.D / BTCUSD 单独成节**，可有独立走势判断。
- 下游只读 `## 摘要卡` 和 `## 供简报引用（通俗结论）`。两个锚点不可改名；只写偏向、压力、支撑与失效条件，不用 GEX、gamma、flip、max pain、1EM、PCR、σ 等术语。

## 1. 环境与到期日

从仓库根目录执行；Node ≥ 22.13，首次运行 TradingView 前在 `.agents/skills/tradingview` 下执行 `npm install`。下文 `og` 指 `options-gex`，`oc` 指 `optioncharts`。

```bash
SK="${PLAYBOOK_DIR:-$PWD}/.agents/skills"
export PATH="$SK/options-gex/bin:$SK/optioncharts/bin:$SK/tradingview/bin:/root/micromamba/envs/pi/bin:$PATH"
FRIDAY=$(python3 - <<'PY'
from datetime import datetime, timedelta
from zoneinfo import ZoneInfo
et = datetime.now(ZoneInfo('America/New_York'))
off = (4 - et.weekday()) % 7
print(et.date() + timedelta(days=off or (7 if et.hour >= 16 else 0)))
PY
)
```

- 按美东时间选最近、尚未到期的周五：正常周五 16:00 ET 起顺延一周；提前收盘时按实际到期截止时刻修正。周末/休市日注明行情冻结于最后一个交易日。不要用本机 `next friday`；遇节假日导致目标日期未上市，核对交易日历并报告，不静默替换到期日。
- `og --exp` 用裸日期，逐只回读 `provenance.selected_exp`，防止无效日期被静默替换。`oc` 用 `expiries <T> --dte 20` 查确切的 `日期:w` / `日期:m`（第三个周五通常是月度）；`--dte` 是上限。
- DTE 默认采用 og，必要时注明 oc 相差 1 天。目标周五当天在标题和报告 §0 标 **DTE 0**，按实际盘前/盘中时点写；窄区间侧重吸附位与到期引力，不外推。

## 2. 抓取

先查各标的到期日后缀，再开始核心轮。核心轮尽量在同一 **1–2 分钟窗口**完成，保存原始输出，记录 UTC、ET 和市场时段。

```bash
# 准备：查五只的到期日后缀，另取期限结构
for t in SPY QQQ GLD IBIT TLT; do optioncharts expiries "$t" --dte 20; done
options-gex scan SPY QQQ --dte 21 --max-exp 8 --concurrency 2 --format compact

# 核心轮：锁定同一到期日
options-gex scan GLD IBIT TLT SPY QQQ --exp "$FRIDAY" --concurrency 2 --format compact
for t in SPY QQQ GLD IBIT TLT; do
  options-gex walls "$t" --exp "$FRIDAY" --no-insights --format compact
done
optioncharts spot GLD IBIT TLT SPY QQQ --format csv
# :w 仅为示例；按实际后缀修改，不同后缀分组 scan
optioncharts scan GLD IBIT TLT SPY QQQ --exp "$FRIDAY:w" --gex --format csv --units
# 以 SPY 为例：五只均取 gex，SPY/QQQ 必取 oi，其余按需；volume 用于量/OI 校验
T=SPY EXP="$FRIDAY:w"
optioncharts gex "$T" --exp "$EXP" --top 400 --format csv
optioncharts oi "$T" --exp "$EXP" --top 400 --format csv
optioncharts volume "$T" --exp "$EXP" --top 400 --format csv
```

- 到期日发现和期限扫描可在核心轮前完成。期限扫描**不要带 `--exp`**，否则 `sign_flips` 被禁用；空列表也要回看各到期日正负号。og 的 `--dte` 仅用于 `expiries`/`scan`，输出可解析 `compact`，不用 `--format json`；注意 og REST 30 次/IP、同链缓存约 60 秒，节制重试。
- 逐格 CSV 存盘后按行权价筛选；默认 `--top 40` 会漏薄格，`gex --strike-range` 不可靠。若分析依赖全链求和，先确认截取足以覆盖所需档位。
- TradingView 用 `tradingview indicators <T> --tf <TF> --count 12 --select <字段> --format csv`：BTCUSD 取 W/1D/4h，USDT.D 取 W/1D，US10Y 取 W/4h，GOLD 取 W/1D，DXY 取 1D，VIX 取 1D/1h。按需取 `time_iso,open,high,low,close,kc1_mid,kc1_lower,kc_low_lower,median_200,macd,macd_hist`。只取 stdout；遇 `database is locked`，间隔 2–3 秒重试，最多 2–3 次。

## 3. 校验与定稿

1. **先逐只定链，再定价。** 同到期日下，把 og `levels.total_oi` 对比本轮 oc `oi_total` 和上一份的两源 OI；同时看墙位及 OI、flip、max pain。总 OI 一致且关键档相符，通常是同链；og 贴近上一份 oc（差 <0.5% 且远小于当日成交）而明显偏离本轮 oc，优先判为旧链。IBIT 首轮也可能对上上一份 og（更旧一档），抓完立即重取其 spot 与总 OI。对不齐时用逐格 OI 和快照日期分辨日期差/口径差；仍不清楚才查当天到期链并与上一份对账。`updated_at`、缓存状态和 spot 一致均不能证明链新鲜；休市冻结不算落后一个交易日。
2. **逐只核 spot。** 看价格、`change`、`as_of`、缓存与已收盘价是否自洽；同批可部分失效，空字段只是警讯。任一无法核实，五只统一改取 `optioncharts raw <T> --endpoint stock_price_widget --no-cache --format compact` 的 `tickers[0].text_preview`。收盘报告只取 `At close`（不取 `After hours`），以「前收 × (1 + 涨跌幅)」或「收盘 − 涨跌额」核对。
3. **按数据状态取舍。** 同链时墙位及 OI、flip、max pain、`net_gex` 优先取 og；成交量/OI/PCR、到期日 EM、逐档及归一化敞口取 oc，各列明示来源。链新价旧只换核验后的 spot、重算距离与位置，不降级整行；og 链旧而 oc 已更新，则该标的所有结论性结构读数改用 oc，缺指标就注明，旧 og 仅在口径节标「只作结构参考」。两源墙位若分处现价两侧、足以改变解读，在表注或正文说明双方选档与含义，不当作同一指标合并。`net_gex` 与 `net_exposure` 即使同链也可能不同，不跨源相减归因。
4. **查逐格异常。** `gex` 中份额 >0.5% 或贴近现价的档，核前一独立轮同档：变化 >3 倍且邻格不动，视为毛刺。可用 `敞口 ÷ (OI × 100 × spot² × 0.01)` 反查隐含 gamma，邻档差 >10 倍时重点复核。确认后剔除异常分量，重算净额、绝对敞口、墙位与 1EM 内统计，披露档位和影响。独立复核用 `gex --no-cache`，看 `exposure_as_of` 和缓存标记；总额接近还要检查逐格（尤其 >$2M 的变动）。SPY/QQQ 大数相减且读数不稳时只写量级或范围，墙位用同轮 call/put 分量反查。
5. **锁最终快照。** 定稿前重跑 `scan` / `walls`，用同窗的 spot、逐格、OI、量与 EM，再逐只对两源总 OI。链在途中刷新则更新滞后标签，重算所有距离、σ 和传导/方向。超时用最近一次完整同窗数据，披露漂移；禁止拿残缺的新轮补旧轮单项。`tradingview` 另标 `coverage.last` / `as_of` / `stale`，日线可能晚数日，以柱时间 UTC 日期写「截至 MM-DD」；盘中 US10Y 4h / VIX 1h 与日线涨跌分开标时，不用指数成交量。

## 4. 分析口径

### 4.1 周五结构与关键位

- 先看现价相对 `gamma_flip`，再读净 GEX 正负（正偏抑制波动，负偏放大波动，不直接等于看多/看空）；近零且贴 flip 时不给方向。`zero_gamma_estimate` 只是网格插值交叉校验。`max_pain` 是临近到期的潜在吸附位，不是日内目标。
- 墙位报 OI 与距离 `(level−spot)/spot`，不沿用工具距离符号。按相对位置及档位净敞口解释：上方 call 墙、下方 put 墙才可能是压力/支撑；同侧或反向贴价按吸附位/吸附带读，并查脚下最近三格及下方最大 put OI 档。call gamma 最大不是 call OI 最大；月度远墙距现价 >15% 时标远墙，另找最近厚正格。
- `put_wall` 距现价 ±1% 时查是否为平值尖峰；两墙同档须比 call/put 分量，区分平值抵消、正敞口真实堆积、负敞口近端放大位。负格是加速区，不能叫支撑或硬顶。近端最大 put OI 限 **现价 ±5%**；若全链最大在远端，另注明。墙位穿越但 OI 未变，先解释价格换侧，不推断建撤仓。
- **±1EM 用单到期日 `expected_move_abs`**（不用锥形 `em_amt` 或四舍五入百分比）。以 `spot ± expected_move_abs` 筛逐格敞口，自算档数、净额和绝对敞口占比，标「自算」；不直接引用 `scan` 的区间汇总。区间合计按 `[a,b)` 逐格求和并写清端点。两端分别量到相邻节点的距离（≤0.5% 提示近邻）、符号和失效位：正端偏吸附，负端偏加速。flip 与 max pain 双双入/出区间是可达性变化，不等于保证钉住；换链首日入区间需等同链下一份验证。
- 跨标的按到期日 EM 对齐（`sigma_pos`）或比较 ±1EM 内的净/绝对敞口占比；单链用 `share_of_abs_total_pct` 找厚格。不能直接比每 1% 价格变动的美元净敞口。
- 量 PCR 先查 `oi_source`，再抽 3–5 个厚格比量与 OI，若接近，再验共同行权价（>90% 的档差 <5% 时视为成交量被 OI 填充）。可疑标的当天不写资金流。有效时结合当日涨跌：涨/跌且量 PCR 高于 OI PCR，提示保护性交易；低于则偏 call 成交或 put 收租，暴跌时优先查现货压力。PCR 跳升 >2 倍、价格变动 <1% 可提示滚动保护。PCR 本身不能证明买卖方向；恐慌看 IV 和日均隐含幅度。

### 4.2 与上一份比较

- 记下两源总 OI 及关键档 OI 供下次对账。换链须在报告 §0、§7 明说：周度/月度链长不同，OI、成交量、净敞口绝对值不可直接比；不把跳增/跳降写成建撤仓。对比现价、几何位置和时间归一化后的隐含幅度。
- 普通日比较 `日均隐含幅度 = 1EM% ÷ √T`，`T` 用实际剩余日数，整数 DTE 只作标签；档位的日均 σ 位置用距离百分比除以日均幅度，与到期日 EM 位置分开。跨休市/提前收盘时并列日历和交易时段口径，后者用 `1EM% ÷ √(剩余交易小时/6.5)` 并据此判断，通俗结论写「实际还剩 X 小时」。DTE 0 不用零作分母。**快照日**若为半天，另在标题和 §0 标注，摘要说明涨跌只覆盖 3.5 小时（以实际收盘时刻核实）。
- 同到期日的新快照：用 `旧 EM × √(T新/T旧) × (IV新/IV旧)` 对照（绝对 EM 还要看 spot 比例）；区分时间缩短和波动定价。GEX 同号且不近零时按 OI、spot²、`1/√T` 粗拆，残差须由逐格分布支持。翻号先看是否穿 flip、上下方厚格/OI 如何变，再用期限曲线内部核验；不做残差倍数。若用逐格 OI 推断增减仓，只看同口径、现价 ±8% 且 `|ΔOI| ≤ 对应交易日成交量` 的档。
- 休市同一冻结快照不做 `1/√T` 放大，不把时间流逝写成持仓变化；写「相隔零个交易日」，涨跌归最后一个交易日。漏报按实际覆盖交易日计，在 §0、§7 写上一份、缺失日和累计跨过的交易日数（周末重复覆盖不算缺日）。

### 4.3 写出传导与剧本

| 标的 | 宏观背景 | 周五结构与传导 |
|---|---|---|
| TLT | US10Y 周线方向/MACD、4h 值、DXY | 写 flip/墙位/吸附位触发后长端利率如何给 QQQ 加压或减压，对应哪个指数价位。 |
| GLD | GOLD 周/日线及 DXY | 结合实际利率与期权触发位，判断和收益率是否共振、风险偏好收缩或缓解。 |
| IBIT | BTC 周线、USDT.D | 结合周五正负节点及墙位破守说明给 QQQ 托底还是退潮。换算 BTC 价位用当日 `IBIT spot / BTCUSD 最近已收盘 1h（或 4h）close`，不写死、不用日线。 |

- **SPY / QQQ** 各写：周五结构（节点、OI、流量）→ 关键位（区间、吸附位、硬顶、下破位、偏向）→ A 基准（区间/收敛）、B 下破风险、C 上破（给触发、目标和概率排序理由）→ 两指数分歧及风偏回落时谁更脆弱。
- **加密**：USDT.D 写周/日趋势、箱体、关键位；BTCUSD 写周/日趋势及 4h 动能、支撑阻力和一周展望。用 IBIT 周五结构互证；同时说明 USDT.D 自箱底反弹、BTC 回调、IBIT 失守时，如何与其他传导腿共振。不把相关性写成必然。

## 5. 日报模板

```markdown
# 期权日报 · YYYY-MM-DD（覆盖美东 MM-DD 周X）

## 摘要卡
目标周五、剩余时间、快照（UTC / ET、交易时段）、来源；SPY/QQQ 的偏向与关键位、三条传导腿、加密走势。只用通俗话。

## 0. 数据口径与快照
列各源时刻、现价、到期日、DTE、链状态/两源总 OI、核心取数窗口及异常处置。

## 1. 周五（MM-DD）一览
五标的：spot / net GEX / flip 与现价位置 / 墙位及 OI / max pain / IV / ±1EM / 量及 OI PCR。表后说明两端节点与失效位。

## 2. 跨资产三条腿如何传导到 SPY / QQQ
### 2.1 TLT / 美债
### 2.2 GLD / 黄金
### 2.3 IBIT / 加密
每条写宏观、期权、触发位、对指数的影响，末尾合成。

## 3. SPY（周五 MM-DD）
## 4. QQQ（周五 MM-DD）
各写结构、关键位、A/B/C 剧本及分歧。

## 5. 周五剧本总表
区间 / 吸附位 / 硬顶 / 下破触发 / 偏向；三条传导腿只写对指数的影响。

## 6. 加密：USDT.D 与 BTCUSD
### 6.1 USDT.D
### 6.2 BTCUSD
### 6.3 合成与互证

## 7. 与上一份报告的差异
首份则注明；否则写同链或换链、墙位和剧本变化，结论反转须明说。

## 供简报引用（通俗结论）
3–6 句，可直接引用，给偏向和关键价位，不用术语。

## 数据来源与免责
```

口径声明：Sell The News 与 optioncharts 为第三方聚合，期权 OPRA 延迟约 15 分钟，OI 通常为上一交易日收盘值；spot 标注实际时点与来源（常规为 Polygon）。GEX 假设 dealer 中介所有合约，上游按 `gamma × OI × 100 × spot² × 0.01`（call 正/put 负）估计，不自行替代其指标。`updated_at` 是计算时刻，`bullish_score` 构成未公开，仅作参考。TradingView 只取已收盘 K 线。报告不构成投资建议。

数字写明来源和时刻，同字段用单一来源、同表不混快照；spot 通常两位小数，百分比一位，敞口用 M/B。不要粘贴英文 insights。

## 6. 落盘检查

- [ ] 周五与 `selected_exp` 一致；三条腿只讲传导；加密独立成节；A/B/C 具备触发和目标。
- [ ] 最后一轮已逐只复核 OI、价格及墙位方向；数值同窗；量、毛刺、±1EM 两端和区间合计均已检查。
- [ ] 比较注明换链、休市或缺报；σ 口径与剩余时段正确；关键数据可追溯，缺项与免责已披露。
- [ ] 日期和路径正确，文件实际存在且非空；两个下游锚点拼写不变、正文无术语。

## 7. 部署与维护

- `run-options-briefing.sh` 通过 `pi -p "@options-briefing-playbook.md"` 执行；gcp 上海时区 cron：`0 5 * * 2-6 /root/pi-playbook/run-options-briefing.sh >> /var/log/run-options-briefing-cron.log 2>&1`。须在 06:00 简报之前交付；异机运行用上海日期同步到 `gcp:/root/pi-playbook/briefing-playbook/` 并校验哈希。
- 脚本用 `flock` 防重入，已有当日非空文件时跳过；有意重跑先移走旧文件。区分 `exit=0` 无产物（脚本会重试一次）与网络/模型中断；若重试无法解析 `@` 路径，改给手册正文或明确文件路径。后续定时任务不自动补缺。
- `.agents/` 不随 git 同步：换机手动拷三个技能，安装 TradingView 依赖，核对 cron 的 Node 与 PATH。新经验只把可复用判据合并回对应章节，不追加逐日流水；日报产物不提交。
