# Codex 本机接手知识库

更新时间：2026-06-10 17:20 CST
项目根目录：`/mnt/ssd01/stocks`  
主机名：`xingm-AI`  
本机局域网 IP：`192.168.0.16`，同时存在 docker/虚拟网卡地址。  

这份文档是基于 `CODEX_HANDOFF.md` 和本机实测环境整理的后续开发支撑文档。交接文档仍有价值，但它原本面向“远端 Ubuntu 机器”；当前工作已经切到本机，后续以本文件和真实文件状态为准。

## 1. 当前结论

- 本目录已在 2026-06-05 初始化为 git 仓库，默认分支为 `main`。初始化前曾有一个空的只读 `.git` 占位导致 `git init` 失败于 `.git/hooks/: Read-only file system`；该空占位已移除，真实仓库已创建。`.gitignore` 已保护 `.env`、`.venv`、analysis/data/db/logs/run 等生产凭据和运行产物。
- 项目已经具备运行态：`.venv`、`.env`、DuckDB、Parquet 数据、日志、pid 文件和 crontab 均存在。
- 查询服务正在运行：`python scripts/query_server.py --host 0.0.0.0 --port 8088`，pid 见 `run/query_server.pid`。
- 本机服务监听：`0.0.0.0:8088`。
- 查询服务健康检查：`http://127.0.0.1:8088/health` 返回 `ok`。
- 外部映射沿用交接信息：`http://guomxin.imwork.net:8088/`。后续如公网访问异常，需单独核对映射是否仍指向本机。

## 2. 敏感信息边界

不要在日志、回答或文档里打印这些值：

- `.env` 中的 `TUSHARE_TOKEN`
- `.env` 中的 `XUEQIU_COOKIE_B64`
- 雪球 cookie/token 中的 `xq_a_token`、`xq_id_token`、`xqat`

本机 `.env` 实测只有以下键名：

```text
TUSHARE_TOKEN
XUEQIU_COOKIE_B64
```

`config/env.example` 当前只包含 `TUSHARE_TOKEN=put_your_tushare_token_here`，没有雪球 cookie 示例。

## 3. Python 环境

系统默认 `python3` 是 `Python 3.7.0`，项目虚拟环境是 `Python 3.10.12`。后续手动执行项目脚本时，优先使用包装脚本，或显式使用 `.venv/bin/python`。

已安装核心包版本：

```text
tushare 1.4.29
pandas 2.3.3
pyarrow 24.0.0
duckdb 1.5.3
python-dotenv 1.2.2
```

`requirements.txt`：

```text
tushare>=1.4.21
pandas>=2.0
pyarrow>=14.0
duckdb>=0.10
python-dotenv>=1.0
```

## 4. 目录结构

核心目录：

```text
/mnt/ssd01/stocks
├── scripts/              # 所有抓取、分析、服务、发帖脚本
├── data/raw/             # Tushare 原始缓存
├── data/factors/         # A 股和港股因子快照 parquet/csv
├── db/                   # DuckDB 文件
├── analysis/h30269/      # H30269 评分、策略、报告和雪球文案
├── logs/                 # cron、抓取、服务、H30269、雪球日志
├── run/                  # query server pid
├── config/               # env 示例
├── .venv/                # Python 3.10 虚拟环境
└── .env                  # 生产 token/cookie，不能打印
```

关键文件：

