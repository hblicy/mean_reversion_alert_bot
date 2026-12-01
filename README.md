# Mean Reversion Alert Bot

机器人读取公开行情并发送 Telegram 提醒。默认启用 ETH/BTC、XAG/XAU 和 US2K/US400，三组均使用双向滚动 β，ENTRY 范围为 |Z| 2.0–3.5，回归带半宽为 0.5σ，冻结基准风险阈值为 5.5σ。US30/US100 和 BZ/CL 默认关闭。

## 行情源

默认使用 Variational 官方只读 API：

```text
https://omni-client-api.prod.ap-northeast-1.variational.io/metadata/v2/stats
```

信号使用 `quotes.size_1k` 的 `(bid + ask) / 2`。缺少该档报价时状态为 `CLOSED_OR_NO_QUOTE`，不会用 mark price 产生信号。`size_1k` 是报价档位，不是建议仓位。资金费继续采集，不筛选信号，也不在组合推送中展示。

| 配置组合 | A 腿 / B 腿 | 默认状态 | 前序窗口（10 分钟桶） | β 初值及范围 |
| --- | --- | --- | --- | --- |
| ETH/BTC | ETH-PERP / BTC-PERP | 启用 | 432（72 小时） | 1.18，0.8–1.6 |
| XAG/XAU | XAG-SWAP / XAU-SWAP | 启用 | 414（约 3 个交易日） | 1.89，1.2–2.3 |
| US2K/US400 | US2K-SWAP / US400-SWAP | 启用 | 966（约 7 个交易日） | 1.07，0.8–1.3 |
| US30/US100 | US30-SWAP / US100-SWAP | 关闭 | 966（约 7 个交易日） | 0.40，0.3–1.0 |
| BZ/CL | BZ-PERP / CL-PERP | 关闭 | 180 | ratio（β=1） |

`US500-PERP` 对应 SPY ETF 永续，`US500-SWAP` 对应 US500 指数。启动时检查全部配置的格式，只对启用组合在线核对 ticker 与合约类型。启用组合的 ticker 缺失或合约类型错配会阻止启动。

所有组合共享一个 HTTP Session，每轮只拉取一次 v2 全量行情，超时 12 秒。429 和网络/服务异常均采用 30、60、120、240、300 秒递增退避；429 的实际等待时间取该阶梯与接口 `retry_after_seconds` 的较大值，成功取得行情后重置。每次请求失败记录原因、连续失败次数和重试间隔，接口恢复时记录日志。v1 `variational_metadata` 保留为永续行情的显式回退，指数 swap 必须使用 v2。Binance/OKX/Yahoo 旧适配器已移除。

