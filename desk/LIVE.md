<a id="live-trading-real-money-off-by-default"></a>
# 实盘交易（真实资金）：默认关闭

先用模拟盘跑满 30 天（`--paper --send`），并保留模拟盘交易日志。
这是研究软件，不构成财务建议。模型给出的判断可能有误，你也可能亏钱。

<a id="what---live-does"></a>
## `--live` 的作用

`openai-tradingagents AAPL --live` 会读取 `reports/AAPL-latest.order.json`（与 `--paper` 使用同一文件），构建
与模拟盘相同的括号订单（限价入场、止盈、止损；Target 1 平掉一半股数，Target 2 平掉剩余股数），
只运行本地检查并打印订单。它不会发送任何内容。本地检查包括：研究结果不是 `--dry-run`，结论为 GO 或 GO SMALLER 且未超过
`OTA_LIVE_MAX_AGE_MIN` 规定的时限；标的是股票而非加密货币；不存在 KILL 文件；通过端点允许列表检查；订单符合已验证的计划，且仓位不超过 20% 上限（不计入你已有的
仓位，因为只有使用 `--send` 时才会从账户读取该仓位）；只允许买入；结合当日日志检查名义金额上限 `OTA_LIVE_MAX_NOTIONAL`；检查
`OTA_LIVE_MAX_ORDERS_PER_DAY` 上限；同一研究结果此前未发送过。启用标志 `OTA_ENABLE_LIVE`、实盘密钥、账户、市场时钟、价格和手动输入的确认，仅在使用 `--send` 时检查。

`openai-tradingagents AAPL --live --send` 会运行相同的本地检查，然后通过下面的其他关卡，接着要求你
输入订单。只有完成这些步骤后，程序才会向 `https://api.alpaca.markets/v2/orders` 提交订单。AI 不会输入订单：订单由 Python 根据已验证的计划构建，并且每个字段都必须与计划一致。

实盘括号订单使用 `time_in_force: gtc`，因此止损单不会在收盘时过期。模拟盘仍使用 `day`。

<a id="every-gate-all-must-pass"></a>
## 所有关卡（必须全部通过）

1. 必须同时指定两个标志：`--live --send`。不带 `--send` 时只会打印订单。
2. 在 `.env` 中设置 `OTA_ENABLE_LIVE=yes`。
3. 使用单独的实盘密钥 `ALPACA_LIVE_KEY` 和 `ALPACA_LIVE_SECRET`。程序绝不会使用模拟盘密钥（`ALPACA_KEY`、`ALPACA_SECRET`）；如果实盘密钥与模拟盘密钥相同，则拒绝实盘交易。
4. 端点允许列表：订单只发送到 `api.alpaca.markets`。只读市场数据来自 `data.alpaca.markets`（仅限 GET 请求）。模拟盘只连接 `paper-api.alpaca.markets`，并拒绝任何其他主机。
5. 名义金额上限：`OTA_LIVE_MAX_NOTIONAL`（默认 1000 USD）涵盖该笔交易的所有部分，以及当日已发送的每笔实盘订单（以日志为准）。
6. `OTA_LIVE_MAX_ORDERS_PER_DAY`（默认 3）。括号订单的每个部分各计为一笔订单，因此一笔带两个目标价的交易计为两笔。
7. 每日亏损止损：根据 Alpaca 账户的 `equity` 与 `last_equity`（昨日收盘时的净值）比较。亏损达到或超过
   `GD_MAX_DAILY_LOSS_PCT`（默认 2；与 `rules.py` 使用的限额相同）时，拒绝交易。
8. 账户检查：如果交易功能或账户被封锁，则拒绝交易；如果净值低于 25,000 USD 且当日交易次数达到 3 次或更多，也会拒绝（模式日内交易者规则）。
9. KILL 文件：desk 文件夹或当前文件夹中存在名为 `KILL` 的文件（或 `GD_KILL_SWITCH` 指定的文件名），就会阻止新订单。
   系统会在订单预览前检查一次，并在每次 POST 前再次检查。
10. 结论：必须为 GO 或 GO SMALLER，不能是 `--dry-run`，且研究结果不能超过 `OTA_LIVE_MAX_AGE_MIN` 规定的时限（默认 30 分钟）。
11. 仓位上限和计划匹配要求与模拟盘相同：20% 仓位上限（计入已有仓位和未结订单）、每个标的和方向最多一笔未结订单，入场价、止损价和目标价必须与验证结果完全一致。
12. 市场：市场必须处于开盘状态，且距离收盘超过 15 分钟（以 Alpaca 时钟为准）。标的必须可交易且处于活跃状态。
13. 价格合理性：最近成交价必须介于止损价与入场价上浮 0.5% 之间。
14. 只允许买入。实盘交易绝不会开立空头仓位。
15. 手动确认：必须准确输入 `BUY 7 AAPL`（方向、总股数、标的）。其他任何输入都会取消交易。没有终端时（例如定时任务中没有 TTY），系统会拒绝实盘交易。

<a id="journal"></a>
## 日志

每项实盘操作都会追加到 `reports/live-journal.csv`（绝不重写）：每次 POST 前写入一条 `intent` 记录，之后再写入 `sent`、`rejected` 或 `cancelled` 记录。每个订单部分都有固定的 `client_order_id`，由标的、研究时间和订单部分生成，因此同一研究结果不能重复发送。如果程序在 POST 后、收到答复前停止，未完成的 intent 会阻止新订单；下次运行时，程序会向 Alpaca 查询该 `client_order_id` 并记录答复。如果第 2 部分被拒，而第 1 部分已发送，第 1 部分会被取消，取消操作也会记入日志。

<a id="how-to-get-alpaca-live-keys"></a>
## 如何获取 Alpaca 实盘密钥

1. 在 alpaca.markets 开设实盘经纪账户（完成身份验证，然后入金）。模拟盘账户无需此步骤。
2. 在 Alpaca 控制台中从 Paper 账户切换到 Live 账户。
3. 在那里生成 API 密钥。实盘和模拟盘密钥是两组不同的密钥，请分开保管。
4. 将密钥写入 `.env`，变量名分别为 `ALPACA_LIVE_KEY` 和 `ALPACA_LIVE_SECRET`。切勿提交 `.env`。

<a id="how-to-stop"></a>
## 如何停止

- 创建 KILL 文件：在 desk 文件夹中运行 `touch KILL`（Windows：`type nul > KILL`）。新订单会立即被阻止。
- 从 `.env` 中移除 `OTA_ENABLE_LIVE=yes`。
- KILL 文件不会影响已经提交到 Alpaca 的订单。请在 Alpaca
  控制台中取消这些订单或平掉仓位；如有需要，也可以在那里撤销实盘密钥。

<a id="other-routes-to-live-orders"></a>
## 实盘订单的其他途径

- Vibe-Trading（HKUDS/Vibe-Trading，MIT）可在用户授权下自行提交实盘订单，并提供 kill switch。支持实盘交易的
  经纪商包括 Alpaca、Binance、OKX、eToro、Futu、MT5、Robinhood 和 Tiger。请阅读其文档并设置自己的限额；本项目的关卡不适用于该途径。
- Alpaca 官方 MCP server（alpacahq/alpaca-mcp-server，MIT）允许 Codex 在聊天中提交订单。默认交易模拟盘
  （`ALPACA_PAPER_TRADE=true`）；将其设为 `ALPACA_PAPER_TRADE=false` 后会切换到实盘，且不受本 desk 的任何关卡限制。
  你需要在 Codex 中自行确认每笔订单。

先用模拟盘跑满 30 天。以上内容不构成财务建议。