- `scripts/query_server.py`：LAN 查询服务和 H30269 页面。
- `scripts/fetch_roe_pe.py`：A 股 ROE/PE 因子抓取。
- `scripts/fetch_hk_roe_pe.py`：港股 ROE/PE 因子抓取。
- `scripts/run_h30269_action_report.sh`：H30269 定时任务主入口。
- `scripts/fetch_nasdaq100.py`：从 Yahoo Finance 抓取纳斯达克100指数 `^NDX` 日线，缓存为 `data/raw/index_daily/NDX_YAHOO_*.parquet`。
- `scripts/analyze_nasdaq100_strategy.py`：基于 Yahoo `^NDX` 日线生成纳斯达克100评分、评分区间回测和行动策略研究报告。
- `scripts/analyze_kcb50_strategy.py`：基于 Tushare `000688.SH` 日线/实时行情生成科创50评分、评分区间回测和行动策略研究报告。
- `scripts/run_kcb50_action_report.sh`：科创50中午/下午收盘刷新入口。
- `scripts/install_kcb50_cron.sh`：安装科创50中午/下午收盘刷新 cron。
- `scripts/analyze_h30269.py`：H30269 评分分析。
- `scripts/apply_h30269_intraday.py`：盘中估算覆盖。
- `scripts/backtest_h30269_recommended_strategy.py`：推荐策略回测。
- `scripts/build_h30269_combined_report.py`：用户可读行动报告。
- `scripts/research_h30269_robust.py`、`scripts/research_h30269_expanded.py`：H30269 全收益口径防过拟合复检。
- `scripts/research_kcb50_robust.py`：科创50 IS/OOS、walk-forward 和参数平台复检。
- `scripts/build_h30269_xueqiu_post.py`：生成雪球文案。
- `scripts/post_xueqiu_status.py`：雪球 HTTP 发帖。
- `scripts/xueqiu_waf_refresh.py`：雪球 WAF/Cookie 刷新。
- `scripts/smoke_check.sh`：只读巡检脚本。
- `scripts/run_backup.sh`：关键凭据、数据库、H30269 收盘归档和雪球发帖历史备份。
- `scripts/install_maintenance_cron.sh`：安装巡检和备份 cron。

## 5. 查询服务

启动、停止、重启：

```bash
cd /mnt/ssd01/stocks
scripts/start_query_server.sh
scripts/stop_query_server.sh
scripts/start_query_server.sh
```

底层启动命令：

```bash
cd /mnt/ssd01/stocks
source .venv/bin/activate
python scripts/query_server.py --host 0.0.0.0 --port 8088
```

路由：

- `/health`：健康检查，返回 `ok`。
- `/`：A 股 ROE / PE 查询。
- `/stocks`：A 股查询的别名。
- `/hk`：港股 ROE / PE 查询。
- `/h30269`：红利低波 H30269 行动报告。
- `/kcb50`：科创50行动报告。
- `/h30269?date=YYYYMMDD`：按日期查看收盘归档。
- `/h30269_score`、`/h30269_strategy`：当前都渲染同一个 H30269 报告页。
- `/h30269_research`：策略研究报告。

查询服务代码会从 `db/a_share_factors.duckdb` 读取最新 `snapshot_trade_date`，并在进程内按数据库文件 mtime 做缓存。更新 DuckDB 后，服务通常不需要重启；mtime 变化会触发重新加载。

页面显示字段：

- A 股：排序、代码、名称、行业、股价、PE(TTM)、ROE(%)、市赚率、ROE公告日、ROE报告期、总市值(亿元)。
- 港股：排序、代码、名称、市场、股价、PE(TTM)、ROE(%)、市赚率、PB(TTM)、股息率(%)、报告期、标准报告期、总市值(亿港元)。

默认过滤：

- A 股默认只显示 PE 和 ROE 都为正的股票；搜索时展示匹配结果。
- 港股默认还会隐藏 ROE 高于 50%、PB 异常、10 亿港元以下市值等明显异常项；搜索时展示匹配结果。

实测查询例子：

- `http://127.0.0.1:8088/?q=600519` 可查到贵州茅台。
- `http://127.0.0.1:8088/hk?q=00700` 可查到腾讯控股。

### 市赚率口径

市赚率以本机代码口径为准：

```python
return pe / roe
```

其中 `roe` 是 Tushare ROE 百分点字段，例如 `10` 表示 `10%`，所以页面口径是：

```text
市赚率 = PE(TTM) / ROE百分点
```

页面实测示例：贵州茅台 `19.16 / 10.57 = 1.8130`。旧交接文档中 `PE(TTM) / ROE(%) / 100` 的写法已废弃。

## 6. 数据与数据库

数据库文件：

```text
db/a_share_factors.duckdb
```

表：

- `factor_daily`：A 股因子快照。
- `hk_factor_daily`：港股因子快照。

实测数据范围：