官方接口说明：[Read-Only API](https://docs.variational.io/technical-documentation/api)。

## 交易时段与采样

每 30 秒轮询，按较早的报价时间划分 600 秒桶，每桶至多采样一次，两腿时间戳都须推进。默认启用的三组允许报价年龄至多 150 秒、双腿报价时间差至多 75 秒。未来报价、时间回退或交叉 BBO 会被拒绝。相同报价可重试未送达的提醒，桶内更新可判断 CLOSE。

`sessions` 使用 `America/New_York`，由 zoneinfo 处理夏令时。美国指数和贵金属 swap 的配置日程为周日 18:00 ET 复市、周五 17:00 ET 起周休，周一至周四 17:00–18:00 ET 每天休市。北京时间的日常休市为夏令时 05:00–06:00、冬令时 06:00–07:00。`sessions.holidays` 按市场记录纽约日期的全天休市，当前预填圣诞节 2026-12-25 和元旦 2027-01-01。各市场的提前收市、临时休市及后续日期需按实际开市安排维护。[CME 假日日程](https://www.cmegroup.com/trading-hours.html)

接口优先。计划开市却缺少报价时，按无报价处理。计划休市时仍接受新鲜的双边报价，并每天至多记录一次 `session table mismatch`。每组每 10 分钟至多记录一条状态摘要，包含 ticker、状态、报价年龄和窗口进度。

计划休市的缺桶保留窗口。默认启用的三组允许相邻采样的开市跨度至多 6 桶（60 分钟），超限时重新预热。启用的 swap 组合复市前 2 个有效桶仅更新统计。任一腿在连续 3 个候选桶中间价不变且报价时间推进时，标记 `STALE`，暂停采样和 ENTRY。新鲜、同步的双边报价仍用于已有跟踪的计时及冻结基准退出判断。平价恢复时从上个已入窗的样本计算缺口。

## 信号逻辑

- `method` 支持 `ratio`（A/B）、`log_ratio`（ln A − ln B）、`beta_spread`（ln A − β ln B）。组合及方向由 legs、allowed_sides 定义，不需增加每组代码分支。
- β 可固定，或用 `rolling_return_ols` 在前序 `rolling_buckets` 个收益上估计并限制在 min/max；数据不足时用 beta.value。当前桶不参与 β 估计。
- Z 使用**当前点之前** W 个价差的均值/样本标准差；前序窗口未满不发信号。默认要求绝对 Z 开始收敛，并且价差实际向前序均值移动。高 Z 为 `short_a_long_b`，低 Z 为 `long_a_short_b`。
- ENTRY 还要求从当前价差回到冻结回归带近端的空间，大于当时双腿 `size_1k` 买卖价差估算的往返成本。成本按 A 腿价差加 β 倍 B 腿价差计算，同桶重试会重新检查最新报价。估算范围限于买卖价差。
- ENTRY 送达后冻结 method、β、均值、标准差、z_close、价差和起始时间。回归 CLOSE 使用冻结参数，需实际朝信号方向移动并达到或越过固定回归带；修改配置及重启不会移动该目标。组合的风险 CLOSE 独立使用 `risk_max_reference_z`：价差较 ENTRY 继续恶化，且相对冻结均值/标准差的方向 Z 达到阈值时提醒；不再使用滚动 Z 或 `entry_max_z` 判断风险退出。滚动窗口重新预热时，只要报价有效且已有冻结基准，仍可判断风险退出。
- Swap 组合按两腿共同开市时间跟踪，计划休市及已观测到的无有效报价期间暂停交易计时。达到 46 个交易小时后若缺少有效报价，恢复后补发 CLOSE。全部默认组合都有自原始 ENTRY 起算的 72 个自然小时上限，到期即可发超时 CLOSE。启动校验重试期间也检查该上限。停机期间到期的提醒在重启后检查。
- 同一合约的已有跟踪沿用原始 ENTRY 时间和冻结基准。风险阈值更新后，如果方向 Z 已达阈值且价差进一步恶化，首个有效报价可能触发风险 CLOSE。缺少冻结均值或标准差的旧信号仍受自然时间上限约束。
- 发送失败不消耗冷却、不创建或清除跟踪；ENTRY 的待重试信号持久化，同桶内重新校验后重试，原报价过期或条件失效即取消。Telegram 返回非 JSON 或拒绝响应视为失败。
- 组合消息保留方向与名义比例、Z、中间价、跟踪时长和北京时间；CLOSE 另含结束原因、ENTRY 固定基准 Z 及原始 ENTRY 时间。模型配比按两腿名义价值计算，不按保证金计算；信号起点不是手动开仓时间。窗口、价差/均值区间、报价年龄、点差、资金费、休市倒计时和计时诊断不再推送。

提醒：CLOSE 不代表你已经盈利或自动平仓；实际交易仍需自行核对两腿合约、手续费、资金费/隔夜费及可成交报价。

## 通用提醒与升级状态

`shadow_mode: true` 会在本地记录 `SHADOW ENTRY` 和 `SHADOW CLOSE`，持久化模拟跟踪和独立冷却；信号、超时和风控退出均只写日志。全部启用组合都在 shadow 模式时，心跳和降级通知也停止发送。`tier: observe` 会在正式提醒中加“观察级·弱相关”标记。

试运行可复制 `config.json` 为 `config.shadow.json`，将目标组合设为 `shadow_mode: true`、关闭其余组合，并给 `state_file` 设置独立路径，再运行 `python bot.py --config config.shadow.json`。同一个状态文件也会分别记录正式跟踪和模拟跟踪。

历史保存 `{bucket, ts, a_mid, b_mid}`，β 变化时可重算价差。前序 Z 和 Z 历史也会持久化。ETH/BTC 保留原状态 ID，可复用原始双腿样本。XAG/XAU swap 使用新状态 ID，从空窗口预热，原永续组合的历史和跟踪记录留在原状态 ID 下。ratio 组合仍兼容旧数值历史及 `SHORT_BZ_LONG_CL` 等旧方向。

状态保存采用临时文件、flush、fsync 和原子替换。已有状态无法读取或 JSON 损坏时拒绝启动，保留原文件。正常运行时，单组合异常不阻止其他组合，主循环记录完整堆栈并继续下一轮。

## 长期行情历史

进入正常轮询后，启用的 `legs` 组合会自动追加到 `state/market_history.sqlite3`；自定义 `state_file` 时，历史库放在该状态文件的同一目录。使用 Python 自带的 SQLite，无需新增依赖或修改配置。原 JSON 状态和滚动窗口仍按原逻辑维护，β、入场条件、采样周期与行情请求次数不变。

- `observations` 保存每轮观察，默认约每 30 秒一次：轮询开始时间、收到报价的时间、两腿 bid/ask 与中间价、接口报价时间、标记价格、点差、资金费、报价档位和当时的模型/时段配置。轮询和接收时间统一为 UTC，接口时间字段保留原始信息。
- `samples` 保存实际进入统计窗口的十分钟样本；JSON `payload` 的 `sample` 字段沿用 `{bucket, ts, a_mid, b_mid}`。按组合、行情源、双腿 ticker、报价档位、采样周期和桶去重，重复处理不会覆盖原样本。不同市场序列应分开回测。
- 休市、无报价、请求失败、过期/不同步/时间回退及平价检测会保留对应状态；无报价时不补价格。桶内有效报价保留在 `observations`，不会冒充新的统计样本。
- v2 的 `funding_raw` 保留接口的 `next` / `last` 与时间字段；`funding` 是当时解析的年化费率，均不等于账户实际资金费流水。归档只保存行情与模型字段，不保存 `.env`、Token 或运行对象。

历史库持续追加，不随窗口淘汰、统计重置、日期变化或重启清空，也不会自动按保留期删除。从升级后运行开始积累，不回填此前未保存的报价；已有状态快照请继续保留，以便后续合并旧中间价样本。

每轮先处理信号，再以 SQLite 事务提交历史。写入失败会保留待写批次并在后续轮询重试，日志包含文件路径及完整错误链，并计入现有健康检查失败轮数；不会清空损坏的库。未写成功的批次暂存在内存，进程退出前仍未恢复写入时，该批次无法保证保留。

历史库属于运行数据，不提交 GitHub。备份或下载前，可停机后复制，或在运行中用 SQLite backup API 生成一致快照；不要只复制正在写入的 WAL 数据库主文件。例如在项目目录执行：

```bash
python3 - <<'PY'
import sqlite3
import time
from contextlib import closing
target = f"state/market_history-{time.time_ns()}.sqlite3"
with closing(sqlite3.connect("file:state/market_history.sqlite3?mode=ro", uri=True)) as source, closing(sqlite3.connect(target)) as backup:
    source.backup(backup)
print(target)
PY
```

## 运行监控

连续 5 次实际失败，或任一组合累计 30 分钟开市时间未更新有效报价，会推送 `bot degraded`，冷却 6 小时。每组独立累计断流时间，消息列出受影响的组合和原因。接口退避等待保留失败计数，计划休市期间仅累计程序或历史存储异常。受影响组合在开市期间恢复有效报价，且本轮无相关错误后，本进程会发送一次恢复通知。每天北京时间 09:00 后，心跳汇报各组窗口进度、报价年龄、开闭市及跟踪状态。

日志由 bot.py 写入 `logs/alert-bot.log`，轮转阈值为 10 MiB，保留 5 份备份（`.1` 最新、`.5` 最旧），正常总量约 60 MiB；单条超大日志可能超过轮转阈值。已有超大历史备份不会在启动时截断；先保留作排查证据，归档后再人工清理，不应据此直接认定当前轮转失效。`start.sh` 不再同时重定向到同一个文件，避免重复写入及轮转失效；其他启动方式也不要使用 `>> logs/alert-bot.log 2>&1`。systemd 示例见 [deploy/alert-bot.service](deploy/alert-bot.service)，部署前修改 User、WorkingDirectory、EnvironmentFile 和 ExecStart；该文件仅供部署参考，不会自动安装或启用。

跟踪中的计时暂停会记录 `CLOCK_PAUSE`，恢复或暂停原因变化时记录 `CLOCK_PAUSE_END`，包含原始 ENTRY 时间、计时边界、暂停秒数、暂停期间的日程开市秒数及累计跟踪秒数。429 限流、无报价、报价过期、两腿时间不同步及时间回退均可能暂停交易时钟。`ENTRY delivered` / `CLOSE delivered` 在 Telegram 确认送达后记录，包含报价时间和冻结基准或结束原因。停机期间按日程估计交易时长。

## 快速开始

```bash
cd ~/mean_reversion_alert_bot
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
nano .env
```

测试通知：

```bash
python bot.py --test-notify
```

仅 Telegram 确认发送成功时返回退出码 0；未配置、发送被拒绝或网络失败时返回 1。

前台运行：

```bash
python bot.py
```

Linux/VPS 后台运行：

```bash
chmod +x start.sh stop.sh
./start.sh
./stop.sh
```

查看日志：

```bash
tail -100f logs/alert-bot.log
```

只跑一轮：

```bash
python bot.py --once
```

## 主要配置

在 `config.json`：

- `quote_size`: 默认 `size_1k`。
- `sample_interval_sec`: 默认 600，统计采样桶长度；与轮询间隔不同。
- `legs.a` / `legs.b` 包含 ticker、显示名称、contract_type 和 session。只有启用的组合会在线核对合约。
- `method` / `beta` 设置价差方法及固定或滚动 β。配置的 β 为正，对应两腿多空配对。
- `window_buckets` 为每组的前序有效样本数，默认值见上表。
- `max_quote_age_sec` / `max_quote_skew_sec` 控制报价年龄与双腿时间差。默认启用组合分别为 150 秒和 75 秒。
- `z_open` 为入场阈值，默认启用组合为 2.0。
- `entry_require_cross` 设为 `true` 时，要求 Z 和实际价差均向参考均值收敛。
- `entry_max_z` / `z_vol_max`: 极端 Z / Z 波动过滤，对双向策略同样生效；0 表示不启用该项。启用 Z 波动过滤时需至少 10 个有效 Z；相同参数重启会恢复 Z 历史，方法或 β 参数改变时重新积累。
- `risk_max_reference_z` 为冻结基准风险退出阈值，默认配置为 5.5。价差相对 ENTRY 恶化且方向 Z 达到阈值时提醒。设为 0 或省略此值会关闭风险阈值检查。
- `max_holding_trading_hours` 为共同开市跟踪上限，默认 swap 组合为 46 小时。
- `max_holding_hours` 为自然时间上限，默认组合为 72 小时。自定义非 `always` 组合需显式配置此项。
- `z_close` 为 ENTRY 固定均值区间的半宽，以 ENTRY 标准差为单位。默认启用组合为 0.5。
- `cooldown_sec`: 同一入场方向冷却时间，默认 1800 秒。
- `close_cooldown_sec`: 平仓提醒冷却时间，默认 300 秒。
- `shadow_position_enabled` 控制是否从 ENTRY 建立跟踪状态，并在触发退出时结束跟踪。
- `max_open_gap_buckets` / `reopen_grace_buckets` / `flat_buckets`：开市缺口、复市宽限和平价检测。
- `shadow_mode` / `tier`：日志观察及提醒等级；`sessions.holidays` 需按实际休市日维护。

离线验证（不访问行情、不发送 Telegram）：

```bash
python -B -m unittest discover -s tests -v
```

离线用例覆盖周日复市、夏令时、平价恢复、冻结退出、多组合断流、点差门控、模拟跟踪、旧状态恢复及通知重试。实时 `--once` 会打印 ticker、状态、报价年龄和窗口进度，正常休市无报价时退出码为 0。验证真实信号需要等相关组合预热，窗口见上表。
