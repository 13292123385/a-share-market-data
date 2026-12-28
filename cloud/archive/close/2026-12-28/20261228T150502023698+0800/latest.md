# 收盘行情

交易日：2026-12-28；状态：partial
采集观察时间：2026-12-28T15:05:02.023698+08:00
全市场口径：沪深北A股全市场快照；以官方代码名单核对覆盖
股票池口径：沪深主板非ST研究池；排除科创、创业和北交所，不代表全A股涨停总数
逐股时点未全部独立核验，代码齐全不等于所有字段已验证。

全市场：5029 行；指数：0/4。
上涨/下跌/平盘：1810/3040/179

完整数据：[指数](indices.json)、[涨停池](limit_up.json)、[炸板池](broken.json)、[跌停池](limit_down.json)、[首板](first_board_candidates.json)、[后续跟踪](followup.json)、[代码覆盖](market_coverage.json)。
单股按六位代码读取 stocks/CODE.json，例如 stocks/600000.json；全量为 market_quotes.json。

## 缺失
- 行情与官方名单代码覆盖不一致或无法核验，详见market_reconciliation
- 深圳A股成交额交叉核验未通过或不可比较
- 候选股同日OHLC缺失5只（含预算未执行）
- 首板后续跟踪存在历史名单或价格缺失，详见followup
- 上证指数指定日期收盘值
- 深证成指指定日期收盘值
- 创业板指指定日期收盘值
- 中证2000指定日期收盘值