```text
factor_daily:
  snapshot_trade_date: 20260529 至 20260604
  distinct dates: 5
  rows: 27543
  latest 20260604 rows: 5511

hk_factor_daily:
  snapshot_trade_date: 20260529 至 20260604
  distinct dates: 5
  rows: 13715
  latest 20260604 rows: 2743
```

`data/raw/` 实测缓存概况：

```text
daily_basic: 5 files，最新 daily_basic_20260604.parquet
fina_indicator: 5 files，最新 fina_indicator_asof_20260604.parquet
hk_basic: 5 files，最新 hk_basic_20260604.parquet
hk_daily: 4 files，最新 hk_daily_20260604.parquet
hk_fina_indicator: 2743 files，按港股代码缓存
index_daily: 18 files，包含 H30269/000300/000922 到 20260605 的缓存
```

`data/factors/` 实测有：

- `a_share_roe_pe_20260529.csv`
- `a_share_roe_pe_20260529.parquet`
- `a_share_roe_pe_20260601.parquet` 至 `a_share_roe_pe_20260604.parquet`
- `hk_roe_pe_20260529.csv`
- `hk_roe_pe_20260529.parquet`
- `hk_roe_pe_20260601.parquet` 至 `hk_roe_pe_20260604.parquet`

## 7. 数据抓取

A 股抓取：

```bash
cd /mnt/ssd01/stocks
scripts/run_fetch.sh
```

常用参数：

```bash
scripts/run_fetch.sh --trade-date YYYYMMDD
scripts/run_fetch.sh --trade-date YYYYMMDD --csv
scripts/run_fetch.sh --allow-missing-roe
```

A 股默认逻辑：

- `daily_basic.pe_ttm` 作为 PE(TTM)。
- `fina_indicator_vip` 作为 ROE 等财务指标。
- 默认 ROE 字段为 `roe_yearly`。
- 按 `ann_date <= trade_date` 选取已公告财报，避免未来函数。
- 输出到 `data/raw/daily_basic/`、`data/raw/fina_indicator/`、`data/factors/`，并写入 DuckDB。

港股抓取：

```bash
cd /mnt/ssd01/stocks
scripts/run_fetch_hk.sh
```

常用参数：

```bash
scripts/run_fetch_hk.sh --trade-date YYYYMMDD
scripts/run_fetch_hk.sh --limit 20
scripts/run_fetch_hk.sh --force-refresh
scripts/run_fetch_hk.sh --csv
```

港股默认逻辑：

- `hk_fina_indicator` 获取 ROE/PE 等指标。
- `hk_daily` 获取交易数据。
- per-stock 原始财务缓存写入 `data/raw/hk_fina_indicator/`。
- 默认 ROE 字段为 `roe_yearly`。
- 输出 `data/factors/hk_roe_pe_YYYYMMDD.parquet` 并写入 DuckDB。

## 8. H30269 行动报告

指数：

```text
H30269.CSI
红利低波
```

主入口：

```bash
cd /mnt/ssd01/stocks
scripts/run_h30269_action_report.sh 10:00
scripts/run_h30269_action_report.sh morning-close
scripts/run_h30269_action_report.sh afternoon-close
```

运行逻辑：

- 先用 Tushare `trade_cal` 判断当天是否 A 股交易日，非交易日直接跳过。
- 通过 `logs/h30269_action_report.lock` 做 `flock` 防重入。
- `10:00` 和 `morning-close`：运行 `analyze_h30269.py` 后再运行 `apply_h30269_intraday.py`，用成分股盘中数据估算指数。
- `afternoon-close`：必须等待 Tushare 官方 `index_daily` 返回当天 H30269 数据；默认最多 36 次，每 300 秒重试一次。未就绪则保留旧报告，不生成伪当天收盘报告。
- 之后运行推荐策略回测、合并报告。
- `morning-close` 和 `afternoon-close` 会生成雪球文案并调用雪球 HTTP 发帖。
- `afternoon-close` 还会归档每日收盘报告到 `analysis/h30269/daily_close_reports/`。

可调环境变量：

```bash
H30269_OFFICIAL_DAILY_MAX_ATTEMPTS=36
H30269_OFFICIAL_DAILY_SLEEP_SECONDS=300
```

当前 H30269 最新状态：

- 最新生成时间：2026-06-10 16:45。
- 最新报告：`analysis/h30269/h30269_combined_report.md`。
- 盘中评分报告：`analysis/h30269/h30269_score_report_latest.md`。
- 推荐策略报告：`analysis/h30269/h30269_recommended_strategy_report.md`。
- 最新交易日：2026-06-10。
- 当前评分：3.10 / 10。
- 下一交易日目标仓位：100.00%。
- 当前不是月度确认日；评分低于 4.0 且站上 MA24，按推荐规则维持 100%。

H30269 归档：

- 已有收盘归档：至少 20260601 至 20260610。
- 已有雪球文案：至少 20260603 至 20260610 的 morning/afternoon；20260610 morning-close 曾因 Cookie 失效失败，重新登录后已补发成功。

## 9. H30269 策略口径

评分含义：

- 分数越低越偏向买入。
- `<=3` 是买入区。
- `3-7` 是中性区。
- `>=7` 是卖出区或降仓风险区。

当前主提示不是早期的“3 分买入、7 分卖出”简单规则。行动报告以推荐策略为主：

- 每月最后一个交易日收盘后确认，下一交易日执行。
- 评分 `<= 4.0`：目标仓位 100%。
- 否则，收盘价 `> MA24`：目标仓位 100%。
- 否则：目标仓位 0%，未投入 H30269 的资金进入现金管理。

回测口径：

- 历史评分使用截至当日可见的扩展分位，至少 252 个有效样本后才出分，避免未来函数。
- 月度信号收盘后确认，下一交易日生效。
- 点位、评分和 MA 信号使用价格指数 `H30269.CSI`。
- 策略收益和持有不动收益使用红利低波全收益指数 `h20269.CSI`（含股息再投资）；盘中估算或全收益当日未发布时用价格收益顺延补缺口。
- 默认扣除 0.10% 的仓位变动成本。
- 空仓资金默认按现金管理年化 2.00% 计入；全收益口径下空仓的机会成本更高，不能再用价格指数低估持有不动收益。
- 必须同时看策略年化、持有年化、年化超额、累计收益、最大回撤、分段表现、换手、成本敏感性和现金收益敏感性。

2026-06-10 16:45 报告中的全收益口径全样本结果：

```text
样本区间：20080125 至 20260610
策略年化收益：11.72%
持有不动年化收益：7.54%
年化超额：4.18%
策略累计收益：665.98%
持有不动累计收益：280.30%
策略最大回撤：-57.11%
持有不动最大回撤：-63.94%
平均仓位：77.75%
仓位变化：68 次，约 3.7 次/年
年均换手：3.7 倍目标资金
```

2026-06 H30269 防过拟合结论：

- 详见 `analysis/h30269/h30269_strategy_review_20260610.md`、`analysis/h30269/robust_research/h30269_robust_strategy_research.md`、`analysis/h30269/robust_research/h30269_expanded_research.md`。
- 原生产策略家族（月度趋势 + 低分保护）在全收益口径下是可实时发现的平台，不是孤峰；扩展更多教科书策略后没有找到更可靠的新策略。
- 但 2019 年以来超额消失，策略角色更偏回撤控制和极端行情保护，不应把近年收益增强说得过满。

## 10. 科创50 策略研究

脚本：

```bash
cd /mnt/ssd01/stocks
scripts/analyze_kcb50_strategy.py
scripts/run_kcb50_action_report.sh morning-close
scripts/run_kcb50_action_report.sh afternoon-close
```

网页：

```text
http://127.0.0.1:8088/kcb50
```

定时任务安装：

```bash
cd /mnt/ssd01/stocks
scripts/install_kcb50_cron.sh
```

默认 cron：

- 11:35 `morning-close`：使用 Tushare 实时指数行情生成当天中午报告并归档；生产策略固定，不用盘中数据重新海选。
- 18:30 `afternoon-close`：等待 Tushare 当天 `000688.SH` 官方日线，生成网页报告并归档到 `analysis/kcb50/daily_close_reports/`。
- 科创50任务不发雪球。

数据：

- 指数代码：`000688.SH`，科创50。
- 数据源：Tushare `index_daily`；`morning-close` 额外使用 `realtime_quote` 生成当天盘中/中午报告。
- 缓存：`data/raw/index_daily/` 下的 `000688_SH_20191231_*.parquet` 等文件，文件名随最新 end_date 变化。
- 基准：`000300.SH` 沪深300、`399006.SZ` 创业板指。
- 输出目录：`analysis/kcb50/`。

评分口径：

- 因科创50历史较短，评分使用短周期温度模型：60日价格位置、60日回撤、20日均线偏离、RSI14、10/15/20日涨幅、20日波动、20日相对沪深300和创业板。
- 每个指标使用截至当日可见的扩展分位，至少 20 个有效样本后出分，避免未来函数。

生产策略固定机制（2026-06-10 起）：

- 每日海选第一名随新数据漂移（2026-06-05 选中 `weekly_pure_momentum_ret15_th0.04` 提示清仓，2026-06-08 起换成 `monthly_band_base0.0_ma25_low3.0_band0.02` 提示满仓），仓位提示来回翻转，因此驱动仓位的生产策略改为固定在 `config/kcb50_production_strategy.json`。
- 海选网格每日照常计算，但只作研究参考；报告会同时显示生产策略和当日海选第一名。
- 生产策略不满足筛选目标时，报告和 stdout 输出 ⚠️ 告警，但不自动切换；换策略需人工修改配置文件并记录原因。
- 配置文件缺失或策略名不在候选集中时，退回自动海选并在报告中告警。

当前固定的生产策略：

- 策略名：`monthly_band_base0.0_ma25_low3.0_band0.02`。
- 规则：每月最后一个交易日确认；收盘价突破 MA25 上方 2% 或评分 <= 3.0 时满仓；跌破 MA25 下方 2% 且评分 > 3.0 时仓位 0% 进现金管理；其他情况保持上一目标。
- 只做多、不做空、不加杠杆，仓位限制 0%-100%；信号收盘后确认，下一交易日执行。
- 单次仓位变化成本：0.10%；空仓现金年化：2.00%。

2026-06-10 报告中的全样本结果（数据截至 2026-06-09）：

```text
策略年化收益：18.29%
持有不动年化收益：4.59%
策略最大回撤：-27.76%
持有不动最大回撤：-62.7%
2022-2023 年化：-7.33%（唯一不达标项，报告持续告警）
2024 至今年化：+50.86%
年均换手：5.1 次
```

重要 caveat：

- 样本期短（2019 年底起），达标线（全样本年化 >= 15% 且各分段为正）对候选高度敏感；2026-06-09 起 14983 个候选中达标数为 0。
- 选择月度均线带的理由：参数邻域（ma30/base0.1/low3.5）均排进前 10，属于平台而非孤峰；月度确认 + 迟滞带换手低；与 2026-06-08 起的线上报告连续。
- 已知缺口是 2022-2023 分段为负；若该缺口长期存在或明显跑输研究第一名，应人工重新评估固定配置。

2026-06 科创50防过拟合结论：

- 详见 `analysis/kcb50/robust_research/kcb50_robust_strategy_research.md`（注意 `analysis/kcb50/` 整体被 gitignore，默认不跟踪）。
- IS 年化排名与 OOS 年化排名 Spearman 约 -0.028，回测排名对未来表现几乎没有预测力。
- 持续重选第一名的 walk-forward 年化大约 2%-6%，不创造稳定价值；固定生产策略可维持，但这是人工风险偏好的固定选择，不是统计显著的“更强策略”。
- 防守型备选是 `weekly_pure_momentum_base0.00_ret15_th0.04`，2022-2023 更稳、回撤更小，但全样本盈利能力低于生产策略；是否切换属于人工决策。

## 11. 雪球发帖

2026-12-01 用户要求：后续雪球文案去掉“当前提示”整段仓位动作，只保留标的、收盘时间、评分及评分区间。修改入口为 `scripts/build_h30269_xueqiu_post.py`。

发帖脚本：

```bash
cd /mnt/ssd01/stocks
source .venv/bin/activate
scripts/post_xueqiu_status.py \
  --text-file analysis/h30269/xueqiu_posts/<file>.txt \
  --session-label morning-close \
  --trade-date YYYYMMDD
```

只验证登录态/文本，不发布：

```bash
cd /mnt/ssd01/stocks
source .venv/bin/activate
scripts/post_xueqiu_status.py \
  --text-file analysis/h30269/xueqiu_posts/<file>.txt \
  --session-label debug \
  --trade-date YYYYMMDD \
  --validate-only
```

干跑：

```bash
cd /mnt/ssd01/stocks
source .venv/bin/activate
scripts/post_xueqiu_status.py \
  --text-file analysis/h30269/xueqiu_posts/<file>.txt \
  --session-label debug \
  --trade-date YYYYMMDD \
  --dry-run
```

正确 HTTP 流程：

1. `GET https://xueqiu.com/provider/session/token.json?api_path=%2Fstatuses%2Fupdate.json` 取 `session_token`。
2. `POST https://xueqiu.com/statuses/update.json`，表单包含 `status`、`allow_reward=false`、`ai_disclose=0`、`session_token`。

`post_xueqiu_status.py` 已内置上述流程。2026-10-19 修补：HTTP 响应中的 `Set-Cookie` 会更新 `.env`，发送时重新读取取令牌后更新的 Cookie；JSON 错误或 HTML 不再仅凭 HTTP 200 视为成功，发布必须返回帖子 ID。`--validate-only` 同时检查发送令牌和文本，已发帖的时段也可真实校验。

取令牌时的 `400016`、访问验证页面，以及明确的 `400019` 拒绝会调用 `xueqiu_waf_refresh.py --write-env`，最多刷新并重试一次。网络异常、发布结果不明不自动重发。刷新使用本机 Google Chrome，优先连接 `127.0.0.1:9223`，否则使用 `run/xueqiu_chrome_profile/` 持久资料无界面启动；不再创建全新的临时登录环境。当前依赖 `playwright>=1.46,<2`。刷新确认发送令牌有效后才保存 Cookie 和实际 User-Agent，账号不一致则停止。

2026-10-22 补充修复：实测令牌请求会从 `xueqiu.com` 跳转至 `www.xueqiu.com`，浏览器上下文取令牌成功，但独立请求只携带扁平 Cookie 头仍失败。完整 Cookie（保留域、路径、有效期）导入 Playwright 独立 HTTP Cookie jar 后成功。正式发送优先使用 `run/xueqiu_http_session.json` 中的完整会话，不手动覆盖 Cookie 头，正常发送无需启动浏览器。会话文件以 `600` 权限原子写入且被 git 忽略；成功响应更新完整会话与兼容 `.env`，失败响应不覆盖已验证会话。刷新必须同时通过正式独立 HTTP 链路校验才记成功，摘要含 `checked_at` 和 `production_transport_checked`。旧的仅 `.env` 配置会在成功刷新后迁移。

告警区分 `cookie_invalid` 和 `verification_required`，后者需要用户在相同 Chrome 资料目录中完成人机验证，不能用自动刷新替代。刷新日志只保存状态摘要。回归检查：`.venv/bin/python -m unittest discover -s tests -v`。

相关文件：

- `logs/xueqiu_post_history.jsonl`
- `logs/xueqiu_cookie_alert.json`
- `logs/xueqiu_waf_refresh.json`
- `run/xueqiu_http_session.json`（凭据，不打印或提交）
- `analysis/h30269/xueqiu_posts/`

重复保护：

- 所有以 `posted` 开头的状态都应视为已发布，包括历史 `posted_via_chrome`。
- 发布仍使用 HTTP 接口；本机专用 Chrome 仅用于必要时恢复登录态和人工验证。

最新实测：

- 2026-10-22 morning-close：修复跨域跳转的 Cookie 处理后补发成功（ID `413374740`），关闭登录浏览器后正式 HTTP 令牌和文本校验仍通过；回归测试包含真实跨主机跳转。
- 2026-06-04 morning-close：HTTP 发帖成功。
- 2026-06-04 afternoon-close：HTTP 发帖成功。
- 2026-06-05 morning-close：HTTP 发帖成功。
- 2026-06-10 morning-close：曾因 `400016` Cookie 失效失败；用户在临时 Chrome 登录后已更新 `.env` 的 `XUEQIU_COOKIE_B64`，`validate-only` 返回 200，并已补发成功（雪球返回 ID `393977733`）。
- 2026-06-03 曾出现 `400019`，后续已通过正确 session token 流程解决。

## 12. 定时任务

本机 `crontab -l` 实测：

```cron
0 20 * * 1-5 cd /mnt/ssd01/stocks && /mnt/ssd01/stocks/scripts/run_fetch.sh >> /mnt/ssd01/stocks/logs/cron.log 2>&1 # a-share-roe-pe-fetch
@reboot cd /mnt/ssd01/stocks && /mnt/ssd01/stocks/scripts/start_query_server.sh >> /mnt/ssd01/stocks/logs/query_server_boot.log 2>&1 # a-share-query-server
45 20 * * 1-5 cd /mnt/ssd01/stocks && /mnt/ssd01/stocks/scripts/run_fetch_hk.sh >> /mnt/ssd01/stocks/logs/hk_fetch.log 2>&1 # hk-roe-pe-fetch
0 10 * * 1-5 cd /mnt/ssd01/stocks && /mnt/ssd01/stocks/scripts/run_h30269_action_report.sh 10:00 >> /mnt/ssd01/stocks/logs/h30269_action_report.log 2>&1 # h30269-action-report
35 11 * * 1-5 cd /mnt/ssd01/stocks && /mnt/ssd01/stocks/scripts/run_h30269_action_report.sh morning-close >> /mnt/ssd01/stocks/logs/h30269_action_report.log 2>&1 # h30269-action-report
30 18 * * 1-5 cd /mnt/ssd01/stocks && /mnt/ssd01/stocks/scripts/run_h30269_action_report.sh afternoon-close >> /mnt/ssd01/stocks/logs/h30269_action_report.log 2>&1 # h30269-action-report
15 9 * * 1-5 cd /mnt/ssd01/stocks && /mnt/ssd01/stocks/scripts/smoke_check.sh >> /mnt/ssd01/stocks/logs/smoke_check.log 2>&1 # stocks-smoke-check
50 19 * * 1-5 cd /mnt/ssd01/stocks && /mnt/ssd01/stocks/scripts/smoke_check.sh >> /mnt/ssd01/stocks/logs/smoke_check.log 2>&1 # stocks-smoke-check
30 22 * * 1-5 cd /mnt/ssd01/stocks && /mnt/ssd01/stocks/scripts/run_backup.sh >> /mnt/ssd01/stocks/logs/backup.log 2>&1 # stocks-backup
35 11 * * 1-5 cd /mnt/ssd01/stocks && /mnt/ssd01/stocks/scripts/run_kcb50_action_report.sh morning-close >> /mnt/ssd01/stocks/logs/kcb50_action_report.log 2>&1 # kcb50-action-report
30 18 * * 1-5 cd /mnt/ssd01/stocks && /mnt/ssd01/stocks/scripts/run_kcb50_action_report.sh afternoon-close >> /mnt/ssd01/stocks/logs/kcb50_action_report.log 2>&1 # kcb50-action-report
```

时间区：本机 `date` 显示 `CST +0800`。这些 cron 时间按本机时区执行。

## 13. 常用检查

服务检查：

```bash
cd /mnt/ssd01/stocks
pgrep -af query_server.py
ss -ltnp | grep 8088
curl -s http://127.0.0.1:8088/health
curl -s http://127.0.0.1:8088/ | head
curl -s http://127.0.0.1:8088/h30269 | head
```

日志：

```bash
tail -n 200 logs/query_server.log
tail -n 200 logs/cron.log
tail -n 200 logs/fetch_roe_pe.log
tail -n 200 logs/fetch_hk_roe_pe.log
tail -n 200 logs/h30269_action_report.log
tail -n 30 logs/xueqiu_post_history.jsonl
cat logs/xueqiu_cookie_alert.json 2>/dev/null || echo "no alert"
```

DuckDB 检查：

```bash
cd /mnt/ssd01/stocks
.venv/bin/python - <<'PY'
import duckdb
con = duckdb.connect('db/a_share_factors.duckdb', read_only=True)
print(con.execute('show tables').fetchall())
for t in ['factor_daily', 'hk_factor_daily']:
    print(t, con.execute(f'''
        select min(snapshot_trade_date), max(snapshot_trade_date),
               count(distinct snapshot_trade_date), count(*)
        from {t}
    ''').fetchall()[0])
PY
```

H30269 手动验证：

```bash
scripts/run_h30269_action_report.sh 10:00
scripts/run_h30269_action_report.sh morning-close
H30269_OFFICIAL_DAILY_MAX_ATTEMPTS=1 scripts/run_h30269_action_report.sh afternoon-close
```

注意：真实 `morning-close` 和 `afternoon-close` 会发雪球。调试时如不想发帖，单独跑下游脚本或使用 `post_xueqiu_status.py --dry-run/--validate-only`。

备份脚本：

```bash
cd /mnt/ssd01/stocks
scripts/run_backup.sh
```

默认备份目录为 `backups/`，包含 `.env`、`db/a_share_factors.duckdb`、H30269 收盘归档、雪球发帖历史和 crontab 快照。归档文件权限为 `600`，备份目录权限为 `700`，默认保留 30 天。

维护 cron：

```bash
cd /mnt/ssd01/stocks
scripts/install_maintenance_cron.sh
```

安装后会在交易日 09:15 和 19:50 运行巡检，在交易日 22:30 运行备份。

## 14. 排障优先级

查询页打不开：

1. `pgrep -af query_server.py`
2. `ss -ltnp | grep 8088`
3. `curl -s http://127.0.0.1:8088/health`
4. 查 `logs/query_server.log`
5. 查公网映射 `guomxin.imwork.net:8088` 是否仍指向本机

A 股/港股数据没更新：

1. 确认当日是否交易日。
2. 确认 `.env` 有 `TUSHARE_TOKEN`，但不要打印值。
3. 查 `logs/cron.log`、`logs/fetch_roe_pe.log`、`logs/hk_fetch.log`、`logs/fetch_hk_roe_pe.log`。
4. 查 `data/factors/*YYYYMMDD*` 是否生成。
5. 查 DuckDB 最新 `snapshot_trade_date`。

H30269 收盘日期不对：

1. 查 `logs/h30269_action_report.log`。
2. 对 `afternoon-close`，必须看到 `official daily data is ready for YYYYMMDD` 才应生成当天收盘报告。
3. 如果官方日线没更新，脚本应保留上一份报告并退出。

雪球发帖失败：

1. 查 `logs/xueqiu_post_history.jsonl`。
2. 查 `logs/xueqiu_cookie_alert.json`。
3. 对 `400016`、`400019` 或访问保护，可先手动刷新一次；若提示 `verification_required`，先在专用 Chrome 中完成人机验证再刷新：

   ```bash
   cd /mnt/ssd01/stocks
   source .venv/bin/activate
   .venv/bin/python scripts/xueqiu_waf_refresh.py --write-env
   ```

4. 再用 `post_xueqiu_status.py --validate-only` 验证。
5. 发帖仍走 HTTP 接口，Chrome 仅恢复登录态；发布结果不明时先人工核实，不盲目补发。

## 15. 后续开发习惯

- 修改前先读真实文件；`CODEX_HANDOFF.md` 只当历史背景。
- 手动跑命令优先使用 `scripts/*.sh` 包装入口，避免系统 Python 3.7。
- 涉及 `.env`、雪球发帖、删除帖、crontab、覆盖历史报告前，先确认用户意图。
- 代码里已有 `__pycache__`，但目录不是 git 仓库，暂时不需要清理，除非后续建立版本管理规则。
- 现在日志里有外部 `CONNECT` 探测请求，`query_server.py` 会返回 501；这不一定是业务故障，但如果公网暴露继续使用，后续可考虑加反向代理、访问控制或更明确的日志降噪。
- 如要做较大改动，建议先补一个最小 smoke test 清单：健康检查、A 股代码查询、港股代码查询、H30269 页面、DuckDB 最新日期、雪球 validate-only。
